Журнал изменений проекта Valinabali относительно исходной версии.

## Точка отсчёта

- Исходная версия: `base/original`, тег `original-source`.
- SHA тега: `3987ac63df3a3520c57b76502decb4f0a3a758da`.
- Доработка: `develop`.

## Файлы

| Файл                         | Статус   | Что произошло                                                                                                                                              |
| ---------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `css/blocks/breadcrumbs.css` | Изменён  | Возврат сбросов списка и `position: relative` у `.breadcrumbs__item`.                                                                                      |
| `css/blocks/btn.css`         | Изменён  | `height: 46px` → `padding: 14px 28px`, добавлен `width: 100%`, сброс кнопки.                                                                               |
| `css/blocks/burger.css`      | Добавлен | Вынесены стили бургера из `header.css`, линии через CSS вместо SVG.                                                                                        |
| `css/blocks/card.css`        | Добавлен | Стили карточек галереи, нейминг `gallery-card`, гибкая сетка через `span`.                                                                                 |
| `css/blocks/footer.css`      | Изменён  | Возврат к архивному виду (`margin: 0` у описания, `0.50` в rgba).                                                                                          |
| `css/blocks/gallery-nav.css` | Изменён  | Сброс списка, `display: block` у иконок, убран `width: 165px` у кнопки, защита от переполнения.                                                            |
| `css/blocks/gallery.css`     | Изменён  | Убраны стили карточек (переехали в `card.css`), убран лишний `margin-bottom` у сетки, добавлен `margin-top: 28px` у кнопки.                                |
| `css/blocks/header.css`      | Изменён  | Грид `1fr auto 1fr`, `flex-wrap`, убраны подчёркивание активной ссылки, `margin-left: -10px` у бургера, `white-space: nowrap`, `header__divider`.          |
| `css/blocks/social.css`      | Изменён  | Возврат сбросов списка, `display: block` у SVG.                                                                                                            |
| `css/global/reboot.css`      | Изменён  | Откат к архивному виду: убраны глобальные сбросы `h1/h2/p/figure/ul/ol`, `scrollbar-color`, `scroll-margin-top`, `svg { display: block }`, сброс `button`. |
| `css/style.css`              | Изменён  | Добавлены импорты `burger.css` и `card.css`.                                                                                                               |
| `gallery.html`               | Изменён  | Инлайн SVG вместо спрайта, возврат footer и breadcrumbs к архивной разметке, удалены мёртвые классы, защита от переполнения.                               |
| `images/sprite.svg`          | Удалён   | Заменён инлайн SVG.                                                                                                                                        |
| `images/sprite/`             | Удалена  | Иконки перенесены инлайн в HTML.                                                                                                                           |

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
- Стили карточек вынесены в `card.css`.
- Жёсткие `grid-row: 1/35` заменены на гибкие `grid-row: 1 / span 34`.
- Убран лишний `margin-bottom: 18px` у сетки.
- Добавлен `margin-top: 28px` у кнопки «Показать ещё».

### Группа 6. Боковая панель

- Проверено выравнивание флага и текста после инлайн SVG.

### Группа 7. Кнопки

- `height: 46px` → `padding: 14px 28px` (кнопка растёт с текстом).
- `.btn` → `width: 100%`.
- Убран `width: 165px` у `.gallery-nav__btn`.

### Дополнительно

- Удалены дублирующиеся `xmlns` у SVG (оставлен только первый).
- Добавлены `overflow-wrap: break-word` и `min-width: 0` для защиты от переполнения.
- Удалены мёртвые классы: `header__burger-btn`, `header__nav-link--active`, `gallery__main`, `gallery-nav__btn`, `social__list`, `footer__logo-link`, обёртки `li` с классами `*-item`.

## Раунды правок по замечаниям заказчика

| Раунд | Замечание                                        | Внесённые изменения                              |
| ----- | ------------------------------------------------ | ------------------------------------------------ |
| 1     | Глобальные стили в reboot ломают другие страницы | Откат reboot, сбросы перенесены в блоки          |
| 1     | Пропали сбросы списка в breadcrumbs и social     | Возврат архивных значений                        |
| 1     | Переписан footer и breadcrumbs                   | Возврат к архивной разметке, инлайн SVG          |
| 1     | Пункты меню не переносятся, ломается вёрстка     | Грид `1fr auto 1fr`, `flex-wrap`, убран `nowrap` |
| 1     | Подчёркивание активной ссылки не по макету       | Убрано                                           |
| 1     | SVG через спрайт                                 | Инлайн SVG в разметке                            |
| 1     | `margin-left: -10px` у бургера — костыль         | Убран, расстояние через `gap`                    |
| 1     | Лишний `div` ради линии                          | Заменён на `border-bottom`                       |
| 1     | Стили `.burger` не в своём файле                 | Вынесены в `burger.css`                          |
| 1     | Неправильный нейминг карточек                    | `card` → `gallery-card`                          |
| 1     | Стили карточек не в своём файле                  | Вынесены в `card.css`                            |
| 1     | Жёсткие `grid-row` ломаются при длинном тексте   | Заменены на `span`                               |
| 1     | `height: 46px` у кнопки не гибкий                | Заменён на `padding: 14px 28px`                  |
| 1     | Индивидуальная ширина у кнопок                   | Унифицирована через `width: 100%` у `.btn`       |

## Как проверить дельту

Сравнить исходную версию и доработку: `compare/original-source...develop`.

## TODO / требует уточнения

- Уточнить расшифровку имён файлов `fanom_tailand`, `malasiya` и `tailand`, если требуются нормализованные названия.
