# Нанятые боты в списке отряда и на карте

Проверены скрипты **Arma Reforger 1.9.0.42**. Версия установленного исполняемого файла подтверждена отдельно. Четыре файла интерфейса полностью совпали с публичным снимком Bohemia Interactive **47ce41bfdd4507030ba3eb34f33b0539c5adef20** после нормализации переводов строк. Проверка запущенного интерфейса и скриншоты ещё не выполнены.

## Вывод для статьи

В штатном интерфейсе игрока HQC нанятые боты не появляются отдельными строками в списке игроков отряда. Для них также не создаются обычные индивидуальные маркеры игроков — членов отряда на карте. Это ограниченный вывод о названных элементах интерфейса: он не означает полного отсутствия любых обозначений ИИ во всех режимах карты, редакторе или модификациях.

Отсутствие строки или такого маркера не доказывает неудачный найм. Проверять принадлежность бойца своему отряду можно через доступность Remove from group при наведении либо выполнение Follow me. Логику этих команд разобрали в [исследовании найма](../Conflict/AI-recruitment.ru.md).

## Список отряда

- [SCR_GroupTileButton.RefreshPlayers](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Groups/SCR_GroupTileButton.c#L677-L697) строит строки по GetPlayerIDs. Вызов ShowAIsInGroup закомментирован. Отдельная функция показа ИИ существует, но не вызывается этим обновлением.
- [SCR_GroupPlayerList.UpdatePlayerList](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Menu/DeployMenu/SCR_FactionPlayerList.c#L274-L302) также получает только GetPlayerIDs и создаёт строки для этих ID; число отображаемых имён соответствует списку игроков.
- В локальном полном поиске ShowAIsInGroup обнаружены определение и закомментированный вызов, без активного вызова в проверенных скриптах интерфейса. Поэтому само наличие функции не является доказательством отображения ботов.

## Обычные маркеры членов отряда

- В [SCR_MapMarkerEntrySquadMember](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Map/Markers/Config/SCR_MapMarkerEntrySquadMember.c#L27-L47) маркер создаётся обработчиком появления игрока: нужен PlayerController, затем устанавливается playerID. Подписка этой записи идёт на события появления, гибели и удаления игроков.
- [SCR_MapMarkerSquadMember.UpdateTarget](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Map/Markers/Objects/SCR_MapMarkerSquadMember.c#L79-L98) получает отслеживаемый объект через PlayerManager.GetPlayerControlledEntity(playerID). Нанятые ИИ не добавляются этим путём как самостоятельные игроки.
- В штатной конфигурации HQC используется CampaignHQCMapMarkerConfig.conf, включающий SCR_MapMarkerEntrySquadMember. Проверены GameMode_CampaignHQC.et, MapFullscreenConflict.conf и конфигурация маркеров.
- Дополнительно локальная подсказка маркера командира SCR_MapMarkerSquadLeaderComponent использует GetPlayerIDs для списка состава. Это согласуется с отсутствием строк ИИ в обычном списке игроков.

## Совпадение источников

SHA-256 рассчитан по полному тексту с LF и без завершающих пустых строк:

| Файл | Совпадение локального и публичного текста | SHA-256 |
| --- | --- | --- |
| SCR_GroupTileButton.c | Полное | 8cd7e82948338c15ca571ccff19aa28bb40f1f79af57a65dc2bc40e62e6924cf |
| SCR_FactionPlayerList.c | Полное | 54de4a4b1b26e677c09e566abd2a62a991863773c0a0338acc9c8fbfb3c43afe |
| SCR_MapMarkerEntrySquadMember.c | Полное | b1045a3d6adc7117fba2080c9e01abcaa7c672cb2b3d41919eea16e17d6f08e3 |
| SCR_MapMarkerSquadMember.c | Полное | 25a4085e094c12926cec3c16db4fffbec1c84f3d8fc9f15270126dfcd9e27b5c |

Перед дополнением опубликованный исходник AI Commanding (редакция **380120**) совпал с локальным. Раздел Legacy сохранён только как TODO.

## Что осталось проверить

- Снять открытый список игроков отряда и обычную карту после успешного найма тех же бойцов; сопоставить с их присутствием рядом и командой Remove from group.
- Записать платформу, сценарий, версию и настройки карты/сервера; отдельно проверить влияние модов.
- Специализированные карты командующего, Game Master и иные обозначения исследовать отдельно, если потребуется. Не переносить на них вывод об индивидуальных маркерах игроков.
