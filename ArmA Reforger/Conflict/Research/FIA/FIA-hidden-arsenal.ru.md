# Скрытый арсенал у края базы: строительство и захват

Проверены ресурсы **Arma Reforger 1.9.0.42** с наследованием; **14 публичных скриптов** совпали с локальными после нормализации CRLF/LF и завершения файла, ревизия **47ce41bfdd4507030ba3eb34f33b0539c5adef20**. Это исследование стандартного HQC; полный цикл в игре остаётся проверкой. Пользователь предоставил и загрузил два кадра размещения/вида арсенала из Tools; они добавлены в EN/RU исходники Tasks and tactics и не подтверждают смену владельца или покупку после захвата. Legacy не объявлен проверенным.

Исходник инструкции: [English](../../Factions/FIA/Tasks-and-tactics.en.wiki), [Русский](../../Factions/FIA/Tasks-and-tactics.ru.wiki). Ссылка и уточнение провайдера добавлены в [Construction](../../Factions/FIA/Construction.en.wiki).

## Что строится и кто строит

Проверенная запись — **E_AmmoStorage_S_FIA_01.et**, Ammunition Supply Point, **325** CAMPAIGN и RANK_CORPORAL. Для FIA это Partisan, **550 XP**; сама возможность открыть провайдер проверяется отдельно. У армейских вариантов такой же бюджет 325/CORPORAL, но в статье число привязано именно к FIA. Наличие своей базы и доступного провайдера не обещано для каждого места: нужна уже существующая подходящая позиция. FIA по стандартным настройкам не основывает и не захватывает базы.

Не требуется, чтобы заготовку непременно строил будущий покупатель FIA: её может заранее оставить игрок армии на своей базе. После перехода базы к другой стороне FIA использует сохранившийся арсенал через общую механику покупки. Строить через обычный вражеский штаб не предлагается: SCR_CampaignBuildingStartUserAction различает доступ по фракции, рангу и присутствию врагов. Строительные машины имеют отдельный any-faction флаг и ограничения пассажиров, но это не даёт им все службы.

## Важное ограничение грузовика

Наследуемый Ural4320_FIA_engineer_box: **m_fBuildingRadius=35**, m_bAnyFactionCanUse=1, traits **SERVICE_HQ (904), TRAIT_FORTIFICATION (28), THEME_MILITARY (108)**. Отсутствуют TRAIT_SERVICE и SERVICE_ARMORY; UseAllAvailableProviders/UseMasterProvider не включены. SERVICE_HQ отдельно исключается при отсутствии права основания базы.

FIA Ammunition Supply Point имеет метки **5,90,27,902,210,12,29,280**: композиция/размер, rearming, SERVICE_ARMORY, TRAIT_SERVICE, FIA, хранение и арсенал. С метками грузовика совпадений нет. Серверный AreLabelsMatching требует совпадение фракционной метки и хотя бы одной метки провайдера. Поэтому каталог из 39 объектов FIA не равен меню строительного Ural; этот грузовик пригоден для укреплений, но не является проверенным способом поставить описанный сервис.

Базовый master provider из Tent_CommandPost_Conflict_FIA_01 имеет **радиус строительства 150** и traits **TRAIT_SERVICE, TRAIT_FORTIFICATION, THEME_MILITARY**, что допускает служебную запись при остальных выполненных проверках. Конкретный базовый провайдер, его ранг, бюджеты и меню следует проверять на выбранной карте. 150 — не универсальный радиус захвата/регистрации и не обещание любой зелёной площадки.

## Радиусы и смена стороны

SCR_MilitaryBaseSystem.RegisterLogicComponent сопоставляет **положение владельца компонента** с центром каждой базы по DistanceSqXZ <= radius². Это горизонтальная регистрация логики службы. SCR_CampaignBuildingEditorComponent отдельно задаёт зону провайдера через GetBuildingRadius. Поставленный в зелёной области макет может оказаться за регистрационным радиусом базы; важны и смещения вложенных служб относительно центра всей композиции. Привязка нескольких перекрывающихся баз требует отдельного теста.

При регистрации SCR_MilitaryBaseLogicComponent.OnBaseRegistered в Campaign синхронизирует фракцию от CampaignMilitaryBase. При смене владельца SCR_MilitaryBaseComponent.OnFactionChanged уведомляет зарегистрированные системы; OnBaseFactionChanged меняет affiliated faction службы. SCR_ServicePointComponent вызывает базовый обработчик и события регистрации для ресурсов.

Shelter_Arsenal_FIA_01 / _US_01 и связанные ArsenalBox-композиции содержат SCR_ArsenalComponent, SCR_FactionAffiliationComponent, ARMORY ServicePoint и DEFAULT SCR_ResourceConsumerServicePoint с ALL/185 м. В обычном арсенале AlwaysUseDefaultFaction не включён, текущая assigned faction берётся из affiliation; OnFactionChanged вызывает RefreshArsenal. Так объясняется обновление каталога после захвата зарегистрированной службы. Пространственное расположение вне базы не гарантирует этой цепочки. Не переносим вывод на Campaign_Cache_FIA с фиксированной default faction/собственным запасом.

## Припасы и пользование

Сервисный потребитель подключает зарегистрированные контейнеры базы и учитывает разрешённые источники. Общая механика покупки, MSAR и счётчика уже описана в [исследовании арсеналов](../Arsenal-access.ru.md). В процедуре предлагается после смены владельца проверить ассортимент, доступный запас и одну платную покупку. Наличие ресурса рядом не означает само по себе, что пункт сменил каталог и принадлежность. Возможность купить предмет не даёт права строить новую службу через вражеский штаб.

Строительство проходит через макет и отдельные строительные этапы; SCR_CampaignBuildingBuildUserAction требует держать гаджет/строительный инструмент в руках. Не считаем неоконченный макет действующим арсеналом. Лес используется как визуально менее заметное место с пригодной геометрией и доступом к ящикам; невидимость для ИИ, постоянная безопасность и точные координаты не обещаны.

## Проверки в игре

1. Выбрать захватываемую FIA/армейскую базу с доступным провайдером; проверить дополнительный Ammunition Supply Point, 325 и порог 549/550 XP для FIA, бюджеты, завершение этапов и точный источник оплаты постройки.
2. Сравнить участок внутри/снаружи зоны базы, но в зоне строительства; зафиксировать центр/радиус базы, места обоих вложенных арсеналов, регистрацию, каталог и припасы. Проверить пригодность лесной площадки, склон и коллизии. Отдельно сравнить базовый провайдер и Ural с его ограниченными вкладками.
3. До/после захвата другой стороной записать сохранность, affiliation, ассортимент, запасы и показания карты. Провести покупку за FIA, сверить списание контейнеров и MSAR; сравнить повторный захват и перекрывающиеся зоны.
4. Два пользовательских кадра лесного арсенала уже получены и добавлены в исходники; сцены смены владельца и платной покупки подтвердить отдельными кадрами. Legacy исследовать отдельно.

## Публичные источники

Ссылки на конкретные строки приведены в сносках [английской инструкции](../../Factions/FIA/Tasks-and-tactics.en.wiki). Все файлы таблицы ниже сопоставлены полностью:

| Путь в scripts/Game | Строк | Совпадение |
| --- | --- | --- |
| [Systems/SCR_MilitaryBaseSystem.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Systems/SCR_MilitaryBaseSystem.c) | 370 | да |
| [Components/Locations/SCR_MilitaryBaseComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Locations/SCR_MilitaryBaseComponent.c) | 919 | да |
| [GameMode/Components/SCR_MilitaryBaseLogicComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Components/SCR_MilitaryBaseLogicComponent.c) | 133 | да |
| [GameMode/Components/SCR_ServicePointComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Components/SCR_ServicePointComponent.c) | 236 | да |
| [Components/Arsenal/SCR_ArsenalComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Arsenal/SCR_ArsenalComponent.c) | 640 | да |
| [UserActions/SCR_CampaignBuildingStartUserAction.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_CampaignBuildingStartUserAction.c) | 300 | да |
| [Building/SCR_CampaignBuildingProviderComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Building/SCR_CampaignBuildingProviderComponent.c) | 1530 | да |
| [Editor/Components/Editor/SCR_CampaignBuildingEditorComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_CampaignBuildingEditorComponent.c) | 860 | да |
| [Editor/Components/Editor/SCR_CampaignBuildingPlacingEditorComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_CampaignBuildingPlacingEditorComponent.c) | 555 | да |
| [UserActions/SCR_CampaignBuildingBuildUserAction.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_CampaignBuildingBuildUserAction.c) | 311 | да |
| [Building/SCR_CampaignBuildingCompositionComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Building/SCR_CampaignBuildingCompositionComponent.c) | 613 | да |
| [GameMode/Components/Resources/Consumer/SCR_ResourceConsumerServicePoint.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Components/Resources/Consumer/SCR_ResourceConsumerServicePoint.c) | 170 | да |
| [Editor/Components/Editor/SCR_CampaignBuildingBudgetEditorComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_CampaignBuildingBudgetEditorComponent.c) | 833 | да |
| [Editor/Components/Editor/SCR_CampaignBuildingPlacingObstructionEditorComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_CampaignBuildingPlacingObstructionEditorComponent.c) | 609 | да |
