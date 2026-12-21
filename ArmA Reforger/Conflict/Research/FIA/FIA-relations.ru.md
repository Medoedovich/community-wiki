# FIA: отношения, маскировка и Renegade

Проверены установленные ресурсы и скрипты **Arma Reforger 1.9.0.42**, стандартный GameMode_CampaignHQC с наследованием. Одиннадцать публичных скриптов побайтово совпали после нормализации переводов строк и завершающих пробелов с ревизией **47ce41bfdd4507030ba3eb34f33b0539c5adef20** официального Arma-Reforger-Script-Diff. Реальные встречи с ИИ, сообщения интерфейса и полный цикл FIA → RNGD → FIA не проверялись. Legacy остаётся TODO.

Исходники: [English](../../Factions/FIA/Relations-and-disguises.en.wiki), [Русский](../../Factions/FIA/Relations-and-disguises.ru.wiki). Целевой адрес: [Arma Reforger:Conflict/Factions/FIA/Relations and disguises](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/FIA/Relations_and_disguises).

## Стандарт HQC

Эффективный SCR_PerceivedFactionManagerComponent в `Prefabs/MP/Modes/Conflict/GameMode_CampaignHQC.et`:

| Поле | Эффективное значение | Основание |
| --- | --- | --- |
| m_eCharacterPerceivedFactionOutfitType | HIGHEST_VALUE | Конфигурация HQC |
| m_ePunishmentKillingWhileDisguised | XP_LOSS | Конфигурация HQC |
| m_bPerceivedFactionChangesAffectsAI | false | Нет переопределения; Attribute("0") в скрипте |
| m_bNoOutfitFactionSetsDefaultFaction | false | Нет переопределения; bool без положительного стандарта |
| m_bEnableTeamKillPunishment | true | Нет переопределения в AdditionalGameModeSettings; Attribute("1") |

Это разные системы: действительная фракция, распознаваемая по одежде фракция и отдельное переопределение восприятия ИИ. В `SetPerceivedFaction_S` передача значения в PerceivableComponent выполняется только при включённом DoesPerceivedFactionChangesAffectsAI. Поэтому нельзя писать, что стандартные боты US/USSR принимают переодетого бойца FIA за своего. Они принадлежат враждебным FIA фракциям; сама форма действительную принадлежность не меняет. Это не исследование дистанций обнаружения, видимости, памяти целей или всех нативных реакций ИИ.

Источники: [настройки восприятия и стандарт AI=false](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/SCR_PerceivedFactionManagerComponent.c#L6-L24), [условная передача в ИИ](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_CharacterFactionAffiliationComponent.c#L432-L487), [стандарт наказаний](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/Components/SCR_AdditionalGameModeSettingsComponent.c#L24-L28).

## Какие отношения действительно подтверждены

В эффективном CampaignFactionManager у US/USSR/FIA нет дополнительных m_aFriendlyFactionsIds. По стандарту m_bFriendlyToSelf=true они дружественны себе. У FIA включено m_bExileRenegadePunishment. У RNGD: m_bFriendlyToSelf=false, m_sParentFactionId=FIA, m_eTeamKillKickPenaltyOverride=NO_KICKS.

При инициализации FIA вызывается `SetFactionFriendlyOneWay(RNGD, FIA)`. Метод записывает RNGD в набор дружественности FIA; обратной записи нет. Таким образом, для прямого DoCheckIfFactionFriendly набор FIA содержит FIA и RNGD, набор RNGD не содержит ни FIA, ни RNGD. **Не следует переносить интуитивное прочтение этого набора на все нативные проверки ИИ.**

Классификатор убийства вызывает именно `victimFaction.DoCheckIfFactionFriendly(killerFaction)`:

| Убийца → жертва | Результат до исключений маскировки |
| --- | --- |
| FIA → FIA | FRIENDLY |
| FIA/RNGD → US/USSR | ENEMY |
| FIA → RNGD | ENEMY |
| RNGD → FIA | FRIENDLY |
| RNGD → RNGD | ENEMY |

Это совпадает с комментарием SetFactionFriendlyOneWay: B получает награду за убийство A, A штрафуется за убийство B. В публичной статье таблица названа таблицей **классификации убийств**, а не таблицей выбора целей ботами. Не заявлено, что FIA AI немедленно атакует каждого RNGD или гарантированно его игнорирует: нужны отдельные игровые проверки обнаружения и ответного огня. Обычные отношения FIA ↔ FIA и враждебность армий не заменены гипотезой о маскировке.

Источники: [инициализация](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Faction/SCR_Faction.c#L758-L818), [односторонняя связь](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/GameMode/FactionManager/SCR_FactionManager.c#L643-L670), [проверка фракции жертвы](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Damage/SCR_InstigatorContextData.c#L333-L369).

NO_KICKS в конфигурации RNGD — отдельное переопределение счётчика киков, не отмена XP-штрафа за убийство FIA. Не обещать отсутствие администраторских санкций или всех возможных механизмов кика сервера.

## Что учитывает одежда

Инвентарь регистрирует предметы в надетых слотах через SCR_ItemOutfitFactionComponent. Из зарегистрированных положительных значений суммируются веса каждой фракции. Отсутствие компонента не даёт веса; лежащая в контейнере форма не считается надетой. HIGHEST_VALUE выбирает наибольшую сумму, а не количество предметов. FULL_OUTFIT — другой режим; его требование куртки и штанов нельзя приписывать HQC по умолчанию.

Примеры эффективных весов:

| Предмет | Фракция | Вес |
| --- | --- | --- |
| Jacket_US_BDU.et / BDU Blouse | US | 40 |
| Hat_Patrol_US_01.et / Patrol Cap | US | 15 |
| Pants_US_BDU.et / BDU Trousers | US | 10, стандарт SCR_OutfitFactionData |
| Jacket_TAZ83_01.et / TAZ 83 Blouse | FIA | 40 |
| Jacket_M70.et / M70 Parka | FIA | 40 |
| Pants_M70.et / M70 Trousers | FIA | 10, стандарт |
| Pants_Trousers_01_DarkGrey_Dirty.et | CIV | 10, стандарт |

Это примеры, не полный каталог. CIV в данных вещи не доказывает наличие активной CIV в данном сценарии: Init отбрасывает отсутствующие фракции. В публичной статье не сделан вывод, что обычный стартовый комплект обязательно распознаётся гражданским.

При равенстве максимальных сумм приоритет имеет GetDefaultAffiliatedFaction, если он среди лидеров. Дальнейший выбор учитывает враждебность и военную фракцию; не обещано, что любая смешанная форма автоматически становится UNKNOWN. Определённая распознаваемая фракция, совпадающая с фактической, даёт DEFAULT_FACTION. Для RNGD **родитель FIA тоже явно даёт DEFAULT_FACTION**, что позволяет зарабатывать обычный боевой XP в одежде FIA.

Индикатор инвентаря сравнивает отображаемую фракцию с текущей фракцией игрока. Его цвет нельзя считать точным отражением всех исключений GetCharacterDisguiseType, особенно FIA как родителя RNGD. Значок также не подтверждает, что ИИ применяет маскировку.

Источники: [регистрация надетых слотов](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Inventory/SCR_CharacterInventoryStorageComponent.c#L1673-L1714), [стандарт веса](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Inventory/SCR_ItemOutfitFactionComponent.c#L6-L40), [выбор фракции](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_CharacterFactionAffiliationComponent.c#L320-L430), [исключение родителя](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_CharacterFactionAffiliationComponent.c#L532-L550), [индикатор](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Inventory/SCR_LocalPerceivedFactionWidgetComponent.c#L33-L94).

## Убийства и пороги

CampaignXPRewards/XPRewards: ENEMY_KILL=20, FRIENDLY_KILL=−50, KILLING_WHILE_DISGUISED=−30. В XPHandler ветка штрафа завершается return: положительные +20 дополнительно не выдаются. Принадлежность жертвы может быть AI или игроком; для проверок наказания есть отдельные исключения GM/управляемого AI. В публичной таблице описаны обычные игроки.

DoesPlayerKillCountAsTeamKill исключает жертву с HOSTILE_FACTION или UNKNOWN_FACTION и учитывает включение наказания. Поэтому нельзя штрафовать союзника просто за убийство фактически дружественного игрока, если сработало исключение по враждебной форме. Для обычных ботов не следует автоматически обещать это исключение: инициализация распознаваемой формы предусмотрена для игроков.

IsEnemyKillPunished проверяет отличающийся от DEFAULT_FACTION тип убийцы, враждебную классификацию убийства, включение наказания и флаги manager. Стандарт HQC использует XP_LOSS, а не WARCRIME. Не названо каждое переодевание военным преступлением или автоматическим киком.

Само переодевание не вызывает снятие XP. При 0 XP подходящее дружественное убийство даёт −50, наказуемое убийство врага под чужой распознаваемой фракцией — −30. FIA Renegade начинается при ≤−21. При восстановлении до ≥−20 получается Volunteer, и обработчик запрашивает переход RNGD → FIA. Два обычных убийства по +20 дают −50 → −30 → −10, если нет других наград или штрафов.

Ранг меняется на текущем персонаже. SetPlayerFaction и callback CreateAndJoinGroup не выдают в этом обработчике новый стартовый инвентарь. Подробности обычной смерти, лимита, смены фракции и источников XP оставлены в [Progression](../../Factions/FIA/Progression.en.wiki). Нельзя рекомендовать смерть, простое ожидание или переодевание как обнуление отрицательного XP. SURVIVAL=0. В статье не обещано сохранение прогресса через рестарт, другой сервер или переподключение.

Источники: [проверки убийств](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Damage/SCR_InstigatorContextData.c#L119-L178), [выбор XP](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_XPHandlerComponent.c#L242-L280), [переход и новая группа](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Components/SCR_CharacterRankComponent.c#L31-L100).

В [Dev Report #23](https://reforger.armaplatform.com/news/dev-report-23) Bohemia признала историческую проблему невозможности повыситься из FIA Renegade из-за конфликта с распознаванием фракции. Наличие исключения родителя в проверенном коде описано отдельно от неподтверждённого утверждения, что возврат исправно работает на любом сервере. Новость не используется как доказательство нынешних чисел XP или настроек 1.9.

## Нюанс UNKNOWN

OnPerceivedFactionChanged при неизвестной фракции задаёт m_PerceivedFaction=null, затем m_bHasPerceivedFaction=false и внутренний UNKNOWN_FACTION. Но GetCharacterDisguiseType при HasPerceivedFaction=false возвращает DEFAULT_FACTION; GetPerceivedFaction возвращает фактическую фракцию. Виджет также скрывается без HasPerceivedFaction. Это возможное расхождение намерения и получаемого значения, а не проверенный игровой баг. Поэтому в статье нет совета раздеться для сброса штрафа и нет безусловного утверждения, что любой UNKNOWN обязательно даёт −30. Наблюдение записано в StrangerThings.

## Что проверить в игре

- FIA-игрок рядом с FIA, US и USSR AI: до стрельбы, после стрельбы, в своей и чужой форме; отдельно с включённым экспериментальным AI-параметром. Не смешивать нативное обнаружение с настройкой perceived faction.
- FIA AI против RNGD: обнаружение, первый огонь и ответный огонь; отдельно игроки FIA → RNGD и RNGD → FIA, фактические XP и исключения одежды. Проверить и RNGD → RNGD.
- Веса одежды и индикатор: куртка/штаны/головной убор, один чужой предмет, равенство сумм, контейнер вместо надетого слота, предметы без данных. Снять UI; не обещать точные цвета без проверки layout.
- По 0 XP: наказуемое убийство своего игрока и бота; убийство противника в своей/чужой форме; исключение дружественного игрока во вражеском комплекте. Отдельно урон без убийства: не переносить на него таблицу событий смерти.
- Полный переход при −21 и возврат при −20, статус текущего персонажа, уведомления, членство группы, доступ к старому укрытию, варианты появления и инвентарь. Проверить родительскую FIA-форму для RNGD, включая изменение одежды после изгнания.
- Состояние UNKNOWN: нет одежды с действительными faction data, значения getter на сервере и клиентах, UI, передача состояния в InstigatorContextData, результат XP. Не обозначать баг подтверждённым до воспроизведения.
- Legacy — отдельное исследование; опубликованный раздел остаётся только TODO.

Локальные материалы проверки находятся в workspace `drafts/Conflict/research/fia-relations`: audit.json, эффективные AST фракций/настроек и public-sources.json. В репозитории сохранены выводы и ссылки; распакованные игровые ресурсы не добавлены.
