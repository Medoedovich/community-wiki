# Нанятые боты в списке отряда и на карте

Проверены скрипты **Arma Reforger 1.9.0.42**. Версия установленного исполняемого файла подтверждена отдельно. Восемь исследованных файлов полностью совпали с публичным снимком Bohemia Interactive **47ce41bfdd4507030ba3eb34f33b0539c5adef20** после нормализации переводов строк. Проверка запущенного интерфейса и скриншоты ещё не выполнены; модификация не собиралась и не испытывалась.

## Вывод для статьи

В штатном интерфейсе игрока HQC нанятые боты не появляются отдельными строками в списке игроков отряда. Для них также не создаются обычные индивидуальные маркеры игроков — членов отряда на карте. Это ограниченный вывод о названных элементах интерфейса: он не означает полного отсутствия любых обозначений ИИ во всех режимах карты, редакторе или модификациях.

Отсутствие строки или такого маркера не доказывает неудачный найм. Проверять принадлежность бойца своему отряду можно через доступность Remove from group при наведении либо выполнение Follow me. Логику этих команд разобрали в [исследовании найма](../Conflict/Research/AI-recruitment.ru.md).

## Список отряда

- [SCR_GroupTileButton.RefreshPlayers](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Groups/SCR_GroupTileButton.c#L677-L697) строит строки по GetPlayerIDs. Вызов ShowAIsInGroup закомментирован. Отдельная функция показа ИИ существует, но не вызывается этим обновлением.
- [SCR_GroupPlayerList.UpdatePlayerList](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Menu/DeployMenu/SCR_FactionPlayerList.c#L274-L302) также получает только GetPlayerIDs и создаёт строки для этих ID; число отображаемых имён соответствует списку игроков.
- В локальном полном поиске ShowAIsInGroup обнаружены определение и закомментированный вызов, без активного вызова в проверенных скриптах интерфейса. Поэтому само наличие функции не является доказательством отображения ботов.

## Обычные маркеры членов отряда

- В [SCR_MapMarkerEntrySquadMember](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Map/Markers/Config/SCR_MapMarkerEntrySquadMember.c#L27-L47) маркер создаётся обработчиком появления игрока: нужен PlayerController, затем устанавливается playerID. Подписка этой записи идёт на события появления, гибели и удаления игроков.
- [SCR_MapMarkerSquadMember.UpdateTarget](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Map/Markers/Objects/SCR_MapMarkerSquadMember.c#L79-L98) получает отслеживаемый объект через PlayerManager.GetPlayerControlledEntity(playerID). Нанятые ИИ не добавляются этим путём как самостоятельные игроки.
- В штатной конфигурации HQC используется CampaignHQCMapMarkerConfig.conf, включающий SCR_MapMarkerEntrySquadMember. Проверены GameMode_CampaignHQC.et, MapFullscreenConflict.conf и конфигурация маркеров.
- Дополнительно локальная подсказка маркера командира SCR_MapMarkerSquadLeaderComponent использует GetPlayerIDs для списка состава. Это согласуется с отсутствием строк ИИ в обычном списке игроков.

## Карта Логистика командующего

Наблюдение пользователя подтверждается кодом: на специализированной карте Логистика есть значки групп ИИ-логистов. Это отдельный механизм отображения, поэтому вывод об обычных индивидуальных маркерах игроков сохраняется.

- [SCR_MapLogisticUI](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Conflict/SCR_MapLogisticUI.c#L61-L124) получает транспортные группы своей фракции из SCR_SuppliesTransportSystem, создаёт по одному SCR_MapUITransportUnit на транспортную группу и обрабатывает добавление/удаление групп.
- [SCR_MapUITransportUnit](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Conflict/SCR_MapUITransportUnit.c#L1-L48) показывает позывной группы и получает координаты через GetMapPosition. Это значок группы, а не отдельная строка или маркер каждого водителя.
- В [SCR_TransportUnitComponent](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/SuppliesTransportSystem/SCR_TransportUnitComponent.c#L51-L54) координаты m_vMapPosition помечены RplProp. Сервер передаёт их клиентам, в том числе когда сами бойцы не загружены на клиенте.
- [UpdateMapPosition](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/SuppliesTransportSystem/SCR_TransportUnitComponent.c#L690-L719) обычно берёт координаты командира группы; в машине это положение машины. Пока командира нет, используется исходная позиция группы либо сохраняется последняя известная. Обновление репликации вызывается при достаточном перемещении.

По этому образцу можно спроектировать показ нанятых бойцов. Для индивидуальных значков понадобятся отдельные цели-персонажи и обновления координат с фильтром принадлежности к нужному отряду. Для дальних бойцов нужно отдельно решить доступность координат вне загрузки персонажей на клиенте. Добавлять нанятым ботам компонент логистической группы ради значка не требуется: подход к отображению можно реализовать отдельно от логики перевозок.

## Точки входа для моддеров: включение списка ИИ

Пользователь подтвердил, что требуется подсказка именно по **включению** показа нанятых ботов.

1. В [SCR_GroupTileButton.RefreshPlayers](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Groups/SCR_GroupTileButton.c#L677-L702) отключён вызов `ShowAIsInGroup();`. Комментарий разработчиков объясняет это проблемами репликации групп ИИ. Для экспериментального мода точка добавления строк ИИ — после успешного обновления обычных строк этого представления. Возвращать вызов следует через модификацию класса в своём аддоне; исходные архивы игры менять не нужно.
2. [ShowAIsInGroup](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Groups/SCR_GroupTileButton.c#L1315-L1368) получает подчинённую группу через GetSlave, затем её GetAIMembers. Для каждого персонажа создаётся строка с именем из SCR_CharacterIdentityComponent, SetCharacter и служебным SetTilePlayerID(-1). Бот не получает ID настоящего игрока. При доработке нужны проверки существования персонажа, виджетов и параметров имени; некоторые выходы из исходной функции прерывают обработку всего оставшегося списка.
3. Этот класс указан в локальных GroupButton.layout и SelectGroupButton.layout. В GroupPlayerList.layout и RoleSelectionMenu.layout используется **другой** класс — [SCR_GroupPlayerList](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/UI/Menu/DeployMenu/SCR_FactionPlayerList.c#L244-L302). Его UpdatePlayerList создаёт строки по GetPlayerIDs и самостоятельно не вызывает ShowAIsInGroup. Для этих представлений потребуется отдельная доработка строк ИИ.
4. Проверить доставку состава ИИ на клиент и обновление после найма/удаления. [GetAIMembers и сериализация SCR_AIGroup](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/blob/47ce41bfdd4507030ba3eb34f33b0539c5adef20/scripts/Game/Entities/SCR_AIGroup.c#L3271-L3420) показывают отдельный массив ИИ: он не является списком playerID и не записывается напрямую в показанные RplSave/RplLoad. Это основание проверить сетевую синхронизацию, включая позднее подключение; точная причина упомянутой разработчиками проблемы здесь не установлена.

Однострочное возвращение вызова — точка для эксперимента, а не проверенное исправление. Для готового решения нужны обновления при изменении состава, очистка старых строк, обработка недоступных на клиенте персонажей и отдельное расширение нужных экранов. Маркеры карты реализуются отдельно по описанному выше подходу Логистики.

## Совпадение источников

SHA-256 рассчитан по полному тексту с LF и без завершающих пустых строк:

| Файл | Совпадение локального и публичного текста | SHA-256 |
| --- | --- | --- |
| SCR_GroupTileButton.c | Полное | 8cd7e82948338c15ca571ccff19aa28bb40f1f79af57a65dc2bc40e62e6924cf |
| SCR_FactionPlayerList.c | Полное | 54de4a4b1b26e677c09e566abd2a62a991863773c0a0338acc9c8fbfb3c43afe |
| SCR_MapMarkerEntrySquadMember.c | Полное | b1045a3d6adc7117fba2080c9e01abcaa7c672cb2b3d41919eea16e17d6f08e3 |
| SCR_MapMarkerSquadMember.c | Полное | 25a4085e094c12926cec3c16db4fffbec1c84f3d8fc9f15270126dfcd9e27b5c |
| SCR_MapLogisticUI.c | Полное | 2c4042575380b1ba72f26345272efcd5403f24699889ef850604b834996987fe |
| SCR_MapUITransportUnit.c | Полное | 8687d11b1beb51bf6ee950e83f3134d60044744fca02fd07392882708c9bc355 |
| SCR_TransportUnitComponent.c | Полное | 2efad24fd5ba5182e7ab27b0cd398c35ff2c11709e708ff6390928d6d7deb8ee |
| SCR_AIGroup.c | Полное | 5dc7786ac8c17be0b7a78f9e010dea57fff0baf10c3716a671820bb91b16e551 |

Перед дополнением опубликованный исходник AI Commanding (редакция **380120**) совпал с локальным. Раздел Legacy сохранён только как TODO.

## Что осталось проверить

- Снять открытый список игроков отряда и обычную карту после успешного найма тех же бойцов; сопоставить с их присутствием рядом и командой Remove from group.
- Записать платформу, сценарий, версию и настройки карты/сервера; отдельно проверить влияние модов.
- Снять карту Логистика командующего с группой водителей; сопоставить один значок группы с составом и положением её командира.
- Для экспериментального мода проверить выделенный сервер, обычное и позднее подключение, смену командира, смерть/удаление бойца, повторное открытие списка и загрузку/выгрузку персонажей на клиенте. Убедиться в отсутствии дублей строк и недоступных для ИИ действий игрока.
- Проверить отдельные значки нанятых бойцов при найме, удалении, смерти и смене отряда; определить поведение вне загрузки персонажа на клиенте и доступность другим игрокам.
- Game Master и иные обозначения исследовать отдельно, если потребуется. Не переносить на них вывод об индивидуальных маркерах игроков.
