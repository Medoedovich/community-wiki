# Советская армия (USSR) в HQC

Версия данных: **Arma Reforger 1.9.0.42**. Версия исполняемого файла проверена локально. Исследованы конфигурации установленной игры с разрешением наследования; запущенные меню и полное появление каждого комплекта ещё не проверены. Изменения вики пользователь публикует вручную. Сверка текущей опубликованной Factions через открытый API не удалась: сервер вернул HTTP 403.

## Результат и отличия от US

- 14 типов отрядов игроков; стартовый порядок совпадает с US. Требования к званию и лимит Transport берутся из эффективных переопределений CampaignFactionManager, а не только отдельных GroupPreset.
- 35 уникальных комплектов, доступных через эти HQC-пресеты. В Assault — Sharpshooter, в Recon — отдельный Scout Sharpshooter в КЛМК. В Mortar — обычный RTO, у US там Scout Radio Operator. Порядок ролей SF также взят из советских пресетов.
- Campaign_USSR_Player_AT зарегистрирован в менеджере комплектов, но не включён в исследованные HQC-пресеты отрядов. В таблицу 35 ролей он не добавлен. У ботов Anti-Tank Specialist с РПГ-7В1 доступен: это отдельные шаблоны ИИ.
- 14 доступных шаблонов ИИ: два отряда командира стороны и двенадцать групп для найма. В разрешённом каталоге есть Maneuver Team, Anti-Tank Team и отдельный вариант Light Anti-Tank Team (KLMK). Названия двух LAT в игре совпадают; KLMK — поясняющая приписка статьи.
- У Driver по конфигурации нет Canteen; два запроса R-148 направлены в разные контейнеры — штаны и куртку. Это наблюдения для проверки, не подтверждённые ошибки.

## Источники и метод

- CampaignFactionManager.et → USSR_Campaign.conf → Configs/GroupPresets/USSR/*.conf: эффективные типы, порядок, лимиты, звания и список ролей.
- CampaignLoadoutManager.et: регистрация роли, её название и фракция. Имена предметов взяты из локализации игры.
- Наследуемые prefab персонажей, слоты одежды, InitialInventoryItems и содержимое разгрузки: состав комплектов. Отключённые слоты исключены, повторные запросы уже занятого слота не удваиваются. Неопознанных целей размещения в 35 комплектах нет.
- MagazineTemplate и AmmoTemplate, включая подствольные гранатомёты: заряженный магазин или выстрел. Запасные магазины считаются отдельно по точному prefab. AmmoConfig задаёт набор вариантов патронов; фактический выбор зависит от AmmoMapping, поэтому весь набор не объявляется содержимым магазина.
- Groups_EntityCatalog_USSR.conf: 50 записей с учётом наследования, 14 содержат BUILDING (32) в EditorData.m_eValidEditorModes. Шаблоны без этого доступа не добавлены как варианты строительства HQC.
- Малые LivingArea_S_Conflict_USSR_01 разрешают GROUPTYPE_ESSENTIAL; большие LivingArea_L_Conflict_USSR_01 — ENTITYTYPE_GROUP. Состав получен из m_aUnitPrefabSlots и реальных prefab бойцов ИИ.
- У защитников и водителей логистов задан m_bRecruitable=0. В остальных двенадцати выбранных шаблонах такого запрета у бойцов не найдено. Для логистов отдельно требуется машина.
- Общие задачи зависят от SCR_EGroupRole. Метки специализации Sapper, Driver, Medic, Crewman, HeliPilot и HeliCrew совпали с US; соответствующие действия проверяют общие роли/метки. Наличие инструмента у бота не доказывает автономную работу специалиста.

[Официальное руководство HQ Commander](https://reforger.armaplatform.com/news/boot-camp-hq-commander) описывает Operations, малые/большие казармы и Logistics. Подробные правила найма находятся в [AI Commanding](../../../AI-Commanding/README.md). Legacy во всех новых публичных исходниках оставлен только TODO.

## Отряды игроков

| № | Отряд | Лимит игроков | Ранг создания | Доступные роли |
| --- | --- | --- | --- | --- |
| 1 | Commander | 1 | Создаётся сценарием | Officer |
| 2 | Reserves |  | Создаётся сценарием | Rifleman<br>Driver |
| 3 | Assault | 6 |  | Rifleman<br>Grenadier<br>Automatic Rifleman<br>RTO<br>Sharpshooter<br>Combat Medic |
| 4 | Recon | 3 |  | Scout Sharpshooter<br>Scout Radio Operator<br>Scout |
| 5 | Anti-Tank | 4 |  | Light AT Rifleman<br>RTO |
| 6 | Engineer | 2 |  | Sapper |
| 7 | Transport | 2 |  | Driver |
| 8 | Machine Gun | 3 | CORPORAL | Machine-Gunner<br>Machine-Gunner Assistant |
| 9 | Medic | 2 |  | Medic |
| 10 | Heli Transport | 4 | SERGEANT | Helicopter Pilot<br>Helicopter Crew |
| 11 | Mechanized | 4 | SERGEANT | Crewman |
| 12 | Mortar | 3 | CORPORAL | Mortar Operator<br>RTO |
| 13 | Special Forces Assault | 6 | CAPTAIN | Special Forces<br>Special Forces Grenadier<br>Special Forces Machine-Gunner<br>Special Forces Radio Operator<br>Special Forces Sharpshooter<br>Special Forces Medic<br>Special Forces Sapper<br>Special Forces Squad Leader |
| 14 | Special Forces Recon | 6 | MAJOR | Special Forces - Recon<br>Special Forces Grenadier - Recon<br>Special Forces Radio Operator - Recon<br>Special Forces Sharpshooter - Recon<br>Special Forces Medic - Recon<br>Special Forces Sapper - Recon<br>Special Forces Squad Leader - Recon |

## Роли и магазины

Таблица фиксирует настроенные контейнеры боеприпасов, а не проверенный остаток при появлении или распределение магазин/патронник. Для одноимённых магазинов сохранена ссылка на конкретный prefab. Боеприпасы по отдельным пулям не расписываются. Полный инвентарь — в [Roles](../../Factions/USSR/Roles.ru.wiki).

| № | Роль | Оружие и заряженные магазины/выстрелы | Запасные магазины/ленты |
| --- | --- | --- | --- |
| 1 | Officer | PM → 1× 9×18mm 8rnd PM Mag — [Magazine_9x18_PM_8rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_9x18_PM_8rnd_Ball.et) | 3× 9×18mm 8rnd PM Mag — [Magazine_9x18_PM_8rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_9x18_PM_8rnd_Ball.et) |
| 2 | Rifleman | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 3 | Driver | AKS-74U → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 2× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 4 | Grenadier | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et)<br>GP-25 → 1× 40mm VOG-25 Fragmentation Grenade | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 5 | Automatic Rifleman | RPK-74 → 1× 5.45×39mm 45rnd RPK-74 Mag — [Magazine_545x39_RPK_45rnd_4Ball_1Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_RPK_45rnd_4Ball_1Tracer.et) | 8× 5.45×39mm 45rnd RPK-74 Mag — [Magazine_545x39_RPK_45rnd_4Ball_1Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_RPK_45rnd_4Ball_1Tracer.et) |
| 6 | RTO | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 4× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 7 | Sharpshooter | SVD → 1× 7.62×54mmR 10rnd SVD Sniper Mag — [Magazine_762x54_SVD_10rnd_Sniper.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_762x54_SVD_10rnd_Sniper.et) | 6× 7.62×54mmR 10rnd SVD Sniper Mag — [Magazine_762x54_SVD_10rnd_Sniper.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_762x54_SVD_10rnd_Sniper.et) |
| 8 | Combat Medic | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 4× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 9 | Scout Sharpshooter | SVD → 1× 7.62×54mmR 10rnd SVD Sniper Mag — [Magazine_762x54_SVD_10rnd_Sniper.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_762x54_SVD_10rnd_Sniper.et) | 6× 7.62×54mmR 10rnd SVD Sniper Mag — [Magazine_762x54_SVD_10rnd_Sniper.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_762x54_SVD_10rnd_Sniper.et) |
| 10 | Scout Radio Operator | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) |
| 11 | Scout | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) |
| 12 | Light AT Rifleman | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et)<br>RPG-22 → 1× 72.5mm HEAT RPG-22 Grenade | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 13 | Sapper | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 14 | Machine-Gunner | PKM → 1× 7.62×54mmR 100rnd PK Belt — [Box_762x54_PK_100rnd_4Ball_1Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Box_762x54_PK_100rnd_4Ball_1Tracer.et)<br>PM → 1× 9×18mm 8rnd PM Mag — [Magazine_9x18_PM_8rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_9x18_PM_8rnd_Ball.et) | 1× 7.62×54mmR 100rnd PK Belt — [Box_762x54_PK_100rnd_4Ball_1Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Box_762x54_PK_100rnd_4Ball_1Tracer.et)<br>1× 9×18mm 8rnd PM Mag — [Magazine_9x18_PM_8rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_9x18_PM_8rnd_Ball.et) |
| 15 | Machine-Gunner Assistant | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 4× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et)<br>4× 7.62×54mmR 100rnd PK Belt — [Box_762x54_PK_100rnd_4Ball_1Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Box_762x54_PK_100rnd_4Ball_1Tracer.et) |
| 16 | Medic | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 4× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 17 | Helicopter Pilot | PM → 1× 9×18mm 8rnd PM Mag — [Magazine_9x18_PM_8rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_9x18_PM_8rnd_Ball.et) | 3× 9×18mm 8rnd PM Mag — [Magazine_9x18_PM_8rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_9x18_PM_8rnd_Ball.et) |
| 18 | Helicopter Crew | PM → 1× 9×18mm 8rnd PM Mag — [Magazine_9x18_PM_8rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_9x18_PM_8rnd_Ball.et) | 3× 9×18mm 8rnd PM Mag — [Magazine_9x18_PM_8rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_9x18_PM_8rnd_Ball.et) |
| 19 | Crewman | AKS-74U → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 4× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 20 | Mortar Operator | AK-74 → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 4× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 21 | Special Forces | AK-74N → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 22 | Special Forces Grenadier | AK-74N → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et)<br>GP-25 → 1× 40mm VOG-25 Fragmentation Grenade | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 23 | Special Forces Machine-Gunner | RPK-74N → 1× 5.45×39mm 45rnd RPK-74 Mag — [Magazine_545x39_RPK_45rnd_4Ball_1Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_RPK_45rnd_4Ball_1Tracer.et)<br>Flare Launcher - Green → 1× Flare Launcher - Green | 8× 5.45×39mm 45rnd RPK-74 Mag — [Magazine_545x39_RPK_45rnd_4Ball_1Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_RPK_45rnd_4Ball_1Tracer.et) |
| 24 | Special Forces Radio Operator | AKS-74UN → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 25 | Special Forces Sharpshooter | SVD → 1× 7.62×54mmR 10rnd SVD Sniper Mag — [Magazine_762x54_SVD_10rnd_Sniper.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_762x54_SVD_10rnd_Sniper.et) | 6× 7.62×54mmR 10rnd SVD Sniper Mag — [Magazine_762x54_SVD_10rnd_Sniper.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_762x54_SVD_10rnd_Sniper.et) |
| 26 | Special Forces Medic | AKS-74UN → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 27 | Special Forces Sapper | AKS-74UN → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et)<br>RPG-22 → 1× 72.5mm HEAT RPG-22 Grenade | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et) |
| 28 | Special Forces Squad Leader | AK-74N → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et)<br>GP-25 → 1× 40mm VOG-25 Fragmentation Grenade | 4× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Last_5Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Last_5Tracer.et)<br>2× 5.45×39mm 30rnd AK Tracer Mag — [Magazine_545x39_AK_30rnd_Tracer.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Tracer.et) |
| 29 | Special Forces - Recon | AK-74N → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) |
| 30 | Special Forces Grenadier - Recon | AK-74N → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et)<br>GP-25 → 1× 40mm VOG-25 Fragmentation Grenade | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) |
| 31 | Special Forces Radio Operator - Recon | AKS-74UN → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) |
| 32 | Special Forces Sharpshooter - Recon | AK-74N → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) |
| 33 | Special Forces Medic - Recon | AKS-74UN → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) |
| 34 | Special Forces Sapper - Recon | AKS-74UN → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et)<br>RPG-22 → 1× 72.5mm HEAT RPG-22 Grenade | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) |
| 35 | Special Forces Squad Leader - Recon | AK-74N → 1× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) | 6× 5.45×39mm 30rnd AK Mag — [Magazine_545x39_AK_30rnd_Ball.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Weapons/Magazines/Magazine_545x39_AK_30rnd_Ball.et) |

## Группы ИИ

Полные таблицы состава и вооружения: [AI groups](../../Redirects/Factions/USSR/AI-groups.ru.wiki). **Бойцов отрядов командира стороны нельзя нанять в отряд игрока.**

| Группа | ИИ | Категория | Prefab |
| --- | --- | --- | --- |
| Fire Team | 4 | Для найма | [Group_USSR_FireGroup.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_FireGroup.et) |
| Fire Team (defenders) | 4 | Командир стороны | [Group_USSR_FireGroup_Guard.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_FireGroup_Guard.et) |
| Maneuver Team | 2 | Для найма | [Group_USSR_ManeuverGroup.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_ManeuverGroup.et) |
| Light Fire Team | 4 | Для найма | [Group_USSR_LightFireTeam.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_LightFireTeam.et) |
| Grenadier Team | 4 | Для найма | [Group_USSR_Team_GL.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_Team_GL.et) |
| Light Anti-Tank Team | 4 | Для найма | [Group_USSR_Team_LAT.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_Team_LAT.et) |
| Anti-Tank Team | 4 | Для найма | [Group_USSR_Team_AT.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_Team_AT.et) |
| Base of Fire Team | 4 | Для найма | [Group_USSR_Team_Suppress.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_Team_Suppress.et) |
| Machine Gun Team | 2 | Для найма | [Group_USSR_MachineGunTeam.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_MachineGunTeam.et) |
| Patrol Team | 2 | Для найма | [Group_USSR_SentryTeam.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_SentryTeam.et) |
| Medical Support Team | 2 | Для найма | [Group_USSR_MedicalSection.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_MedicalSection.et) |
| Light Anti-Tank Team (KLMK) | 4 | Для найма | [Group_USSR_Team_LAT_KLMK.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/KLMK/Group_USSR_Team_LAT_KLMK.et) |
| Logistics Team | 2 | Командир стороны | [Group_USSR_Transport.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_Transport.et) |
| Engineer Team | 2 | Для найма | [Group_USSR_EngineerTeam.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/Groups/OPFOR/Group_USSR_EngineerTeam.et) |

## Контрольные суммы исходных конфигураций

SHA-256 рассчитан по исходному тексту из архивов игры. Полный машинный аудит хранится в рабочем исследовании drafts/Conflict/research/ussr/audit.json вне репозитория.

| Ресурс | SHA-256 |
| --- | --- |
| [USSR_Campaign.conf](enfusion://ResourceManager/~ArmaReforger:Configs/Factions/USSR_Campaign.conf) | ceb1c5dc44e67d9a28093b713e7c61af2095967d96dd1c1349f641381da73bad |
| [Groups_EntityCatalog_USSR.conf](enfusion://ResourceManager/~ArmaReforger:Configs/EntityCatalog/USSR/Groups_EntityCatalog_USSR.conf) | ea273ca991da4acc711f6170aa520b8f2b22390a9dca24a8481c8159ffc8402b |
| [CampaignFactionManager.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/MP/Campaign/CampaignFactionManager.et) | 5a65a2439d469f478b23f1ec400185289c8ac12c03ad715588ee59dccdf4e398 |
| [CampaignLoadoutManager.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/MP/Campaign/CampaignLoadoutManager.et) | d2510fc9362422749429bad35c451872323575388a1daec1414ec8bf1e5371e6 |
| [GameMode_CampaignHQC.et](enfusion://ResourceManager/~ArmaReforger:Prefabs/MP/Modes/Conflict/GameMode_CampaignHQC.et) | d431d2759eb604cb59648f63f3fdbb1f0e68a62e97ca83bc24d64055c4ce6f69 |

## Оставшиеся проверки

- Сверить меню всех отрядов, звания и фактическую доступность 35 комплектов в стандартном HQC без модов.
- Проверить появление, счётчики боеприпасов и магазин/патронник; отдельно совпадающие имена обычных, смешанных и трассирующих магазинов.
- Создать все 14 групп ИИ, сверить два LAT-шаблона, состав, казармы и запрет найма защитников/логистов.
- Проверить поведение ИИ-специалистов и логистов в игре; не считать заявленные назначения подтверждением автономных действий.
- Проверить Driver: отсутствие фляжки и два радио.
