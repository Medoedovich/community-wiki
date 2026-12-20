# Замеченные странности

Наблюдения, необычные различия и возможные ошибки. Запись здесь не означает, что поведение является багом: оно может быть штатным. Для наблюдений указываем контекст, версию игры, источник и то, что ещё нужно проверить.

## Arma Reforger

### У Driver нет Canteen

- **Контекст:** Conflict HQC, US Army, роль Driver, данные игры **1.9.0.42**.
- **Наблюдение:** в исследованном штатном комплекте Driver отсутствует Canteen (фляжка).
- **Источник:** [комплект Driver](ArmA%20Reforger/Conflict/Factions/US/Roles.en.wiki#us-hqc-role-driver), prefab `Campaign_US_Player_Driver.et`.
- **Статус:** наблюдение по конфигурации; отсутствие фляжки может быть предусмотренным отличием роли. Проверка при появлении в запущенной игре ещё не проводилась.

- [ ] Проверить свежий штатный комплект Driver в игре и уточнить, предусмотрено ли отсутствие фляжки.


### USSR Driver: фляжка и два радио

- **Контекст:** Conflict HQC, USSR, Driver, данные **1.9.0.42**.
- **Наблюдение:** Canteen отсутствует; настроены два R-148 Radio. Один запрос направлен в `Pants/Pants_M88.et`, второй — в `Jacket/Jacket_M88_rolledup.et`. Количество сохранено в таблице роли.
- **Источник:** [USSR Driver](ArmA%20Reforger/Conflict/Factions/USSR/Roles.en.wiki#ussr-hqc-role-driver), `Campaign_USSR_Player_Driver.et` и его наследуемый комплект.
- **Статус:** наблюдение по конфигурации; штатность отличий и результат при появлении в игре ещё не проверены.

- [ ] Проверить свежий комплект без модов и сохранённой экипировки.


### FIA Variant08: цель размещения фонарика не соответствует куртке

- **Контекст:** Conflict HQC, FIA, случайный стартовый комплект, `Campaign_FIA_Player_Variant08.et`, **1.9.0.42**.
- **Наблюдение:** надета `Jacket_M70.et`, но наследуемый запрос фонарика с `TargetPurpose=64` всё ещё указывает `Jacket/Jacket_TAZ83_01.et`. Эту цель не удалось сопоставить с надетой одеждой.
- **Источник:** [Variant08](ArmA%20Reforger/Conflict/Factions/FIA/Roles.en.wiki#fia-hqc-variant-08), вариант и его родитель `Campaign_FIA_Player.et`.
- **Статус:** расхождение в конфигурации, не подтверждённый баг. Нативное запасное размещение и фактическое наличие фонарика не проверены. Таблица отражает настроенный запрос.

- [ ] Проверить появление фонарика, слот/контейнер и возможность использования в игре.

### Randomized Spawn: радиус проверки и погибшие персонажи

- **Контекст:** стандартный случайный спавн FIA, данные и скрипты **1.9.0.42**.
- **Наблюдение:** в SCR_SpawnPoint.GetRandomPositionAndRotation поле m_fRandomSpawnSafetyRadius используется как условие включения, но QueryEntitiesBySphere получает литерал 100. Изменение положительного значения параметра, судя по этому коду, не меняет радиус поиска.
- **Наблюдение:** CheckEnemyProximity сравнивает фракцию SCR_ChimeraCharacter без проверки состояния жизни. Погибший персонаж другой фракции может участвовать в отклонении позиции.
- **Источник:** [проверенный скрипт](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Respawn/SCR_SpawnPoint.c#L856-L906), [исследование появления FIA](ArmA%20Reforger/Conflict/FIA-spawning.ru.md).
- **Статус:** наблюдения по коду, не подтверждённые в игре баги. Стандартное значение параметра и так 100; точное влияние тел и переопределений требует воспроизведения.

- [ ] Сравнить положительные значения параметра, отключение значением 0, живого и погибшего персонажа другой фракции у позиции-кандидата.

### FIA Living Quarters: требование отсутствующего звания Sergeant

- **Контекст:** Conflict HQC, FIA, данные и скрипты **1.9.0.42**.
- **Наблюдение:** провайдер LivingArea_S_FIA_01 использует SERGEANT, но шкала FIA содержит Volunteer (PRIVATE), Partisan (CORPORAL) и Captain (MAJOR). Прямое сравнение впервые допускает Captain, 1100 XP.
- **Нюанс UI:** действие запрашивает GetRankName(SERGEANT), а точный поиск такого звания в шкале FIA возвращает пустую строку. Подпись причины отказа может оказаться пустой.
- **Источник:** [исследование прогресса FIA](ArmA%20Reforger/Conflict/FIA-progression.ru.md), [проверка доступа](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UserActions/SCR_CampaignBuildingStartUserAction.c#L54-L80), [поиск названия звания](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Ranks/SCR_RankContainer.c#L182-L221).
- **Статус:** сопоставление конфигурации и кода; фактическая подпись UI и порог доступа ещё не проверены в игре. Не обозначено подтверждённым багом.

- [ ] Проверить действие у FIA до/после 1100 XP, текст причины отказа и локализацию.

### Неизвестная форма: внутренний UNKNOWN и возвращаемый DEFAULT

- **Контекст:** распознаваемая фракция игрока, скрипты **1.9.0.42**; проверка HQC по конфигурациям.
- **Наблюдение:** OnPerceivedFactionChanged при неизвестной фракции задаёт m_PerceivedFaction=null, m_bHasPerceivedFaction=false и внутренний UNKNOWN_FACTION. Но GetCharacterDisguiseType при HasPerceivedFaction=false возвращает DEFAULT_FACTION, а GetPerceivedFaction — фактическую фракцию. Виджет также скрывается без HasPerceivedFaction. Это может расходиться с предусмотренными проверками наказания для UNKNOWN.
- **Источник:** [проверки getter](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_CharacterFactionAffiliationComponent.c#L26-L60), [смена состояния](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_CharacterFactionAffiliationComponent.c#L494-L580), [исследование отношений FIA](ArmA%20Reforger/Conflict/FIA-relations.ru.md).
- **Статус:** расхождение по коду, не подтверждённый игровой баг. В публичной статье нет совета раздеться для сброса штрафа и нет безусловного обещания штрафа для любого UNKNOWN.

- [ ] Воспроизвести без одежды с действительными faction data; сравнить сервер/клиент, getter, UI, контекст убийства и фактический XP. Отдельно проверить сетевой порядок обновлений.
