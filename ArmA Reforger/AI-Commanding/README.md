# AI Commanding

Исходники статьи [Arma Reforger:AI Commanding](https://community.bistudio.com/wiki/Arma_Reforger:AI_Commanding).

- [English](AI-Commanding.en.wiki).
- [Русский](AI-Commanding.ru.wiki).
- [Исследование найма и основания выводов](../Conflict/AI-recruitment.ru.md).
- [План скриншотов и проверки отображения ботов в интерфейсе](../TODO.md#ai-commanding--скриншоты-и-интерфейс).

## Содержание и состояние

Текущий черновик со статусом WIP описывает найм и удаление бойцов ИИ в Conflict HQC: полномочия командира отряда, требования, управление, лимит четырёх ботов отдельно от мест игроков, недоступных бойцов и замену нанятых бойцов. Текст перенесён из Factions без изменения правил; изменены уровни заголовков и добавлены введение, оглавление и источники самостоятельной статьи.

Данные основаны на конфигурациях и скриптах **1.9.0.42**. Полная проверка в запущенной игре остаётся в [TODO](../TODO.md). Legacy содержит только `{{Wiki|TODO}}`; предварительное исследование этого режима не включается в публикацию до завершения проверки.

Для иллюстраций запланированы меню Recruit и Remove from group, нанятые бойцы рядом с игроком, список отряда и карта. Наблюдение об отсутствии нанятых ботов в списке отряда и на карте пока требует проверки; после подтверждения его нужно описать как нюанс интерфейса.

В Factions сохранён раздел Recruiting AI с краткой ссылкой. US/AI groups ведёт сразу на HQC этой статьи; состав групп, вооружение и запрет найма отрядов командира остаются на странице US.

## Публикация

1. Создать **Arma Reforger:AI Commanding** из [английского исходника](AI-Commanding.en.wiki). Summary: `Create AI Commanding with HQC recruitment guidance`.
2. Обновить [Factions](../Conflict/Factions.en.wiki). Summary: `Move AI recruitment guidance to AI Commanding`.
3. Обновить [US/AI groups](../Conflict/Factions/US/AI-groups.en.wiki). Summary: `Link recruitment guidance to AI Commanding`.

Исходники используют MediaWiki, ссылки через `{{Link}}` и оглавление `{{TOC|subtoc}}`. Изменения хранятся в файлах и обычных коммитах; обновление GitHub само по себе не публикует страницы вики.
