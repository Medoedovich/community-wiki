# Техника FIA: каталог, получение, цены, списание и звания

Проверены установленные ресурсы **Arma Reforger 1.9.0.42**, включая наследование. **12 публичных скриптов** совпали с локальными после нормализации CRLF/LF и завершения файла; ревизия **47ce41bfdd4507030ba3eb34f33b0539c5adef20**. Результаты относятся к стандартной конфигурации HQC. Размещение каждого сервиса, реальные меню, покупки и возвраты **не проверены в игре**. Legacy остаётся TODO.

Исходники: [English](../../Factions/FIA/Vehicles.en.wiki), [Русский](../../Factions/FIA/Vehicles.ru.wiki). Новый адрес: [Arma Reforger:Conflict/Factions/FIA/Vehicles](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/FIA/Vehicles).

## Каталог и ограничения метода

Источник фракции — FIA в эффективном Prefabs/MP/Campaign/CampaignFactionManager.et, каталог типа VEHICLE. Базовый ресурс Configs/EntityCatalog/FIA/Vehicles_EntityCatalog_FIA.conf теперь использует **m_aMultiLists**. В них 20 моделей, 19 с SCR_EntityCatalogSpawnerData; список Helicopters пуст. У Ural Ammo Truck есть редакторские данные, но нет данных обычного заказа. Нельзя считать все prefab с FIA в имени доступным ассортиментом.

Отдельно сохранены три старых отключения в m_aEntityEntryList: {5C54F92F4674F967}, {5C54F92F466216D7}, {5C54F92F54200650}, все m_bEnabled=0 без Prefab. Последний ID совпадает с BTR-70 в новом многосписочном каталоге. В скрипте InitCatalog включённые элементы вложенных списков добавляются в плоский; последующий базовый проход удаляет выключенные элементы по экземплярам. Явного скриптового объединения этих двух путей по ID не найдено. **Это не доказывает результат нативного наследования/сериализации**: итоговое присутствие BTR нужно проверить в runtime-каталоге и меню. В статье его 850 обозначено бюджетом, доступность и возврат не объявлены подтверждёнными.

Основания: [развёртывание multi-list](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/EntityCatalog/SCR_EntityCatalogMultiList.c#L36-L64), [каталог фракции и обязательные spawner data](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Spawner/CatalogSpawner/SCR_CatalogEntitySpawnerComponent.c#L365-L401).

Использован локальный read-only помощник role-loadouts.cjs. Он разрешает наследование ресурсов, но не автоматически раскрывает все Prefab-ссылки SlotManager. Для функций сервисных грузовиков отдельно прочитаны вложенные части. Скомпилированные EBIN-слои карт этим методом не прочитаны. Не обнаруженная текстовая ссылка на сервис не равна доказанному отсутствию объекта в мире.

## Где можно получать

| Пункт | Фильтр | Льготный период | После периода | Множитель генератора | Диапазон генератора |
| --- | --- | --- | --- | --- | --- |
| VehicleService_FIA_Small.et | VEHICLE_CAR | 60 с / зона 250 м | 0,70 | 0,333 | 25 м |
| VehicleService_FIA.et | VEHICLE_TRUCK **или** VEHICLE_APC | 60 с / зона 250 м | 0,70 | 0,333 | 135 м |

Оба ресурса лежат в Prefabs/Props/Military/Compositions/FIA/. Малый сервис входит в строящийся Prefabs/Compositions/Slotted/SlotFlatSmall/VehicleMaintenance_S_FIA_01.et за **450**. Ему соответствуют десять машин с VEHICLE_CAR. Отдельный truck/APC-пресет тоже имеет служебный тип LIGHT_VEHICLE_DEPOT: не переименован в подтверждённый строящийся тяжёлый автопарк. Его размещение в стандартных HQC-миссиях пока не установлено. Проверка 185 текстовых FIA/MP campaign prefab не нашла прямую ссылку на него; это ограниченный поиск, не проверка скомпилированных миров.

Не путать 250 м льготной области, диапазон генератора и m_fMaxSlotDistance=10 малого сервиса. На заказ влияют фракция сервиса, фильтры, запасы, подходящее свободное место, ранг и другие проверки. [проверки заказа](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Spawner/CatalogSpawner/SCR_CatalogEntitySpawnerComponent.c#L596-L683).

Сценарные машины — отдельный канал. Prefabs/Systems/AmbientVehicles/AmbientVehicleSpawnpoint_FIA.et задаёт фракцию FIA и наследует BASE_GAME. Спавнер фильтрует каталог, затем выбирает взвешенную запись. Фильтры, вероятность, место и повторное появление могут быть переопределены миссией. Не заявлены постоянные координаты, гарантированная модель или грузовик у каждого тайника. [отбор и выбор машины](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Locations/SCR_AmbientVehicleSpawnPointComponent.c#L405-L468). Захваченная машина не считается заказом FIA и не добавлена в его покупной каталог.

## Цены и звания

Читается суммарный UI-бюджет объекта и детей: CAMPAIGN даёт цену; **тип** RANK_* задаёт ранг, не число m_Value. Без рангового бюджета SpawnerData использует PRIVATE. Для FIA это Volunteer; CORPORAL впервые достигается на Partisan, **550 XP**. Для Ammo Truck указан только UI-бюджет, поскольку SpawnerData нет. У BTR действительность предложения не подтверждена.

[цена и минимум ранга](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/EntityCatalog/EntityCatalogEntryData/SCR_EntityCatalogSpawnerData.c#L203-L320); [проверка ранга](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Spawner/CatalogSpawner/SCR_CatalogEntitySpawnerComponent.c#L336-L361). В Missions/23_Campaign_HQC_Arland.conf, _Everon.conf и _Cain.conf нет отключения требования: m_bIgnoreMinimumVehicleRank по умолчанию 0 ([параметр миссии](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Mission/SCR_MissionHeaderCampaign.c#L21-L22)). Требование покупки не выдано за запрет входа в найденную машину.

| Модель | Бюджет/цена | Расчётный возврат вне периода | Первый ранг заказа | Данные заказа |
| --- | --- | --- | --- | --- |
| S105 Car | 75 | 53 | Volunteer | есть |
| UAZ-469 Off-road - Open Top | 125 | 88 | Volunteer | есть |
| UAZ-469 Off-road | 150 | 105 | Volunteer | есть |
| UAZ-469 Off-road - PKM | 280 | 196 | Volunteer | есть |
| UAZ-469 Off-road - UK-59 | 250 | 175 | Volunteer | есть |
| S1203 Minibus | 100 | 70 | Volunteer | есть |
| S1203 Cargo | 90 | 63 | Volunteer | есть |
| Ural-4320 Transport Truck | 200 | 140 | Volunteer | есть |
| Ural-4320 Transport Truck - Canopy | 200 | 140 | Volunteer | есть |
| Ural-4320 Fuel Truck | 160 | 112 | Volunteer | есть |
| Ural-4320 Command Truck | 420 | 294 | Partisan, 550 XP | есть |
| Ural-4320 Arsenal Truck | 380 | 266 | Partisan, 550 XP | есть |
| Ural-4320 Ammo Truck | 380 | не подтверждён | не запись заказа | нет |
| Ural-4320 Repair Truck | 125 | 88 | Volunteer | есть |
| Ural-4320 Construction Truck | 260 | 182 | Volunteer | есть |
| BTR-70 Armored Personnel Carrier | 850 | не подтверждён | Partisan, 550 XP | есть |
| BRDM-2 Reconnaissance Vehicle | 725 | 508 | Partisan, 550 XP | есть |
| UAZ-452A Ambulance | 185 | 130 | Volunteer | есть |
| UAZ-452 Cargo Van | 200 | 140 | Volunteer | есть |
| UAZ-452 Transport Van | 200 | 140 | Volunteer | есть |

Для расчётного возврата взяты исправная машина, отсутствие припасов, выбранный проверенный FIA-сервис и истёкший льготный период: **ceil(0,70 × C)**. Для BTR и Ammo Truck число намеренно не вынесено в публичную таблицу как доступная сделка.

## Функции и вложенные части

- УАЗ-469 PKM и UK-59 различаются установленным пулемётом; гражданские S105, S1203, УАЗ-469 без оружия и пассажирские/грузовые УАЗ-452 не названы боевыми машинами.
- S1203 Cargo и UAZ-452 Cargo имеют метку большего хранилища припасов, чем пассажирские варианты. Литры/число припасов не вычислялись из одной метки и не обещаны.
- UAZ-452A Ambulance содержит SCR_HealSupportStationComponent с функциями здоровья/крови. Это не гарантия полного восстановления любого состояния.
- Ural Fuel: отдельно проверена VehParts/FIA/Ural4320_FIA_fuel_tank.et, FuelSupportStation.
- Ural Repair: VehParts/Ural4320_FIA_repair_box.et, RepairSupportStation/Arsenal.
- Ural Arsenal: VehParts/Ural4320_FIA_arsenal_box.et, Arsenal/ResupplySupportStation.
- Ural Construction: VehParts/Ural4320_FIA_engineer_box.et, CampaignBuildingProvider. Не отменяет m_bCanBuildBases=0 у FIA.
- Ural Command: VehParts/FIA/Ural4320_FIA_combox.et с наследованием Ural4320_combox.et/Vehicle_Command_Base.et, радиооборудование и арсенал. Возрождение на радиомашинах по умолчанию выключено в проверенной HQC: [default 0](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Respawn/SCR_PlayerSpawnPointManagerComponent.c#L18-L19). Сервер/редактор/сохранение могут менять настройку. Наличие машины не объявлено достаточным условием мобильного спавна.
- BTR-70 и BRDM-2 имеют метки вооружённой плавающей бронетехники. Боекомплект, места и эксплуатационные числа ещё не проверены в игре.

## Списание и формула

Локализованное действие: **Decommission [+%1 supplies] / Списать [+%1 к припасам]**, ресурс Prefabs/Vehicles/Core/Configs/Actions/ActionUIInfo/ActionUIInfo_Decommission.conf. Это SCR_ResourceEntityRefundAction, не Sell из арсенала.

Сервер требует подходящий сервис/генератор, отсутствие занятых или заблокированных мест и дружественность игрока к окружающей базе. Запускается генерация возврата, затем машина удаляется. В статье предложено высадить людей и забрать ценности; не заявлена автоматическая продажа всех вещей. [действие и удаление](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_ResourceEntityRefundAction.c#L55-L90), [сумма и проверки](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_ResourceEntityRefundAction.c#L200-L260), [выбор сервиса](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_ResourceEntityRefundAction.c#L306-L340).

Пусть S — оставшиеся виртуальные SUPPLIES, C — каталоговая цена, H — взвешенное состояние физических hitzone:

- Во льготном периоде: **ceil(S + C × generatorMultiplier)**.
- После: **ceil(S + C × postGraceMultiplier × refundCurve(H))**.

Повреждения взвешиваются по MaxHealth зон, с факторами 1 / 0,6 / 0,1. Кривая сервиса по умолчанию имеет узлы H 0/0,2/0,55/0,9 → 0,5/0,675/0,8/1, Akima/OpenFlat; для исправного H=1 применяется 1. В статье не приведена универсальная фиксированная цена продажи повреждённой машины. GetStoredResources читает SUPPLIES, не топливо и произвольный инвентарь. Исходная цена берётся через default affiliated faction и UI CAMPAIGN, а не через механизм продажи чужих вещей с множителем 0,4. [состояние и расчёт](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_ResourceEntityRefundAction.c#L94-L197), [поиск цены](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_ResourceEntityRefundAction.c#L370-L448), [ceil](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Helpers/SCR_ResourceSystemHelper.c#L250-L252).

**Неожиданность:** у обоих проверенных FIA service-point генераторов множитель **0,333**. Поэтому льготная ветка не обещает 100%: пустая S105 за 75 даёт расчётные 25, а вне периода исправная — 53. RequestGeneration не применяет множитель второй раз, Store передаёт полученное количество в контейнер. Это статический результат, не подтверждённая игровая ошибка. Записано в StrangerThings и TODO.

Период заканчивается по времени 60 с или выходу зарегистрированной машины за область 250 м (проверяется bounding-box/sphere). Это не расстояние до генератора и не гарантия повторного периода после возвращения. [снятие регистрации](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Spawner/CatalogSpawner/SCR_CatalogEntitySpawnerComponent.c#L1365-L1405), [генерация](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Generator/SCR_ResourceGenerator.c#L245-L266). Генератор может иметь резервный сценарий выдачи через контейнеры, поэтому статье не приписан универсальный отказ при полном складе или автоматическая потеря всего переполнения.

## Проверки в игре

1. Для свежих HQC Арланда/Эверона/Колгуева записать реальные пункты FIA, координаты, фильтры и доступные машины. Проверить малый построенный сервис и наличие отдельного truck/APC-пресета, не считая открытый Workbench доказательством штатной доступности.
2. Сравнить runtime FIA VEHICLE catalogue с исходными multi-list/legacy override; проверить BTR-70. Для Ammo Truck отдельно проверить сценарное появление и возможность списания, не приписывая обычный заказ.
3. Для каждой предлагаемой модели сверить цену и фактическое списание, Volunteer/Partisan, 549/550 XP, миссионное отключение ранга, занятые места спавна и нехватку ресурсов.
4. Проверить Decommission до/после 60 с, выход за 250 м и возврат, 25/135 м генераторов, пустую/гружёную и исправную/повреждённую машину. Снять UI и реальные ресурсы получателя. Для S105 сравнить прогноз 25/53; для чужой захваченной техники отдельно проверить исходный каталог.
5. Проверить экипаж, блокировки, дружественную/чужую базу, переполнение склада, содержимое грузового инвентаря и действия после удаления. Не считать виртуальные припасы эквивалентом всех вещей и топлива.
6. Проверить вместимость/начальные ресурсы, пассажиров, оружие и боеприпасы, медицинскую/ремонтную/топливную/строительную/арсенальную службу. Сравнить radio-vehicle spawning off/on и сохранения.
7. Отдельно изучить Legacy; снять скриншоты меню заказа, рангового отказа, списания и результата.

## Сверенные публичные скрипты

| Путь в scripts/Game | Строк | Совпадение |
| --- | --- | --- |
| [EntityCatalog/SCR_EntityCatalogMultiList.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/EntityCatalog/SCR_EntityCatalogMultiList.c) | 127 | да |
| [EntityCatalog/SCR_EntityCatalog.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/EntityCatalog/SCR_EntityCatalog.c) | 726 | да |
| [EntityCatalog/EntityCatalogEntryData/SCR_EntityCatalogSpawnerData.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/EntityCatalog/EntityCatalogEntryData/SCR_EntityCatalogSpawnerData.c) | 361 | да |
| [Components/Spawner/CatalogSpawner/SCR_CatalogEntitySpawnerComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Spawner/CatalogSpawner/SCR_CatalogEntitySpawnerComponent.c) | 1479 | да |
| [UserActions/SCR_ResourceEntityRefundAction.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_ResourceEntityRefundAction.c) | 451 | да |
| [Sandbox/Resources/Helpers/SCR_ResourceSystemHelper.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Helpers/SCR_ResourceSystemHelper.c) | 296 | да |
| [Sandbox/Resources/Generator/SCR_ResourceGenerator.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Generator/SCR_ResourceGenerator.c) | 429 | да |
| [Sandbox/Resources/Generator/Actions/SCR_ResourceGeneratorActionStore.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Generator/Actions/SCR_ResourceGeneratorActionStore.c) | 34 | да |
| [Components/Locations/SCR_AmbientVehicleSpawnPointComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Locations/SCR_AmbientVehicleSpawnPointComponent.c) | 598 | да |
| [GameMode/Respawn/SCR_PlayerSpawnPointManagerComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Respawn/SCR_PlayerSpawnPointManagerComponent.c) | 380 | да |
| [Mission/SCR_MissionHeaderCampaign.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Mission/SCR_MissionHeaderCampaign.c) | 57 | да |
| [GameMode/SCR_GameModeCampaign.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/SCR_GameModeCampaign.c) | 1939 | да |
