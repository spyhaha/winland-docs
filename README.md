# Winland — Technical & Game Design Master Encyclopedia

**Жанр:** Масштабная средневековая планетарная MMO-песочница (`Градостроение + RTS в реальном времени` в духе *Manor Lords* и *Kenshi* с суверенными Державами игроков, геометрической территорией, Альянсами и караванной торговлей).

**Утверждённый технологический стек:**
- **Сервер:** 100% нативный `Rust` (`Tier A` тактический RTS + `Tier B` региональный + `Tier C` планетарный континуум, без 3D-движка на сервере) + `PostgreSQL`.
- **Клиент:** `Unity 6 LTS (URP Forward+ PBR, C#, GPU Crowd Instancing)` + общая нативная библиотека генерации планеты по `PlanetSeed`.

---

## Главная точка входа в документацию

- **[MASTER INDEX — Полная карта энциклопедии (`docs/MASTER_INDEX.md`)](docs/MASTER_INDEX.md)**
- **[КОНСТИТУЦИЯ И РУКОВОДСТВО ПО ДОКУМЕНТАЦИИ (`DOCUMENTATION_STYLE_GUIDE.md`)](docs/_meta/DOCUMENTATION_STYLE_GUIDE.md)**
- **[ЛЕНТА ЭВОЛЮЦИИ ЛОГИЧЕСКИХ СТРУКТУР ДЛЯ ИИ НА ПК (`docs/_evolution/`)](docs/_evolution/README.md)**
- **[ПОЛНЫЙ ВИЗУАЛЬНЫЙ ЧЕРТЁЖ ВСЕХ ЭЛЕМЕНТОВ ИГРЫ (`VISUAL_BLUEPRINT`)](docs/16_graphics_and_rendering/VISUAL_BLUEPRINT_WORLD_CITIES_ARMIES_AND_EFFECTS.md)**
- **[ВЕТКА `STAGE-2` (ПОСЛЕ `LOCAL-08`): ПАРАЛЛЕЛЬНЫЕ ПОТОКИ ДОВОДКИ ИГРЫ И BLENDER-АССЕТОВ](docs/23_development_roadmap/STAGE2_PARALLEL_POLISH_AND_ASSET_TRACKS.md)**
- **[АРХИТЕКТУРА ИНТЕРФЕЙСА В СТИЛЕ *MANOR LORDS* (`SYS-UI-002`)](docs/18_ui_and_ux/MANOR_LORDS_UI_UX_ARCHITECTURE.md)**
- **[АРХИТЕКТУРА ТАКТИЧЕСКИХ БОЁВ (*TOTAL WAR + MANOR LORDS*) И ЖИВОГО ПЕЙЗАЖА (`SYS-CMB-002`)](docs/03_combat_systems/TOTAL_WAR_TACTICAL_COMBAT_AND_WORLD_FEEL.md)**
- **[КОНВЕЙЕР СОЗДАНИЯ ВСЕХ 3D-МОДЕЛЕЙ И 2D-СПРАЙТОВ ЧЕРЕЗ BLENDER (`ART-01 .. ART-09`)](docs/20_content_pipeline_and_tools/BLENDER_ASSET_PRODUCTION_PIPELINE_AND_CATALOG.md)**
- **[ГАЙД ПЕРВОГО ИЗОЛИРОВАННОГО ЛОКАЛЬНОГО БИЛДА (`BUILD v0.1-LOCAL` на `127.0.0.1`)](docs/23_development_roadmap/FIRST_LOCAL_BUILD_GUIDE.md)**
- **[ПОШАГОВЫЙ ПЛЕЙБУК ДЛЯ ИИ НА WINDOWS (`TASK-01 .. TASK-34`)](docs/23_development_roadmap/AI_STEP_BY_STEP_BUILD_PLAYBOOK.md)**
- **[ГОТОВЫЙ ШАБЛОН `AGENTS.md` (Максимальная экономия токенов Codex)](docs/23_development_roadmap/AGENTS_TEMPLATE_FOR_WINDOWS_CODEX.md)**
- **[Архитектура кодовой базы `Windows + Rust + Code-First Unity 6`](docs/12_engine_architecture/SPEC_WINDOWS_RUST_UNITY6_CODE_ARCHITECTURE.md)**

### Промышленные инженерные спецификации (Побайтовые контракты, БД и точные таблицы чисел)
- **[HARD SPEC: Полевое снабжение и Обозы, Дороги и Внутренняя логистика, Экология ресурсов (*Manor Lords*), Щит 24ч, Война и Оккупация](docs/01_game_design/HARD_SPEC_LOGISTICS_ECOLOGY_WAR_AND_OCCUPATION.md)**
- **[HARD SPEC: 14 фаз серверного тика (`50 мс`), 32-байтный `SoldierSlot` и C-ABI контракт `planet_gen.dll`](docs/12_engine_architecture/HARD_SPEC_SERVER_TICK_AND_FFI_CONTRACT.md)**
- **[HARD SPEC: Побайтовый сетевой протокол, все `OpCode 0x0101..0x020F`, Rate-Limits и коды ошибок](docs/13_network_architecture/HARD_SPEC_WIRE_PROTOCOL_OPCODES_AND_ERRORS.md)**
- **[HARD SPEC: Поколоночная схема 10 таблиц `PostgreSQL 17` и атомарный формат `world_save.bin`](docs/14_backend_and_infrastructure/HARD_SPEC_POSTGRES_SCHEMA_AND_BINARY_BLOBS.md)**
- **[HARD SPEC: Все точные формулы, габариты/HP/стоимость 28 зданий и боевые статы всех войск/кораблей/осадных машин](docs/26_data_architecture_and_telemetry/HARD_SPEC_BALANCE_NUMBERS_BUILDINGS_UNITS_COMBAT.md)**

### Ключевые надсистемные реестры
- [Реестр утверждённых и предложенных решений (`ADR`)](docs/_meta/DECISION_REGISTRY.md)
- [Реестр канона мира](docs/_meta/CANON_REGISTRY.md)
- [Единый каталог систем (`SYS-*`)](docs/_meta/SYSTEM_CATALOG.md)
- [Единый каталог игровых сущностей (`ENT-*`)](docs/_meta/ENTITY_CATALOG.md)
- [Матрица зависимостей и сквозных инвариантов](docs/_meta/SYSTEM_DEPENDENCY_MATRIX.md)
- [Канонический глоссарий терминов](docs/_meta/GLOSSARY.md)
- [Открытые вопросы (`Q-*`)](docs/_meta/OPEN_QUESTIONS.md)
- [Журнал изменений (`CHANGELOG`)](docs/_meta/CHANGELOG.md)

### Ключевые полные 24-пунктные спецификации и производственные руководства
- **[Планета, континенты с баффами/дебаффами и рандомный старт (`SYS-WLD-001`)](docs/02_world_design/SPEC_SYS_WLD_001_planet_continents_biomes_and_spawn.md)**
- **[Державы игроков, геометрическая территория, законы границ/пошлин и Альянсы (`SYS-POL-001`)](docs/06_factions_and_military/SPEC_SYS_POL_001_polities_geometric_territory_and_alliances.md)**
- **[Сверхмасштабируемые дивизии (100 000+ юнитов) и локальная RTS-камера (`SYS-ARM-001`)](docs/06_factions_and_military/SPEC_SYS_ARM_001_mass_divisions_and_rts_command.md)**
- **[6-ступенчатое развитие поселения и караванная торговля (`SYS-ECO-001`)](docs/08_economy_and_crafting/SPEC_SYS_ECO_001_settlement_progression_and_trade_caravans.md)**
- **[Полный каталог всех 34 ресурсов, рецептов кузниц/мастерских, механики караванов и Устава Альянсов (`SPEC-DATA-001`)](docs/08_economy_and_crafting/SPEC_DATA_CATALOG_001_resources_recipes_trade_and_alliances_detail.md)**
- **[Огромное до-пороховое Дерево Технологий (6 ветвей × 4 эпохи), Типы специализации поселений и Бартер/Монета (`SYS-TEC-001`)](docs/08_economy_and_crafting/SPEC_SYS_TEC_001_technology_tree_and_settlement_specializations.md)**
- **[Пристани, Верфи, Торговый/Транспортный/Военный Флот, Мосты и Коневодство (`SYS-NAV-001`)](docs/04_vehicles_and_transport/SPEC_SYS_NAV_001_ships_shipyards_bridges_and_cavalry_mounts.md)**
- **[Первая минута игры, Демография, Возрождение после потери городов и 5 базовых навыков Правителя (`SYS-CHR/POP-001`)](docs/05_character_systems/SPEC_SYS_CHR_POP_001_starter_spawn_demography_exile_and_ruler_skills.md)**
- **[Единая система боя, юнит Правителя, круглосуточные 24/7 осады и дикий PvE-мир (`SYS-CMB-001 / SYS-SIG-001`)](docs/03_combat_systems/SPEC_SYS_CMB_SIG_001_unified_combat_24x7_sieges_and_wild_pve.md)**
- **[Сетевой протокол `Rust ↔ Unity 6`, мост `planet_gen.dll` и схема БД `PostgreSQL` (`SYS-NET-001 / SYS-PER-001`)](docs/13_network_architecture/SPEC_SYS_NET_PER_001_rust_unity_protocol_and_persistence.md)**
- **[Полная раскладка всех 8 экранов интерфейса на `Unity 6 UI Toolkit` (`SYS-UI-001`)](docs/18_ui_and_ux/SPEC_UI_UX_001_rts_hud_strategic_screens_and_uitoolkit_layout.md)**
- **[Расчёт ресурсов сервера (10 игроков), ПК разработки, сроков и запуск разработки](docs/23_development_roadmap/hardware_costs_timeline_and_dev_setup.md)**
- **[Гид по реалистичным средневековым 3D-моделям и устройству клиента](docs/20_content_pipeline_and_tools/realistic_medieval_assets_and_preproduction_kit.md)**
