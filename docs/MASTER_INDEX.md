# MASTER DOCUMENT — ТЕХНИЧЕСКАЯ И ГЕЙМДИЗАЙНЕРСКАЯ ЭНЦИКЛОПЕДИЯ ПРОЕКТА

**Жанр и формат:** Средневековая планетарная MMO-песочница: `Градостроение + RTS в реальном времени (Manor Lords + Kenshi)` с локальной RTS-камерой вокруг поселений и дивизий (режим от 1-го лица — опциональный модуль зрелищности боя; без FP-выживания)
**Версия документации:** `v1.5.0 — STAGE-2 PARALLEL MATURATION: MANOR LORDS UI, TOTAL WAR COMBAT & BLENDER TRACKS (EVO-0003)`
**Дата обновления:** `2027-01-02`
**Статус фундамента:** Закреплена конституция Книги-Чертежа (`DOCUMENTATION_STYLE_GUIDE.md`): удалены все рассуждения об отвергнутых вариантах, добавлен подробный визуальный чертёж каждого элемента игры (`VISUAL_BLUEPRINT`), внедрена лента последовательной эволюции логических структур `docs/_evolution/EVO-XXXX` со свободой кодовой реализации для ИИ на ПК.

---

## 1. НАДСИСТЕМНЫЕ РЕЕСТРЫ УПРАВЛЕНИЯ (`_meta/`)

Единый источник истины по принятым решениям, терминам, сущностям, системам и канону мира. Любое изменение тематических разделов обязано синхронизироваться с этими реестрами:

- [Реестр архитектурных и продуктовых решений (ADR)](_meta/DECISION_REGISTRY.md)
- **[Руководство и стиль ведения документации (`DOCUMENTATION_STYLE_GUIDE.md`)](_meta/DOCUMENTATION_STYLE_GUIDE.md)**
- **[Лента эволюции логических структур для ИИ на ПК (`_evolution/`)](_evolution/README.md)**
- [Реестр канона вселенной и сеттинга](_meta/CANON_REGISTRY.md)
- [Единый каталог систем и подсистем (`SYS-*`)](_meta/SYSTEM_CATALOG.md)
- [Единый каталог игровых сущностей (`ENT-*`)](_meta/ENTITY_CATALOG.md)
- [Матрица межсистемных зависимостей и инвариантов](_meta/SYSTEM_DEPENDENCY_MATRIX.md)
- [Канонический глоссарий терминов](_meta/GLOSSARY.md)
- [Реестр открытых вопросов (`Q-*`)](_meta/OPEN_QUESTIONS.md)
- [Журнал изменений документации (`CHANGELOG`)](_meta/CHANGELOG.md)

### Стандарты и шаблоны (`_templates/`)
- [Шаблон спецификации системы (15 пунктов + 3 уровня симуляции A/B/C)](_templates/TEMPLATE_SYSTEM_SPEC.md)
- [Шаблон пакета эволюции структур (`EVO-XXXX`)](_templates/TEMPLATE_EVOLUTION_DELTA.md)
- [Шаблон записи решения (ADR)](_templates/TEMPLATE_ADR.md)
- [Шаблон разбора новой идеи (13 разделов)](_templates/TEMPLATE_IDEA_BREAKDOWN.md)
- [Шаблон записи лора и проверки канона](_templates/TEMPLATE_LORE_ENTRY.md)

---

## 2. КАРТА РАЗДЕЛОВ MASTER DOCUMENT (`00–27`)

### Контур I. Фундамент, Геймдизайн, Мир и Игровые Системы

| Раздел | Назначение в рамках средневековой планетарной MMO | Ключевые документы | Статус |
| :--- | :--- | :--- | :--- |
| **[00 — Project Foundation](00_project_foundation/README.md)** | Видение игры, неизменяемые принципы, 3 уровня симуляции мира (`A/B/C`), технологический стек | [Видение и столпы](00_project_foundation/vision_and_pillars.md), [Три уровня симуляции A/B/C](00_project_foundation/simulation_tiers_abc.md), [Технологический стек (15 критериев)](00_project_foundation/tech_stack_research.md) | `SPEC_DRAFT` |
| **[01 — Game Design](01_game_design/README.md)** | Якоря RTS-камеры, Походные обозы и боезапас, Внутренняя логистика, Экология ресурсов, Щит 24ч, Война и Оккупация | **[HARD SPEC: Снабжение, Экология, Война и Оккупация](01_game_design/HARD_SPEC_LOGISTICS_ECOLOGY_WAR_AND_OCCUPATION.md)**, [RTS и правила лидера](01_game_design/hybrid_control_and_character_rules.md) | `PRODUCTION_READY` |
| **[02 — World Design](02_world_design/README.md)** | Процедурная планета по `Seed`, континенты с климатическими баффами/дебаффами, рандомный старт, `Seed + Delta` | [Планетарная генерация и стриминг](02_world_design/planetary_generation_and_streaming.md), **[24-п. Спецификация SYS-WLD-001](02_world_design/SPEC_SYS_WLD_001_planet_continents_biomes_and_spawn.md)** | `SPEC_DRAFT` |
| **[03 — Combat Systems](03_combat_systems/README.md)** | Бой шеренг, пластика строя и знамёна *Total War + Manor Lords*, Правитель, 24/7 осады и дикий PvE | **[Архитектура боёв Total War и живого мира](03_combat_systems/TOTAL_WAR_TACTICAL_COMBAT_AND_WORLD_FEEL.md)**, [Спецификация Боя и 24/7 Осад](03_combat_systems/SPEC_SYS_CMB_SIG_001_unified_combat_24x7_sieges_and_wild_pve.md) | `PRODUCTION_READY` |
| **[04 — Vehicles & Transport](04_vehicles_and_transport/README.md)** | Пристани и Верфи, Торговые/Транспортные/Военные корабли, морской бой, речные мосты, коневодство и линейка войск без пороха | **[24-п. Спецификация Флота, Мостов и Коней SYS-NAV-001](04_vehicles_and_transport/SPEC_SYS_NAV_001_ships_shipyards_bridges_and_cavalry_mounts.md)** | `SPEC_APPROVED` |
| **[05 — Character Systems](05_character_systems/README.md)** | Старт с повозкой, 5 автоотслеживаемых навыков Правителя, возрождение Державы в изгнании, демография и руины | **[24-п. Спецификация Старта, Демографии и Правителя](05_character_systems/SPEC_SYS_CHR_POP_001_starter_spawn_demography_exile_and_ruler_skills.md)** | `SPEC_APPROVED` |
| **[06 — Factions & Military](06_factions_and_military/README.md)** | Именные Державы со старта (`N` поселений), геометрическая территория по мощи и прямым, законы границ, Альянсы и массовые дивизии | **[24-п. Спецификация Держав и Территории SYS-POL-001](06_factions_and_military/SPEC_SYS_POL_001_polities_geometric_territory_and_alliances.md)**, **[24-п. Спецификация Дивизий SYS-ARM-001](06_factions_and_military/SPEC_SYS_ARM_001_mass_divisions_and_rts_command.md)** | `SPEC_APPROVED` |
| **[07 — AI & NPC](07_ai_and_npc/README.md)** | Демография жителей, приток мигрантов, наёмники, пленные, ИИ 24/7 гарнизона и лагерей разбойников | См. [Демография](05_character_systems/SPEC_SYS_CHR_POP_001_starter_spawn_demography_exile_and_ruler_skills.md) и [ИИ Гарнизона/Разбойников](03_combat_systems/SPEC_SYS_CMB_SIG_001_unified_combat_24x7_sieges_and_wild_pve.md) | `SPEC_APPROVED` |
| **[08 — Economy & Crafting](08_economy_and_crafting/README.md)** | 6 ступеней города, **6 типов специализации поселений**, **72+ технологии (6 ветвей × 4 эпохи)**, Бартер + Чеканка серебра, караваны | **[Спецификация Поселений и Караванов](08_economy_and_crafting/SPEC_SYS_ECO_001_settlement_progression_and_trade_caravans.md)**, **[Дерево Технологий и Специализации Городов](08_economy_and_crafting/SPEC_SYS_TEC_001_technology_tree_and_settlement_specializations.md)** | `SPEC_APPROVED` |
| **[09 — Social & Multiplayer](09_social_and_multiplayer/README.md)** | Правило `1 Игрок = 1 Держава`, коалиционные Альянсы Держав, таможенные союзы и убежище для разгромленных союзников | См. [Альянсы и Договоры](06_factions_and_military/SPEC_SYS_POL_001_polities_geometric_territory_and_alliances.md) | `SPEC_APPROVED` |
| **[10 — Quests & Events](10_quests_and_events/README.md)** | Древние руины с научными трактатами, пограничные серебряные жилы, суровые зимы/засухи и орды мародёров | См. [Точки притяжения и события мира](05_character_systems/SPEC_SYS_CHR_POP_001_starter_spawn_demography_exile_and_ruler_skills.md) | `SPEC_APPROVED` |
| **[11 — Lore & Narrative](11_lore_and_narrative/README.md)** | Средневековый мир, 11 опор лора под механики, отсутствие NPC-империй, варианты исторической завязки мира | [Фундамент лора и варианты завязки](11_lore_and_narrative/lore_foundation_and_variants.md) | `SPEC_DRAFT` |
| **[25 — Fortifications & Structures](25_fortifications_and_structures/README.md)** | Поселения, поэтапное модульное строительство и разрушение, бесшовные замки с внутренней инфраструктурой без загрузок | [Модульное строительство и бесшовные замки](25_fortifications_and_structures/modular_buildings_and_seamless_castles.md) | `SPEC_DRAFT` |

### Контур II. Движок, Сеть, Серверная Симуляция и Безопасность

| Раздел | Назначение | Ключевые документы | Статус |
| :--- | :--- | :--- | :--- |
| **[12 — Engine Architecture](12_engine_architecture/README.md)** | Архитектура кодовой базы под `Windows + Rust + Code-First Unity 6 LTS`, изоляция `sim_core` и экономия токенов ИИ | **[Архитектура кода Windows + Rust + Unity 6](12_engine_architecture/SPEC_WINDOWS_RUST_UNITY6_CODE_ARCHITECTURE.md)** | `SPEC_APPROVED` |
| **[13 — Network Architecture](13_network_architecture/README.md)** | Бинарный протокол `Rust ↔ Unity 6`, C-ABI мост `planet_gen.dll`, 6 категорий трафика и 8 таблиц `PostgreSQL` | **[24-п. Спецификация Сети и БД SYS-NET/PER-001](13_network_architecture/SPEC_SYS_NET_PER_001_rust_unity_protocol_and_persistence.md)** | `SPEC_APPROVED` |
| **[14 — Backend & Infrastructure](14_backend_and_infrastructure/README.md)** | Поколоночная схема 9 таблиц `PostgreSQL 17`, индексы, формат `world_save.bin` и защита от повреждения сейвов | **[HARD SPEC: Схема БД и бинарных блобов](14_backend_and_infrastructure/HARD_SPEC_POSTGRES_SCHEMA_AND_BINARY_BLOBS.md)** | `PRODUCTION_READY` |
| **[15 — Physics & Simulation](15_physics_and_simulation/README.md)** | Хитбоксы ближнего боя, стрелы/осадные снаряды, модульные обрушения укреплений, коллизии плотных строев | [Индекс физики](15_physics_and_simulation/README.md) | `CONCEPT` |
| **[16 — Graphics & Rendering](16_graphics_and_rendering/README.md)** | **Полный визуальный чертёж игры:** 3 эшелона камеры, биомы/сезоны, стадии стройки/проломов, границы Держав, строй и флот | **[Полный Визуальный Чертёж Игры](16_graphics_and_rendering/VISUAL_BLUEPRINT_WORLD_CITIES_ARMIES_AND_EFFECTS.md)** | `PRODUCTION_READY` |
| **[17 — Audio](17_audio/README.md)** | Звуковая картина средневекового боя, лязг строя, акустика залов замка, масштабирование звука между 1P и RTS-камерой | [Индекс аудиосистемы](17_audio/README.md) | `CONCEPT` |
| **[18 — UI & UX](18_ui_and_ux/README.md)** | **Архитектура и дизайн-система интерфейса *Manor Lords*** + раскладка всех 8 экранов игры | **[Архитектура UI/UX Manor Lords](18_ui_and_ux/MANOR_LORDS_UI_UX_ARCHITECTURE.md)**, [Состав 8 экранов](18_ui_and_ux/SPEC_UI_UX_001_rts_hud_strategic_screens_and_uitoolkit_layout.md) | `PRODUCTION_READY` |
| **[19 — Security & Anti-Cheat](19_security_and_anticheat/README.md)** | Защита от дюпа предметов, серверная проверка ударов/приказов, фильтрация тумана войны в RTS-режиме (Anti-MapHack) | [Индекс безопасности](19_security_and_anticheat/README.md) | `CONCEPT` |
| **[26 — Data Architecture & Telemetry](26_data_architecture_and_telemetry/README.md)** | Единый числовой справочник всех формул, габаритов/HP 27 зданий и боевых характеристик всех войск/кораблей | **[HARD SPEC: Числа, формулы, здания и статы войск](26_data_architecture_and_telemetry/HARD_SPEC_BALANCE_NUMBERS_BUILDINGS_UNITS_COMBAT.md)**, [Модель данных](26_data_architecture_and_telemetry/world_conceptual_data_model.md) | `PRODUCTION_READY` |

### Контур III. Инструменты, Качество, Эксплуатация и Управление

| Раздел | Назначение | Ключевые документы | Статус |
| :--- | :--- | :--- | :--- |
| **[20 — Content Pipeline & Tools](20_content_pipeline_and_tools/README.md)** | **Пошаговый конвейер генерации 100% моделей, VAT-анимаций и 2D-иконок в Blender (`ART-01..09`)** с жёсткими критериями реализма и оптимизации | **[Конвейер Blender 3D/2D (`ART-01..09`)](20_content_pipeline_and_tools/BLENDER_ASSET_PRODUCTION_PIPELINE_AND_CATALOG.md)** | `PRODUCTION_READY` |
| **[21 — Live Operations](21_live_operations/README.md)** | Администрирование постоянного мира, резервирование и восстановление регионов, миграции без потери построек | [Индекс эксплуатации](21_live_operations/README.md) | `CONCEPT` |
| **[22 — Testing & Quality](22_testing_and_quality/README.md)** | 10 стресс-сценариев готовности систем и 7 автоматических тестов согласованности состояния мира | [Критерии готовности и тесты консистентности](22_testing_and_quality/state_consistency_and_readiness_criteria.md) | `SPEC_DRAFT` |
| **[23 — Development Roadmap](23_development_roadmap/README.md)** | **Ветка `STAGE-2` (2 параллельных потока ИИ после `LOCAL-08`)**, гайд `LOCAL-01..08`, плейбук и шаблон `AGENTS.md` | **[Параллельные потоки STAGE-2](23_development_roadmap/STAGE2_PARALLEL_POLISH_AND_ASSET_TRACKS.md)**, [Гайд LOCAL-01..08](23_development_roadmap/FIRST_LOCAL_BUILD_GUIDE.md), [Плейбук 34 шагов](23_development_roadmap/AI_STEP_BY_STEP_BUILD_PLAYBOOK.md) | `PRODUCTION_READY` |
| **[24 — Decisions (ADR)](24_decisions_adr/README.md)** | Полные карточки архитектурных и геймдизайнерских решений с обоснованием и альтернативами | [Пакет базовых решений ADR-0001..0014](24_decisions_adr/ADR_INITIAL_FOUNDATION.md) | `ACTIVE` |
| **[27 — Localization & Accessibility](27_localization_and_accessibility/README.md)** | Многоязычность средневековой терминологии, читаемость тактических знаков и интерфейса | [Индекс локализации](27_localization_and_accessibility/README.md) | `CONCEPT` |
