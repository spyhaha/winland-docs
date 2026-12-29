# ПОБАЙТОВАЯ СПЕЦИФИКАЦИЯ СЕТЕВОГО ПРОТОКОЛА (`WIRE PROTOCOL & OPCODES REFERENCE`)

**Статус документа:** `PRODUCTION_SPEC`
**Порядок байт во всех пакетах:** Строго **`Little-Endian` (LE)** (нативен для x86_64 Windows и Linux, читается без перестановки байт).
**Кодировка всех строк:** `UTF-8` с префиксом длины `u16` в байтах (без завершающего нуля, жёсткий лимит имени Державы/Города/Дивизии `<= 48 байт`).

---

## 1. ЕДИНЫЙ БИНАРНЫЙ ЗАГОЛОВОК КАДРА (`16 БАЙТ` ПЕРЕД КАЖДЫМ ПАКЕТОМ)

Любое сообщение `Клиент → Сервер` и `Сервер → Клиент` (как по TCP в локальном прототипе, так и в потоках QUIC/UDP в бете) начинается с идентичного 16-байтного заголовка:

| Смещение | Поле | Тип | Значение и правила валидации |
| :-: | :--- | :-: | :--- |
| `00..01` | `protocol_magic` | `u16` | Константа `0x574C` (`"WL"`). Если не совпадает — немедленный разрыв соединения! |
| `02` | `protocol_version`| `u8` | Текущая версия протокола (`1` для `v0.1-local`, увеличивается при несовместимых изменениях). |
| `03` | `frame_flags` | `u8` | `Bit0: ZstdCompressedPayload` (включается автоматически, если `payload_len > 512 байт`), `Bit1: UrgentAlert`. |
| `04..05` | `opcode` | `u16` | Код операции из реестра ниже (`0x0100..0x01FF` — Клиент→Сервер; `0x0200..0x02FF` — Сервер→Клиент). |
| `06..07` | `request_seq` | `u16` | Монотонный номер команды клиента (возвращается сервером в `Msg_CommandAck/Error` для привязки ответа UI). |
| `08..11` | `server_tick` | `u32` | Текущий номер 20-герцового тика сервера (в пакетах клиента — последний известный клиенту тик сервера). |
| `12..15` | `payload_len` | `u32` | Размер тела пакета после заголовка в байтах. **Жёсткий потолок безопасности:** `<= 262 144 байт (256 КБ)` для `Client→Server` (защита от OOM-атаки переполнением буфера!). |

---

## 2. ПОЛНЫЙ РЕЕСТР КОМАНД `КЛИЕНТ → СЕРВЕР` (`OPCODES 0x0101 .. 0x012F`)

| OpCode | Имя пакета | Лимит частоты (`Rate-Limit`) | Точный пополевой состав `Payload` |
| :-: | :--- | :-: | :--- |
| `0x0101` | `Cmd_HandshakeAuth` | `2 / сек` | `client_version: u32`, `auth_mode: u8` (`0=LocalDevToken`, `1=LoginPass`, `2=SessionJWT`), `login_str: Str`, `secret_or_token: Str`, `invite_code: Str` |
| `0x0102` | `Cmd_FoundOrExilePolity`| `1 / сек` | `polity_name: Str(3..32)`, `primary_color_rgb: u32`, `secondary_color_rgb: u32`, `emblem_id: u16`, `spawn_mode: u8` (`0=RandomWild`, `1=AllySanctuary`), `ally_polity_id: u32` |
| `0x0103` | `Cmd_DeployFounderCart` | `2 / сек` | `cart_entity_id: u64`, `deploy_x_m: f32`, `deploy_y_m: f32`, `capital_name: Str`, `specialization: u8` (для 1-й столицы игнорируется и принудительно = `0 Balanced`) |
| `0x0104` | `Cmd_FocusCameraAnchor` | `10 / сек` | `anchor_kind: u8` (`0=Settlement`, `1=Division`, `2=Fleet`, `3=Ruler`), `anchor_id: u64` |
| `0x0105` | `Cmd_PlaceStructure` | `15 / сек` | `settlement_id: u32`, `archetype_id: u16`, `local_x_cm: i32`, `local_y_cm: i32`, `yaw_millirad: u16` |
| `0x0106` | `Cmd_DemolishOrRepair` | `10 / сек` | `settlement_id: u32`, `module_uid: u32`, `action: u8` (`0=Repair`, `1=Demolish`) |
| `0x0107` | `Cmd_AssignWorkers` | `15 / сек` | `settlement_id: u32`, `building_module_uid: u32`, `target_worker_count: u16` |
| `0x0108` | `Cmd_UpgradeSettlement` | `2 / сек` | `settlement_id: u32`, `chosen_specialization: u8` (`0..5`, применяется при выборе профиля для городов `2..N`) |
| `0x0109` | `Cmd_SelectResearch` | `4 / сек` | `tech_node_id: u16` |
| `0x010A` | `Cmd_SetBorderLaw` | `4 / сек` | `target_polity_id: u32` (`0 = правило по умолчанию для всех нейтралов`), `passage_policy: u8` (`0=Open, 1=Toll, 2=AllianceOnly, 3=Closed`), `transit_toll_silver: u16`, `trade_tariff_pct: u8` (`0..30`), `embargo_flag: u8` |
| `0x010B` | `Cmd_AllianceOp` | `2 / сек` | `op_type: u8` (`0=Create, 1=Invite, 2=Accept, 3=Leave, 4=Kick, 5=DeclareWar, 6=OfferTruce`), `target_id: u32`, `name_or_tag: Str`, `governance_mode: u8` (`0=Hegemon, 1=EqualCouncil`) |
| `0x010C` | `Cmd_PublishTradeOffer` | `5 / сек` | `settlement_id: u32`, `offer_slot: u8`, `sell_res_id: u16`, `sell_qty: u32`, `payment_mode: u8` (`0=Silver, 1=BarterRes`), `price_res_id: u16`, `unit_price: u32`, `alliance_only: u8` |
| `0x010D` | `Cmd_DispatchCaravan` | `4 / сек` | `origin_settlement_id: u32`, `target_settlement_id: u32`, `target_offer_id: u64`, `requested_batches: u16`, `via_sea_ship_id: u64` (`0=сухопутный обоз`), `escort_division_id: u64` |
| `0x010E` | `Cmd_MusterDivision` | `4 / сек` | `settlement_id: u32`, `division_name: Str`, `front_rank_troop_type: u8`, `front_slots: u8`, `rear_rank_troop_type: u8`, `rear_slots: u8` (сумма слотов `16..200`) |
| `0x010F` | `Cmd_ReinforceOrDisband`| `4 / сек` | `division_id: u64`, `action: u8` (`0=ReinforceFromGarrisonCity`, `1=DisbandToResidents`) |
| `0x0110` | `Cmd_DivisionTacticalOrder`| `25 / сек`| `count: u8 (1..32)`, `division_ids: u64[count]`, `order_kind: u8` (`0=MoveFormation, 1=AttackDivision, 2=AttackStructure, 3=ManWallModule, 4=BoardShip, 5=Hold, 6=Retreat`), `target_region_id: u32`, `line_start_x_m: f32`, `line_start_y_m: f32`, `line_end_x_m: f32`, `line_end_y_m: f32`, `formation_type: u8`, `stance: u8`, `target_entity_id: u64` |
| `0x0111` | `Cmd_RulerAction` | `15 / сек` | `action_kind: u8` (`0=MoveTo, 1=AttachToDivision, 2=Detach, 3=EquipItem, 4=LootCorpseContainer`), `target_x_m: f32`, `target_y_m: f32`, `target_entity_id: u64`, `item_slot: u8` |
| `0x0112` | `Cmd_SetGarrisonDoctrine`| `4 / сек`| `settlement_id: u32`, `wall_archer_div_ids: u64[4]`, `gate_reserve_div_ids: u64[4]`, `auto_sally_vs_trebuchets: u8` |
| `0x0113` | `Cmd_BuildVesselOrSiege`| `4 / сек` | `settlement_or_camp_id: u64`, `engine_or_ship_archetype: u16`, `qty: u8` |
| `0x0114` | `Cmd_CaptureResolution` | `2 / сек` | `captured_settlement_id: u32`, `decision: u8` (`0=AnnexToPolity`, `1=PillageWarehouses`, `2=RazeFortifications`) |
| `0x011F` | `Cmd_PingHeartbeat` | `2 / сек` | `client_timestamp_ms: u64` |

---

## 3. ПОЛНЫЙ РЕЕСТР ПАКЕТОВ `СЕРВЕР → КЛИЕНТ` (`OPCODES 0x0201 .. 0x021F`)

| OpCode | Имя пакета | Категория и частота | Точный пополевой состав `Payload` |
| :-: | :--- | :--- | :--- |
| `0x0201` | `Msg_AuthWelcome` | Кат. 1 (`Reliable`) | `account_id: u64`, `polity_id: u32` (`0` = нужно открыть Экран создания Державы!), `planet_seed: u64`, `scale_tier: u8`, `season: u8`, `ruler_entity_id: u64`, `unlocked_tech_bits_128: u8[16]` |
| `0x0202` | `Msg_CommandResult` | Кат. 1 (`Reliable`) | `echo_request_seq: u16`, `error_code: u16` (`0 = OK`, иначе код из Раздела 4), `created_entity_id: u64` |
| `0x0203` | `Msg_PolityBordersDelta`| Кат. 3 (`Reliable`) | `changed_polities_count: u16`, массив `[polity_id: u32, name: Str, color_primary: u32, alliance_id: u32, default_tariff_pct: u8, default_passage: u8, rings_count: u8, vertices_world_xy: (f32,f32)[]]` |
| `0x0204` | `Msg_RegionHydrated` | Кат. 1 (`Reliable`) | `region_id: u32`, `chopped_masks_64chunks: u8[64*64]`, `structures_count: u16`, массив `StructureModuleRecord[24B]`, `wild_camps_count: u8`, массив `[camp_id: u64, x: f32, y: f32, tier: u8]` |
| `0x0205` | `Msg_TacticalTickSnapshot`| Кат. 2 (`20 Гц`) | `region_id: u32`, `visible_divisions_count: u16`, массив по **`48 байт на дивизию`**: `[div_id: u64, owner_polity_id: u32, pos_x: f32, pos_y: f32, facing_millirad: u16, rank_width: u8, formation: u8, morale_pct: u8, fatigue_pct: u8, troop_front: u8, troop_rear: u8, alive_bitmask_200bits: u8[25], flags: u8]` + видимые `Правители` и `Корабли/Осадные машины` |
| `0x0206` | `Msg_CombatEventsBatch` | Кат. 5 (`Reliable`) | Массив компактных событий тика: `SlotKilled(div_id, slot_idx)`, `VolleyArc(from_xy, to_xy, proj_type, count)`, `ModuleDamaged(module_uid, new_hp, new_damage_state)`, `ChunkBitDepleted(chunk_idx, bit_idx)`, `CorpseSpawned(corpse_id, x, y, owner_name)` |
| `0x0207` | `Msg_SettlementDetail` | Кат. 1 (`1–2 Гц` для открытого города) | `settlement_id: u32`, `tier: u8`, `specialization: u8`, `settlement_power: u32`, `pop_total: u16`, `pop_free: u16`, `housing_cap: u16`, `satisfaction_pct: u8`, `stocks_34_resources: u32[34]` |
| `0x0208` | `Msg_EmpireSidebarSync` | Кат. 6 (`0.5 Гц`) | `treasury_silver: i64`, `active_tech_id: u16`, `tech_progress_permille: u16`, `ruler_5_skills_xp: u32[5]`, краткий список всех своих городов `[id, region_id, name, tier, under_siege_flag]`, своих дивизий `[id, region_id, name, alive_count, max_count, state]` и караванов `[id, region_id, progress_pct]` |
| `0x0209` | `Msg_StrategicAlert` | Кат. 1 (`Urgent`) | `alert_type: u8` (`1=BorderTrespass, 2=SettlementUnderSiege, 3=AllyUnderSiege, 4=RulerSlain, 5=CaravanArrived, 6=CaravanAmbushed, 7=ExileTriggered`), `region_id: u32`, `x: f32`, `y: f32`, `actor_polity_name: Str` |
| `0x020F` | `Msg_PongHeartbeat` | Кат. 2 | `echo_client_ts: u64`, `server_tick: u32` |

---

## 4. КАНОНИЧЕСКАЯ ТАБЛИЦА КОДОВ ОШИБОК СЕРВЕРА (`ERR_0000 .. ERR_0025`)

Клиент никогда не гадает, почему команда отклонена — он показывает точную причину по коду `error_code`:
- `0x0000` (`ERR_OK`) — команда исполнена;
- `0x0001` (`ERR_AUTH_INVALID`) — неверный логин/пароль или токен;
- `0x0002` (`ERR_INVITE_REQUIRED`) — неверный инвайт-код ЗБТ;
- `0x0003` (`ERR_VERSION_MISMATCH`) — версия клиента устарела относительно сервера;
- `0x0004` (`ERR_RATE_LIMITED`) — превышен лимит частоты пакетов;
- `0x0005` (`ERR_NOT_OWNER`) — сущность или поселение не принадлежит вашей Державе;
- `0x0006` (`ERR_FOREIGN_TERRITORY`) — точка находится внутри чужой суверенной территории Державы;
- `0x0007` (`ERR_TERRAIN_BLOCKED`) — недопустимый уклон рельефа (`> 20°`), вода или пересечение с другим зданием;
- `0x0008` (`ERR_INSUFFICIENT_RESOURCES`) — не хватает ресурсов на складе поселения;
- `0x0009` (`ERR_INSUFFICIENT_TREASURY`) — не хватает серебра в Казне Державы;
- `0x000A` (`ERR_INSUFFICIENT_POPULATION`) — нет свободных живых жителей для набора/назначения;
- `0x000B` (`ERR_TECH_LOCKED`) — не изучена требуемая технология в Дереве Технологий;
- `0x000C` (`ERR_TIER_OR_SPEC_MISMATCH`) — ступень или специализация поселения не допускает эту постройку;
- `0x000D` (`ERR_UNDER_SIEGE_LOCK`) — действие заблокировано во время активного штурма поселения;
- `0x000E` (`ERR_ALLIANCE_TRUCE_ACTIVE`) — атака запрещена: действует 60-минутный `Anti-Backstab` таймер после выхода из Альянса;
- `0x000F` (`ERR_BORDER_CLOSED_OR_EMBARGO`) — торговый маршрут заблокирован эмбарго или закрытой границей;
- `0x0010` (`ERR_OUT_OF_INTERACTION_RANGE`) — юнит Правителя или дивизия слишком далеко от цели/контейнера трупа.
