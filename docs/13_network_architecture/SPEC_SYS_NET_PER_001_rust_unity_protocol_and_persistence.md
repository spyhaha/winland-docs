# ПОЛНАЯ СПЕЦИФИКАЦИЯ: СЕТЕВОЙ ПРОТОКОЛ `RUST ↔ UNITY 6`, НАТИВНЫЙ МОСТ ГЕНЕРАЦИИ И СХЕМА СОХРАНЕНИЯ В `POSTGRESQL` (`SYS-NET-001`, `SYS-PER-001`)

**Идентификатор системы:** `SYS-NET-001` (Сеть и репликация) + `SYS-PER-001` (Хранение и БД)
**Раздел Master Document:** `# 13 — Network Architecture` / `# 14 — Backend & Infrastructure`
**Категория статуса:** `УТВЕРЖДЕНО` по стеку (`ADR-0013`, `ADR-0019`); протокол пакетов и таблиц — `ПРЕДЛОЖЕНО` как стандарт реализации для ИИ-агента на Windows.
**Зрелость документа:** `SPEC_APPROVED` *(Точные побайтовые коды операций `OpCode 0x0101..0x020F` и финальная поколоночная схема из **10 таблиц `PostgreSQL 17`** зафиксированы в [`HARD_SPEC_WIRE_PROTOCOL_OPCODES_AND_ERRORS.md`](HARD_SPEC_WIRE_PROTOCOL_OPCODES_AND_ERRORS.md) и [`../14_backend_and_infrastructure/HARD_SPEC_POSTGRES_SCHEMA_AND_BINARY_BLOBS.md`](../14_backend_and_infrastructure/HARD_SPEC_POSTGRES_SCHEMA_AND_BINARY_BLOBS.md) — при любых расхождениях приоритет имеют файлы `HARD_SPEC_*`!).*

---

## КАНОНИЧЕСКАЯ АРХИТЕКТУРА СИСТЕМЫ (`[STRUCT: Network & Persistence | Rev: r1]`)
- Компактный бинарный обмен между авторитетным `Rust-сервером` и клиентом `Unity 6` без лишних аллокаций памяти (абстракция транспорта: `TCP_NODELAY` для локального старта с прозрачным переключением на `QUIC / UDP` для сетевой игры) + единый нативный модуль генерации планеты `planet_gen.dll` и транзакционное хранение мира. *(Все конкретные форматы пакетов и таблиц служат логическим ориентиром — ИИ-разработчик вправе адаптировать сериализацию под свою кодовую базу при сохранении полноты данных и серверных проверок).*

---

## ПОЛНЫЙ СИСТЕМНЫЙ ЧЕРТЁЖ

### 1–3. Назначение, роль и 6 обязательных категорий сетевых данных
Система связывает авторитетный `Rust-сервер` с клиентами `Unity 6`, гарантируя защиту от читов (особенно MapHack в RTS-режиме!) и надёжное сохранение мира в `PostgreSQL`.

Все передаваемые по сети данные строго разделены на **6 категорий с разной частотой и приоритетом**:

| Категория | Что передаётся | Канал и частота | Кто получает (Interest Management) |
| :--- | :--- | :--- | :--- |
| **1. Критические состояния** | Инвентарь и смерть Правителя, баланс Казны и складов игрока, смена владельца поселения, указы Державы | `Reliable`, мгновенно с подтверждением | Только владелец (или участники события в зоне обзора) |
| **2. Часто изменяющиеся** | Позиция/курс знамени дивизии, позиция Правителя, прогресс захвата донжона в бою | `Unreliable Sequenced`, `10–20 Гц` | Клиенты, чья активная RTS-камера смотрит на регион **И** чьи войска физически видят объект сквозь туман войны |
| **3. Редко изменяющиеся** | Вершины геометрических полигонов Держав, ступени развития поселений, дипломатические статусы Альянсов, сезон | `Reliable`, только по факту изменения (дельта) | Все игроки (для стратегической карты известных земель) |
| **4. Декоративные данные** | Фаза взмаха флага, локальная пыль копыт, разлёт камней при разрушении стены | **0 байт по сети!** Вычисляется клиентом локально по факту движения/события | Локально на клиенте |
| **5. Дискретные события** | `SoldierSlotKilled`, `WallModuleBreached`, `ArrowVolleyFired`, `BorderTrespassAlert`, `DeltaTreeChopped` | `Reliable`, пакетно в конце серверного тика | Подписчики активного региона `Tier A` (или члены Альянса для тревоги) |
| **6. Сводки удалённых регионов** | Краткий статус своих далёких поселений и марширующих дивизий на боковой панели империи (численность, еда, прогресс марша) | `Reliable`, раз в `2–5 секунд` | Только владелец этих поселений и дивизий |

### 4. Нативный мост генерации планеты (`planet_gen` Rust → Unity 6 на Windows)
Чтобы никогда не писать алгоритм шумов, континентов и рек дважды (на Rust и на C#) и исключить малейшее расхождение высот земли между сервером и клиентом:
1. Модуль `server/crates/planet_gen` компилируется в два артефакта одновременно: как обычная Rust-библиотека для сервера и как нативная динамическая библиотека Windows **`planet_gen.dll`** с чистым C-интерфейсом (`cdylib`).
2. На стороне Unity 6 (`client/Assets/Plugins/x86_64/planet_gen.dll`) C#-клиент вызывает всего 3 чистые функции без выделения памяти (передавая указатель на заранее выделенный буфер `NativeArray`):
   - `pg_generate_macro_map(seed, scale_tier, out_regions_buffer)` — континенты, биомы и баффы/дебаффы для глобуса/карты;
   - `pg_generate_region_heightmap(seed, region_id, out_heights_f32_buffer)` — сетка высот региона для `Terrain / Mesh` в Unity;
   - `pg_generate_chunk_resources(seed, region_id, chunk_id, delta_bitmask, out_trees_and_ores_buffer)` — точные позиции живых деревьев и камней для GPU Instancing.

### 5–11. Контракт основных пакетов `Клиент → Сервер` и `Сервер → Клиент`
- **Команды Клиента (Сервер НЕ верит ни одной цифре, проверяя все права и ресурсы!):**
  - `Cmd_AuthAndJoin(Token, DesiredPolityName, BannerColors)`
  - `Cmd_FocusRtsCamera(AnchorType [Settlement/Division], AnchorEntityID)` — переключает подписку клиента на нужный регион и поднимает его в `Tier A`.
  - `Cmd_PlaceBuilding(SettlementID, BuildingType, LocalPos, Rotation)`
  - `Cmd_CreateOrReinforceDivision(SettlementID, TemplateConfig)`
  - `Cmd_IssueDivisionOrder(DivisionIDs[], OrderType, TargetPos, FormationWidth, Stance)`
  - `Cmd_MoveRulerUnit(TargetPos / AttachToDivisionID)`
  - `Cmd_SetPolityBorderLaw(TargetPolityOrDefault, PassageRule, TariffPercent)`
  - `Cmd_DispatchCaravan(OriginSettlementID, TargetSettlementID, CargoList, EscortDivisionID)`
  - `Cmd_AllianceAction(Create / Invite / Accept / DeclareWar)`
- **Ответы Сервера:**
  - `Msg_WorldWelcome(PlanetSeed, ScaleTier, CurrentSeason, PlayerPolityID, RulerEntityID)`
  - `Msg_PolityTerritoriesSnapshot(ListOfPolities[ID, Name, Color, PolygonVertices2D, TariffRate])`
  - `Msg_RegionHydratedSnapshot(RegionID, RegionDeltaBytes, BuildingsList, VisibleResidentsSummary)`
  - `Msg_DivisionsTickDelta(ServerTick, VisibleDivisions[ID, Pos2D, Angle, Formation, Morale, AliveBitmask])`
  - `Msg_CombatAndWorldEvents(EventsBatch[])`
  - `Msg_EmpireSidebarSummary(OwnSettlementsStatus[], OwnDivisionsStatus[], TreasuryBalance)`

### 12–17. Архитектура хранения в `PostgreSQL` и защита от потери данных (`SYS-PER-001`)

База данных `PostgreSQL` разделена на **8 компактных, строго нормализованных таблиц** без избыточности:

| Таблица БД | Ключ и назначение | Когда пишется на диск |
| :--- | :--- | :--- |
| `world_meta` | `world_id`: `planet_seed`, `scale_tier`, `current_calendar_tick`, `season` | Раз в минуту и при чистой остановке |
| `accounts_and_rulers` | `player_id`: логин/хеш, `polity_id`, `ruler_entity_id`, навыки Правителя, координаты, `equipment_blob`, `inventory_blob` | Транзакционно при смене экипировки, смерти, прокачке |
| `polities_and_alliances` | `polity_id`: имя Державы, герб, `treasury_balance`, таблица законов прохода/пошлин, `alliance_id` | Мгновенно (ACID) при каждом изменении казны, пошлин или договора |
| `diplomatic_treaties` | `treaty_id`: стороны, статус (`War/Truce/Trade/Alliance`), сроки действия | Мгновенно при заключении/разрыве |
| `region_deltas` | `region_id`: `version_epoch`, сжатый `zstd` бинарный пакет `delta_blob` (маски вырубленного леса, остатки рудных жил) | Пакетно раз в `30 сек` для «грязных» (`Dirty`) регионов и при выгрузке `Tier A → C` |
| `settlements_and_buildings` | `settlement_id`: `polity_id`, `region_id`, ступень `1..6`, пул населения по профессиям, `warehouses_blob`, массив модулей зданий/стен `[type, pos, stage, hp]` | Транзакционно при постройке/проломе стены/захвате + чекпоинт экономики раз в `30 сек` |
| `divisions` | `division_id`: `polity_id`, имя, опыт, мораль, маршрут/приказ, `soldier_slots_blob` (упакованные 32-байтные слоты живых бойцов), `battle_history_jsonb` | Мгновенно при наборе/роспуске/конце боя + чекпоинт раз в `30 сек` |
| `active_caravans_and_corpses` | `entity_id`: координаты на тракте/земле, владелец, защищённый `cargo_container_blob`, таймер истечения (для трупов) | Мгновенно (ACID) при отправке каравана, смерти Правителя или обыске трупа! |

### 18–24. Отказоустойчивость, рестарты, борьба с гонками и этапы реализации
- **Защита от дюпа предметов и серебра:** любые операции `Склад ↔ Караван`, `Казна Покупателя → Пошлина Транзитной Державы + Казна Продавца` и `Обыск трупа Правителя` выполняются внутри одной транзакции памяти Rust-сервера с немедленной записью в журнал `PostgreSQL`. Два игрока физически не могут забрать один меч с трупа, так как сервер обрабатывает команды строго последовательно в очереди тика региона.
- **Обработка обрыва связи (`Disconnect`):** если у игрока пропал интернет посреди боя, его соединение закрывается, подписка RTS-камеры очищается, но его **Правитель и Дивизии остаются в мире**: дивизии доигрывают бой под управлением тактического ИИ удержания позиции, а Правитель отступает вместе со своей гвардейской дивизией (никакого мгновенного телепорта из окружения выдёргиванием шнура!).
