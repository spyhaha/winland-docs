# ПРОМЫШЛЕННАЯ СПЕЦИФИКАЦИЯ ХРАНЕНИЯ ДАННЫХ: СХЕМА `POSTGRESQL 17`, БИНАРНЫЙ ФОРМАТ `WORLD_SAVE.BIN` И ЖУРНАЛ ВОССТАНОВЛЕНИЯ

**Статус документа:** `PRODUCTION_SPEC`
**Назначение:** Задать поколоночную структуру всех таблиц БД, индексов, внешних ключей, формат файла локального сохранения `world_save.bin` и атомарный протокол записи, исключающий повреждение сейва или дюп предметов при отключении питания/крэше сервера.

---

## 1. КОНТРАКТ ИНТЕРФЕЙСА ХРАНИЛИЩА `WorldStorage` (ЕДИНЫЙ ДЛЯ LOCAL И PROD)

Ядро `sim_core` никогда не вызывает SQL напрямую — оно отдаёт в конце тика (Фаза 14) пакет `PersistenceCommitBatch`, который обрабатывается одной из двух реализаций:
1. **`LocalFileStorage` (Режим `--local` для первого билда на Windows):**
   - Запись строго через паттерн **Атомарной Подмены (`Write-Temp-Fsync-Rename`)**: сериализация среза со сжатием `zstd (level 3)` во временный файл `world_save.bin.tmp` → принудительный сброс буфера ОС на диск (`flush/sync_all`) → атомарное переименование `world_save.bin.tmp` поверх `world_save.bin` (с хранением предыдущей копии `world_save.bin.bak`).
   - Даже если выдернуть шнур питания ПК ровно в миллисекунду сохранения, основной файл `world_save.bin` никогда не окажется обрезанным наполовину!
   - Заголовок `world_save.bin` (`32 байта`): `magic: "WLSAVE01" (8B)`, `format_version: u32`, `planet_seed: u64`, `saved_at_tick: u64`, `crc32_uncompressed: u32`.
2. **`PostgresStorage` (Режим `--prod` для Бета-сервера и ММО на VPS):**
   - Пул соединений `8..16` коннектов; уровень изоляции для финансовых/предметных операций — `READ COMMITTED` с явными строковыми блокировками `FOR UPDATE` в порядке возрастания `EntityID` (исключает `Deadlock`!).

---

## 2. ПОЛНАЯ ПОКОЛОНОЧНАЯ СХЕМА БАЗЫ ДАННЫХ `POSTGRESQL 17` (10 ТАБЛИЦ, ВЕРСИОНИРОВАННЫЕ БЛОБЫ)

> **Стандарт обратной совместимости бинарных полей (`Versioned Blob Header`):** каждый `BYTEA`-блоб в БД и в `world_save.bin` начинается с 4-байтного префикса `[blob_schema_ver: u16, element_count: u16]`, чтобы добавление новых ресурсов или слотов в будущих патчах читалось со старых сохранений без бинарной поломки!

### Таблица 1. `world_state` (Глобальный паспорт планеты — ровно 1 строка)
| Колонка | Тип SQL | Null? | Ключ / Ограничение | Назначение |
| :--- | :--- | :-: | :--- | :--- |
| `world_id` | `SMALLINT` | `NOT NULL` | `PK`, `CHECK (world_id = 1)` | Гарантия единственной записи мира |
| `planet_seed` | `BIGINT` | `NOT NULL` | Неизменяемое | 64-битный `PlanetSeed` |
| `scale_tier` | `SMALLINT` | `NOT NULL` | `0, 1, 2` | Размер сетки планеты (`64 / 384 / 6144` региона) |
| `current_tick` | `BIGINT` | `NOT NULL` | `>= 0` | Последний сохранённый 20-Гц тик сервера |
| `current_season` | `SMALLINT` | `NOT NULL` | `0..3` | `0=Spring, 1=Summer, 2=Autumn, 3=Winter` |
| `next_entity_uid` | `BIGINT` | `NOT NULL` | Монотонный счётчик | Выдача глобальных уникальных `EntityID` без коллизий |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `DEFAULT NOW()` | Метка времени последнего чекпоинта |

### Таблица 2. `accounts` (Авторизация, инвайты ЗБТ и привязка `1 Игрок = 1 Держава`)
| Колонка | Тип SQL | Null? | Ключ / Индекс | Назначение |
| :--- | :--- | :-: | :--- | :--- |
| `account_id` | `BIGSERIAL` | `NOT NULL` | `PK` | Уникальный ID игрока |
| `login_lower` | `VARCHAR(32)` | `NOT NULL` | `UNIQUE INDEX` | Логин в нижнем регистре |
| `password_argon2` | `VARCHAR(128)`| `NOT NULL` | — | Хеш пароля `Argon2id` (соль внутри строки) |
| `invite_code_used` | `VARCHAR(24)` | `NULL` | `INDEX` | Использованный ключ доступа на ЗБТ |
| `role_flags` | `SMALLINT` | `NOT NULL` | `DEFAULT 0` | `0=Player`, `1=Moderator`, `2=ServerAdmin`, `8=Banned` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | — | Дата регистрации |
| `last_login_at` | `TIMESTAMPTZ` | `NULL` | — | Последний вход в игру |

### Таблица 3. `polities` (Державы игроков, Казна и Дерево Технологий)
| Колонка | Тип SQL | Null? | Ключ / Индекс | Назначение |
| :--- | :--- | :-: | :--- | :--- |
| `polity_id` | `SERIAL` | `NOT NULL` | `PK` | ID Державы (`>= 1`) |
| `owner_account_id` | `BIGINT` | `NOT NULL` | `UNIQUE FK -> accounts` | Строгий инвариант БД: **`1 Аккаунт = ровно 1 Держава`**! |
| `polity_name` | `VARCHAR(32)` | `NOT NULL` | `UNIQUE INDEX` | Уникальное название Державы на карте |
| `primary_color_rgb` | `INTEGER` | `NOT NULL` | — | Основной цвет территории и щитов |
| `secondary_color_rgb`| `INTEGER` | `NOT NULL` | — | Дополнительный цвет знамени |
| `emblem_id` | `SMALLINT` | `NOT NULL` | — | Индекс геральдического символа |
| `treasury_silver` | `BIGINT` | `NOT NULL` | `CHECK (treasury_silver >= 0)` | Баланс Казны Державы в серебряных монетах |
| `unlocked_tech_128b` | `BYTEA` | `NOT NULL` | `CHECK (octet_length = 16)` | 128-битная маска изученных технологий (не сгорает при разгроме!) |
| `active_tech_id` | `SMALLINT` | `NOT NULL` | `DEFAULT 0` | Текущее исследование (`0` = не выбрано) |
| `research_points_acc`| `INTEGER` | `NOT NULL` | `DEFAULT 0` | Накопленные Очки Знаний в текущем исследовании |
| `default_passage` | `SMALLINT` | `NOT NULL` | `0..3` | Закон прохода по умолчанию |
| `default_toll_silver`| `INTEGER` | `NOT NULL` | `0..5000` | Плата за проход по умолчанию |
| `default_tariff_pct` | `SMALLINT` | `NOT NULL` | `CHECK (0..30)` | Таможенная пошлина `%` по умолчанию |
| `shield_until_tick` | `BIGINT` | `NOT NULL` | `DEFAULT 0` | Тик окончания **24-часового щита защиты** новой/возрождённой Державы (`0` = снят) |
| `alliance_id` | `INTEGER` | `NULL` | `FK -> alliances`, `INDEX` | Текущий Альянс (`NULL` = вне блоков) |

### Таблица 4. `alliances_and_treaties` (Альянсы, индивидуальные законы границ и Anti-Backstab таймеры)
- `alliances`: `alliance_id (PK)`, `alliance_name VARCHAR(32) UNIQUE`, `tag VARCHAR(4) UNIQUE`, `leader_polity_id INT`, `governance_mode SMALLINT (0=Hegemon, 1=Council)`, `map_color_rgb INT`.
- `polity_relations`: составной ключ `(polity_a_id, polity_b_id)`: `relation_state SMALLINT (0=Neutral, 1=TradePact, 2=War, 3=DissolutionTruce)`, `custom_passage SMALLINT`, `custom_tariff_pct SMALLINT`, **`truce_until_tick BIGINT`** *(хранит 60-минутный запрет удара в спину после выхода из Альянса и 15-минутную задержку повышения пошлин!)*.

### Таблица 5. `rulers` (Физический юнит Правителя, его экипировка и 5 навыков)
| Колонка | Тип SQL | Null? | Ключ | Назначение |
| :--- | :--- | :-: | :--- | :--- |
| `ruler_entity_id` | `BIGINT` | `NOT NULL` | `PK` | Глобальный `EntityID` юнита Правителя |
| `polity_id` | `INTEGER` | `NOT NULL` | `UNIQUE FK -> polities` | Принадлежность Державе |
| `region_id` | `INTEGER` | `NOT NULL` | `INDEX` | Текущий регион нахождения |
| `pos_x_m` / `pos_y_m`| `REAL` | `NOT NULL` | — | Координаты в регионе (`0.0 .. 2048.0`) |
| `hp_current` | `SMALLINT` | `NOT NULL` | — | Текущее здоровье (`0` = ждёт респавна в столице) |
| `respawn_ready_tick` | `BIGINT` | `NOT NULL` | `DEFAULT 0` | Кулдаун возрождения (растёт при смерти внутри осаждённого замка) |
| `attached_division_id`| `BIGINT` | `NULL` | — | К какой дивизии прикреплён командиром |
| `equipped_items_blob`| `BYTEA` | `NOT NULL` | `5 слотов × 16B = 80B` | Шлем, Доспех, Оружие, Щит, Боевой конь (выпадают при смерти!) |
| `bag_items_blob` | `BYTEA` | `NOT NULL` | `До 16 слотов × 16B` | Личная сумка Правителя (выпадает при смерти!) |
| `skills_xp_5x4b` | `BYTEA` | `NOT NULL` | `20 байт (5 × u32)` | Опыт 5 навыков: `[Command, Combat, Stewardship, Commerce, SiegeMarch]` |

### Таблица 6. `region_deltas_and_roads` (Изменения природы, лесопосадки, фауна и дорожная сеть региона)
- `region_id (INT PK)`, `authority_epoch (BIGINT NOT NULL)`, `chopped_64chunks_4kb (BYTEA NOT NULL — взрослые срубленные деревья)`, **`saplings_planted_blob (BYTEA — высаженные Лесничим саженцы с тиком созревания +2 сезона)`**, **`depleted_veins_blob (BYTEA — конечный остаток руды/камня/глины в жилах)`**, **`wildlife_herds_blob (BYTEA — текущая популяция зверей/рыбы)`**, **`roads_grid_8m_blob (BYTEA zstd — сетка грунтовых и каменных дорог 256×256)`**.

### Таблица 7. `settlements` (Города, Специализации, Склады 34 ресурсов и Модули замков)
| Колонка | Тип SQL | Null? | Ключ / Индекс | Назначение |
| :--- | :--- | :-: | :--- | :--- |
| `settlement_id` | `SERIAL` | `NOT NULL` | `PK` | ID поселения |
| `polity_id` | `INTEGER` | `NOT NULL` | `FK -> polities`, `INDEX` | Владеющая Держава |
| `region_id` | `INTEGER` | `NOT NULL` | `INDEX` | В каком регионе стоит центр города |
| `center_x_m` / `center_y_m`| `REAL` | `NOT NULL` | — | Центр Ратуши / Донжона (вершина полигона территории Державы!) |
| `settlement_name` | `VARCHAR(32)` | `NOT NULL` | — | Название города |
| `is_capital` | `BOOLEAN` | `NOT NULL` | — | Флаг столицы Державы |
| `tier` | `SMALLINT` | `NOT NULL` | `CHECK (1..6)` | Ступень развития (`I .. VI`) |
| `specialization` | `SMALLINT` | `NOT NULL` | `CHECK (0..5)` | `0=Balanced, 1=Farm, 2=Industrial, 3=Military, 4=Fortress, 5=Port` |
| `pop_by_job_blob` | `BYTEA` | `NOT NULL` | `12 × u16 = 24B` | Точное число живых жителей по 12 профессиям |
| `satisfaction_pct` | `SMALLINT` | `NOT NULL` | `0..100` | Довольство населения |
| `stocks_34_blob` | `BYTEA` | `NOT NULL` | `34 × u32 = 136B` | Авторитетный баланс всех 34 ресурсов на складах города |
| `structures_blob` | `BYTEA` | `NOT NULL` | `N × 24B (zstd)` | Прямой массив `StructureModuleRecord[24B]` всех зданий, стен и проломов (`+last_hit_tick` в runtime для 60-сек запрета ремонта)! |
| `garrison_doctrine_blob`| `BYTEA` | `NOT NULL` | `72 байта` | Настройки ИИ обороны 24/7 для оффлайна |
| `occupation_until_tick`| `BIGINT` | `NOT NULL` | `DEFAULT 0` | Тик окончания 60-минутной оккупации после захвата (`-50%` выработки, запрет рекрутинга) |
| `soil_fertility_pct` | `SMALLINT` | `NOT NULL` | `DEFAULT 100` | Текущее плодородие пашен города (`40..100%`, севооборот) |

### Таблица 8. `divisions_vessels_and_wagons` (Дивизии, Походные Обозы снабжения и Корабли)
- `division_id (BIGINT PK)`, `polity_id (INT FK, INDEX)`, `division_name VARCHAR(32)`, `region_id (INT INDEX)`, `pos_x_m REAL`, `pos_y_m REAL`, `facing_millirad SMALLINT`, `formation SMALLINT`, `rank_width SMALLINT`, `morale_pct SMALLINT`, **`carried_rations SMALLINT`**, **`carried_ammo_permille SMALLINT`**, `experience_xp INT`, `active_order_blob BYTEA`, **`soldier_slots_blob BYTEA`** *(массив `SoldierSlot[32B]`)*, `battle_chronicle_jsonb JSONB`, `embarked_on_vessel_id BIGINT NULL`.
- `baggage_wagons` (Походные военные обозы): `wagon_id (BIGINT PK)`, `polity_id INT`, `region_id INT`, `pos_x_m REAL`, `pos_y_m REAL`, `rations_stored SMALLINT (0..800)`, `ammo_batches_stored SMALLINT`, `home_settlement_id INT`, `auto_shuttle_pct SMALLINT`.
- `vessels`: `vessel_id (BIGINT PK)`, `polity_id (INT FK)`, `ship_class SMALLINT (1..6)`, `region_id INT`, `pos_x_m REAL`, `pos_y_m REAL`, `hull_hp SMALLINT`, `sail_hp SMALLINT`, `cargo_34_blob BYTEA (136B)`.

### Таблица 9. `caravans_offers_and_corpses` (Торговые ордера, Караваны в пути с Escrow и Трупы с лутом)
- `trade_offers`: `offer_id (BIGSERIAL PK)`, `settlement_id (INT FK)`, `sell_res_id SMALLINT`, `reserved_qty INT`, `available_qty INT`, `payment_mode SMALLINT`, `price_res_id SMALLINT`, `unit_price INT`, `alliance_only BOOLEAN`.
- `active_caravans`: `caravan_id (BIGINT PK)`, `buyer_polity_id INT`, `seller_polity_id INT`, `origin_settlement_id INT`, `target_settlement_id INT`, `region_id INT`, `pos_x_m REAL`, `pos_y_m REAL`, `phase SMALLINT (0=Outbound, 1=ReturningWithGoods)`, **`escrow_silver BIGINT`**, **`cargo_34_blob BYTEA (136B)`**, `escort_division_id BIGINT NULL`.
- `world_containers` (трупы Правителей и сундуки лагерей разбойников): `container_id (BIGINT PK)`, `region_id INT`, `pos_x_m REAL`, `pos_y_m REAL`, `items_blob BYTEA`, `expires_at_tick BIGINT`.

### Таблица 10. `internal_supply_lines_and_offline_logs` (Внутренние авто-обозы Державы и дайджест оффлайн-событий)
- `internal_supply_lines`: `line_id (SERIAL PK)`, `polity_id (INT FK)`, `origin_settlement_id INT`, `target_settlement_id INT`, `mode SMALLINT (0=Schedule, 1=Quota)`, `rules_4items_blob BYTEA`.
- `offline_event_digest`: `log_id (BIGSERIAL PK)`, `polity_id (INT INDEX)`, `happened_at_tick BIGINT`, `event_kind SMALLINT`, `silver_delta INT`, `summary_text VARCHAR(160)`.
