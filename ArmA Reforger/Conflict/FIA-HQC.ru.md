# FIA в HQC: группы игроков, случайный комплект и ИИ

Версия данных: **Arma Reforger 1.9.0.42**. Версия установленного исполняемого файла проверена. Это исследование конфигураций с разрешением наследования и скриптов, без проверки запущенного меню, реального появления и размещения каждого предмета.

## Основные выводы

- В эффективном CampaignFactionManager FIA playable=1, commander available=0, capture bases=0. В FIA_Campaign.conf отдельно стоит playable=0, но менеджер его переопределяет: читать только этот файл недостаточно.
- Нет настроенных GroupRolePreset или PredefinedGroups. Не переносим на FIA семь стартовых армейских групп или 14 типов специализированных отрядов.
- Обычная группа наследует Campaign_PlayableGroup → PlayableGroup, лимит шесть игроков. Новый отряд использует путь IsGroupRolesConfigured=false: в меню нужны свободная частота, отсутствие пустой группы и более одного участника в текущей группе, если она есть. Проверка двух незаполненных групп определённого типа сюда не применяется.
- Зарегистрирован один FIA-комплект Randomized loadout. GetLoadoutResource вызывает GetRandomVariant; девятнадцать включённых вариантов и базовый prefab дают двадцать кандидатов. Это один вариант выбора комплекта в интерфейсе, а не двадцать ролей.
- Во всех двадцати настроен ПМ с установленным магазином. Дополнительные магазины, одежда и отдельные предметы отличаются. Общая статья обновлена ссылкой; подробные комплекты и шаблоны ИИ вынесены на отдельные подстраницы.
- В каталоге FIA тринадцать групп: пять с BUILDING, восемь без него. Фильтры групп казарм FIA допускают пять строительных шаблонов; это не подтверждает конкретные места сценарного появления остальных восьми.
- У провайдера LivingArea_S_FIA_01 включено m_bCanCommandAI=1, доступ SERGEANT, m_bUseMasterProvider=1; композиция включена в Compositions_FreeRoamBuilding_HQC. При отключённой системе XP проверка звания в пользовательском действии пропускается. Создание требует подходящего дружественного провайдера, припасов и бюджета ИИ. Уточнение по [шкале FIA](FIA-progression.ru.md): SERGEANT — внутренний порог, а первый доступный FIA-уровень, проходящий сравнение, — Captain при 1100 XP.
- m_bCanBuildBases=0 проверяется при **основании новой базы**, а не означает запрет любого строительства. Отсутствие командующего не равнозначно отсутствию меню у существующего строительного провайдера. Полная механика баз FIA остаётся для отдельной проверки.
- Пять строительных шаблонов не отключают найм явно через m_bRecruitable=0. Найм существующего бойца требует текущего командира группы и отдельных проверок. Огневая группа содержит пять бойцов, а штатный лимит найма — четыре ИИ на группу игроков. Создание команды и найм в отряд — разные действия.

## Двадцать вариантов одного комплекта

Количество запасных магазинов ниже не включает установленный магазин ПМ. Таблицы отражают запросы начального инвентаря; результат размещения в контейнерах ещё не проверен.

| № | Вариант | Prefab | Запасные магазины ПМ | Бинты | Жгуты | РГД-5 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Базовый | `Campaign_FIA_Player.et` | 1 | 1 | 1 | 0 |
| 2 | variant-01 | `Campaign_FIA_Player_Variant01.et` | 2 | 1 | 1 | 0 |
| 3 | variant-02 | `Campaign_FIA_Player_Variant02.et` | 1 | 1 | 1 | 0 |
| 4 | variant-03 | `Campaign_FIA_Player_Variant03.et` | 1 | 3 | 1 | 0 |
| 5 | variant-04 | `Campaign_FIA_Player_Variant04.et` | 2 | 1 | 2 | 0 |
| 6 | variant-05 | `Campaign_FIA_Player_Variant05.et` | 1 | 1 | 1 | 0 |
| 7 | variant-06 | `Campaign_FIA_Player_Variant06.et` | 1 | 1 | 1 | 0 |
| 8 | variant-07 | `Campaign_FIA_Player_Variant07.et` | 1 | 1 | 1 | 0 |
| 9 | variant-08 | `Campaign_FIA_Player_Variant08.et` | 1 | 1 | 1 | 0 |
| 10 | variant-09 | `Campaign_FIA_Player_Variant09.et` | 1 | 1 | 1 | 0 |
| 11 | variant-10 | `Campaign_FIA_Player_Variant10.et` | 1 | 1 | 1 | 1 |
| 12 | variant-11 | `Campaign_FIA_Player_Variant11.et` | 1 | 1 | 1 | 0 |
| 13 | variant-12 | `Campaign_FIA_Player_Variant12.et` | 1 | 1 | 1 | 0 |
| 14 | variant-13 | `Campaign_FIA_Player_Variant13.et` | 1 | 1 | 1 | 0 |
| 15 | variant-14 | `Campaign_FIA_Player_Variant14.et` | 1 | 1 | 1 | 0 |
| 16 | variant-15 | `Campaign_FIA_Player_Variant15.et` | 1 | 1 | 1 | 0 |
| 17 | variant-16 | `Campaign_FIA_Player_Variant16.et` | 1 | 1 | 1 | 0 |
| 18 | variant-17 | `Campaign_FIA_Player_Variant17.et` | 1 | 2 | 1 | 1 |
| 19 | variant-18 | `Campaign_FIA_Player_Variant18.et` | 3 | 2 | 1 | 0 |
| 20 | variant-19 | `Campaign_FIA_Player_Variant19.et` | 2 | 1 | 1 | 0 |

Порядок Other items: B8, часы если есть, R-148E, компас, карта FIA, лопатка если есть, фонарик, дополнительные предметы (Shopping List), Canteen последней. Отсутствующие предметы не дописываются; количество сохраняется.

## Группы ИИ

| Группа | ИИ | BUILDING | Prefab |
| --- | --- | --- | --- |
| Rifle Squad | 7 | Нет | `Group_FIA_RifleSquad.et` |
| Fire Team | 5 | Да | `Group_FIA_FireTeam.et` |
| Light Fire Team | 4 | Нет | `Group_FIA_LightFireTeam.et` |
| Light Anti-Tank Team | 4 | Да | `Group_FIA_Team_LAT.et` |
| Anti-Tank Team | 4 | Да | `Group_FIA_Team_AT.et` |
| Machine Gun Team | 2 | Да | `Group_FIA_MachineGunTeam.et` |
| Patrol Team | 2 | Нет | `Group_FIA_SentryTeam.et` |
| Recon Team | 2 | Нет | `Group_FIA_ReconTeam.et` |
| Sharpshooter Team | 2 | Да | `Group_FIA_SharpshooterTeam.et` |
| Platoon HQ | 3 | Нет | `Group_FIA_PlatoonHQ.et` |
| Medical Support Team | 2 | Нет | `Group_FIA_MedicalSection.et` |
| Ammunition Supply Team | 4 | Нет | `Group_FIA_AmmoTeam.et` |
| Sapper Team | 2 | Нет | `Group_FIA_SapperTeam.et` |

Пять строительных шаблонов: Fire Team (5), Light Anti-Tank Team (4), Anti-Tank Team (4), Machine Gun Team (2), Sharpshooter Team (2). Состав и вооружение получены из фактических m_aUnitPrefabSlots и prefab бойцов ИИ. Задачи в статье — варианты применения по снаряжению; самостоятельное лечение, ремонт или передача боеприпасов не подтверждены только названием роли.

Восемь остальных записей — шаблоны каталога, не подтверждённый список покупок или размещения на карте. Патрули, гарнизоны и Remnants нужно отдельно связать с миссиями HQC. Публичный раздел Scenario patrols and defenders остаётся TODO. Legacy во всех новых исходниках тоже только TODO.

## Нерешённое размещение фонарика Variant08

Вариант надевает Jacket_M70.et, но наследуемый запрос фонарика TargetPurpose=64 всё ещё указывает Jacket/Jacket_TAZ83_01.et. Эту цель не удалось сопоставить с надетой одеждой. Не установлено, выполняет ли нативная система запасное размещение, оставляет ли фонарик в другом контейнере либо пропускает запрос. В таблице показан **настроенный запрос**, а не подтверждённый результат появления. Наблюдение записано в StrangerThings. Другие изменения контейнеров, включая запрос фляжки при смене сумки, также нужно проверить в игре; заявлений об их нативном запасном размещении не делаем.

## Проверенные источники

- Prefabs/MP/Campaign/CampaignFactionManager.et с наследованием Configs/Factions/FIA_Campaign.conf.
- Prefabs/MP/Campaign/CampaignLoadoutManager.et, Campaign_FIA_Player.et и девятнадцать перечисленных m_sVariantPrefab.
- Prefabs/Groups/Campaign_PlayableGroup.et и PlayableGroup.et.
- Groups_EntityCatalog_FIA.conf, фактические группы и персонажи, LivingArea_S_FIA_01.et и реестр композиций HQC.
- [Официальное описание 1.7](https://reforger.armaplatform.com/news/partisan-update): игровая FIA, начальное снаряжение, тайники и укрытия. Дополнительные магазины и гранаты вариантов получены из текущих ресурсов, а не перенесены из краткой новости.

Следующие четыре полных скрипта совпали с публичным снимком **47ce41bfdd4507030ba3eb34f33b0539c5adef20** после нормализации LF и завершающих пустых строк:

| Скрипт | SHA-256 |
| --- | --- |
| [SCR_GroupsManagerComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Groups/SCR_GroupsManagerComponent.c) | 38597f46553e05341ca718db73dd4f2192329f744634ccf5c097e23d8756d893 |
| [SCR_PlayerLoadout.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Loadout/SCR_PlayerLoadout.c) | 2c7cbda90378d041264185ce4332c658ddb65b216a4f56932a96e8156d50fe6e |
| [SCR_EditableEntityComponentClass.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/EditableEntity/SCR_EditableEntityComponentClass.c) | 6c1d1f03f849bf6c166c369af5211b27fc4d87ff1d17db2f7095539915d76eab |
| [SCR_EditableEntityVariantData.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/EditableEntity/SCR_EditableEntityVariantData.c) | 0bd9c2ae57fdeb95e404f902e48c3b443ec38a630ec97273efcb8086e19f6596 |

Полный машинный аудит ресурсов и снимок скриптов находятся в рабочем исследовании drafts/Conflict/research/fia вне репозитория.

## Что проверить дальше

- Меню FIA: шесть мест, создание групп, отсутствие специализаций и командира фракции; фактическое имя группы и поведение автоматического создания.
- Все двадцать вариантов в контролируемой сессии/Tools: запасные магазины, медицина, гранаты, фонарик и фляжка после смены одежды/сумок.
- Казармы FIA: доступ от сержанта, пять групп в меню, стоимость/бюджет, состав, размещение и найм; создание и найм проверять отдельно.
- Привязка реальных патрулей и защитников к миссиям HQC.
- Следующий этап: тайники и Shopping List, припасы, укрытия, возрождение, развитие и практические задачи FIA.
