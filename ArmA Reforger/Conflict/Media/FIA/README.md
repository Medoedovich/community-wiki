# Скриншоты FIA — подготовка к загрузке

[← Статьи о фракциях](../../Factions/README.md) · [TODO FIA](../../Factions/FIA/TODO.md)

**Статус:** оригиналы сохранены без обработки; загрузка в Community Wiki ещё не выполнена. Управление браузером не запустилось с ошибкой «failed to write kernel assets: Системе не удается найти указанный путь». Свежие страницы и форма загрузки также недоступны через веб-инструмент. Готовые вставки хранятся отдельно, чтобы до загрузки файлов не добавлять в исходники несуществующие изображения.

Разрешение каждого изображения — 3440×1440; размеры файлов и SHA-256 сохранены в [manifest.json](manifest.json). Снимки предоставлены пользователем, получены из Arma Reforger Tools; на кадрах указана версия 1.9.0.42 (Steam). Дата 2026-12-21 взята из исходных имён. Точный сценарий, карта, настройки и отсутствие модов не зафиксированы.

## Файлы для загрузки

| Изображение | Описание для формы загрузки | Upload summary |
| --- | --- | --- |
| [Arma_Reforger_FIA_Arsenal_Placement_2026-12-21.png](Arma_Reforger_FIA_Arsenal_Placement_2026-12-21.png) | [English](Arma_Reforger_FIA_Arsenal_Placement_2026-12-21.description.en.wiki) | Upload a wooded-edge ammunition supply point placement screenshot |
| [Arma_Reforger_FIA_Arsenal_Wooded_Edge_2026-12-21.png](Arma_Reforger_FIA_Arsenal_Wooded_Edge_2026-12-21.png) | [English](Arma_Reforger_FIA_Arsenal_Wooded_Edge_2026-12-21.description.en.wiki) | Upload a screenshot of an ammunition supply point among trees |
| [Arma_Reforger_FIA_Selection_Warning_2026-12-21.png](Arma_Reforger_FIA_Selection_Warning_2026-12-21.png) | [English](Arma_Reforger_FIA_Selection_Warning_2026-12-21.description.en.wiki) | Upload the FIA selection warning screenshot |

1. Открыть [Special:Upload](https://community.bistudio.com/wiki/Special:Upload) и загрузить три PNG по очереди под подготовленными именами. Если имя занято другим изображением, выбрать свободное и заменить его во вставках.
2. В описание скопировать соответствующий файл description.en.wiki. Авторские права на игру принадлежат Bohemia Interactive; в форме выбрать предусмотренное этой вики оформление лицензии игрового скриншота. Шаблон лицензии здесь не придуман и не проставлен автоматически.
3. Проверить страницы загруженных файлов и только после этого добавить вставки в актуальные исходники статей. Не заменять весь опубликованный текст старой копией: свежий исходник вики сейчас не удалось прочитать.

## Вставки в статьи

### Tasks and tactics

[Статья](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/FIA/Tasks_and_tactics), раздел **Concealed arsenal at a base edge**, после вводного абзаца, перед нумерованными шагами:

- [Вставка EN](Tasks-and-tactics.insert.en.wiki)
- [Вставка RU](Tasks-and-tactics.insert.ru.wiki)

После загрузки удалить из вводного абзаца слова «and the example screenshot», сохранив статус полного теста: «a complete build–capture–purchase test is still pending». В русском исходнике заменить «полный цикл строительства, захвата и покупки, а также скриншот примера ещё ожидаются» на «полный цикл строительства, захвата и покупки ещё ожидается».

**Summary:** `Illustrate a concealed arsenal and its placement at a wooded base edge`

### Spawning

[Статья](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/FIA/Spawning), раздел **Deployment options**, перед первым абзацем. Предупреждение относится к выбору FIA, а не к условиям отдельных точек возрождения:

- [Вставка EN](Spawning.insert.en.wiki)
- [Вставка RU](Spawning.insert.ru.wiki)

**Summary:** `Add a screenshot of the FIA selection warning`

## Что ещё проверить

Два строительных кадра показывают предпросмотр размещения и вид пункта среди деревьев. Они не показывают смену владельца базы, покупки вражеского снаряжения, списание при покупке или XP за доставку. Значения панели базы не выдаём за счётчик арсенала. Разницу запасов между двумя кадрами не объявляем контролируемым измерением стоимости. Полный цикл проверки остаётся в TODO.

После загрузки и вставки обновить статус в этом файле, manifest.json и TODO FIA, а затем синхронизировать основные EN/RU исходники и drafts.
