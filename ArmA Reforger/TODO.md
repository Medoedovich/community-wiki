# TODO

## Базовые механики

- [ ] Описать фракции.
- [ ] Описать опыт и способы его получения.
- [ ] Описать, какие строения существуют и какие функции они выполняют.
- [ ] Скинуть с плеча РПГ — описать действие и управление в игре, добавить в русскую и английскую версии руководства.

## Supplies and Logistics: дополнения и проверки

Для [статьи Supplies and Logistics](https://community.bistudio.com/wiki/Arma_Reforger:Supplies_and_Logistics) и её исходников: [English](Supplies-and-Logistics/Supplies-and-Logistics.en.wiki), [Русский](Supplies-and-Logistics/Supplies-and-Logistics.ru.wiki). Список переносит незакрытые задачи из скрытых блоков статьи и добавляет проверки описанных по коду механик в игре. Готовые разделы статьи заново писать не требуется.

### Скриншоты

Снимать стандартную игру без модов, меняющих проверяемую механику; записывать версию, сценарий и платформу. Сохранять оригиналы в полном разрешении. Для передач и расхода припасов снимать состояния до и после; подписи ниже сверять с фактическим кадром перед загрузкой в вики.

- [ ] **1. Источники и хранение.** Показать табличку доступа к припасам, текущий запас и вместимость хранилища. Раздел: **Sources and storage**.

  **Caption:** A supply access sign and the storage's current stock and capacity.

- [ ] **2. Перегрузка между машинами.** Показать оба контейнера в инвентаре и количество припасов до и после передачи. Раздел: **Transferring supplies between vehicles**.

  **Caption:** Transferring supplies between nearby vehicle containers through inventory.

- [ ] **3. Переноска в рюкзаке.** Показать стопку припасов в совместимом рюкзаке и оставшуюся вместимость. Раздел: **Carrying supplies in a backpack**.

  **Caption:** Supplies carried in a compatible backpack.

- [ ] **4. Выкладка на землю.** Снять перетаскивание припасов в область Vicinity и появившийся физический ящик. Раздел: **Dropping supplies on the ground**.

  **Caption:** Moving supplies into Vicinity creates a physical supply box on the ground.

- [ ] **5. Быстрая передача у таблички.** Показать положение занятого сиденья относительно таблички и экран ближайших контейнеров, где одновременно доступны хранилище и машина. Раздел: **Practical tip: use the sign and inventory**.

  **Caption:** With the occupied seat close to the supply sign, the storage and vehicle are accessible through the nearby inventory view.

- [ ] **6. Боеприпасы и взрывчатка.** Показать сумку снабжения рядом с ящиком припасов, доступные предметы и изменение запаса при пополнении. Раздел: **Ammunition and explosives**.

  **Caption:** A resupply pack using supplies from a nearby field supply box.

- [ ] **7. Медицинские предметы.** Показать аптечку на земле, получение бесплатных бинтов/жгутов и расход припасов на физраствор/морфин. При необходимости использовать несколько кадров. Раздел: **Medical items**.

  **Caption:** A deployed medkit provides medical items; saline and morphine require accessible supplies.

- [ ] **8. Ремонт техники.** Показать повреждённую машину, гаечный ключ или ремонтную поддержку и доступный запас припасов. Раздел: **Vehicle repairs**. Подходящий кадр можно использовать также в статье [Vehicle Repair](Vehicle-Repair/Vehicle-Repair.en.wiki), если он соответствует обеим подписям.

  **Caption:** Repairing a damaged vehicle with accessible supplies and appropriate repair support.

- [ ] **9. Опыт за доставку.** Зафиксировать награду загрузчика и другого игрока, выполнившего выгрузку, за одну подходящую доставку. Указать доставленное количество и версию; сохранить кадры обоих участников. Раздел: **Supply delivery XP**.

  **Caption:** Delivery XP for the recorded loader and assistance XP for a different player unloading the same delivery.

- [ ] **10. Личный лимит и MSAR.** Показать личный лимит припасов отдельно от общего запаса базы. Раздел: **Personal allocation and MSAR**.

  **Caption:** Personal supply allocation is shown separately from the base's supply stock.

- [ ] **11. Командующий HQC и логистика ИИ.** Показать выбор источника, приоритет и порог запаса получателя, а также назначенную задачу снабжения. Раздел: **HQC commander and AI logistics**.

  **Caption:** The HQC logistics interface showing a supply source, destination settings and a resupply task.

### Управление на геймпадах

- [ ] **Xbox:** проверить полную последовательность быстрой загрузки и выгрузки у таблички с водительского места: открыть инвентарь, перейти к Vicinity, выбрать хранилище/машину, задать количество и подтвердить передачу. Записать стандартную схему управления, короткие нажатия и удержания; снять подсказки кнопок.
- [ ] **PlayStation:** отдельно проверить ту же последовательность в стандартной схеме управления и снять подсказки кнопок. Не переносить комбинации с Xbox без проверки.

### Проверки в игре

Для каждого случая фиксировать версию, сценарий, настройки наград, переданное количество и изменение общего XP; награды за другие действия учитывать отдельно. Описания, полученные из скриптов 1.9.0.42, пока не заменяют эти проверки.

- [ ] **Обычная и быстрая передача:** проверить загрузку и выгрузку через действие машины и через инвентарь у таблички, в том числе с водительского места. Сравнить фактически принятый запас и XP за полный груз 1 500 и порции по 100 при одинаковых условиях.
- [ ] **Условия XP и помощь с выгрузкой:** проверить выгрузку внутри радиуса действующей базы, расстояние ровно 200 м и более 200 м от погрузки, собственную выгрузку и выгрузку другим игроком. Отдельно записать награды загрузчика и помощника.
- [ ] **Совместная погрузка и частичные передачи:** воспроизвести пример A загружает 500, B добавляет 500, C выгружает; проверить одну передачу 1 000 и несколько меньших. Зафиксировать выбранную запись загрузчика и остаток, не предполагать равное распределение XP.
- [ ] **Несколько машин, смерть и отключение:** проверить погрузку двух машин одним игроком до первой выгрузки, смерть и возрождение загрузчика, его отключение на момент разгрузки товарищем. Отдельно отметить получение припасов базой и начисление XP.
- [ ] **Перегрузка, переноска и полевой запас:** проверить передачу между машинами, переноску в рюкзаке, выкладку на землю и использование такого запаса сумкой снабжения, аптечкой и средствами ремонта; записать фактический расход и доступность действий.

### Ссылки на обсуждения в официальном Arma Discord

Нужны ссылки на конкретные сообщения или ветки. Ответы разработчиков/сотрудников отделять от предложений сообщества; предложение не описывать как уже реализованную механику.

- [ ] Добавить проверенную ссылку на обсуждение опыта за доставку и совместной погрузки.
- [ ] Добавить проверенную ссылку на обсуждение передачи через инвентарь у таблички.
- [ ] Добавить ссылку на публикацию идеи достижения за погрузку припасов и [ARGF-1009](https://report.bistudio.com/issues/ARGF-1009) в `reforger_conflict`.
- [ ] Добавить ссылку на обсуждение созданной статьи в `community_wiki`.

После выполнения дополнений загрузить выбранные изображения в вики, вставить их в соответствующие разделы, синхронизировать английский и русский исходники и отметить выполненные пункты в обоих скрытых TODO. При изменении заголовков обновить ссылки оглавления.

### Отдельное историческое исследование, вне статьи вики

- [ ] Найти исходники и конфигурацию ванильных сборок 1.3–1.5, установить точный патч изменения расчёта XP и проверить восстановленный пример 100 XP целиком против 105 XP порциями за 1 500 припасов. Пока это расчёт по [разбору версии 1.3](https://www.reddit.com/r/ArmaReforger/comments/1jw4fr3/understanding_how_supplies_grant_xp_in_13/) и [руководству весны 2025 года](https://steamcommunity.com/sharedfiles/filedetails/?id=3455918519), без проверки старой сборки. Исторический нюанс в статью вики не добавлять.

## Vehicle Repair: скриншоты

Для [статьи Vehicle Repair](https://community.bistudio.com/wiki/Arma_Reforger:Vehicle_Repair). План раскрывает десять сцен из скрытого TODO статьи: 13 игровых кадров и два кадра Workbench. Подписи ниже подготовлены на английском для вставки в вики.

### Подготовка

- Снимать стандартную игру без модов, меняющих ремонт. Записать фактическую версию игры, сценарий и платформу.
- Включить английский интерфейс. В кадрах с действиями сохранить название компонента, подсказку взаимодействия, прогресс и сведения о припасах, которые действительно показывает интерфейс.
- Сохранять оригиналы в полном разрешении. Для статьи выбирать кадрирование, при котором читается нужная часть интерфейса.
- Для пар «до/после» использовать одну машину и один компонент. После съёмки сверить подписи с тем, что видно на изображениях; не добавлять невидимые численные показания.

### Игровые кадры

- [ ] **1. Ключ в инвентаре.** Показать предмет Wrench, его иконку и название. Раздел: **First repair**. Файл: `Arma_Reforger_Vehicle_Repair_Wrench.jpg`.

  **Caption:** The wrench in the character's inventory.

- [ ] **2. Интерфейс полевого ремонта.** Держать ключ у повреждённого компонента; показать выбранное действие, состояние компонента, прогресс и доступные сведения о цене и запасе припасов. Снимать без внешней ремонтной поддержки. Раздел: **First repair**. Файл: `Arma_Reforger_Vehicle_Repair_Interface.jpg`.

  **Caption:** Repairing a damaged vehicle component with a wrench.

- [ ] **3. Достигнут полевой предел.** Отремонтировать один компонент до предела ключа и снять сообщение о необходимости более подходящей ремонтной поддержки. Припасов должно оставаться достаточно, чтобы показать именно ограничение ремонта. Раздел: **Repairable components and the field limit**. Файл: `Arma_Reforger_Vehicle_Repair_Field_Limit.jpg`.

  **Caption:** The component has reached the field repair limit; further repairs require repair support.

- [ ] **4. Припасы в технике до ремонта.** Показать грузовой запас припасов в обычной машине, доступной ремонтирующему. Для этой сцены оставить один доступный источник припасов и проводить ремонт без ремонтного грузовика, рампы или базовой зоны обслуживания. Раздел: **Accessing supplies**. Файл: `Arma_Reforger_Vehicle_Repair_Supplies_Before.jpg`.

  **Caption:** Supplies stored in vehicle cargo before field repairs.

- [ ] **5. Припасы в технике после ремонта.** Провести восстановление повреждённого компонента, не выгружая припасы на землю, затем показать уменьшившийся запас в той же машине. Использовать вместе с предыдущим кадром; тушение пожара для этой пары не подходит, поскольку само не расходует припасы. Раздел: **Accessing supplies**. Файл: `Arma_Reforger_Vehicle_Repair_Supplies_After.jpg`.

  **Caption:** After field repairs, the vehicle's supply stock has decreased without unloading supplies onto the ground.

- [ ] **6. Металлическая рампа: общий вид.** Снять узнаваемую рампу и машину в положении для ремонта. Для демонстрации выбрать рампу вне базы, без другой ремонтной поддержки и доступных припасов. Раздел: **Repair ramps**. Файл: `Arma_Reforger_Vehicle_Repair_Metal_Ramp.jpg`.

  **Caption:** A vehicle positioned at a standard metal repair ramp.

- [ ] **7. Металлическая рампа: ремонт.** С ключом продолжить ремонт компонента выше полевого предела и показать интерфейс действия. Общий вид предыдущего кадра должен позволять понять, где стоит машина. Раздел: **Repair ramps**. Файл: `Arma_Reforger_Vehicle_Repair_Metal_Ramp_Action.jpg`.

  **Caption:** A standard metal repair ramp supports repairs beyond the field repair limit without consuming supplies.

- [ ] **8. Бетонная рампа: общий вид.** Снять вторую разновидность рампы и положение машины. Использовать стандартную рампу вне базы, без другой ремонтной поддержки и доступных припасов. Раздел: **Repair ramps**. Файл: `Arma_Reforger_Vehicle_Repair_Concrete_Ramp.jpg`.

  **Caption:** A vehicle positioned at a standard concrete repair ramp.

- [ ] **9. Бетонная рампа: ремонт.** Показать ремонт компонента выше полевого предела с ключом, в паре с общим видом рампы. Раздел: **Repair ramps**. Файл: `Arma_Reforger_Vehicle_Repair_Concrete_Ramp_Action.jpg`.

  **Caption:** A standard concrete repair ramp supports repairs beyond the field repair limit without consuming supplies.

- [ ] **10. Ремонтный грузовик.** Поставить заправленный припасами ремонтный M923A1 или Ural-4320 рядом с повреждённой машиной, остановить обе и показать ремонт ключом. По возможности включить в кадр обе машины и сведения о доступных припасах; выбрать ракурс, позволяющий узнать ремонтный вариант грузовика. Раздел: **Repair trucks**. Файл: `Arma_Reforger_Vehicle_Repair_Repair_Truck.jpg`.

  **Caption:** Using a wrench to repair a damaged vehicle with support from a stocked repair truck.

- [ ] **11. Вертолёт у Light Vehicle Depot.** Посадить и остановить повреждённый вертолёт в ремонтной зоне работающего депо с припасами. Показать ремонт ключом и достаточно окружения, чтобы определить тип депо. Убедиться, что компонент получает поддержку депо и ремонт продолжается выше полевого предела. Раздел: **Maintenance points and helipads**, рядом с подсказкой о вертолётах. Файл: `Arma_Reforger_Vehicle_Repair_Helicopter_Light_Depot.jpg`.

  **Caption:** A Light Vehicle Depot providing repair support for a helicopter.

- [ ] **12. Вертолёт у Heavy Vehicle Depot.** Повторить предыдущую сцену у работающего тяжёлого депо с припасами; снять отдельный кадр с узнаваемым депо и ремонтом вертолёта. Раздел: **Maintenance points and helipads**. Файл: `Arma_Reforger_Vehicle_Repair_Helicopter_Heavy_Depot.jpg`.

  **Caption:** A Heavy Vehicle Depot providing repair support for a helicopter.

- [ ] **13. Тушение ключом.** Снять горящий компонент, ключ в руке и именно действие тушения. Огонь и название взаимодействия должны быть видны одновременно. Раздел: **Extinguishing vehicle fires**. Файл: `Arma_Reforger_Vehicle_Repair_Extinguishing.jpg`.

  **Caption:** Using the wrench's extinguishing interaction on a burning vehicle component.

### Workbench: кадры для авторов сценариев

- [ ] **14. Prefab металлической рампы.** Открыть в Resource Manager `Prefabs/Structures/Industrial/Repair/RampVehicle_01/RampVehicle_01_metal.et`. Показать модель в предпросмотре и читаемое имя выбранного ресурса. Раздел: **Workbench resources**. Файл: `Arma_Reforger_Vehicle_Repair_Workbench_Metal_Ramp.jpg`.

  **Caption:** The placeable metal repair ramp prefab, RampVehicle_01_metal.et, in Workbench's Resource Manager.

- [ ] **15. Prefab бетонной рампы.** Аналогично показать `Prefabs/Structures/Industrial/Repair/RampVehicle_01/RampVehicle_01_concrete.et` с предпросмотром модели и именем ресурса. Раздел: **Workbench resources**. Файл: `Arma_Reforger_Vehicle_Repair_Workbench_Concrete_Ramp.jpg`.

  **Caption:** The placeable concrete repair ramp prefab, RampVehicle_01_concrete.et, in Workbench's Resource Manager.

### Добавление в статью

Отмечать пункт после съёмки и проверки кадра. Затем загрузить изображения в Community Wiki, вставить рядом с соответствующими разделами и обновить скрытый TODO в исходнике статьи. Парные кадры припасов и рамп удобнее разместить рядом в галерее.

Пример вставки готового кадра:

```mediawiki
[[File:Arma_Reforger_Vehicle_Repair_Wrench.jpg|thumb|The wrench in the character's inventory.]]
```
