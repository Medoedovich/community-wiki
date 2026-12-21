# Доставки FIA для US/USSR и помощь разным сторонам

Проверены скрипты и наследуемые ресурсы **Arma Reforger 1.9.0.42**, включая HQC-конфигурацию и заголовки Arland/Everon/Kolguyev. **16 публичных скриптов** совпали с локальными после нормализации CRLF/LF и завершения файла, ревизия **47ce41bfdd4507030ba3eb34f33b0539c5adef20**. Это статическая проверка; реальные рейсы, интерфейс, списание/поступление ресурсов и награды ещё требуют проверки в игре. Legacy отдельно не установлен.

Исходники: [Supplies and Logistics](../../../Supplies-and-Logistics/Supplies-and-Logistics.en.wiki), [тактика FIA](../../Factions/FIA/Tasks-and-tactics.en.wiki), [прогресс FIA](../../Factions/FIA/Progression.en.wiki).

## Основной вывод

В штатном пути начисления **нет требования совпадения фракции загрузчика и базы-получателя**. FindClosestBase выбирает ближайшую инициализированную базу без фильтра фракции; OnSuppliesUnloaded проверяет радиус, запись и количество, затем передаёт XP выбранному загрузчику и при необходимости помощнику. Поэтому US/USSR как получатель не исключает обычный доставочный XP FIA. Это общее свойство доставки, а не особая надбавка или специальная роль FIA.

[поиск базы](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignMilitaryBaseManager.c#L888-L914), [условия и получатели](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignNetworkComponent.c#L774-L839), [передача награды контроллеру](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_XPHandlerComponent.c#L879-L910).

## Припасы должны действительно передаваться

Отсутствие фракционного фильтра в XP не открывает любой склад. Сохраняются условия самой передачи: включённый ресурсный тип, подходящие отправитель/получатель, запас машины, свободная вместимость, радиус и права контейнеров. Destroyed-vehicle checks закрывают штатные действия у уничтоженной машины. В действии разгрузки нет отдельного сравнения фракций игрока и получающей базы; после доступной передачи вызывается событие VEHICLE_UNLOAD.

[операция разгрузки](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/UserActions/SCR_ResourceContainerVehicleUnloadAction.c#L36-L74), [повреждения и доступность](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/UserActions/SCR_ResourceContainerVehicleUnloadAction.c#L95-L155). При передаче через инвентарь сервер проверяет **доступность исходного** компонента для персонажа; наличие чужого получателя не отменяет проверок источника. [передача через инвентарь](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Sandbox/SCR_ResourcePlayerControllerInventoryComponent.c#L715-L750), [доступ к исходному ресурсу](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/SCR_ResourceComponent.c#L168-L183).

Проверены конкретные параметры:

| Ресурс | Параметры, относящиеся к передаче |
| --- | --- |
| Prefabs/Vehicles/Wheeled/Ural4320/VehParts/Ural4320_cargo.et, вложенная часть транспортного Ural | CARGO_VEHICLE-контейнер FACTION; VEHICLE_UNLOAD consumer SELF / 40 м; VEHICLE_UNLOAD generator ALL / 12 м, multiplier 1 |
| SupplyStack_01_V1_storage.et | STORED-контейнер ALL, стандартные 100/100; генератор DEFAULT_STORAGE ALL |
| SupplyShippingContainers_01_10ft.et | STORED-контейнер ALL, стандартные 500/500; генератор DEFAULT_STORAGE ALL |

Два последних пути находятся в Prefabs/Props/Military/SupplyBox/. Начальные значения не обещают свободное место при приезде. 40 м потребителя Ural не выданы за дальность разгрузки в чужой склад: у генератора другая настройка, а каждый источник/получатель имеет свои условия. Общий helper не раскрывает Prefab-ссылки SlotManager автоматически; cargo-часть проверена отдельно от корня машины.

## Условия XP

1. Учтённая загрузка должна сохранить позицию, ссылку на компонент машины и количество. После загрузки записывается весь текущий запас контейнера. Одна запись игрока заменяется при следующей погрузке другой машины.
2. При разгрузке должен быть найден подходящий загрузчик этой машины; выгружаемое количество не должно превышать оставшееся учтённое. Пустая позиция vector.Zero отклоняется.
3. Смещение от сохранённой погрузки до разгрузки должно быть **строго больше 200 м по XZ**. Длинный объезд при близких начальной/конечной точках не помогает.
4. Позиция разгрузки должна находиться в радиусе выбранной ближайшей инициализированной базы. FindClosestBase выбирает по трёхмерному расстоянию, а проверка радиуса использует XZ. В перекрывающихся зонах не следует заменять это условием «какая-нибудь база поблизости».
5. Обычная награда идёт загрузчику. Если другой игрок разгружает, поиск ведётся среди подключённых игроков без фильтра стороны, после чего применяется коэффициент помощи. Возможность выполнить саму выгрузку проверяется отдельно.
6. Глобальные настройки наград, множители, округление и возможные переопределения сохраняются. Поступление припасов базе само по себе не доказывает начисление XP.

[типы операций и запись погрузки](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignNetworkComponent.c#L687-L770), [зачёт разгрузки](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignNetworkComponent.c#L774-L839), [расчёт, изменение XP и ранга](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_PlayerXPHandlerComponent.c#L437-L541).

Дополнительный случай: если в исходной очереди не было STORED-контейнера, OnBeforePlayerInteraction помечает загрузку orphan. Тогда запись допускается только при загрузке в радиусе подходящей базы или ближе установленной границы 100 м от supply depot. Это одна из причин, почему произвольный перенос полевого груза не следует объявлять гарантированной новой доставкой. [флаг orphan](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignNetworkComponent.c#L663-L679), [проверка исходного места](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignNetworkComponent.c#L730-L758).

По коду множитель обычного доставочного события — q/100. Награда: round(R × q/100 × G), где R — настроенный SUPPLIES_DELIVERED, G — текущий XP multiplier. В CampaignXPRewards запись не переопределяет величину, а SCR_XPRewardInfo по умолчанию задаёт 10; это не универсальная фиксированная награда за любой грузовик. Базовая помощь 0,5, у заголовка миссии по умолчанию −1 (не переопределять); в трёх проверенных HQC отдельного переопределения нет. Cooldown награды по умолчанию не включён, но конфигурация может его менять. [значения reward и cooldown](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignXPRewardList.c#L15-L25), [переопределение помощи](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Mission/SCR_MissionHeaderCampaign.c#L24-L25). Положительный доставочный XP также проходит обычное пополнение личного allocation по его конфигурации, не добавляя припасы к другой базе: [пополнение личного лимита](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_PlayerSupplyAllocationComponent.c#L290-L291).

## Помощь обеим сторонам

Запись доставки не хранит выбранную поддерживаемую фракцию и не обязывает снабжать только одну армию. В том же матче FIA может закончить подходящую доставку US, затем загрузить следующий груз допустимым способом и сделать подходящую доставку USSR. Каждая операция заново проходит условия; это не прибавка к XP за смену получателя и не возврат потерянной записи.

Основная награда не определяется водительским местом. Если груз загрузил игрок US, а FIA только привёз и выгрузил его, основным загрузчиком остаётся US; FIA может претендовать на помощь, если остальные условия выполнены. Чтобы получить основную награду лично, FIA должен быть учтённым загрузчиком. В опубликованной инструкции нет обещания автоматического XP за простое вождение.

Это соглашение игроков о поддержке, а не смена игровой фракции или дипломатических отношений. Доставочный путь не содержит команды перемирия/смены фракции; обычные [отношения FIA и ИИ](FIA-relations.ru.md) сохраняются. В подписчиках s_OnSuppliesDelivered найден модуль достижений; механизм формального союза этим событием не установлен. Награды за лечение, ремонт и перевозку исследуются как отдельные события, а не выводятся из условий снабжения.

## Оставшиеся проверки

- Выполнить FIA → US и FIA → USSR, записать ресурсный компонент/фракцию, реальное количество, расход машины, рост базы и общий XP.
- Одним игроком FIA сделать оба рейса в одном матче без смены стороны; сравнить свой груз, загрузку игроком армии, разгрузку самим FIA/помощником другой стороны и фактическую доступность операций.
- Проверить 200 м и больше 200 м, позицию на/за границей базы, ближайшую базу в перекрывающихся зонах, полный получатель, частичный груз, повторные загрузки, смерть и отключение загрузчика.
- Сравнить действие машины, передачу через инвентарь и исключённую перегрузку между машинами. Для orphan отдельно проверить базу/депо/поле.
- Проверить XP, ранг и allocation отдельно от физических запасов, настройки награды и помощи, реакцию ИИ; снять кадры до/после. Другие виды помощи и Legacy исследовать отдельно.

## Сверенные публичные скрипты

| Путь в scripts/Game | Строк | Совпадение |
| --- | --- | --- |
| [Campaign/SCR_CampaignNetworkComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignNetworkComponent.c) | 895 | да |
| [Components/SCR_XPHandlerComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_XPHandlerComponent.c) | 1162 | да |
| [Components/SCR_PlayerXPHandlerComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_PlayerXPHandlerComponent.c) | 567 | да |
| [Components/Sandbox/SCR_ResourcePlayerControllerInventoryComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Sandbox/SCR_ResourcePlayerControllerInventoryComponent.c) | 1090 | да |
| [Sandbox/Resources/SCR_ResourceComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/SCR_ResourceComponent.c) | 1606 | да |
| [Sandbox/Resources/UserActions/SCR_ResourceContainerVehicleUnloadAction.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/UserActions/SCR_ResourceContainerVehicleUnloadAction.c) | 210 | да |
| [Sandbox/Resources/UserActions/SCR_ResourceContainerVehicleLoadAction.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/UserActions/SCR_ResourceContainerVehicleLoadAction.c) | 222 | да |
| [Sandbox/Resources/Consumer/SCR_ResourceConsumer.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Consumer/SCR_ResourceConsumer.c) | 1160 | да |
| [Sandbox/Resources/Container/SCR_ResourceContainer.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Container/SCR_ResourceContainer.c) | 1000 | да |
| [Sandbox/Resources/Generator/SCR_ResourceGenerator.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Generator/SCR_ResourceGenerator.c) | 429 | да |
| [UserActions/SCR_ScriptedUserAction.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_ScriptedUserAction.c) | 304 | да |
| [GameMode/SCR_GameModeCampaign.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/SCR_GameModeCampaign.c) | 1939 | да |
| [Mission/SCR_MissionHeaderCampaign.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Mission/SCR_MissionHeaderCampaign.c) | 57 | да |
| [Components/SCR_PlayerSupplyAllocationComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_PlayerSupplyAllocationComponent.c) | 565 | да |
| [Campaign/SCR_CampaignXPRewardList.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignXPRewardList.c) | 87 | да |
| [Campaign/SCR_CampaignMilitaryBaseManager.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Campaign/SCR_CampaignMilitaryBaseManager.c) | 1511 | да |
