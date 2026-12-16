# Vehicle Repair

Руководство по ремонту техники в Arma Reforger: ключ, припасы, ремонтные грузовики и рампы, пункты обслуживания и ремонт вертолётов. Доступен полный английский исходник в разметке MediaWiki.

**Текущая версия в этом снимке: v4.** Общее оформление вики и обязательный ключ.

- [English — исходник статьи](Vehicle-Repair.en.wiki).
- [История изменений](CHANGELOG.md).
- [Опубликованная статья Community Wiki](https://community.bistudio.com/wiki/Arma_Reforger:Vehicle_Repair).
- [Исходная редакция этого снимка: 379977](https://community.bistudio.com/wiki?title=Arma_Reforger:Vehicle_Repair&oldid=379977).

## Содержание

Полевой ремонт, предел восстановления компонентов, поиск припасов внутри техники и хранилищ, полный ремонт у грузовиков и рамп, базовые зоны обслуживания, тушение, бонусы специалистов и пилотов, переворачивание техники и решение типичных проблем. Состав дополнений зависит от версии; изменения перечислены ниже.

## Версии

Каждая опубликованная редакция вики сохранена отдельным коммитом, тегом и GitHub Release. В релизе приложены полный файл `.wiki` и контрольная сумма SHA-256. Теги этой статьи используют префикс `vehicle-repair-`. Номера v1, v2 и последующих выпусков обозначают редакции статьи, а не версии игры.

| Версия | Изменения | Редакция вики | GitHub |
| --- | --- | --- | --- |
| v1 | Исходная статья | [379968](https://community.bistudio.com/wiki?title=Arma_Reforger:Vehicle_Repair&oldid=379968) | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/vehicle-repair-v1) |
| v2 | Вертолёты, ресурсы Workbench и задачи для скриншотов | [379969](https://community.bistudio.com/wiki?title=Arma_Reforger:Vehicle_Repair&oldid=379969) | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/vehicle-repair-v2) |
| v3 | Заметное предупреждение о протоколе Workbench | [379971](https://community.bistudio.com/wiki?title=Arma_Reforger:Vehicle_Repair&oldid=379971) | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/vehicle-repair-v3) |
| v4 | Общее оформление вики и обязательный ключ | [379977](https://community.bistudio.com/wiki?title=Arma_Reforger:Vehicle_Repair&oldid=379977) | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/vehicle-repair-v4) |

Исходники получены из публичной истории Community Wiki и сохранены с переводами строк LF. Автор опубликованных редакций — **Pr9inichek**. В v4 оформление согласовано с примером Supplies and Logistics после правок **Lou Montana**.

## Проверенная версия и ограничения

Механики исследованы по скриптам и стандартным ресурсам **Arma Reforger 1.9.0.42**, Steam build **26639613**. Это статический анализ; отдельная проверка в запущенной игре не проводилась. Сценарии, настройки сервера и моды могут менять пределы ремонта, расход припасов и зоны обслуживания. Стандартные металлические и бетонные рампы описаны с их настройками по умолчанию.

Публичные скрипты: [BohemiaInteractive/Arma-Reforger-Script-Diff, 1.9.0.42](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff/commit/47ce41bfdd4507030ba3eb34f33b0539c5adef20). Таблица ресурсов для проверки параметров находится в статье. Архивы игры и извлечённые игровые файлы в этот репозиторий не включены.

## Как использовать

Открой `Vehicle-Repair.en.wiki` и скопируй полный текст в **Edit source** страницы Community Wiki. Перед сохранением проверь **Show changes** и **Show preview**. В описании релиза приведён Summary соответствующей опубликованной правки.

Разметка использует шаблоны Bohemia Interactive Community Wiki. Для ссылок `enfusion://` нужны Arma Reforger Tools и зарегистрированный протокол. Задачи для скриншотов сохранены в скрытом комментарии TODO.

Публикация файлов и релизов в этом репозитории сама по себе не изменяет страницу Community Wiki.
