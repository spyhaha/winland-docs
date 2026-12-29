# Winland — Technical & Game Design Master Encyclopedia

**Жанр:** Масштабная средневековая планетарная MMO-песочница (`Градостроение + RTS в реальном времени` в духе *Manor Lords* и *Kenshi* с суверенными Державами игроков, геометрической территорией, Альянсами и караванной торговлей).

**Утверждённый технологический стек:**
- **Сервер:** 100% нативный `Rust` (`Tier A` тактический RTS + `Tier B` региональный + `Tier C` планетарный континуум, без 3D-движка на сервере) + `PostgreSQL`.
- **Клиент:** `Unity 6 LTS (URP Forward+ PBR, C#, GPU Crowd Instancing)` + общая нативная библиотека генерации планеты по `PlanetSeed`.

---

## Главная точка входа в документацию

- **[MASTER INDEX — Полная карта энциклопедии (`docs/MASTER_INDEX.md`)](docs/MASTER_INDEX.md)**
- **[ПОШАГОВЫЙ ПЛЕЙБУК ДЛЯ ИИ НА WINDOWS (`TASK-01 .. TASK-30`)](docs/23_development_roadmap/AI_STEP_BY_STEP_BUILD_PLAYBOOK.md)**
- **[ГОТОВЫЙ ШАБЛОН `AGENTS.md` (Максимальная экономия токенов Codex)](docs/23_development_roadmap/AGENTS_TEMPLATE_FOR_WINDOWS_CODEX.md)**
- **[Архитектура кодовой базы `Windows + Rust + Code-First Unity 6`](docs/12_engine_architecture/SPEC_WINDOWS_RUST_UNITY6_CODE_ARCHITECTURE.md)**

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
- **[Единая система боя, юнит Правителя, круглосуточные 24/7 осады и дикий PvE-мир (`SYS-CMB-001 / SYS-SIG-001`)](docs/03_combat_systems/SPEC_SYS_CMB_SIG_001_unified_combat_24x7_sieges_and_wild_pve.md)**
- **[Сетевой протокол `Rust ↔ Unity 6`, мост `planet_gen.dll` и схема БД `PostgreSQL` (`SYS-NET-001 / SYS-PER-001`)](docs/13_network_architecture/SPEC_SYS_NET_PER_001_rust_unity_protocol_and_persistence.md)**
- **[Расчёт ресурсов сервера (10 игроков), ПК разработки, сроков и запуск разработки](docs/23_development_roadmap/hardware_costs_timeline_and_dev_setup.md)**
- **[Гид по реалистичным средневековым 3D-моделям и устройству клиента](docs/20_content_pipeline_and_tools/realistic_medieval_assets_and_preproduction_kit.md)**
