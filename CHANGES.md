Журнал изменений проекта Valinabali относительно исходной версии.

## Точка отсчёта

- Исходная версия: `base/original`, тег `original-source`.
- SHA тега: `3987ac63df3a3520c57b76502decb4f0a3a758da`.
- Доработка: `develop`.

## Файлы

| Файл                          | Статус   | Что произошло                                                                                                                                                                                                                                                                                                                                                        |
| ----------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `css/blocks/breadcrumbs.css`  | Изменён  | Возврат сбросов списка и `position: relative` у `.breadcrumbs__item`.                                                                                                                                                                                                                                                                                                |
| `css/blocks/btn.css`          | Изменён  | `height: 46px` → `padding: 13px` + `border: 1px solid transparent` (итоговая высота 46px), `width: 100%`, сброс кнопки.                                                                                                                                                                                                                                              |
| `css/blocks/burger.css`       | Добавлен | Вынесены стили бургера из `header.css`, линии через CSS вместо SVG.                                                                                                                                                                                                                                                                                                  |
| `css/blocks/gallery-card.css` | Добавлен | Стили карточек галереи (переименован из `card.css`), нейминг `gallery-card`, гибкая сетка через `grid-row: span 2`.                                                                                                                                                                                                                                                  |
| `css/blocks/footer.css`       | Изменён  | Возврат к архивному виду (`margin: 0` у описания, `0.50` в rgba).                                                                                                                                                                                                                                                                                                    |
| `css/blocks/gallery-nav.css`  | Изменён  | Сброс списка, `display: block` у иконок, убран `width: 165px` у кнопки, возвращены стили `.gallery-nav__link--active`.                                                                                                                                                                                                                                               |
| `css/blocks/gallery.css`      | Изменён  | Убраны стили карточек (переехали в `gallery-card.css`), убран `grid-auto-rows: 10px`, убран `.gallery__show-more`, отступ до кнопки через `margin-bottom` у сетки.                                                                                                                                                                                                   |
| `css/blocks/header.css`       | Изменён  | Грид `1fr auto 1fr`, `flex-wrap`, убрано подчёркивание активной ссылки, убран `margin-left: -10px` у бургера, `div.header__divider` → `border-bottom`, добавлен `.header__logo { display: block }`, `.header__favorite-icon`.                                                                                                                                        |
| `css/blocks/social.css`       | Изменён  | Возврат сбросов списка, `display: block` у SVG.                                                                                                                                                                                                                                                                                                                      |
| `css/global/reboot.css`       | Изменён  | Откат к архивному виду: убраны глобальные сбросы `h1/h2/p/figure/ul/ol`, `scrollbar-color`, `scroll-margin-top`, `svg { display: block }`, сброс `button`.                                                                                                                                                                                                           |
| `css/style.css`               | Изменён  | Добавлены импорты `burger.css` и `gallery-card.css`.                                                                                                                                                                                                                                                                                                                 |
| `gallery.html`                | Изменён  | Инлайн SVG вместо спрайта, возвращены классы `li` из архива (`header__nav-item`, `header__menu-item`, `gallery-nav__item`, `breadcrumbs__item`), возвращены `footer__logo-link` и `social__list`, добавлен `gallery__main`, добавлены `viewBox` у флагов Доминиканы и Италии, `aria-label` у навигации по странам, убраны `gallery__show-more` и `gallery-nav__btn`. |
| `images/sprite.svg`           | Удалён   | Заменён инлайн SVG.                                                                                                                                                                                                                                                                                                                                                  |
| `images/sprite/`              | Удалена  | Иконки перенесены инлайн в HTML.                                                                                                                                                                                                                                                                                                                                     |

## Что доработано

### Группа 1. Reboot.css

- Откат глобальных стилей к архивному виду.
- Сбросы перенесены точечно в блоки: `header.css`, `gallery-nav.css`, `social.css`, `breadcrumbs.css`, `btn.css`.
- `display: block` у иконок добавлен в `header.css`, `social.css`, `gallery-nav.css`.

### Группа 2. Сбросы в breadcrumbs и social

- Возврат `padding: 0`, `margin: 0`, `list-style: none` в оба файла.
- Возврат `.breadcrumbs__item { position: relative }`.
- Возврат `flex-shrink: 0` у SVG в `social.css`.

### Группа 3. HTML footer и breadcrumbs

- Footer: SVG инлайн, `social__list` вместо `social__item`, aria-label как в архиве.
- Breadcrumbs: убраны `section`, `h2`, `nav`, `aria-current`; возвращён `aria-label` у «Главная».
- Title: дефис вместо тире.

### Группа 4. Шапка

- `header__top` → грид `1fr auto 1fr` (логотип по центру).
- `flex-wrap: wrap` у списков навигации.
- Убрано подчёркивание у активной ссылки.
- Убран `margin-left: -10px` у бургера.
- `div.header__divider` → `border-bottom` у `header__top`.
- Стили `.burger` вынесены в отдельный `burger.css`.
- Бургер переделан на CSS-линии (2 линии 36×2px с зазором 10px).

### Группа 5. Галерея

- Нейминг `card` → `gallery-card` (строгий БЭМ).
- Стили карточек вынесены в `gallery-card.css` (файл переименован из `card.css`).
- Убрана линейка `grid-auto-rows: 10px` — ряды sizing по контенту.
- Высокие карточки (pos-3, pos-6, pos-7) → `grid-row: span 2`.
- Остальные карточки — только `grid-column`, ряд определяется авто-размещением.
- Дубай пересекается по вертикали с Абу-Даби, как в макете.

### Группа 6. Боковая панель

- Проверено выравнивание флага и текста после инлайн SVG.

### Группа 7. Кнопки

- `.btn` → `width: 100%`, `padding: 13px` (равномерно со всех сторон), `border: 1px solid transparent`.
- Итоговая высота кнопки: 13 + 1 + 18 + 1 + 13 = **46px** (рамка не прибавляется).
- `.btn--outline` меняет только `border-color` и `color`.
- Убраны `.gallery__show-more` и `.gallery-nav__btn` (не нужны при `width: 100%`).

### Дополнительно

- Удалены дублирующиеся `xmlns` у SVG (оставлен только первый).
- Убраны «подстраховки» `overflow-wrap: break-word`, `min-width: 0`, `white-space: normal` — без них всё переносится само.
- К SVG сердечка обращение по классу `.header__favorite-icon`, а не по тегу.
- Добавлен `viewBox="0 0 20 15"` у флагов Доминиканы и Италии (выравнивание с остальными флагами).
- Заменён `aria-labelledby="gallery-nav-title"` на `aria-label="Навигация по странам"` (заголовок удалён).
- Возвращены из архива классы: `header__nav-item`, `header__menu-item`, `gallery-nav__item`, `breadcrumbs__item`, `footer__logo-link`, `social__list`, `gallery__main`.

## Раунды правок по замечаниям заказчика

| Раунд | Замечание                                                     | Внесённые изменения                                                                                |
| ----- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 1     | Глобальные стили в reboot ломают другие страницы              | Откат reboot, сбросы перенесены в блоки                                                            |
| 1     | Пропали сбросы списка в breadcrumbs и social                  | Возврат архивных значений                                                                          |
| 1     | Переписан footer и breadcrumbs                                | Возврат к архивной разметке, инлайн SVG                                                            |
| 1     | Пункты меню не переносятся, ломается вёрстка                  | Грид `1fr auto 1fr`, `flex-wrap`, убран `nowrap`                                                   |
| 1     | Подчёркивание активной ссылки не по макету                    | Убрано                                                                                             |
| 1     | SVG через спрайт                                              | Инлайн SVG в разметке                                                                              |
| 1     | `margin-left: -10px` у бургера — костыль                      | Убран, расстояние через `gap`                                                                      |
| 1     | Лишний `div` ради линии                                       | Заменён на `border-bottom`                                                                         |
| 1     | Стили `.burger` не в своём файле                              | Вынесены в `burger.css`                                                                            |
| 1     | Неправильный нейминг карточек                                 | `card` → `gallery-card`                                                                            |
| 1     | Стили карточек не в своём файле                               | Вынесены в `card.css` (позже переименован в `gallery-card.css`)                                    |
| 1     | Жёсткие `grid-row` ломаются при длинном тексте                | Заменены на `span`                                                                                 |
| 1     | `height: 46px` у кнопки не гибкий                             | Заменён на `padding: 14px 28px` (позже уточнён до `13px` + прозрачная рамка)                       |
| 1     | Индивидуальная ширина у кнопок                                | Унифицирована через `width: 100%` у `.btn`                                                         |
| 2     | SVG логотипа строчный — лишние пиксели под шапкой             | `.header__logo { display: block }`                                                                 |
| 2     | «Подстраховки» `white-space`, `overflow-wrap`, `min-width`    | Убраны из `header.css`, `gallery-nav.css`, `gallery-card.css`                                      |
| 2     | SVG сердечка через тег, а не по классу                        | Добавлен класс `.header__favorite-icon`                                                            |
| 2     | У `li` в меню и боковой панели нет классов                    | Возвращены `header__nav-item`, `header__menu-item`, `gallery-nav__item`                            |
| 2     | У `div` вокруг сетки и кнопки нет класса                      | Возвращён `gallery__main`                                                                          |
| 2     | У пунктов крошек пропал `breadcrumbs__item`                   | Возвращён                                                                                          |
| 2     | Сетка на линейке 10px — подписи уходят под следующую карточку | Убран `grid-auto-rows: 10px`, высокие карточки → `grid-row: span 2`                                |
| 2     | Файл `card.css` не соответствует блоку `gallery-card`         | Переименован в `gallery-card.css`                                                                  |
| 2     | `.gallery__show-more` не нужен при `width: 100%` у `.btn`     | Убран из CSS и HTML                                                                                |
| 2     | Пропали стили `.gallery-nav__link--active`                    | Возвращены `color: #9e5fc4; font-weight: 700`                                                      |
| 2     | `aria-labelledby` ссылается на удалённый `h2`                 | Заменён на `aria-label="Навигация по странам"`                                                     |
| 2     | У Доминиканы и Италии нет `viewBox` — флаги выше текста       | Добавлен `viewBox="0 0 20 15"`                                                                     |
| 2     | Паддинги кнопки 28px, рамка ломает высоту 46px                | `padding: 13px`, `border: 1px solid transparent`, у `.btn--outline` меняется только `border-color` |
| 2     | В подвале пропали `footer__logo-link` и `social__list`        | Возвращены как в архиве                                                                            |

## Как проверить дельту

Сравнить исходную версию и доработку: `compare/original-source...develop`.
