# TODO: Vehicle Repair

## Оглавление

- [Запланировано](#запланировано)
- [Выполнено](#выполнено)

[← Общее TODO](../TODO.md) · [Руководство](README.md)

## Запланировано

### Скриншоты

Для [статьи Vehicle Repair](https://community.bistudio.com/wiki/Arma_Reforger:Vehicle_Repair). План раскрывает десять сцен из скрытого TODO статьи: 13 игровых кадров и два кадра Workbench. Подписи ниже подготовлены на английском для вставки в вики.

#### Подготовка

- Снимать стандартную игру без модов, меняющих ремонт. Записать фактическую версию игры, сценарий и платформу.
- Включить английский интерфейс. В кадрах с действиями сохранить название компонента, подсказку взаимодействия, прогресс и сведения о припасах, которые действительно показывает интерфейс.
- Сохранять оригиналы в полном разрешении. Для статьи выбирать кадрирование, при котором читается нужная часть интерфейса.
- Для пар «до/после» использовать одну машину и один компонент. После съёмки сверить подписи с тем, что видно на изображениях; не добавлять невидимые численные показания.

#### Игровые кадры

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

#### Workbench: кадры для авторов сценариев

- [ ] **14. Prefab металлической рампы.** Открыть в Resource Manager `Prefabs/Structures/Industrial/Repair/RampVehicle_01/RampVehicle_01_metal.et`. Показать модель в предпросмотре и читаемое имя выбранного ресурса. Раздел: **Workbench resources**. Файл: `Arma_Reforger_Vehicle_Repair_Workbench_Metal_Ramp.jpg`.

  **Caption:** The placeable metal repair ramp prefab, RampVehicle_01_metal.et, in Workbench's Resource Manager.

- [ ] **15. Prefab бетонной рампы.** Аналогично показать `Prefabs/Structures/Industrial/Repair/RampVehicle_01/RampVehicle_01_concrete.et` с предпросмотром модели и именем ресурса. Раздел: **Workbench resources**. Файл: `Arma_Reforger_Vehicle_Repair_Workbench_Concrete_Ramp.jpg`.

  **Caption:** The placeable concrete repair ramp prefab, RampVehicle_01_concrete.et, in Workbench's Resource Manager.

#### Добавление в статью

Отмечать пункт после съёмки и проверки кадра. Затем загрузить изображения в Community Wiki, вставить рядом с соответствующими разделами и обновить скрытый TODO в исходнике статьи. Парные кадры припасов и рамп удобнее разместить рядом в галерее.

Пример вставки готового кадра:

```mediawiki
[[File:Arma_Reforger_Vehicle_Repair_Wrench.jpg|thumb|The wrench in the character's inventory.]]
```

## Выполнено

Выполненных пунктов пока нет.
