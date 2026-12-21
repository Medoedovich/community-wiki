# Чужие арсеналы в Conflict: доступ, оплата и показанный запас

Проверены установленные скрипты, локализация и наследуемые ресурсы **Arma Reforger 1.9.0.42**; версия исполняемого файла сверена. **13 публичных скриптов** совпали с локальными после нормализации CRLF/LF и завершения файла, ревизия **47ce41bfdd4507030ba3eb34f33b0539c5adef20**. Результат относится к обычной покупке предмета в стандартном HQC. Реальные покупки и показания интерфейса ещё не проверены в игре; Legacy не объявлен проверенным.

Исходники общей механики: [English](../../Supplies-and-Logistics/Supplies-and-Logistics.en.wiki), [Русский](../../Supplies-and-Logistics/Supplies-and-Logistics.ru.wiki). Ссылки добавлены в FIA [Tasks and tactics](../Factions/FIA/Tasks-and-tactics.en.wiki) и [Progression](../Factions/FIA/Progression.en.wiki). Это общая механика Conflict, а не исключительное преимущество FIA.

## Кто может пользоваться

Стандартные ArsenalBox_US и ArsenalBox_USSR наследуют SCR_OpenStorageAction. Он открывает инвентарь через SetStorageToOpen/OpenInventory; базовый SCR_InventoryAction проверяет доступность предмета, блокировку/анимацию, наличие инвентаря/владения персонажем и доступ к контенту. Проверки совпадения фракции покупателя и арсенала в этом пути нет.

Серверный RpcAsk_ArsenalRequestItem_ получает контролируемого покупателя, проверяет целевое хранилище, расстояние, пространственную допустимость запроса и запись предмета. Он не требует захвата базы или совпадения фракций. Не утверждаем удалённую покупку, обход блокировок, доступ к любому специальному арсеналу/моду или автоматическое разрешение всех взаимодействий с припасами.

Основания: [открытие](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_OpenStorageAction.c#L3-L16), [обычные проверки](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_InventoryAction.c#L30-L88), [покупка](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Sandbox/SCR_ResourcePlayerControllerInventoryComponent.c#L391-L545). Пространственный ValidateItemRequest — нативный метод; его внутренний код здесь не исследован. Вывод ограничен обычными доступными арсеналами и штатным интерфейсом.

Каталог и цена выбираются через **GetAssignedFaction арсенала**, а не через фракцию покупателя. В обычном интерфейсе GetRequiredRank берётся из этого каталога, сравнивается с рангом персонажа и может выключить слот. HQC включает m_bRankLockedItems=1. Чужой арсенал не объявлен способом получить любой предмет без ранга. [назначенная фракция и фильтры](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Arsenal/SCR_ArsenalComponent.c#L323-L367), [ранговый индикатор/доступность](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Inventory/SCR_ArsenalInventorySlotUI.c#L141-L177), [источник ранга](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Inventory/SCR_ArsenalInventorySlotUI.c#L364-L404).

## Чьи припасы расходуются

Запрос передаёт ресурсный компонент арсенала. Из него берётся DEFAULT consumer SUPPLIES, по каталогу/переопределению рассчитывается цена, применяется GetBuyMultiplier, затем TryPerformResourceConsumption вызывает RequestConsumtion. Потребитель сортирует свою очередь зарегистрированных контейнеров и уменьшает их запас. **Фракция покупателя не перенаправляет оплату на его домашнюю базу.**

Если очередью арсенала обслуживаются контейнеры вражеской базы, покупка уменьшит их запас. Если источник — отдельный ящик/тайник или иной разрешённый контейнер, расход будет из него. Потому «все покупки у противника всегда уменьшают весь запас базы» — слишком сильная формулировка. Бесплатный предмет не демонстрирует платное списание.

[цена и оплата через арсенал](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Sandbox/SCR_ResourcePlayerControllerInventoryComponent.c#L468-L545), [списание из очереди](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Consumer/SCR_ResourceConsumer.c#L894-L928).

**MSAR — отдельный баланс.** Сервер проверяет достаточность личного лимита при совпадении фракций; UI GetPersonalResourceCost возвращает 0 при различии. Обработчик успешного запроса OnArsenalRequestItem тоже возвращается до списания allocation, если GetAssignedFaction != buyer.GetFaction. Таким образом, в проверенном HQC чужая покупка оплачивается ресурсами арсенала, но не личным MSAR покупателя. Ранг и физический запас продолжают иметь значение. Это явно выражено в трёх местах, а не выведено из отсутствия одного вызова.

[персональная цена в UI](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Inventory/SCR_ArsenalInventorySlotUI.c#L207-L233), [условие списания MSAR](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_PlayerSupplyAllocationComponent.c#L377-L415), [серверная проверка и расход](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Sandbox/SCR_ResourcePlayerControllerInventoryComponent.c#L522-L545).

Не смешиваем этот путь с прямым переносом виртуальных ресурсов: CanBeUsedByCharacter имеет собственную проверку фракции и исключение для source base. Возможность купить предмет не доказывает возможность выгрузить чужие ресурсы в свой грузовик. [другой механизм доступа](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/SCR_ResourceComponent.c#L168-L183).

## Какой запас показывает интерфейс

SCR_InventoryOpenedStorageArsenalUI.RefreshResources использует GetAvailableResources ресурсного компонента открытого арсенала. Helper возвращает DEFAULT consumer.GetAggregatedResourceValue; consumer читает агрегат своей очереди. Это доступные этому арсеналу припасы, а не вместимость, личный MSAR или безусловно весь запас базы.

Локализация #AR-Supplies_Arsenal_Availability: **%1 available / Доступно: %1**. Форматирование числа не заменяет проверку точного расхода по контейнерам.

[вывод счётчика](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Inventory/SCR_InventoryOpenedStorageArsenalUI.c#L32-L54), [источник суммы](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Helpers/SCR_ResourceSystemHelper.c#L152-L166), [агрегат очереди](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Consumer/SCR_ResourceConsumer.c#L587-L593), [добавление контейнеров в сумму](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/ContainerQueue/SCR_ResourceContainerQueue.c#L636-L670).

### Проверенные ресурсы

| Ресурс | Потребитель | Права | Радиус потребителя | Дополнительно |
| --- | --- | --- | --- | --- |
| ArsenalBox_Base.et, наследуется US/USSR | SCR_ResourceConsumerServicePoint / DEFAULT | ALL | 185 м | Поддерживает регистрацию контейнеров базы |
| Campaign_Cache_FIA.et | SCR_ResourceConsumer / DEFAULT | SELF | 20 м | Свой контейнер: начальные 50, вместимость 300; saving disabled |

Пути: Prefabs/Props/Military/Arsenal/ArsenalBoxes/ArsenalBox_Base.et, US/ArsenalBox_US.et, USSR/ArsenalBox_USSR.et, FIA/Campaign_Cache_FIA.et. В GameMode_CampaignHQC включены rank locks и Military Supply Allocation. Радиус потребителя не равен дистанции, с которой игрок открывает арсенал, и не объявлен универсальной границей всех зарегистрированных базовых запасов.

SCR_ResourceConsumerServicePoint при регистрации базы получает её очередь и подписывается на добавление/удаление контейнеров. OnBaseContainerRegistered передаёт подходящий контейнер в RegisterContainer. Поэтому подключённый сервис может видеть зарегистрированные запасы базы; он не обязан использовать только один ближайший ящик. Права проверяются **между арсеналом и контейнером**, а не заменяются фракцией покупателя. Соседние подходящие источники и переопределения также могут менять итог.

[подключение базы](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Components/Resources/Consumer/SCR_ResourceConsumerServicePoint.c#L44-L77), [обновления контейнеров](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Components/Resources/Consumer/SCR_ResourceConsumerServicePoint.c#L114-L143), [права потребителя](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Consumer/SCR_ResourceConsumer.c#L255-L305), [права контейнера](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Container/SCR_ResourceContainer.c#L229-L273).

Чтение числа в арсенале противника поэтому полезно для разведки доступного ресурса. Без сравнения списка источников и показания карты базы нельзя назвать число точной суммой всех её складов. Работа скрытого арсенала после захвата базы, перемена каталога/связей и лесное размещение **этим исследованием не проверялись** и остаются в [плане FIA](../Factions/FIA/TODO.md#скрытый-арсенал-на-краю-базы).

## Проверки в игре

1. Попарно US/USSR/FIA → доступный чужой арсенал: открыть меню и получить дешёвый платный предмет. Записать версию, миссию, платформу, настройки, фракции и prefab; отдельно проверить отключённый/заблокированный сервис и место в инвентаре.
2. Сравнить собственный и чужой арсенал при недостаточном/достаточном ранге и личном MSAR. Зафиксировать обычную доступность слота, исходную цену и фактическое изменение личного баланса.
3. До/после одной покупки сравнить счётчик арсенала и контейнеры обслуживающей базы, а также запас своей удалённой базы. Исключить параллельные траты/поставки, сравнить бесплатный предмет и нехватку ресурсов.
4. Сопоставить связанную с базой службу, отдельный ящик, контейнеры рядом/далеко, другой фракции и разные права. Сверить счётчик с картой базы, отдельно вместимость и личный лимит.
5. Снять открытый арсенал другой стороны, счётчик и состояния до/после. Проверку скрытой окраинной точки после захвата и Legacy проводить отдельно.

## Публикация

Свежий исходник Supplies and Logistics получить не удалось: API Community Wiki вернул **HTTP 403**. Полный локальный файл содержит подготовленные разделы, но не объявлен свежей редакцией вики. В актуальный исходник переносить **Using another faction's arsenal** и **Reading the arsenal supply counter**, их пункты оглавления и сноски. Если на странице уже есть раздел/вызов references, использовать его без дублирования. Остальные правки редакторов сохранять.

## Проверенные публичные скрипты

| Путь в scripts/Game | Строк | Совпадение |
| --- | --- | --- |
| [UserActions/SCR_OpenStorageAction.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_OpenStorageAction.c) | 20 | да |
| [UserActions/SCR_InventoryAction.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_InventoryAction.c) | 133 | да |
| [Components/Sandbox/SCR_ResourcePlayerControllerInventoryComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Sandbox/SCR_ResourcePlayerControllerInventoryComponent.c) | 1090 | да |
| [Components/Arsenal/SCR_ArsenalComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/Arsenal/SCR_ArsenalComponent.c) | 640 | да |
| [UI/Inventory/SCR_ArsenalInventorySlotUI.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Inventory/SCR_ArsenalInventorySlotUI.c) | 451 | да |
| [Components/SCR_PlayerSupplyAllocationComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_PlayerSupplyAllocationComponent.c) | 565 | да |
| [UI/Inventory/SCR_InventoryOpenedStorageArsenalUI.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Inventory/SCR_InventoryOpenedStorageArsenalUI.c) | 150 | да |
| [Sandbox/Resources/Helpers/SCR_ResourceSystemHelper.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Helpers/SCR_ResourceSystemHelper.c) | 296 | да |
| [Sandbox/Resources/Consumer/SCR_ResourceConsumer.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Consumer/SCR_ResourceConsumer.c) | 1160 | да |
| [GameMode/Components/Resources/Consumer/SCR_ResourceConsumerServicePoint.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Components/Resources/Consumer/SCR_ResourceConsumerServicePoint.c) | 170 | да |
| [Sandbox/Resources/Container/SCR_ResourceContainer.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/Container/SCR_ResourceContainer.c) | 1000 | да |
| [Sandbox/Resources/SCR_ResourceComponent.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/SCR_ResourceComponent.c) | 1606 | да |
| [Sandbox/Resources/ContainerQueue/SCR_ResourceContainerQueue.c](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Sandbox/Resources/ContainerQueue/SCR_ResourceContainerQueue.c) | 832 | да |
