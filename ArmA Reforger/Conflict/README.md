# Conflict: Factions

Исходники статей о фракциях режима Conflict в Arma Reforger: США, СССР и FIA. Общая страница содержит общие сведения, а подробные материалы фракций постепенно выносятся на отдельные подстраницы.

**Ранее сверены опубликованные редакции:** Factions 380108, US 380110 и Roles 380109. Подготовлены общий для US и USSR список стартовых отрядов и сводная таблица всех 34 ролей US.

- Общая статья: [English](Factions.en.wiki), [Русский](Factions.ru.wiki).
- Армия США: [English](Factions/US.en.wiki), [Русский](Factions/US.ru.wiki).
- Роли армии США: [English](Factions/US/Roles.en.wiki), [Русский](Factions/US/Roles.ru.wiki).
- Группы ИИ армии США: [English](Factions/US/AI-groups.en.wiki), [Русский](Factions/US/AI-groups.ru.wiki).
- [История изменений](CHANGELOG.md).
- [Проверка магазинов и боеприпасов всех 34 ролей US в HQC](US-HQC-ammunition.ru.md).
- [Группы ИИ US в HQC: состав, задачи и проверка доступности](US-HQC-AI-groups.ru.md).
- [Группы ИИ US в Legacy: сравнение с HQC и сценарные патрули](US-Legacy-AI-groups.ru.md).
- [Найм ботов в HQC и Legacy: правила и основания проверки](AI-recruitment.ru.md).
- [Статья Community Wiki](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions).
- Страница US: [Arma Reforger:Conflict/Factions/US](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/US).
- Адрес новой страницы Roles: [Arma Reforger:Conflict/Factions/US/Roles](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/US/Roles).
- Адрес новой страницы групп ИИ: [Arma Reforger:Conflict/Factions/US/AI groups](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/US/AI_groups).

## Редакции

Изменения хранятся в файлах и обычных коммитах. Перечисленные снимки английского исходника взяты из истории вики с нормализацией переводов строк в LF и завершающим переводом строки. Текущие файлы могут содержать подготовленные к публикации правки из [истории изменений](CHANGELOG.md). Русские файлы — соответствующие переводы; они не обозначают отдельные публикации русской страницы на вики.

| Редакция вики | Содержание | Коммит |
| --- | --- | --- |
| [380100](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions?oldid=380100) | Исходный макет | [4256051](https://github.com/Medoedovich/community-wiki/commit/425605169954a9e1e7b27a6e03cd2439a989939b) |
| [380101](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions?oldid=380101) | Оглавление | [85eb4e0](https://github.com/Medoedovich/community-wiki/commit/85eb4e0b9bf322869646053e6048fe29cfd7d1aa) |
| [380102](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions?oldid=380102) | Отряды и роли US в HQC | [c5c263d](https://github.com/Medoedovich/community-wiki/commit/c5c263d34ec4cadd89c9547588137ce575c2324c) |
| [380103](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions?oldid=380103) | Комплекты ролей и оформление таблиц | [d278b49](https://github.com/Medoedovich/community-wiki/commit/d278b490c69b910e35a3f55fe1c0907d67da0394) |
| [380106](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions?oldid=380106) | Магазины, инвентарь US и единый порядок Other items | [4bfe1db](https://github.com/Medoedovich/community-wiki/commit/4bfe1db) |
| [US 380107](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/US?oldid=380107), [Factions 380108](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions?oldid=380108) | US вынесена из общей статьи | [5d902ff](https://github.com/Medoedovich/community-wiki/commit/5d902ff) |
| [Roles 380109](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/US/Roles?oldid=380109), [US 380110](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/US?oldid=380110) | Роли и комплекты вынесены со страницы US | [1ba4591](https://github.com/Medoedovich/community-wiki/commit/1ba4591) |

Редакции до 380107 содержат общую статью до разделения. Актуальные исходники общей страницы находятся в этой папке, страницы US — в подпапке Factions, ролей US — в Factions/US.

## Содержание и состояние

**Общая статья Factions** содержит введение, область описания и версию данных, общий для US и USSR список стартовых групп HQC, правила создания отрядов и выбора ролей, а также общий раздел Recruiting AI (HQC and Legacy). В нём описаны полномочия командира отряда, действия найма и удаления, управление, отсутствие дополнительного звания у Recruit, лимит четырёх ИИ отдельно от мест игроков и ограничения по доступности бойца. Данные основаны на ресурсах 1.9.0.42; проверки в запущенной игре остаются в TODO. Общая статья также содержит ссылку на US, текущие заготовки СССР и FIA и раздел сравнения фракций. Материалы СССР и FIA пока остаются здесь; их можно вынести по тому же образцу позже.

**Страница Factions/US** содержит HQC → Squads and roles: 14 типов отрядов игроков, лимиты и звания, особенности и доступные роли. Ссылки каждой роли ведут на соответствующий раздел страницы Roles. Стартовые группы и общие правила доступны по ссылке на основную статью; сам список здесь не повторяется. Рядом с таблицей поясняется только значение пустой ячейки требований к званию. Раздел AI groups содержит краткую ссылку на отдельную страницу групп ИИ. Legacy остаётся заготовкой.

**Страница Factions/US/AI groups** разделяет 11 групп ботов HQC на два отряда командира стороны (Fire Team defenders и Logistics Team) и девять групп для найма. Над таблицей отрядов командира явно указано, что их бойцов нельзя нанять в отряд игрока. Столбец Features убран из таблиц групп и сценарных патрулей; вооружение указано рядом с ролью в составе, сведения о медрюкзаках, ремкомплектах и дополнительных лентах сохранены в описаниях. Здесь же находятся условия доступности через малые/большие казармы и примечания о непроверенном поведении специалистов. В Legacy добавлены сравнение конфигураций с HQC и таблица пяти шаблонов сценарных патрулей. Состав 11 групп совпадает, поэтому таблицы не дублируются. Отдельно оговорено, что наличие Logistics Team в каталоге Legacy не подтверждает работоспособность доставки из HQC. Раздел Legacy исследован по ресурсам Эверона и Арланда; меню и поведение в игре ещё не проверены.

**Страница Factions/US/Roles** начинается со сводной таблицы из 34 строк: No., Name и Prefab. Название каждой роли ведёт к её разделу. В индивидуальных таблицах оставлены четыре столбца: Weapons and ammunition, Equipment, Medical supplies и Other items. Name и Prefab вынесены в сводку. Legacy оставлен отдельной заготовкой; обратная ссылка ведёт к отрядам US.

Примечание об открытии Prefab в Arma Reforger Tools находится непосредственно у сводки ролей. Ссылка на каталог Assets включена в источники этой страницы.

Для каждой роли US приведён штатный комплект; прямая ссылка на campaign prefab находится в сводной таблице. Оружие и боеприпасы, одежда и экипировка, медицина и прочие предметы показаны отдельными открытыми столбцами. Под оружием указан установленный магазин или заряженный выстрел; запасные магазины и ленты перечислены отдельно. Вложенные пункты содержат количество и игровые названия предметов; ссылки магазинов ведут прямо на их prefab. Содержимое комплектов сохранено. Результаты технической проверки находятся в отдельном файле US-HQC-ammunition.ru.md.

Разделы СССР и FIA, сравнение HQC и Legacy и другие темы остаются в работе. Для групп ИИ US ещё нужны проверка меню и поведения специалистов в игре; опубликованные роли игроков не используются как замена составу ботов. Общие задачи сохранены в [TODO](../TODO.md).

## Порядок Other items

Во всех таблицах ролей использовать один порядок:

1. M22 Binoculars.
2. Wristwatch.
3. AN/PRC-68 Radio.
4. Compass.
5. Map (NATO).
6. M1967 Entrenching Tool.
7. Flashlight.
8. Canteen.

Отсутствующие в комплекте предметы пропускать; количество сохранять. Если появятся дополнительные предметы этой категории, помещать их после Flashlight и перед Canteen. Фляжка, как новый предмет, всегда завершает список. Тот же порядок применяется в русском переводе.

## Магазины и боеприпасы

Проверены `MagazineTemplate` и `AmmoTemplate` оружия, а также `MaxAmmo`, `AmmoConfig` и `AmmoMapping` магазинов с учётом наследования. Результаты для каждой роли и ссылки на prefab собраны в [отдельной таблице проверки](US-HQC-ammunition.ru.md).

В статье US используются игровые названия магазинов без дополнительных обозначений патронов: например, STANAG Mag и STANAG Tracer Mag. Принадлежность магазина или выстрела к оружию показана вложенностью списка. Количество установленных и запасных магазинов указано отдельно; одинаковые игровые названия могут вести на разные prefab.

Ёмкость в названии магазина номинальная. Остаток патронов в установленном магазине и патроннике после появления ещё не проверен в игре. Различия конфигураций не обозначены как подтверждённые ошибки. [Оставшиеся проверки](../TODO.md#conflict-factions--комплекты-ролей).

## Источники и проверка

Введение ссылается на официальные материалы [обновления 1.7](https://reforger.armaplatform.com/news/partisan-update) и [1.7.0.41 Changelog](https://reforger.armaplatform.com/news/changelog-may-28-2026). Это исторический контекст появления игровой FIA.

Данные HQC относятся к стандартной игре **1.9.0.42**. Состав отрядов и требования исследованы по конфигурациям, скриптам и локализации и сопоставлены со скриншотами меню. Состав комплектов получен из campaign prefab с учётом наследования и содержимого экипировки. Полная проверка в запущенной игре не проводилась. Сценарии, настройки сервера, моды и сохранённые комплекты могут менять поведение.

## Разметка

Все исходники используют MediaWiki. `{{Wiki|WIP}}` отмечает статью в работе; `{{Wiki|TODO}}` и скрытые комментарии обозначают незавершённые разделы. Ссылки оформлены через `{{Link|...}}`. Каждая страница имеет оглавление `{{TOC|subtoc}}`; при переименовании разделов нужно обновлять его ссылки. Якоря `us-hqc-role-*` сохранены на странице Roles. Таблица отрядов US ссылается на Factions/US/Roles с этими якорями. Старые ссылки на роли в общей статье или на странице US нужно направлять туда же.

## Публикация разделения

1. Обновить общую страницу Arma Reforger:Conflict/Factions исходником [Factions.en.wiki](Factions.en.wiki): общий стартовый список US/USSR и игровые правила HQC.
2. Обновить Arma Reforger:Conflict/Factions/US/Roles исходником [Roles.en.wiki](Factions/US/Roles.en.wiki): сводка ролей и четырёхколоночные таблицы комплектов.
3. Обновить Arma Reforger:Conflict/Factions/US исходником [US.en.wiki](Factions/US.en.wiki): ссылка на общий список вместо повторения стартовых отрядов.

Сначала публикуются общие игровые правила, затем страницы, которые на них ссылаются. Короткие пояснения к конкретной таблице остаются рядом с ней. Обновление файлов в GitHub само по себе не изменяет страницы вики.

## Публикация правил найма

1. Обновить общую Factions из [Factions.en.wiki](Factions.en.wiki). Summary: `Explain AI recruitment requirements, steps and limits for HQC and Legacy`.
2. Обновить AI groups из [AI-groups.en.wiki](Factions/US/AI-groups.en.wiki), добавив ссылку на общие правила. На момент проверки опубликована редакция 380117: текущий файл также включает подготовленные ранее Legacy и разделение отрядов командира. Summary для совокупности правок: `Document Legacy AI, separate commander groups and link recruitment rules`.

## Публикация страницы групп ИИ

1. Создать Arma Reforger:Conflict/Factions/US/AI groups из [AI-groups.en.wiki](Factions/US/AI-groups.en.wiki). Summary: `Create a dedicated page for US HQC AI groups`.
2. Обновить Arma Reforger:Conflict/Factions/US из [US.en.wiki](Factions/US.en.wiki), заменив подробный раздел ссылкой. Summary: `Move AI group details to a dedicated subpage`.
