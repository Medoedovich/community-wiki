# Shopping List: файл для загрузки

- [Готовый PNG](<Upload/Arma Reforger FIA Shopping List.png>) — 1 456 323 байт, 1731×909, меньше 2 000 000 байт.
- [Исходный пользовательский кадр](<Arma Reforger FIA Shopping List.original.png>), сохранён без изменений.
- [Описание для формы загрузки](<Upload/Arma Reforger FIA Shopping List Annotated.description.en.wiki>).
- Upload summary: `Upload an annotated FIA Shopping List inventory illustration`.
- Подпись EN: `Hover over the Shopping List in your inventory to display weapon-cache coordinates.`
- Подпись RU: «Наведите курсор на Shopping List в инвентаре, чтобы увидеть координаты тайников с оружием».

Статус исправлен по уточнению пользователя: файл подготовлен, но не загружен. Special:Upload показывает блокировку Cloudflare; пользователь уже обратился в официальный Discord. Причина и лимит количества изображений не установлены. Изображение и уточнение про наведение курсора сохранены в полных EN/RU черновиках Weapon caches; загрузка файла и публикация статьи отложены до восстановления доступа. Для аннотации использован встроенный imagegen. Результат имеет разрешение 1731×909; это AI-assisted правка с перерисовкой, а не побитово точная обрезка. Визуально сверены названия, пять строк координат и масса предмета.

По уточнению пользователя, Lou Montana также не смог загрузить файл из-за той же блокировки; загрузка не выполнена. Планируемое имя на вики: `Arma Reforger FIA Shopping List.png`, как в пользовательской папке «Опубликовать».

## Плановая публикация Weapon caches

Shopping List ещё не загружен. Ссылка на него сохранена в файлах .planned; основной исходник для текущей публикации содержит уже загруженные снимок схрона и каталог арсенала. [Текущая правка и статусы](Weapon-cache-upload.md).

- [Страница](https://community.bistudio.com/wiki/Arma_Reforger:Conflict/Factions/FIA/Weapon_caches).
- [Полный исходник EN](../../Factions/FIA/Weapon-caches.planned.en.wiki) · [RU](../../Factions/FIA/Weapon-caches.planned.ru.wiki).
- [Точечная вставка EN](Weapon-caches.planned.update.en.wiki) · [RU](Weapon-caches.planned.update.ru.wiki). Свежий исходник вики недоступен для автоматической сверки: вставить в актуальный текст при наличии других изменений.
- **Summary:** `Add cache and arsenal screenshots and clarify Shopping List hover coordinates`

В черновиках ссылка на будущее изображение размещена после первого абзаца Shopping List; инструкция уточнена также в Finding a cache и Troubleshooting. После восстановления доступа сначала загрузить изображение, затем сохранить правку статьи.

## Промпт

Edit target: the attached real Arma Reforger inventory screenshot. Precise screenshot crop and annotation for an encyclopedia, NOT a redesigned UI. Crop away only the bottom of the screenshot, retaining its full width and the top approximately 410 pixels out of the original 1033: the crop ends just below the Shopping List tooltip at y=400, above the Kolobok Backpack section at y=420. Keep the existing top faction insignia, Volunteer rank, M70 Parka and Pants - Dark Brown headers, inventory cells, Shopping List item and its complete tooltip. Add exactly two thin bright yellow rectangular OUTLINES, about 3 original pixels thick, no fill: one around the tan paper Shopping List item's inventory cell (approximately x=440,y=143,width=78,height=79 in the original 781-pixel-wide screenshot), the other around the full dark Shopping List tooltip (approximately x=440,y=222,width=141,height=180). Do not obscure text with the outlines. Preserve all remaining source imagery and UI text exactly, without changing, inventing, reordering or redrawing icons or contents. In particular preserve the tooltip coordinates verbatim: 022 076; 055 039; 050 104; 112 027; 024 051. Preserve Shopping List and 0.01 kg. No arrows, additional labels, border, zoomed inset, captions or other additions. This is documentary source material. Output a cropped PNG suitable for wiki upload, preferably original crop resolution about 781x410, no additional blank area.
