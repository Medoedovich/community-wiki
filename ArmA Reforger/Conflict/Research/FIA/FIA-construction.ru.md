# Строительство FIA: каталог, функции, цены и звания

Проверены установленные ресурсы **Arma Reforger 1.9.0.42**, включая наследование. Версия исполняемого файла сверена. **11 скриптов** совпали с публичной ревизией **47ce41bfdd4507030ba3eb34f33b0539c5adef20** официального Arma-Reforger-Script-Diff после нормализации переводов строк и завершения файла. Проверка относится к стандарту HQC; запуск меню, размещение каждого сооружения и работа всех сервисов ещё не проверены в игре. Legacy остаётся только TODO.

Исходники: [English](../../Factions/FIA/Construction.en.wiki), [Русский](../../Factions/FIA/Construction.ru.wiki). Целевой адрес: [Arma Reforger:Conflict/Factions/FIA/Construction](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/FIA/Construction).

## Как определён список

Из эффективного `Prefabs/MP/Modes/Conflict/GameMode_CampaignHQC.et`, компонента SCR_CampaignBuildingManagerComponent, прочитано **m_sPrefabsToBuildResource**. Он ссылается на `Configs/Editor/PlaceableEntities/Compositions/Compositions_FreeRoamBuilding_HQC.conf`. Это реестр **103 композиций**, а не все prefab с FIA в имени. SCR_PlaceableEntitiesGameModeRegistry передаёт этот список режиму редактора строительства.

Для каждого prefab разрешено наследование и прочитан корневой SCR_EditableEntityComponent.m_UIInfo. Объединены m_aAuthoredLabels и m_aAutoLabels. Отобраны записи с **FACTION_FIA**, числовой эквивалент **12** из EEditableEntityLabel. Получено **39 уникальных записей**:

| Группа таблицы | Записей |
| --- | --- |
| Сервисы и снабжение | 8 |
| Оборонительные позиции и оружие | 19 |
| Заграждения, укрытия и вспомогательные объекты | 12 |

Наличие метки FIA важнее имени файла: ряд общих укреплений имеет USSR в пути или UI-фракции, но также разрешён FIA-меткой. Маленькая сетка FIA имеет нужную метку и включена в реестр даже без отдельного m_sFaction. Отбор только по имени `_FIA_` пропустил бы значительную часть доступных записей.

Это состав общего реестра, а не утверждение о 39 одновременно открытых кнопках у любого провайдера. SCR_CampaignBuildingEditorComponent добавляет метку **фракции провайдера** и отдельно отбирает вкладки по GetAvailableTraits/TabContainLabel. Бюджеты, текущие припасы, положение и доступ к провайдеру остаются проверками. Случай захваченного чужого строительного транспорта не приравнен к обычному FIA-провайдеру.

Источники: [режим получает список из менеджера](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Containers/PlaceableEntities/SCR_PlaceableEntitiesGameModeRegistry.c#L4-L22), [фильтр фракции](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_CampaignBuildingEditorComponent.c#L199-L205), [фракция провайдера](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_CampaignBuildingEditorComponent.c#L266-L282), [вкладки](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_CampaignBuildingEditorComponent.c#L339-L355).

## Откуда цены

Цена — значение **CAMPAIGN** в `m_UIInfo.m_EntityBudgetCost`. В таблицу не перенесены бюджеты PROPS/SYSTEMS/AI из m_EntityChildrenBudgetCost. SetCompositionCost читает именно CAMPAIGN из бюджета объекта; менеджер строительных ресурсов вызывает потребление у провайдера. Цены не являются стоимостью последующих покупок оружия, техники или ИИ и не означают бесплатного заполнения склада. Возврат за демонтаж — отдельный механизм, не предмет этой таблицы.

Примеры сервисов из текущей конфигурации:

| Сервис | Припасы | Дополнительный порог постройки |
| --- | --- | --- |
| Radio Relay Station | 275 | Нет |
| Ammunition Supply Point | 325 | Partisan, 550 XP |
| Light Vehicle Maintenance Point | 450 | Нет |
| Fuel Supply Point | 50 | Нет |
| Living Quarters | 275 | Partisan, 550 XP |
| Field Hospital | 300 | Partisan, 550 XP |
| Encampment | 325 | Captain, 1100 XP |
| Supply Depot, пустой строительный вариант | 175 | Нет |

Полный набор **39 строк** с ценами находится в EN/RU-статьях; варианты одинакового названия не объединены. Сохранены отдельные строки пяти Defensive Position, трёх Machine-Gun Nest, разных стен и блокпостов. Название взято из локализации; пояснения геометрии, оружия и индексы общих вариантов — редакционные различители, не новые официальные названия. Глобальная нумерация 1–39 группирует близкие объекты, не обещая порядка игрового меню.

Источники: [получение цены композиции](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Building/SCR_CampaignBuildingCompositionComponent.c#L292-L305), [ресурсное потребление и отдельный возврат](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignBuildingManagerComponent.c#L233-L314). Ссылки на каждый конкретный prefab встроены в название строки статьи.

## Ранг постройки и доступ к сервису

Выбранные записи распределены так: **26** без дополнительного бюджета ранга, **8** с первым доступным уровнем Partisan, **5** с Captain. Для каждой строки проверены RANK_* и числовое m_Value, затем сопоставлены с **эффективной шкалой FIA из CampaignFactionManager**:

| Бюджет объекта | Значение | Первый обычный ранг FIA |
| --- | --- | --- |
| Нет отдельного RANK_* | 0 | Нет дополнительного требования объекта; доступ к провайдеру всё равно проверяется |
| RANK_CORPORAL | 2 | Partisan, 550 XP |
| RANK_SERGEANT | 3 | Captain, 1100 XP |
| RANK_LIEUTENANT | 4 | Captain, 1100 XP |

Captain FIA имеет внутренний уровень MAJOR=6. В FIA нет Sergeant/Lieutenant между Partisan=2 и Captain=6. Бюджет редактора использует GetUserRank; при выключенной системе XP соответствующий бюджет ранга не используется. В пустых ячейках вики нет слова «Рядовой» или тире: там отсутствует дополнительный ранг самого объекта, а не все возможные ограничения.

**Living Quarters:** E_LivingArea_S_FIA_01 имеет CAMPAIGN=275 и RANK_CORPORAL=2, поэтому его можно **построить с Partisan**. Но вложенный SCR_CampaignBuildingProviderComponent в LivingArea_S_FIA_01 имеет **m_iRank=SERGEANT**. Действие входа сравнивает его с текущим рангом; первое доступное звание FIA — **Captain**. Это разные проверки, а не конфликт двух источников. В AI groups добавлена цена/порог постройки перед уже описанным доступом к меню. Найм существующего бота по-прежнему отдельное действие.

Сравнение размещения использует GetMaxBudgetValue=highestRank, GetCurrentBudgetValue=highestRank−userRank и current+cost≤max. Оно сводится к userRank≥cost. Не следует смешивать это с методом GetMaxBudget, который отдельно формирует отображаемое значение бюджета.

Источники: [максимум бюджета](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_CampaignBuildingBudgetEditorComponent.c#L151-L178), [текущий бюджет](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_CampaignBuildingBudgetEditorComponent.c#L254-L274), [сравнение при размещении](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Editor/Components/Editor/SCR_BudgetEditorComponent.c#L164-L188), [зависимость от XP-системы](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Building/SCR_CampaignBuildingRankBudgetToEvaluateData.c#L3-L11), [вход в меню провайдера](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_CampaignBuildingStartUserAction.c#L54-L80), [шкала прогресса FIA](FIA-progression.ru.md).

## Функции: что проверено

- **Ammunition Supply Point:** вложенные Shelter_Arsenal_FIA_01/02 содержат арсеналы и resupply-компоненты. Указана функция получения снаряжения/боеприпасов; не обещано, что весь каталог бесплатен или доступен без проверок.
- **Light Vehicle Maintenance Point:** присутствуют CatalogEntitySpawner, RepairSupportStation и признаки ремонта/пополнения боеприпасов техники. Конкретный каталог машин, их отдельные цены и ремонтные расходы не подменены ценой постройки 450.
- **Fuel Supply Point:** FuelSupportStation; указана заправка техники без обещания бесплатного бесконечного топлива.
- **Living Quarters:** BuildingProvider с m_bCanCommandAI=1, отдельные CatalogEntitySpawner/DefenderSpawner. Доступ к созданию и наборы групп отосланы к общей AI groups.
- **Field Hospital:** функции проверены дополнительно по вложенным `Tent_Medical_FIA_01.et` и `Tent_Medical_FIA_02.et`. Есть медицинский арсенал и HealSupportStation с лечением здоровья/крови. Это не обещание автоматического полного исцеления любого состояния.
- **Radio Relay Station:** AntennaServicePoint и ScriptedRadio; указана радиорелейная служба базы. Наличие антенны не даёт FIA права захвата. Дальность и эффект на конкретной базе нужно сверять отдельно.
- **Encampment:** содержит SCR_SpawnPoint с m_sFaction=FIA и арсенал. Не приписано автоматическое основание полноценной базы или включённая антенна: вложенный AntennaServicePoint имеет Enabled=0. Спавн зависит от обычных проверок доступности/припасов.
- **Supply Depot:** выбран `_Empty` из строительного реестра. Это ресурсный склад, не набор тайников Shopping List. В конфигурации виртуального контейнера выключено пополнение m_bEnableResourceGain=0; не обещано пассивное производство ресурсов. Вместимость и реальные запасы после постройки ещё проверяются в игре.
- **Огневые позиции:** отличены PKM Machine-Gun Nest (85), NSV Machine-Gun Nest (200), NSV/SPP Machine-Gun Nest (350), отдельные PKM/NSV/NSV-SPP установки, зенитный NSV/SPP и миномёт 2Б14. Для трёх гнёзд проверены ссылки на Sandbag_MG_USSR_01_PKM/NSV/NSV_SPP во вложенных композициях. Автоматический стрелок не гарантирован.
- **Укрытия/заграждения:** описаны геометрическая защита, препятствия, визуальная маскировка и освещение. Числовые бонусы к броне, полная непроходимость и гарантированная невидимость для ИИ не добавлены.

Для функций использованы конкретные вложенные prefab, а не только английское имя или список компонентов корня. Например, медицинские и арсенальные службы в госпитале/оружейном пункте находятся в подкомпозициях. Таблица не является новым исследованием всего лечения, радиосети или логистики.

## Что не входит в эти 39 строк

В строительном реестре с FIA-меткой нет нового штаба/FOB, тяжёлого автопарка и вертолётной площадки. Это не заявление об отсутствии подобных объектов во всех миссиях: сценарное размещение и доступ к уже стоящему объекту — другие проверки. У стандартной FIA m_bCanBuildBases=0 и m_bCanCaptureBases=0. Проверка нового основания из CanFactionBuildNewBase не равнозначна запрету всех построек у пригодного дружественного провайдера.

Источник: [проверка основания новой базы](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignMilitaryBaseManager.c#L138-L146), эффективный CampaignFactionManager и [предыдущее исследование FIA](FIA-HQC.ru.md).

Military Tent покупается через арсенал за 200 и развёртывается предметом; она не включена в 39 строительных композиций. Её подробные правила остаются в [Hideouts](FIA-hideouts.ru.md). Тайники Shopping List также не объявлены постройкой Supply Depot: [исследование тайников](FIA-weapon-caches.ru.md).

## Проверки в игре

- Снять вкладки/превью и проверить FIA-метки у всех 39 записей, включая общие USSR-объекты и маленькую сетку. Сопоставить строки одинаковых имён с реальными вариантами и не выдавать порядок таблицы за порядок меню.
- Для доступных провайдеров сравнить набор вкладок, фракцию, радиус/место, лимиты объектов и припасы. Проверить требуемую сумму и фактическое списание каждой постройки; цену предметов/машин/ИИ учитывать отдельно.
- Проверить пороги 550/1100 XP: постройка Living Quarters на Partisan и отказ/доступ меню до/после Captain. Сверить UI для внутренних Sergeant/Lieutenant при отсутствии этих названий у FIA; сравнить отключённую систему XP отдельно.
- Проверить полный цикл строительства и функциональность: арсенал, ремонт/боеприпасы техники, топливо, здоровье/кровь и медицинские предметы, AI-меню и бюджеты, радиослужба на базе, появление на Encampment.
- Проверить исходный запас/вместимость пустого Supply Depot, пополнение и отсутствие обещанного пассивного ресурса. Различать цену здания, физический запас и цену действия сервиса.
- Для позиций проверить установленное оружие, начальные боеприпасы, назначение оператора и пополнение. Для заграждений/сеток/освещения — размещение и фактические свойства.
- Отдельно изучить предустановленные объекты миссий и Legacy. Общая задача о сооружениях всех фракций остаётся открытой; завершён только статический каталог FIA HQC.

Локальный пакет `drafts/Conflict/research/fia-building` содержит audit.json (103/39), rows.json (порядок и поля таблиц), генератор EN/RU и public-sources.json. В репозитории сохранены статья, исследование и ссылки; распакованные ресурсы игры не добавлены.
