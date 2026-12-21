# Supplies and Logistics

Подробное руководство по припасам и логистике в немодифицированном Conflict HQC. Доступны английский исходник и полный русский перевод в разметке MediaWiki.

**Текущая версия в этом снимке: v9.** Английский исходник обновлён по предоставленной редакции Community Wiki с правками Lou Montana; русский перевод синхронизирован с этой редакцией.

После v9 в файлах добавлена ссылка на тайники FIA и сохранено показанное на скриншоте уточнение Vehicle repairs о ремонтных эстакадах. Полная свежая редакция вики не сверена: прямое чтение вернуло HTTP 403. Для публикации ссылки используйте текущий исходник страницы и добавьте в Further reading только `* {{Link|Arma Reforger:Conflict/Factions/FIA/Weapon caches|FIA weapon caches: Shopping List, equipment and resupply}}.`. Summary: `Link FIA cache resupply guidance`.

- [English — исходник статьи](Supplies-and-Logistics.en.wiki).
- [Русский — перевод статьи](Supplies-and-Logistics.ru.wiki).
- [История изменений](CHANGELOG.md).
- [План дополнений, проверок и скриншотов](TODO.md).
- [Опубликованная статья Community Wiki](https://community.bistudio.com/wiki/Arma_Reforger:Supplies_and_Logistics).
- [Ссылка из Conflict — Supplies](https://community.bistudio.com/wiki/Arma_Reforger:Conflict#Supplies).

## Покупки в чужих арсеналах — подготовленное дополнение

Добавлены Using another faction's arsenal и Reading the arsenal supply counter: общий доступ, каталог арсенала, источник оплаты, MSAR и пределы трактовки счётчика. Проверены HQC 1.9.0.42 и 13 совпавших публичных скриптов; игровые операции и Legacy остаются проверками. [Исследование](../Conflict/Research/Arsenal-access.ru.md), [план проверки](../Conflict/TODO.md#арсеналы-и-припасы).

API вики вернул HTTP 403: переносить новые подразделы, пункты оглавления и сноски в актуальную редакцию, сохраняя правки других редакторов. Если раздел источников уже есть, не дублировать. Локальный полный исходник не объявлен свежим снимком вики.

| Страница | Исходник | Summary |
| --- | --- | --- |
| Supplies and Logistics | [English](Supplies-and-Logistics.en.wiki) | `Explain cross-faction arsenal access, payment and available supplies` |
| FIA/Tasks and tactics | [English](../Conflict/Factions/FIA/Tasks-and-tactics.en.wiki) | `Link common enemy-arsenal and supply-counter guidance` |
| FIA/Progression | [English](../Conflict/Factions/FIA/Progression.en.wiki) | `Link foreign-arsenal rules for personal supply allocation` |

## Межфракционные доставки — подготовленное дополнение

Добавлен Delivering to another faction: отсутствие фракционного фильтра в XP, отдельные проверки передачи и учёта, загрузчик/помощник и поддержка обеих армий за FIA в одном матче. Уточнено, что радиус проверяется у ближайшей инициализированной базы. [Исследование](../Conflict/Research/FIA/FIA-deliveries.ru.md), [план проверки](../Conflict/Factions/FIA/TODO.md#снабжение-и-помощь-другим-сторонам). Точные изменения переносить в актуальный исходник, сохраняя правки редакторов; прямое чтение вики недоступно.

Summary: `Clarify cross-faction supply deliveries and XP eligibility`.

## Содержание

Источники и хранение припасов, транспорт, загрузка и выгрузка, передача через табличку и инвентарь, совместное получение XP, личный лимит MSAR и логистика ИИ. Состав разделов зависит от версии; дополнения перечислены в истории изменений.

## Версии

Каждый снимок имеет отдельный коммит, тег и GitHub Release. В релизе приложен полный файл `.wiki` и контрольная сумма SHA-256. Теги этой статьи используют префикс `supplies-and-logistics-`.

| Версия | Изменения | GitHub |
| --- | --- | --- |
| v1 | Исходная статья | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/supplies-and-logistics-v1) |
| v2 | Перегрузка, рюкзаки и исторические тайники | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/supplies-and-logistics-v2) |
| v3 | Ограничение системы XP | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/supplies-and-logistics-v3) |
| v4 | Пояснения MarioE и исторический контекст | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/supplies-and-logistics-v4) |
| v5 | Выделенные подсказки и ограничения | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/supplies-and-logistics-v5) |
| v6 | Оглавление, TODO и полевое снабжение | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/supplies-and-logistics-v6) |
| v7 | Зелёные практические подсказки | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/supplies-and-logistics-v7) |
| v8 | Полный русский перевод и двуязычный выпуск | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/supplies-and-logistics-v8) |
| v9 | Актуальная редакция вики с правками Lou Montana | [Релиз](https://github.com/Medoedovich/community-wiki/releases/tag/supplies-and-logistics-v9) |

В v1–v7 сохранены английские редакции. Начиная с v8, в релизе приложены английский и русский исходники и их SHA-256.

## Русская версия

Переведены все разделы, таблицы, подписи источников, оглавление, подсказки и скрытый TODO. Внутренние ссылки ведут на русские заголовки; адреса источников и технические имена параметров сохранены.

В v9 обе версии используют оглавление `TOC|subtoc`, внешние ссылки `Link` и стандартные информационные подсказки `Feature`. Дополнен переход к статье Vehicle Repair и уточнение о стандартных ремонтных эстакадах. Спасибо **Lou Montana** за улучшение оформления на вики.

Названия «Поблизости», «Аптечка», «Сумка снабжения», «Логистика», «Жилая зона» и другие термины сверены с доступной русской локализацией игры. Клавиша инвентаря оформлена шаблоном `Controls`, как в русском руководстве по базовым взаимодействиям. Задача проверки кнопок Xbox/PlayStation остаётся в TODO; новые комбинации управления не добавлялись.

## Как использовать

Общий [порядок публикации](../../RULES.md#публикация-и-summary), правила языков и отдельного Summary для каждой страницы собраны в RULES.md. Текущее дополнение и его Summary указаны в начале этого README.

Снимки сохраняют содержание соответствующих редакций. Текущие файлы используют шаблоны Community Wiki `TOC`, `Link` и `Feature`; в русском тексте также используется `Controls`. В архивных v7–v8 подсказки оформлены через `Messagebox`. Подробная логика XP относится к опубликованным скриптам **1.9.0.42**; настройки сценария, сервера и обновления могут менять поведение. Описания не заменяют проверку в игре; подготовка файлов и публикация на вики выполняются отдельно.
