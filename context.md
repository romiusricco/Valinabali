# Проект: Valinabali

## Структура проекта
```text
Valinabali/
├── css/
│   ├── blocks/
│   │   ├── breadcrumbs.css
│   │   ├── btn.css
│   │   ├── burger.css
│   │   ├── footer.css
│   │   ├── gallery-card.css
│   │   ├── gallery-nav.css
│   │   ├── gallery.css
│   │   ├── header.css
│   │   └── social.css
│   ├── global/
│   │   ├── container.css
│   │   ├── fonts.css
│   │   ├── reboot.css
│   │   └── visually-hidden.css
│   └── style.css
├── fonts/
├── images/
├── .gitattributes
├── CHANGES.md
├── context.md
├── gallery.html
├── net_structure.md
└── README.md
```

## Содержимое файлов

### `.gitattributes`
```text
CHANGES.md        export-ignore
README.md         export-ignore
net_structure.md  export-ignore
.gitattributes    export-ignore
context.md        export-ignore
```

### `CHANGES.md`
```md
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

```

### `README.md`
```md
# Valinabali

Статический проект на HTML и CSS — страница галереи фотографий турагентства.

## Демо

[Репозиторий проекта](https://github.com/romiusricco/Valinabali.git)

## Быстрый старт

Откройте `gallery.html` через Live Server.

## Стек

- HTML5
- CSS3 (Grid, Flexbox, Custom Properties)
- Инлайн SVG (без спрайтов)

## Возможности

- Адаптивная шапка с гридом `1fr auto 1fr` и переносом пунктов меню.
- Галерея на CSS Grid с гибкой сеткой (`grid-row: span N`).
- Навигация по странам с инлайн-иконками флагов.
- Хлебные крошки и подвал в архивной разметке.
- Защита от переполнения длинным текстом (`overflow-wrap: break-word`).

## Структура проекта

```text
css/
├── blocks/
│   ├── breadcrumbs.css
│   ├── btn.css
│   ├── burger.css
│   ├── card.css
│   ├── footer.css
│   ├── gallery-nav.css
│   ├── gallery.css
│   ├── header.css
│   └── social.css
├── global/
│   ├── container.css
│   ├── fonts.css
│   ├── reboot.css
│   └── visually-hidden.css
└── style.css
fonts/
gallery.html
images/
├── abu-dabi.jpg
├── dubai.jpg
├── fanom_tailand.jpg
├── galata_stambul.jpg
├── night_stambul.jpg
├── nusa_penida.jpg
├── park_tailand.jpg
├── rice_bali.jpg
└── sunset_maldive.jpg

 Архитектура веток

| Ветка           | Назначение             |
| --------------- | ---------------------- |
| `main`          | эталон исходника       |
| `develop`       | рабочая ветка с фичами |
| `portfolio`     | витрина + GitHub Pages |
| `release/X.Y.Z` | ревью-версия без фичей |

## О доработке

Исходник находится в `base/original` (тег `original-source`).
Детали изменений — в [CHANGES.md](./CHANGES.md).
Сравнение: `compare/original-source...develop`.

## Лицензия

Лицензия не указана.

```

```

### `context.md`
```md
# Проект: Valinabali

## Структура проекта
```text
Valinabali/
├── css/
│   ├── blocks/
│   │   ├── breadcrumbs.css
│   │   ├── btn.css
│   │   ├── burger.css
│   │   ├── card.css
│   │   ├── footer.css
│   │   ├── gallery-nav.css
│   │   ├── gallery.css
│   │   ├── header.css
│   │   └── social.css
│   ├── global/
│   │   ├── container.css
│   │   ├── fonts.css
│   │   ├── reboot.css
│   │   └── visually-hidden.css
│   └── style.css
├── fonts/
├── images/
├── .gitattributes
├── CHANGES.md
├── gallery.html
├── net_structure.md
└── README.md
```

## Содержимое файлов

### `.gitattributes`
```text
CHANGES.md        export-ignore
README.md         export-ignore
net_structure.md  export-ignore
.gitattributes    export-ignore
context.md        export-ignore
```

### `CHANGES.md`
```md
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

```

### `README.md`
```md
# Valinabali

Статический проект на HTML и CSS — страница галереи фотографий турагентства.

## Демо

[Репозиторий проекта](https://github.com/romiusricco/Valinabali.git)

## Быстрый старт

Откройте `gallery.html` через Live Server.

## Стек

- HTML5
- CSS3 (Grid, Flexbox, Custom Properties)
- Инлайн SVG (без спрайтов)

## Возможности

- Адаптивная шапка с гридом `1fr auto 1fr` и переносом пунктов меню.
- Галерея на CSS Grid с гибкой сеткой (`grid-row: span N`).
- Навигация по странам с инлайн-иконками флагов.
- Хлебные крошки и подвал в архивной разметке.
- Защита от переполнения длинным текстом (`overflow-wrap: break-word`).

## Структура проекта

```text
css/
├── blocks/
│   ├── breadcrumbs.css
│   ├── btn.css
│   ├── burger.css
│   ├── card.css
│   ├── footer.css
│   ├── gallery-nav.css
│   ├── gallery.css
│   ├── header.css
│   └── social.css
├── global/
│   ├── container.css
│   ├── fonts.css
│   ├── reboot.css
│   └── visually-hidden.css
└── style.css
fonts/
gallery.html
images/
├── abu-dabi.jpg
├── dubai.jpg
├── fanom_tailand.jpg
├── galata_stambul.jpg
├── night_stambul.jpg
├── nusa_penida.jpg
├── park_tailand.jpg
├── rice_bali.jpg
└── sunset_maldive.jpg

 Архитектура веток

| Ветка           | Назначение             |
| --------------- | ---------------------- |
| `main`          | эталон исходника       |
| `develop`       | рабочая ветка с фичами |
| `portfolio`     | витрина + GitHub Pages |
| `release/X.Y.Z` | ревью-версия без фичей |

## О доработке

Исходник находится в `base/original` (тег `original-source`).
Детали изменений — в [CHANGES.md](./CHANGES.md).
Сравнение: `compare/original-source...develop`.

## Лицензия

Лицензия не указана.

```

```

### `gallery.html`
```html
<!DOCTYPE html>
<html lang="ru">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <link rel="stylesheet" href="css/style.css">
  <title>Галерея фотографий - Valinabali</title>
</head>

<body>
  <!-- Шапка проекта -->
  <header class="header">
    <div class="container">
      <div class="header__top">
        <nav class="header__nav" aria-label="Основная навигация">
          <ul class="header__nav-list">
            <li>
              <a class="header__nav-link" href="#">О&nbsp;турагентстве</a>
            </li>
            <li>
              <a class="header__nav-link" href="#">Безопасность</a>
            </li>
            <li>
              <a class="header__nav-link" href="#" aria-current="page">Галерея</a>
            </li>
          </ul>
        </nav>
        <a class="header__logo-link" href="#" aria-label="Valinabali — на главную">
          <svg width="140" height="40" fill="none" aria-hidden="true">
            <path d="M139.568 14.27V26H136.984V14.27H139.568Z" fill="white" />
            <path
              d="M131.1 14.27V23.042C131.1 23.3253 131.179 23.5406 131.338 23.688C131.496 23.8353 131.723 23.909 132.018 23.909H136.115L136.234 25.864C135.429 25.9546 134.585 26.0056 133.701 26.017C132.828 26.0396 131.955 26.051 131.083 26.051C130.233 26.051 129.587 25.8243 129.145 25.371C128.714 24.9063 128.499 24.317 128.499 23.603V14.27H131.1Z"
              fill="white" />
            <path
              d="M123.716 14.27C123.932 14.27 124.119 14.3323 124.277 14.457C124.447 14.5816 124.561 14.746 124.617 14.95L128.017 26H125.365L122.968 17.381C122.923 17.1883 122.878 16.9956 122.832 16.803C122.787 16.599 122.747 16.4063 122.713 16.225H122.254C122.22 16.4063 122.181 16.599 122.135 16.803C122.101 16.9956 122.056 17.1883 121.999 17.381L119.602 26H116.933L120.35 14.95C120.407 14.746 120.515 14.5816 120.673 14.457C120.843 14.3323 121.036 14.27 121.251 14.27L123.716 14.27ZM125.518 20.951V22.906H119.432V20.951H125.518Z"
              fill="white" />
            <path
              d="M112.366 14.134C113.386 14.134 114.196 14.2246 114.797 14.406C115.409 14.576 115.851 14.882 116.123 15.324C116.395 15.766 116.531 16.3893 116.531 17.194C116.531 18.0326 116.367 18.673 116.038 19.115C115.721 19.5456 115.194 19.795 114.457 19.863V19.965C115.364 20.0443 115.998 20.3503 116.361 20.883C116.724 21.4043 116.905 22.1353 116.905 23.076C116.905 23.8806 116.763 24.504 116.48 24.946C116.208 25.388 115.777 25.6996 115.188 25.881C114.61 26.051 113.851 26.136 112.91 26.136C112.151 26.136 111.488 26.1303 110.921 26.119C110.366 26.119 109.85 26.1076 109.374 26.085C108.898 26.0623 108.411 26.034 107.912 26L108.167 24.198C108.439 24.2093 108.96 24.2206 109.731 24.232C110.513 24.2433 111.42 24.249 112.451 24.249C112.927 24.249 113.301 24.2036 113.573 24.113C113.845 24.0223 114.032 23.858 114.134 23.62C114.247 23.3706 114.304 23.0193 114.304 22.566C114.304 22.0786 114.247 21.7103 114.134 21.461C114.021 21.2003 113.822 21.019 113.539 20.917C113.267 20.815 112.887 20.7583 112.4 20.747H108.15V19.098H112.366C112.785 19.0866 113.114 19.0413 113.352 18.962C113.601 18.8826 113.777 18.7296 113.879 18.503C113.981 18.2763 114.032 17.959 114.032 17.551C114.032 17.1316 113.975 16.8143 113.862 16.599C113.76 16.3723 113.579 16.2193 113.318 16.14C113.057 16.0606 112.695 16.021 112.23 16.021C111.595 16.021 111.034 16.021 110.547 16.021C110.06 16.021 109.623 16.0266 109.238 16.038C108.853 16.038 108.496 16.0493 108.167 16.072L107.912 14.27C108.365 14.2246 108.802 14.1963 109.221 14.185C109.652 14.1623 110.116 14.151 110.615 14.151C111.114 14.1396 111.697 14.134 112.366 14.134ZM110.462 14.27V26H107.912V14.27H110.462Z"
              fill="white" />
            <path
              d="M103.096 14.27C103.311 14.27 103.498 14.3323 103.657 14.457C103.827 14.5816 103.94 14.746 103.997 14.95L107.397 26H104.745L102.348 17.381C102.302 17.1883 102.257 16.9956 102.212 16.803C102.166 16.599 102.127 16.4063 102.093 16.225H101.634C101.6 16.4063 101.56 16.599 101.515 16.803C101.481 16.9956 101.435 17.1883 101.379 17.381L98.9817 26H96.3127L99.7297 14.95C99.7864 14.746 99.8941 14.5816 100.053 14.457C100.223 14.3323 100.415 14.27 100.631 14.27L103.096 14.27ZM104.898 20.951V22.906H98.8117V20.951H104.898Z"
              fill="white" />
            <path
              d="M95.8252 14.27V25.065C95.8252 25.6883 95.5135 26 94.8902 26H93.4622C93.1789 26 92.9635 25.9376 92.8162 25.813C92.6689 25.677 92.5329 25.4786 92.4082 25.218L89.1612 19.064C89.0252 18.8033 88.8892 18.5143 88.7532 18.197C88.6285 17.8796 88.5209 17.5736 88.4302 17.279H88.2432C88.2772 17.585 88.3055 17.8966 88.3282 18.214C88.3509 18.52 88.3622 18.826 88.3622 19.132V26H85.8972V15.205C85.8972 14.5816 86.2145 14.27 86.8492 14.27H88.2602C88.5322 14.27 88.7362 14.338 88.8722 14.474C89.0195 14.5986 89.1612 14.7913 89.2972 15.052L92.4422 21.019C92.5782 21.2796 92.7199 21.5686 92.8672 21.886C93.0146 22.2033 93.1562 22.532 93.2922 22.872H93.4962C93.4622 22.532 93.4339 22.2033 93.4112 21.886C93.3999 21.5573 93.3942 21.2343 93.3942 20.917L93.3772 14.27H95.8252Z"
              fill="white" />
            <path d="M84.2144 14.27V26H81.6304V14.27H84.2144Z" fill="white" />
            <path
              d="M75.746 14.27V23.042C75.746 23.3253 75.8254 23.5406 75.984 23.688C76.1427 23.8353 76.3694 23.909 76.664 23.909H80.761L80.88 25.864C80.0754 25.9546 79.231 26.0056 78.347 26.017C77.4744 26.0396 76.6017 26.051 75.729 26.051C74.879 26.051 74.233 25.8243 73.791 25.371C73.3604 24.9063 73.145 24.317 73.145 23.603V14.27H75.746Z"
              fill="white" />
            <path
              d="M68.3626 14.27C68.5779 14.27 68.7649 14.3323 68.9236 14.457C69.0936 14.5816 69.2069 14.746 69.2636 14.95L72.6636 26H70.0116L67.6146 17.381C67.5693 17.1883 67.5239 16.9956 67.4786 16.803C67.4333 16.599 67.3936 16.4063 67.3596 16.225H66.9006C66.8666 16.4063 66.8269 16.599 66.7816 16.803C66.7476 16.9956 66.7023 17.1883 66.6456 17.381L64.2486 26H61.5796L64.9966 14.95C65.0533 14.746 65.1609 14.5816 65.3196 14.457C65.4896 14.3323 65.6823 14.27 65.8976 14.27L68.3626 14.27ZM70.1646 20.951V22.906H64.0786V20.951H70.1646Z"
              fill="white" />
            <path
              d="M62.7439 14.27L59.5479 25.286C59.4912 25.49 59.3779 25.66 59.2079 25.796C59.0492 25.932 58.8566 26 58.6299 26H56.2499C56.0119 26 55.8079 25.932 55.6379 25.796C55.4792 25.66 55.3772 25.49 55.3319 25.286L52.1189 14.27H54.8049L56.9469 22.736C56.9922 22.9513 57.0376 23.1723 57.0829 23.399C57.1396 23.6143 57.1849 23.8296 57.2189 24.045H57.6609C57.6949 23.8296 57.7346 23.6086 57.7799 23.382C57.8366 23.1553 57.8932 22.9343 57.9499 22.719L60.0749 14.27H62.7439Z"
              fill="white" />
            <g clip-path="url(#clip0_2539_11)">
              <rect width="40" height="40" fill="url(#paint0_linear_2539_110)" />
              <path
                d="M12.1923 20.0947C9.34323 20.1069 6.70322 20.6851 5.41602 21.088C5.41602 21.088 17.0925 23.0695 18.0638 31.1301C9.19089 18.3372 -0.487305 33.8089 -0.487305 33.8089C1.53054 33.2796 7.30863 31.7084 11.167 32.3712C13.8068 32.8247 16.3802 35.218 16.2691 35.1878C9.978 36.7356 -0.0164608 64.7344 1.68065 67.0082C3.19393 68.7469 4.70884 68.1538 6.22232 67.2717C6.97145 61.3379 12.8176 35.3034 19.9713 37.405C19.9724 37.4053 19.9734 37.4047 19.9744 37.405C20.5767 37.6112 21.1464 37.9728 21.1773 38.5253C21.2362 39.5778 20.5567 41.2979 20.7172 42.4926C21.0891 45.2649 21.632 46.2291 22.4214 47.1963C24.3068 46.1365 26.1108 42.3155 26.4839 40.3343C28.1733 41.0741 30.889 42.7875 33.1045 49.1512C34.2627 43.1879 32.5924 38.4841 27.1093 36.3955C29.4838 35.3692 39.819 40.5626 41.0805 43.4571C42.3079 38.2377 33.6262 31.8509 26.3983 32.1903C27.784 31.8287 29.3069 32.2512 30.756 31.1841C32.7005 29.7523 34.9682 28.5191 37.0813 27.1946C29.9747 24.1035 23.4165 25.6298 22.9547 28.8292C22.5919 21.7284 17.0814 20.0741 12.1922 20.0948L12.1923 20.0947Z"
                fill="white" />
            </g>
            <defs>
              <linearGradient id="paint0_linear_2539_110" x1="20" y1="0" x2="20" y2="40" gradientUnits="userSpaceOnUse">
                <stop offset="0" stop-color="#FAAD66" />
                <stop offset="0.844644" stop-color="#F849C7" />
              </linearGradient>
              <clipPath id="clip0_2539_11">
                <rect width="40" height="40" fill="white" />
              </clipPath>
            </defs>
          </svg>
        </a>
        <div class="header__actions">
          <a class="header__city-link" href="#">
            <svg class="header__city-icon" width="17" height="21" aria-hidden="true">
              <path
                d="M8.34753 0C6.13364 0 4.01043 0.879465 2.44497 2.44492C0.87951 4.01038 4.52991e-05 6.1336 4.52991e-05 8.34749C-0.00682457 10.4248 0.767922 12.4287 2.17039 13.9612L7.95103 20.6861C8.00001 20.7434 8.06081 20.7894 8.12926 20.8209C8.19771 20.8524 8.27217 20.8688 8.34753 20.8688C8.42289 20.8688 8.49736 20.8524 8.56581 20.8209C8.63426 20.7894 8.69506 20.7434 8.74404 20.6861L14.5247 13.9612C15.9271 12.4287 16.7019 10.4248 16.695 8.34749C16.695 6.1336 15.8156 4.01038 14.2501 2.44492C12.6846 0.879465 10.5614 0 8.34753 0ZM13.7317 13.2829L8.34753 19.5488L2.9634 13.2882C2.00548 12.2432 1.37235 10.942 1.14122 9.54341C0.910088 8.14478 1.09095 6.70912 1.66176 5.41152C2.23256 4.11392 3.16863 3.01047 4.3558 2.23574C5.54297 1.46101 6.92994 1.04849 8.34753 1.04849C9.76513 1.04849 11.1521 1.46101 12.3393 2.23574C13.5264 3.01047 14.4625 4.11392 15.0333 5.41152C15.6041 6.70912 15.785 8.14478 15.5539 9.54341C15.3227 10.942 14.6896 12.2432 13.7317 13.2882V13.2829Z"
                fill="white" />
              <path
                d="M8.34758 4.69543C7.62528 4.69543 6.9192 4.90962 6.31863 5.31091C5.71805 5.7122 5.24997 6.28257 4.97355 6.94989C4.69714 7.61721 4.62482 8.35151 4.76573 9.05994C4.90665 9.76836 5.25447 10.4191 5.76521 10.9298C6.27596 11.4406 6.92669 11.7884 7.63511 11.9293C8.34353 12.0702 9.07783 11.9979 9.74515 11.7215C10.4125 11.4451 10.9828 10.977 11.3841 10.3764C11.7854 9.77585 11.9996 9.06976 11.9996 8.34746C11.9996 7.37888 11.6148 6.44998 10.93 5.76509C10.2451 5.0802 9.31616 4.69543 8.34758 4.69543ZM8.34758 10.956C7.83165 10.956 7.32731 10.8031 6.89833 10.5164C6.46935 10.2298 6.135 9.82238 5.93756 9.34572C5.74012 8.86907 5.68846 8.34457 5.78912 7.83855C5.88977 7.33253 6.13821 6.86773 6.50303 6.50291C6.86785 6.13809 7.33266 5.88965 7.83867 5.78899C8.34469 5.68834 8.86919 5.74 9.34585 5.93744C9.82251 6.13488 10.2299 6.46923 10.5165 6.89821C10.8032 7.32719 10.9562 7.83153 10.9562 8.34746C10.9562 9.0393 10.6813 9.70281 10.1921 10.192C9.70293 10.6812 9.03943 10.956 8.34758 10.956Z"
                fill="white" />
            </svg>
            <span class="header__city-text">Вылет из&nbsp;<span class="header__city-point">Новосибирска</span></span>
          </a>
          <button class="header__favorite-btn" type="button" aria-label="Избранное">
            <svg width="22" height="20" aria-hidden="true">
              <path
                d="M11 20C10.6868 20 10.3848 19.8841 10.1495 19.6734C9.26077 18.8794 8.40392 18.1331 7.64793 17.4749L7.64407 17.4714C5.42766 15.5415 3.5137 13.8747 2.18201 12.2329C0.693375 10.3974 0 8.65708 0 6.75591C0 4.90876 0.619858 3.20464 1.74527 1.95726C2.88411 0.695126 4.44676 0 6.14587 0C7.4158 0 8.57881 0.410249 9.60251 1.21926C10.1191 1.62762 10.5874 2.1274 11 2.71036C11.4127 2.1274 11.8809 1.62762 12.3977 1.21926C13.4214 0.410249 14.5844 0 15.8543 0C17.5532 0 19.1161 0.695126 20.2549 1.95726C21.3803 3.20464 22 4.90876 22 6.75591C22 8.65708 21.3068 10.3974 19.8182 12.2327C18.4865 13.8747 16.5727 15.5413 14.3566 17.4711C13.5993 18.1304 12.7411 18.8778 11.8503 19.6738C11.6152 19.8841 11.313 20 11 20ZM6.14587 1.31685C4.81099 1.31685 3.5847 1.86121 2.6926 2.84979C1.78723 3.85329 1.28856 5.24046 1.28856 6.75591C1.28856 8.35489 1.87015 9.78493 3.17415 11.3927C4.43451 12.9467 6.30919 14.5791 8.47978 16.4693L8.48381 16.4727C9.24265 17.1336 10.1029 17.8827 10.9982 18.6826C11.8988 17.8812 12.7604 17.1308 13.5207 16.469C15.6911 14.5788 17.5657 12.9467 18.826 11.3927C20.1299 9.78493 20.7114 8.35489 20.7114 6.75591C20.7114 5.24046 20.2128 3.85329 19.3074 2.84979C18.4155 1.86121 17.189 1.31685 15.8543 1.31685C14.8764 1.31685 13.9786 1.63448 13.1859 2.26083C12.4794 2.81926 11.9873 3.52519 11.6987 4.01914C11.5504 4.27315 11.2892 4.42476 11 4.42476C10.7108 4.42476 10.4496 4.27315 10.3013 4.01914C10.0129 3.52519 9.52077 2.81926 8.81413 2.26083C8.02139 1.63448 7.12358 1.31685 6.14587 1.31685Z"
                fill="white" />
            </svg>
          </button>
          <button class="burger" type="button" aria-label="Открыть меню">
            <span class="burger__line"></span>
            <span class="burger__line"></span>
          </button>
        </div>
      </div>
      <nav class="header__menu" aria-label="Категории отдыха">
        <ul class="header__menu-list">
          <li><a class="header__menu-link" href="#">Пляжный отдых</a></li>
          <li><a class="header__menu-link" href="#">Отдых с&nbsp;детьми</a></li>
          <li><a class="header__menu-link" href="#">Свадебное путешествие</a></li>
          <li><a class="header__menu-link" href="#">Спокойный отдых</a></li>
          <li><a class="header__menu-link" href="#">Экскурсионные туры</a></li>
          <li><a class="header__menu-link" href="#">На&nbsp;берегу океана</a></li>
          <li><a class="header__menu-link" href="#">Отдых в&nbsp;первый раз</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <div class="breadcrumbs">
      <div class="container">
        <ul class="breadcrumbs__list">
          <li>
            <a class="breadcrumbs__link" href="#" aria-label="Ссылка на главную страницу">Главная</a>
          </li>
          <li>
            <span class="breadcrumbs__link breadcrumbs__link--active">Галерея</span>
          </li>
        </ul>
      </div>
    </div>

    <!-- Галерея фотографий -->
    <section class="gallery">
      <div class="container">
        <h1 class="visually-hidden">Галерея фотографий направлений</h1>
        <div class="gallery__content">
          <div>
            <div class="gallery__grid">
              <figure class="gallery-card gallery-card--pos-1">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/galata_stambul.jpg" width="500" height="300"
                    alt="Галатская башня над кварталами Стамбула">
                </a>
                <figcaption class="gallery-card__caption">Галата, Стамбул</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-2">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/rice_bali.jpg" width="365" height="300"
                    alt="Зелёные рисовые террасы среди пальм">
                </a>
                <figcaption class="gallery-card__caption">Рисовые террасы, Тегалаланг, Бали</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-3">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/night_stambul.jpg" width="365" height="410"
                    alt="Ночная подсветка мечети и&nbsp;огни на&nbsp;воде Босфора">
                </a>
                <figcaption class="gallery-card__caption">Волшебные арабские ночи в&nbsp;Стамбуле</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-4">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/nusa_penida.jpg" width="240" height="240"
                    alt="Бирюзовая вода и&nbsp;скалы у&nbsp;пляжа">
                </a>
                <figcaption class="gallery-card__caption">Пляж и&nbsp;скалы в&nbsp;Нуса Пенида</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-5">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/sunset_maldive.jpg" width="240" height="240"
                    alt="Пальмы на&nbsp;фоне розового закатного неба">
                </a>
                <figcaption class="gallery-card__caption">Закат, Мальдивы</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-6">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/abu-dabi.jpg" width="500" height="300"
                    alt="Белоснежная мечеть с&nbsp;золотой подсветкой арок">
                </a>
                <figcaption class="gallery-card__caption">Архитектура, Абу-Даби</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-7">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/dubai.jpg" width="365" height="490"
                    alt="Вид сверху на&nbsp;отель-парус и&nbsp;искусственные острова">
                </a>
                <figcaption class="gallery-card__caption">Дубай</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-8">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/fanom_tailand.jpg" width="240" height="320"
                    alt="Обезьяна среди стеблей бамбука">
                </a>
                <figcaption class="gallery-card__caption">Район Фаном, Сураттхани, Таиланд</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-9">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/park_tailand.jpg" width="240" height="320"
                    alt="Лодка на&nbsp;изумрудном озере среди карстовых скал">
                </a>
                <figcaption class="gallery-card__caption">Национальный парк Као&nbsp;Сок, Таиланд</figcaption>
              </figure>
            </div>
            <button class="btn btn--outline gallery__show-more" type="button">Показать ещё</button>
          </div>

          <nav class="gallery-nav" aria-labelledby="gallery-nav-title">
            <ul class="gallery-nav__list">
              <li>
                <a class="gallery-nav__link gallery-nav__link--active" href="#" aria-current="true">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 11 17" aria-hidden="true">
                    <path
                      d="M7.91665 4.3L1.25 1.41667V0.625C1.25 0.283333 0.966667 0 0.625 0C0.283333 0 0 0.283333 0 0.625V16.0417C0 16.3833 0.283333 16.6667 0.625 16.6667C0.966667 16.6667 1.25 16.3833 1.25 16.0417V12.7417L8.09998 9.35833C8.09998 9.35833 8.09998 9.35833 8.10832 9.35833C9.49165 8.64167 10.2333 7.71667 10.1916 6.74167C10.15 5.76667 9.34165 4.9 7.91665 4.3Z"
                      fill="#9E5FC4" />
                  </svg>
                  Все
                </a>
              </li>
              <li>
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" aria-hidden="true">
                    <mask id="mask0_2616_211" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_211)">
                      <path
                        d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_211" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_211)">
                        <path d="M0 5.71429H8.57143V0H0V5.71429Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#083D7A" />
                        <path d="M11.4285 14.2857H19.9999V8.57141H11.4285V14.2857Z" fill-rule="evenodd"
                          clip-rule="evenodd" fill="#083D7A" />
                        <path d="M0 14.2857H8.57143V8.57141H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#DF1E35" />
                        <path d="M11.4285 5.71429H19.9999V0H11.4285V5.71429Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#DF1E35" />
                        <mask id="mask2_2616_211" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="8" y="6"
                          width="4" height="3">
                          <path
                            d="M8.98993 6.13269C8.43207 6.69058 8.43207 7.59513 8.98993 8.15298C9.54785 8.71091 10.4524 8.71091 11.0103 8.15298C11.5681 7.59513 11.5681 6.69058 11.0103 6.13269"
                            fill-rule="evenodd" clip-rule="evenodd" fill="white" />
                        </mask>
                        <g mask="url(#mask2_2616_211)">
                          <path
                            d="M8.65311 5.79596C7.90925 6.53982 7.90925 7.74583 8.65311 8.48969L9.32654 7.81626C8.95461 7.44433 8.95461 6.84132 9.32654 6.4694L8.65311 5.79596ZM8.65311 8.48969C9.39696 9.23355 10.603 9.23355 11.3469 8.48969L10.6735 7.81626C10.3015 8.18819 9.69847 8.18819 9.32654 7.81626L8.65311 8.48969ZM11.3469 8.48969C12.0908 7.74583 12.0908 6.53982 11.3469 5.79596L10.6735 6.4694C11.0454 6.84132 11.0454 7.44433 10.6735 7.81626L11.3469 8.48969Z"
                            fill="#0F6D1A" />
                        </g>
                        <path
                          d="M10.0001 7.61909C10.2631 7.61909 10.4763 7.40587 10.4763 7.14287C10.4763 6.87989 10.2631 6.66669 10.0001 6.66669C9.73714 6.66669 9.52393 6.87989 9.52393 7.14287C9.52393 7.40587 9.73714 7.61909 10.0001 7.61909Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="#042F60" />
                      </g>
                    </g>
                  </svg>
                  Доминикана
                </a>
              </li>
              <li>
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" aria-hidden="true">
                    <mask id="mask0_2616_232" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_232)">
                      <path
                        d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_232" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_232)">
                        <path d="M19.9999 0H13.3333V14.2857H19.9999V0Z" fill="#E43D4C" />
                        <path d="M0 14.2857H6.66666V0H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#1BB65D" />
                      </g>
                    </g>
                  </svg>
                  Италия
                </a>
              </li>
              <li>
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_194" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_194)">
                      <path
                        d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_194" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_194)">
                        <path d="M0 2.85714H20V0H0V2.85714Z" fill-rule="evenodd" clip-rule="evenodd" fill="#0B389F" />
                        <path d="M0 8.57144H20V5.71429H0V8.57144Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#0B389F" />
                        <path d="M0 14.2857H20V11.4286H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#0B389F" />
                        <path d="M0 0L9.52379 7.14286L0 14.2857V0Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#E12A43" />
                        <path
                          d="M3.33326 7.87336L2.21367 8.68386L2.63852 7.36857L1.52173 6.55425L2.90389 6.55188L3.33326 5.2381L3.76264 6.55188L5.1448 6.55425L4.028 7.36857L4.45285 8.68386L3.33326 7.87336Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="white" />
                      </g>
                    </g>
                  </svg>
                  Куба
                </a>
              </li>
              <li>
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_247" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_247)">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                      <mask id="mask1_2616_247" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="0" y="0"
                        width="20" height="15">
                        <path
                          d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                          fill="white" />
                      </mask>
                      <g mask="url(#mask1_2616_247)">
                        <path
                          d="M20 0H9.52379V0.952379H20V0ZM20 1.90476H9.52379V2.85714H20V1.90476ZM9.52379 3.80952H20V4.76191H9.52379V3.80952ZM20 5.71429H9.52379V6.66666H20V5.71429ZM0 7.61907H20V8.57143H0V7.61907ZM20 9.52379H0V10.4762H20V9.52379ZM0 11.4286H20V12.3809H0V11.4286ZM20 13.3334H0V14.2857H20V13.3334Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="#E1244A" />
                        <path d="M11.4286 0H0V7.61907H11.4286V0Z" fill="#0C3F8E" />
                        <path
                          d="M4.76193 6.66668C5.43701 6.66668 6.0574 6.43256 6.54634 6.04107C6.28733 6.13768 6.00699 6.19049 5.71431 6.19049C4.39934 6.19049 3.33336 5.1245 3.33336 3.80954C3.33336 2.49457 4.39934 1.42859 5.71431 1.42859C6.00699 1.42859 6.28733 1.48139 6.54634 1.57801C6.0574 1.18652 5.43701 0.952393 4.76193 0.952393C3.18397 0.952393 1.90479 2.23158 1.90479 3.80954C1.90479 5.38749 3.18397 6.66668 4.76193 6.66668ZM6.79262 5.52567L7.6191 4.59049L8.44553 5.52567L8.22967 4.29646L9.4761 4.23339L8.38046 3.63576L9.10824 2.62194L7.95788 3.10592L7.6191 1.90478L7.28024 3.10592L6.12986 2.62194L6.8577 3.63576L5.76206 4.23339L7.00849 4.29646L6.79262 5.52567Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="#FFD34F" />
                      </g>
                    </g>
                  </svg>
                  Малайзия
                </a>
              </li>
              <li>
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_302" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_302)">
                      <path
                        d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_302" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_302)">
                        <path d="M0 2.85714H20V0H0V2.85714Z" fill-rule="evenodd" clip-rule="evenodd" fill="#F12532" />
                        <path d="M0 14.2857H20V11.4286H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#F12532" />
                        <path d="M0 9.52378H20V4.7619H0V9.52378Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#322B6C" />
                      </g>
                    </g>
                  </svg>
                  Таиланд
                </a>
              </li>
              <li>
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_287" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_287)">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                      <mask id="mask1_2616_287" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="0" y="0"
                        width="20" height="15">
                        <path
                          d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                          fill="white" />
                      </mask>
                      <g mask="url(#mask1_2616_287)">
                        <path d="M20 0H0V14.2857H20V0Z" fill="#E92434" />
                        <path
                          d="M13.5863 7.69171L12.7114 8.75236L12.7711 7.37871L11.4919 6.87445L12.8167 6.50664L12.9011 5.13428L13.6603 6.28062L14.9915 5.93673L14.1359 7.01301L14.8744 8.17286L13.5863 7.69171Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="white" />
                        <path
                          d="M12.4305 9.77415C11.6463 10.781 10.4225 11.4286 9.04743 11.4286C6.6805 11.4286 4.76172 9.50979 4.76172 7.14286C4.76172 4.77593 6.6805 2.85715 9.04743 2.85715C10.4225 2.85715 11.6463 3.50471 12.4305 4.51151C11.8253 4.07157 11.0644 3.80951 10.2378 3.80951C8.26536 3.80951 6.66637 5.3019 6.66637 7.14285C6.66637 8.98379 8.26536 10.4761 10.2378 10.4761C11.0644 10.4761 11.8254 10.2141 12.4305 9.77415Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="white" />
                      </g>
                    </g>
                  </svg>
                  Турция
                </a>
              </li>
              <li>
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_273" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_273)">
                      <path
                        d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_273" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_273)">
                        <path d="M0 9.52378H20V4.7619H0V9.52378Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#0C47B7" />
                        <path d="M0 14.2857H20V9.52377H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#E53B35" />
                      </g>
                    </g>
                  </svg>
                  Россия
                </a>
              </li>
              <li>
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_262" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_262)">
                      <path d="M20 0H0V14.2857H20V0Z" fill="url(#paint0_linear_2616_262)" />
                      <path d="M19.9999 0H9.52368V14.2857H19.9999V0Z" fill="url(#paint1_linear_2616_262)" />
                      <path d="M6.66666 0H0V14.2857H6.66666V0Z" fill="url(#paint2_linear_2616_262)" />
                      <path d="M13.3334 0H6.66675V14.2857H13.3334V0Z" fill="url(#paint3_linear_2616_262)" />
                    </g>
                    <defs>
                      <linearGradient id="paint0_linear_2616_262" x1="10" y1="0" x2="10" y2="14.2857"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="white" />
                        <stop offset="1" stop-color="#F0F0F0" />
                      </linearGradient>
                      <linearGradient id="paint1_linear_2616_262" x1="14.7618" y1="0" x2="14.7618" y2="14.2857"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="#F44653" />
                        <stop offset="1" stop-color="#EE2A39" />
                      </linearGradient>
                      <linearGradient id="paint2_linear_2616_262" x1="3.33334" y1="0" x2="3.33334" y2="14.2857"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="#1035BB" />
                        <stop offset="1" stop-color="#042396" />
                      </linearGradient>
                      <linearGradient id="paint3_linear_2616_262" x1="10.0001" y1="0" x2="10.0001" y2="14.2857"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="white" />
                        <stop offset="1" stop-color="#F0F0F0" />
                      </linearGradient>
                    </defs>
                  </svg>
                  Франция
                </a>
              </li>
              <li>
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_316" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_316)">
                      <path
                        d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_316" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_316)">
                        <path
                          d="M9.99983 11.4285C12.3668 11.4285 14.2855 9.50976 14.2855 7.14283C14.2855 4.77589 12.3668 2.85712 9.99983 2.85712C7.6329 2.85712 5.71411 4.77589 5.71411 7.14283C5.71411 9.50976 7.6329 11.4285 9.99983 11.4285Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="url(#paint0_linear_2616_316)" />
                      </g>
                    </g>
                    <defs>
                      <linearGradient id="paint0_linear_2616_316" x1="5.71411" y1="2.85712" x2="5.71411" y2="11.4285"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="#D81441" />
                        <stop offset="1" stop-color="#BB0831" />
                      </linearGradient>
                    </defs>
                  </svg>
                  Япония
                </a>
              </li>
            </ul>
            <button class="btn btn--primary" type="button">Подобрать туры</button>
          </nav>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container">
      <div class="footer__content">
        <a href="#" aria-label="Ссылка на главную">
          <svg width="140" height="40" fill="none" aria-hidden="true">
            <path d="M139.568 14.27V26H136.984V14.27H139.568Z" fill="white" />
            <path
              d="M131.1 14.27V23.042C131.1 23.3253 131.179 23.5406 131.338 23.688C131.496 23.8353 131.723 23.909 132.018 23.909H136.115L136.234 25.864C135.429 25.9546 134.585 26.0056 133.701 26.017C132.828 26.0396 131.955 26.051 131.083 26.051C130.233 26.051 129.587 25.8243 129.145 25.371C128.714 24.9063 128.499 24.317 128.499 23.603V14.27H131.1Z"
              fill="white" />
            <path
              d="M123.716 14.27C123.932 14.27 124.119 14.3323 124.277 14.457C124.447 14.5816 124.561 14.746 124.617 14.95L128.017 26H125.365L122.968 17.381C122.923 17.1883 122.878 16.9956 122.832 16.803C122.787 16.599 122.747 16.4063 122.713 16.225H122.254C122.22 16.4063 122.181 16.599 122.135 16.803C122.101 16.9956 122.056 17.1883 121.999 17.381L119.602 26H116.933L120.35 14.95C120.407 14.746 120.515 14.5816 120.673 14.457C120.843 14.3323 121.036 14.27 121.251 14.27L123.716 14.27ZM125.518 20.951V22.906H119.432V20.951H125.518Z"
              fill="white" />
            <path
              d="M112.366 14.134C113.386 14.134 114.196 14.2246 114.797 14.406C115.409 14.576 115.851 14.882 116.123 15.324C116.395 15.766 116.531 16.3893 116.531 17.194C116.531 18.0326 116.367 18.673 116.038 19.115C115.721 19.5456 115.194 19.795 114.457 19.863V19.965C115.364 20.0443 115.998 20.3503 116.361 20.883C116.724 21.4043 116.905 22.1353 116.905 23.076C116.905 23.8806 116.763 24.504 116.48 24.946C116.208 25.388 115.777 25.6996 115.188 25.881C114.61 26.051 113.851 26.136 112.91 26.136C112.151 26.136 111.488 26.1303 110.921 26.119C110.366 26.119 109.85 26.1076 109.374 26.085C108.898 26.0623 108.411 26.034 107.912 26L108.167 24.198C108.439 24.2093 108.96 24.2206 109.731 24.232C110.513 24.2433 111.42 24.249 112.451 24.249C112.927 24.249 113.301 24.2036 113.573 24.113C113.845 24.0223 114.032 23.858 114.134 23.62C114.247 23.3706 114.304 23.0193 114.304 22.566C114.304 22.0786 114.247 21.7103 114.134 21.461C114.021 21.2003 113.822 21.019 113.539 20.917C113.267 20.815 112.887 20.7583 112.4 20.747H108.15V19.098H112.366C112.785 19.0866 113.114 19.0413 113.352 18.962C113.601 18.8826 113.777 18.7296 113.879 18.503C113.981 18.2763 114.032 17.959 114.032 17.551C114.032 17.1316 113.975 16.8143 113.862 16.599C113.76 16.3723 113.579 16.2193 113.318 16.14C113.057 16.0606 112.695 16.021 112.23 16.021C111.595 16.021 111.034 16.021 110.547 16.021C110.06 16.021 109.623 16.0266 109.238 16.038C108.853 16.038 108.496 16.0493 108.167 16.072L107.912 14.27C108.365 14.2246 108.802 14.1963 109.221 14.185C109.652 14.1623 110.116 14.151 110.615 14.151C111.114 14.1396 111.697 14.134 112.366 14.134ZM110.462 14.27V26H107.912V14.27H110.462Z"
              fill="white" />
            <path
              d="M103.096 14.27C103.311 14.27 103.498 14.3323 103.657 14.457C103.827 14.5816 103.94 14.746 103.997 14.95L107.397 26H104.745L102.348 17.381C102.302 17.1883 102.257 16.9956 102.212 16.803C102.166 16.599 102.127 16.4063 102.093 16.225H101.634C101.6 16.4063 101.56 16.599 101.515 16.803C101.481 16.9956 101.435 17.1883 101.379 17.381L98.9817 26H96.3127L99.7297 14.95C99.7864 14.746 99.8941 14.5816 100.053 14.457C100.223 14.3323 100.415 14.27 100.631 14.27L103.096 14.27ZM104.898 20.951V22.906H98.8117V20.951H104.898Z"
              fill="white" />
            <path
              d="M95.8252 14.27V25.065C95.8252 25.6883 95.5135 26 94.8902 26H93.4622C93.1789 26 92.9635 25.9376 92.8162 25.813C92.6689 25.677 92.5329 25.4786 92.4082 25.218L89.1612 19.064C89.0252 18.8033 88.8892 18.5143 88.7532 18.197C88.6285 17.8796 88.5209 17.5736 88.4302 17.279H88.2432C88.2772 17.585 88.3055 17.8966 88.3282 18.214C88.3509 18.52 88.3622 18.826 88.3622 19.132V26H85.8972V15.205C85.8972 14.5816 86.2145 14.27 86.8492 14.27H88.2602C88.5322 14.27 88.7362 14.338 88.8722 14.474C89.0195 14.5986 89.1612 14.7913 89.2972 15.052L92.4422 21.019C92.5782 21.2796 92.7199 21.5686 92.8672 21.886C93.0146 22.2033 93.1562 22.532 93.2922 22.872H93.4962C93.4622 22.532 93.4339 22.2033 93.4112 21.886C93.3999 21.5573 93.3942 21.2343 93.3942 20.917L93.3772 14.27H95.8252Z"
              fill="white" />
            <path d="M84.2144 14.27V26H81.6304V14.27H84.2144Z" fill="white" />
            <path
              d="M75.746 14.27V23.042C75.746 23.3253 75.8254 23.5406 75.984 23.688C76.1427 23.8353 76.3694 23.909 76.664 23.909H80.761L80.88 25.864C80.0754 25.9546 79.231 26.0056 78.347 26.017C77.4744 26.0396 76.6017 26.051 75.729 26.051C74.879 26.051 74.233 25.8243 73.791 25.371C73.3604 24.9063 73.145 24.317 73.145 23.603V14.27H75.746Z"
              fill="white" />
            <path
              d="M68.3626 14.27C68.5779 14.27 68.7649 14.3323 68.9236 14.457C69.0936 14.5816 69.2069 14.746 69.2636 14.95L72.6636 26H70.0116L67.6146 17.381C67.5693 17.1883 67.5239 16.9956 67.4786 16.803C67.4333 16.599 67.3936 16.4063 67.3596 16.225H66.9006C66.8666 16.4063 66.8269 16.599 66.7816 16.803C66.7476 16.9956 66.7023 17.1883 66.6456 17.381L64.2486 26H61.5796L64.9966 14.95C65.0533 14.746 65.1609 14.5816 65.3196 14.457C65.4896 14.3323 65.6823 14.27 65.8976 14.27L68.3626 14.27ZM70.1646 20.951V22.906H64.0786V20.951H70.1646Z"
              fill="white" />
            <path
              d="M62.7439 14.27L59.5479 25.286C59.4912 25.49 59.3779 25.66 59.2079 25.796C59.0492 25.932 58.8566 26 58.6299 26H56.2499C56.0119 26 55.8079 25.932 55.6379 25.796C55.4792 25.66 55.3772 25.49 55.3319 25.286L52.1189 14.27H54.8049L56.9469 22.736C56.9922 22.9513 57.0376 23.1723 57.0829 23.399C57.1396 23.6143 57.1849 23.8296 57.2189 24.045H57.6609C57.6949 23.8296 57.7346 23.6086 57.7799 23.382C57.8366 23.1553 57.8932 22.9343 57.9499 22.719L60.0749 14.27H62.7439Z"
              fill="white" />
            <g clip-path="url(#clip0_2539_11_footer)">
              <rect width="40" height="40" fill="url(#paint0_linear_2539_110_footer)" />
              <path
                d="M12.1923 20.0947C9.34323 20.1069 6.70322 20.6851 5.41602 21.088C5.41602 21.088 17.0925 23.0695 18.0638 31.1301C9.19089 18.3372 -0.487305 33.8089 -0.487305 33.8089C1.53054 33.2796 7.30863 31.7084 11.167 32.3712C13.8068 32.8247 16.3802 35.218 16.2691 35.1878C9.978 36.7356 -0.0164608 64.7344 1.68065 67.0082C3.19393 68.7469 4.70884 68.1538 6.22232 67.2717C6.97145 61.3379 12.8176 35.3034 19.9713 37.405C19.9724 37.4053 19.9734 37.4047 19.9744 37.405C20.5767 37.6112 21.1464 37.9728 21.1773 38.5253C21.2362 39.5778 20.5567 41.2979 20.7172 42.4926C21.0891 45.2649 21.632 46.2291 22.4214 47.1963C24.3068 46.1365 26.1108 42.3155 26.4839 40.3343C28.1733 41.0741 30.889 42.7875 33.1045 49.1512C34.2627 43.1879 32.5924 38.4841 27.1093 36.3955C29.4838 35.3692 39.819 40.5626 41.0805 43.4571C42.3079 38.2377 33.6262 31.8509 26.3983 32.1903C27.784 31.8287 29.3069 32.2512 30.756 31.1841C32.7005 29.7523 34.9682 28.5191 37.0813 27.1946C29.9747 24.1035 23.4165 25.6298 22.9547 28.8292C22.5919 21.7284 17.0814 20.0741 12.1922 20.0948L12.1923 20.0947Z"
                fill="white" />
            </g>
            <defs>
              <linearGradient id="paint0_linear_2539_110_footer" x1="20" y1="0" x2="20" y2="40"
                gradientUnits="userSpaceOnUse">
                <stop offset="0" stop-color="#FAAD66" />
                <stop offset="0.844644" stop-color="#F849C7" />
              </linearGradient>
              <clipPath id="clip0_2539_11_footer">
                <rect width="40" height="40" fill="white" />
              </clipPath>
            </defs>
          </svg>
        </a>
        <div class="footer__info">
          <a class="footer__info-tel" href="tel:8800000000">8 800 000-00-00</a>
          <p class="footer__info-description">ежедневно с&nbsp;10:00 до&nbsp;21:00</p>
        </div>
        <ul class="social">
          <li>
            <a class="social__link" href="#" aria-label="Ссылка на youtube">
              <svg width="20" height="20" fill="none" aria-hidden="true">
                <path
                  d="M18.9906 5.49952C18.7745 4.69629 18.1412 4.06315 17.3381 3.84686C15.8708 3.44531 10.0018 3.44531 10.0018 3.44531C10.0018 3.44531 4.13284 3.44531 2.66557 3.83155C1.87793 4.0477 1.2292 4.69643 1.01305 5.49952C0.626953 6.96664 0.626953 10.0093 0.626953 10.0093C0.626953 10.0093 0.626953 13.0673 1.01305 14.5191C1.22934 15.3222 1.86248 15.9555 2.66571 16.1718C4.14829 16.5733 10.0019 16.5733 10.0019 16.5733C10.0019 16.5733 15.8708 16.5733 17.3381 16.1871C18.1413 15.971 18.7745 15.3377 18.9908 14.5346C19.3769 13.0673 19.3769 10.0248 19.3769 10.0248C19.3769 10.0248 19.3923 6.96664 18.9906 5.49952Z"
                  fill="#9E5FC4" />
                <path d="M8.13477 12.82L13.0152 10.0091L8.13477 7.19812V12.82Z" fill="white" />
              </svg>
            </a>
          </li>
          <li>
            <a class="social__link" href="#" aria-label="Ссылка на вконтакте">
              <svg width="20" height="20" aria-hidden="true">
                <path fill-rule="evenodd" clip-rule="evenodd"
                  d="M18.7447 4.95695C18.8722 4.50164 18.7447 4.16699 18.1382 4.16699H16.1325C15.6225 4.16699 15.3875 4.45605 15.26 4.77489C15.26 4.77489 14.24 7.43872 12.795 9.16908C12.3276 9.66997 12.1151 9.82916 11.8601 9.82916C11.7326 9.82916 11.5481 9.66998 11.5481 9.21467V4.95695C11.5481 4.41046 11.4001 4.16699 10.975 4.16699H7.82325C7.50463 4.16699 7.31295 4.42059 7.31295 4.66098C7.31295 5.17908 8.03528 5.29851 8.10977 6.75561V9.9205C8.10977 10.6144 7.99287 10.7402 7.73786 10.7402C7.05794 10.7402 5.40411 8.06427 4.42305 5.00254C4.23079 4.40739 4.03796 4.16699 3.52537 4.16699H1.51969C0.946641 4.16699 0.832031 4.45605 0.832031 4.77489C0.832031 5.3441 1.5121 8.16743 3.99814 11.9014C5.65568 14.4512 7.99058 15.8337 10.1154 15.8337C11.3905 15.8337 11.5481 15.5266 11.5481 14.9978V13.0705C11.5481 12.4565 11.6688 12.334 12.0724 12.334C12.3701 12.334 12.88 12.4933 14.0701 13.7228C15.4299 15.1797 15.654 15.8337 16.419 15.8337H18.4247C18.9977 15.8337 19.2843 15.5266 19.1189 14.9207C18.9381 14.3168 18.2889 13.4409 17.4273 12.4023C16.9598 11.8102 16.2586 11.1727 16.0462 10.854C15.7487 10.4441 15.8336 10.2621 16.0462 9.89794C16.0462 9.89794 18.4897 6.20943 18.7447 4.9571V4.95695Z"
                  fill="#9E5FC4" />
              </svg>
            </a>
          </li>
        </ul>
      </div>
    </div>
  </footer>
</body>

</html>
```

### `net_structure.md`
```md
## Механика сетки

Строка `10px` — это **не ряд макета, а линейка**. `row-gap: 0`, поэтому зазор между карточками живёт внутри её собственной ячейки. Высокие карточки могут пересекаться по строкам с соседями из других столбцов.

### Формула

span = (высота_картинки + 40) / 10

где `40 = 10 (margin-bottom ссылки) + 15 (line-height подписи) + 15 (зазор до следующей карточки)`

| Картинка | Блок | Span |
| -------- | ---- | ---- |
| 300      | 340  | 34   |
| 410      | 450  | 45   |
| 240      | 280  | 28   |
| 490      | 530  | 53   |
| 320      | 360  | 36   |

## Колонки

Контейнер `1160 − 40 = 1120`. Галерея `1120 − 215 − 20 = 885`.
7 колонок: `(885 − 6×20) / 7 = 109.286px`

| Span      | Расчёт | Макет | Δ   |
| --------- | ------ | ----- | --- |
| 2 колонки | 238.6  | 240   | 1.4 |
| 3 колонки | 367.9  | 365   | 2.9 |
| 4 колонки | 497.1  | 500   | 2.9 |

Старты колонок: `0 · 129.3 · 258.6 · 387.9 · 517.1 · 646.4 · 775.7`

## Карточки

Линия строки `N` = `y = (N−1) × 10`.

| №   | Фото          | column | row    | y-диапазон | Макет top    |
| --- | ------------- | ------ | ------ | ---------- | ------------ |
| 1   | Галата        | 1/5    | 1/35   | 0–340      | 183 → 0 ✓    |
| 2   | Рисовые       | 5/8    | 1/35   | 0–340      | 183 → 0 ✓    |
| 3   | Ночи Стамбула | 1/4    | 35/80  | 340–790    | 523 → 340 ✓  |
| 4   | Нуса Пенида   | 4/6    | 35/63  | 340–620    | 523 → 340 ✓  |
| 5   | Закат         | 6/8    | 35/63  | 340–620    | 523 → 340 ✓  |
| 6   | Абу-Даби      | 4/8    | 63/97  | 620–960    | 803 → 620 ✓  |
| 7   | Дубай         | 1/4    | 80/133 | 790–1320   | 973 → 790 ✓  |
| 8   | Фаном         | 4/6    | 97/133 | 960–1320   | 1143 → 960 ✓ |
| 9   | Као Сок       | 6/8    | 97/133 | 960–1320   | 1143 → 960 ✓ |

## Почему пересечения законны

- Стамбул: строки **35–80**, колонки **1–3**
- Абу-Даби: строки **63–97**, колонки **4–7**

Строки накладываются (63–80), колонки — нет. Grid разрешает это без конфликта.

Итого сетка: `132 строки × 10 = 1320px`, видимый контент заканчивается на `1305`.

Проверка кнопки: `1320 + 28 = 1348` от верха галереи → `183 + 1348 = 1531` — совпадает с макетом. Низ кнопки `1577` + `margin-bottom: 80` = `1657`, футер в макете `~1655` (Δ2).

## Разметка карточки

`figure > a > img` + `figcaption` — `figcaption` остаётся прямым потомком `figure` (требование HTML-валидатора), ссылка обёртывает только изображение и получает доступное имя из `alt`.

## Ручки подгонки

| Что двигать            | Эффект                      | Ограничение                        |
| ---------------------- | --------------------------- | ---------------------------------- |
| `margin-bottom` ссылки | Вертикаль подписи           | `0…25px`, span не меняется         |
| `grid-row` start       | Сдвиг карточки по вертикали | Кратно 10px                        |
| `grid-auto-rows`       | Шаг линейки                 | `5px` даст точность 5, но spans ×2 |
| `column-gap`           | Ширина колонок              | Пересчитать spans не нужно         |
| Высота картинки        | —                           | Требует пересчёта span             |

Ключевое: **span задаёт ячейку, контент просто должен влезть**.

## Глобальные сбросы

В `reboot.css` централизованы: `box-sizing`, обнуление `margin` у `h1/h2/p/figure/ul/ol`, сброс списков, `img`/`svg` в `block`, сброс `a` и `button` (включая `font: inherit`), скроллбар в палитре проекта. Блоки этих свойств не дублируют.

```

### `css/style.css`
```css
/* Global */
/* ------------------------------------ */
@import "global/fonts.css";
@import "global/reboot.css";
@import "global/visually-hidden.css";
@import "global/container.css";

/* Blocks */
/* ------------------------------------ */
@import "blocks/btn.css";
@import "blocks/header.css";
@import "blocks/burger.css";
@import "blocks/breadcrumbs.css";
@import "blocks/gallery.css";
@import "blocks/card.css";
@import "blocks/gallery-nav.css";
@import "blocks/footer.css";
@import "blocks/social.css";
```

### `css/blocks/breadcrumbs.css`
```css
.breadcrumbs {
  padding: 15px 0 0;
  margin: 0 0 30px 0;
}

.breadcrumbs__list {
  display: flex;
  gap: 24px;
  padding: 0;
  margin: 0;
  list-style: none;
}

.breadcrumbs__item {
  position: relative;
}

.breadcrumbs__link {
  display: block;
  font-size: 14px;
  line-height: 18px;
  position: relative;
}

.breadcrumbs__link--active {
  color: #a1a1a1;
}

.breadcrumbs__link:not(span)::after {
  content: "";
  width: 3px;
  height: 3px;
  background-color: #a1a1a1;
  border-radius: 50%;
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  right: -14px;
}
```

### `css/blocks/btn.css`
```css
.btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    padding: 14px 28px;
    border: none;
    background: none;
    font: inherit;
    color: inherit;
    cursor: pointer;
    border-radius: 60px;
    font-size: 14px;
    font-weight: 500;
    line-height: 18px;
}

.btn--outline {
    border: 1px solid #9e5fc4;
    color: #9e5fc4;
}

.btn--primary {
    background-color: #9e5fc4;
    color: #ffffff;
}
```

### `css/blocks/burger.css`
```css
.burger {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 10px;
    padding: 0;
    border: none;
    background: none;
    font: inherit;
    color: inherit;
    cursor: pointer;
    width: 40px;
    height: 40px;
}

.burger__line {
    display: block;
    width: 36px;
    height: 2px;
    background-color: #ffffff;
}
```

### `css/blocks/card.css`
```css
.gallery-card {
    margin: 0;
}

.gallery-card__link {
    display: block;
    margin-bottom: 5px;
    border-radius: 8px;
}

.gallery-card__image {
    width: 100%;
    border-radius: 8px;
}

.gallery-card__caption {
    color: rgba(36, 36, 36, 0.5);
    text-align: right;
    font-size: 13px;
    line-height: 15px;
    max-width: 100%;
    overflow-wrap: break-word;
}

/* Позиционирование через span (высота блока / 10) */
.gallery-card--pos-1 {
    grid-column: 1 / 5;
    grid-row: 1 / span 34;
}

.gallery-card--pos-2 {
    grid-column: 5 / 8;
    grid-row: 1 / span 34;
}

.gallery-card--pos-3 {
    grid-column: 1 / 4;
    grid-row: 35 / span 45;
}

.gallery-card--pos-4 {
    grid-column: 4 / 6;
    grid-row: 35 / span 28;
}

.gallery-card--pos-5 {
    grid-column: 6 / 8;
    grid-row: 35 / span 28;
}

.gallery-card--pos-6 {
    grid-column: 4 / 8;
    grid-row: 63 / span 34;
}

.gallery-card--pos-7 {
    grid-column: 1 / 4;
    grid-row: 80 / span 53;
}

.gallery-card--pos-8 {
    grid-column: 4 / 6;
    grid-row: 97 / span 36;
}

.gallery-card--pos-9 {
    grid-column: 6 / 8;
    grid-row: 97 / span 36;
}

/* Размеры изображений */
.gallery-card--pos-1 .gallery-card__image,
.gallery-card--pos-2 .gallery-card__image,
.gallery-card--pos-6 .gallery-card__image {
    height: 300px;
}

.gallery-card--pos-3 .gallery-card__image {
    height: 410px;
}

.gallery-card--pos-4 .gallery-card__image,
.gallery-card--pos-5 .gallery-card__image {
    height: 240px;
}

.gallery-card--pos-7 .gallery-card__image {
    height: 490px;
}

.gallery-card--pos-8 .gallery-card__image,
.gallery-card--pos-9 .gallery-card__image {
    height: 320px;
}
```

### `css/blocks/footer.css`
```css
.footer {
  background-color: #000000;
  padding: 40px 0;
}

.footer__content {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  align-items: center;
  gap: 20px;
}

.footer__info {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.footer__info-tel {
  color: #ffffff;
  font-size: 32px;
  font-weight: 700;
  line-height: 36px;
  letter-spacing: -0.02em;
}

.footer__info-description {
  color: rgba(255, 255, 255, 0.50);
  font-size: 14px;
  line-height: 18px;
  margin: 0;
}
```

### `css/blocks/gallery-nav.css`
```css
.gallery-nav {
    background-color: #ffffff;
    border-radius: 16px;
    padding: 25px 20px 20px;
}

.gallery-nav__list {
    padding: 0;
    margin: 0 0 25px 0;
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

.gallery-nav__link {
    display: flex;
    align-items: center;
    gap: 10px;
    color: #242424;
    font-size: 16px;
    line-height: 20px;
    min-width: 0;
    overflow-wrap: break-word;
}

.gallery-nav__icon {
    display: block;
    width: 20px;
    height: 20px;
    flex-shrink: 0;
}
```

### `css/blocks/gallery.css`
```css
.gallery {
    margin: 0 0 80px;
}

.gallery__content {
    display: grid;
    grid-template-columns: 1fr 215px;
    gap: 20px;
    align-items: start;
}

.gallery__grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    grid-auto-rows: 10px;
    column-gap: 20px;
    row-gap: 0;
    margin-bottom: 18px;
}

.gallery__show-more {
    width: 100%;
}
```

### `css/blocks/header.css`
```css
.header {
    background: linear-gradient(180deg, #6e48db 0%, #9e5fc4 100%);
    padding-top: 15px;
}

.header__top {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: center;
    padding-bottom: 15px;
    border-bottom: 2px solid rgba(255, 255, 255, 0.2);
}

.header__nav {
    justify-self: start;
}

.header__nav-list,
.header__menu-list {
    padding: 0;
    margin: 0;
    list-style: none;
    display: flex;
    flex-wrap: wrap;
}

.header__nav-list {
    gap: 30px;
}

.header__menu-list {
    gap: 29px;
    padding: 15px 0;
}

.header__nav-link,
.header__city-link,
.header__menu-link {
    color: #ffffff;
    font-size: 15px;
    font-weight: 500;
    line-height: 20px;
}

.header__city-text {
    overflow-wrap: break-word;
}

.header__city-point {
    text-decoration: underline;
}

.header__logo-link {
    display: block;
    justify-self: center;
}

.header__actions {
    display: flex;
    align-items: center;
    gap: 30px;
    justify-self: end;
    min-width: 0;
}

.header__city-link {
    display: flex;
    align-items: center;
    gap: 8px;
}

.header__favorite-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    border: none;
    background: none;
    font: inherit;
    color: inherit;
    cursor: pointer;
    width: 40px;
    height: 40px;
    border-radius: 8px;
}

.header__city-icon,
.header__favorite-btn svg {
    display: block;
}

.header__menu-link {
    white-space: normal;
    overflow-wrap: break-word;
}
```

### `css/blocks/social.css`
```css
.social {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  justify-content: flex-end;
  gap: 15px
}

.social__link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 1px solid rgba(158, 95, 196, 0.50);
}

.social__link svg {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
}
```

### `css/global/container.css`
```css
.container {
    max-width: 1160px;
    width: 100%;
    margin: 0 auto;
    padding: 0 20px;
}
```

### `css/global/fonts.css`
```css
@font-face {
  font-family: "Exo-2";
  src: url("../../fonts/Exo2-Regular.woff2") format("woff2"),
    url("../../fonts/Exo2-Regular.woff") format("woff");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Exo-2";
  src: url("../../fonts/Exo2-Medium.woff2") format("woff2"),
    url("../../fonts/Exo2-Medium.woff") format("woff");
  font-weight: 500;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Exo-2";
  src: url("../../fonts/Exo2-SemiBold.woff2") format("woff2"),
    url("../../fonts/Exo2-SemiBold.woff") format("woff");
  font-weight: 600;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Exo-2";
  src: url("../../fonts/Exo2-Bold.woff2") format("woff2"),
    url("../../fonts/Exo2-Bold.woff") format("woff");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

### `css/global/reboot.css`
```css
* {
  box-sizing: border-box;
}

body {
  font-family: "Exo-2", "Arial", sans-serif;
  color: #242424;
  margin: 0;
  padding: 0;
  background-color: #f4f4f5;
}

img {
  display: block;
  max-width: 100%;
  object-fit: cover;
  height: auto;
}

a {
  color: #242424;
  text-decoration: none;
}
```

### `css/global/visually-hidden.css`
```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  white-space: nowrap;
  border: 0;
  clip: rect(0 0 0 0);
  clip-path: inset(100%);
}
```

```

### `gallery.html`
```html
<!DOCTYPE html>
<html lang="ru">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <link rel="stylesheet" href="css/style.css">
  <title>Галерея фотографий - Valinabali</title>
</head>

<body>
  <!-- Шапка проекта -->
  <header class="header">
    <div class="container">
      <div class="header__top">
        <nav class="header__nav" aria-label="Основная навигация">
          <ul class="header__nav-list">
            <li class="header__nav-item">
              <a class="header__nav-link" href="#">О&nbsp;турагентстве</a>
            </li>
            <li class="header__nav-item">
              <a class="header__nav-link" href="#">Безопасность</a>
            </li>
            <li class="header__nav-item">
              <a class="header__nav-link header__nav-link--active" href="#" aria-current="page">Галерея</a>
            </li>
          </ul>
        </nav>
        <a class="header__logo-link" href="#" aria-label="Valinabali — на главную">
          <svg class="header__logo" width="140" height="40" fill="none" aria-hidden="true">
            <path d="M139.568 14.27V26H136.984V14.27H139.568Z" fill="white" />
            <path
              d="M131.1 14.27V23.042C131.1 23.3253 131.179 23.5406 131.338 23.688C131.496 23.8353 131.723 23.909 132.018 23.909H136.115L136.234 25.864C135.429 25.9546 134.585 26.0056 133.701 26.017C132.828 26.0396 131.955 26.051 131.083 26.051C130.233 26.051 129.587 25.8243 129.145 25.371C128.714 24.9063 128.499 24.317 128.499 23.603V14.27H131.1Z"
              fill="white" />
            <path
              d="M123.716 14.27C123.932 14.27 124.119 14.3323 124.277 14.457C124.447 14.5816 124.561 14.746 124.617 14.95L128.017 26H125.365L122.968 17.381C122.923 17.1883 122.878 16.9956 122.832 16.803C122.787 16.599 122.747 16.4063 122.713 16.225H122.254C122.22 16.4063 122.181 16.599 122.135 16.803C122.101 16.9956 122.056 17.1883 121.999 17.381L119.602 26H116.933L120.35 14.95C120.407 14.746 120.515 14.5816 120.673 14.457C120.843 14.3323 121.036 14.27 121.251 14.27L123.716 14.27ZM125.518 20.951V22.906H119.432V20.951H125.518Z"
              fill="white" />
            <path
              d="M112.366 14.134C113.386 14.134 114.196 14.2246 114.797 14.406C115.409 14.576 115.851 14.882 116.123 15.324C116.395 15.766 116.531 16.3893 116.531 17.194C116.531 18.0326 116.367 18.673 116.038 19.115C115.721 19.5456 115.194 19.795 114.457 19.863V19.965C115.364 20.0443 115.998 20.3503 116.361 20.883C116.724 21.4043 116.905 22.1353 116.905 23.076C116.905 23.8806 116.763 24.504 116.48 24.946C116.208 25.388 115.777 25.6996 115.188 25.881C114.61 26.051 113.851 26.136 112.91 26.136C112.151 26.136 111.488 26.1303 110.921 26.119C110.366 26.119 109.85 26.1076 109.374 26.085C108.898 26.0623 108.411 26.034 107.912 26L108.167 24.198C108.439 24.2093 108.96 24.2206 109.731 24.232C110.513 24.2433 111.42 24.249 112.451 24.249C112.927 24.249 113.301 24.2036 113.573 24.113C113.845 24.0223 114.032 23.858 114.134 23.62C114.247 23.3706 114.304 23.0193 114.304 22.566C114.304 22.0786 114.247 21.7103 114.134 21.461C114.021 21.2003 113.822 21.019 113.539 20.917C113.267 20.815 112.887 20.7583 112.4 20.747H108.15V19.098H112.366C112.785 19.0866 113.114 19.0413 113.352 18.962C113.601 18.8826 113.777 18.7296 113.879 18.503C113.981 18.2763 114.032 17.959 114.032 17.551C114.032 17.1316 113.975 16.8143 113.862 16.599C113.76 16.3723 113.579 16.2193 113.318 16.14C113.057 16.0606 112.695 16.021 112.23 16.021C111.595 16.021 111.034 16.021 110.547 16.021C110.06 16.021 109.623 16.0266 109.238 16.038C108.853 16.038 108.496 16.0493 108.167 16.072L107.912 14.27C108.365 14.2246 108.802 14.1963 109.221 14.185C109.652 14.1623 110.116 14.151 110.615 14.151C111.114 14.1396 111.697 14.134 112.366 14.134ZM110.462 14.27V26H107.912V14.27H110.462Z"
              fill="white" />
            <path
              d="M103.096 14.27C103.311 14.27 103.498 14.3323 103.657 14.457C103.827 14.5816 103.94 14.746 103.997 14.95L107.397 26H104.745L102.348 17.381C102.302 17.1883 102.257 16.9956 102.212 16.803C102.166 16.599 102.127 16.4063 102.093 16.225H101.634C101.6 16.4063 101.56 16.599 101.515 16.803C101.481 16.9956 101.435 17.1883 101.379 17.381L98.9817 26H96.3127L99.7297 14.95C99.7864 14.746 99.8941 14.5816 100.053 14.457C100.223 14.3323 100.415 14.27 100.631 14.27L103.096 14.27ZM104.898 20.951V22.906H98.8117V20.951H104.898Z"
              fill="white" />
            <path
              d="M95.8252 14.27V25.065C95.8252 25.6883 95.5135 26 94.8902 26H93.4622C93.1789 26 92.9635 25.9376 92.8162 25.813C92.6689 25.677 92.5329 25.4786 92.4082 25.218L89.1612 19.064C89.0252 18.8033 88.8892 18.5143 88.7532 18.197C88.6285 17.8796 88.5209 17.5736 88.4302 17.279H88.2432C88.2772 17.585 88.3055 17.8966 88.3282 18.214C88.3509 18.52 88.3622 18.826 88.3622 19.132V26H85.8972V15.205C85.8972 14.5816 86.2145 14.27 86.8492 14.27H88.2602C88.5322 14.27 88.7362 14.338 88.8722 14.474C89.0195 14.5986 89.1612 14.7913 89.2972 15.052L92.4422 21.019C92.5782 21.2796 92.7199 21.5686 92.8672 21.886C93.0146 22.2033 93.1562 22.532 93.2922 22.872H93.4962C93.4622 22.532 93.4339 22.2033 93.4112 21.886C93.3999 21.5573 93.3942 21.2343 93.3942 20.917L93.3772 14.27H95.8252Z"
              fill="white" />
            <path d="M84.2144 14.27V26H81.6304V14.27H84.2144Z" fill="white" />
            <path
              d="M75.746 14.27V23.042C75.746 23.3253 75.8254 23.5406 75.984 23.688C76.1427 23.8353 76.3694 23.909 76.664 23.909H80.761L80.88 25.864C80.0754 25.9546 79.231 26.0056 78.347 26.017C77.4744 26.0396 76.6017 26.051 75.729 26.051C74.879 26.051 74.233 25.8243 73.791 25.371C73.3604 24.9063 73.145 24.317 73.145 23.603V14.27H75.746Z"
              fill="white" />
            <path
              d="M68.3626 14.27C68.5779 14.27 68.7649 14.3323 68.9236 14.457C69.0936 14.5816 69.2069 14.746 69.2636 14.95L72.6636 26H70.0116L67.6146 17.381C67.5693 17.1883 67.5239 16.9956 67.4786 16.803C67.4333 16.599 67.3936 16.4063 67.3596 16.225H66.9006C66.8666 16.4063 66.8269 16.599 66.7816 16.803C66.7476 16.9956 66.7023 17.1883 66.6456 17.381L64.2486 26H61.5796L64.9966 14.95C65.0533 14.746 65.1609 14.5816 65.3196 14.457C65.4896 14.3323 65.6823 14.27 65.8976 14.27L68.3626 14.27ZM70.1646 20.951V22.906H64.0786V20.951H70.1646Z"
              fill="white" />
            <path
              d="M62.7439 14.27L59.5479 25.286C59.4912 25.49 59.3779 25.66 59.2079 25.796C59.0492 25.932 58.8566 26 58.6299 26H56.2499C56.0119 26 55.8079 25.932 55.6379 25.796C55.4792 25.66 55.3772 25.49 55.3319 25.286L52.1189 14.27H54.8049L56.9469 22.736C56.9922 22.9513 57.0376 23.1723 57.0829 23.399C57.1396 23.6143 57.1849 23.8296 57.2189 24.045H57.6609C57.6949 23.8296 57.7346 23.6086 57.7799 23.382C57.8366 23.1553 57.8932 22.9343 57.9499 22.719L60.0749 14.27H62.7439Z"
              fill="white" />
            <g clip-path="url(#clip0_2539_11)">
              <rect width="40" height="40" fill="url(#paint0_linear_2539_110)" />
              <path
                d="M12.1923 20.0947C9.34323 20.1069 6.70322 20.6851 5.41602 21.088C5.41602 21.088 17.0925 23.0695 18.0638 31.1301C9.19089 18.3372 -0.487305 33.8089 -0.487305 33.8089C1.53054 33.2796 7.30863 31.7084 11.167 32.3712C13.8068 32.8247 16.3802 35.218 16.2691 35.1878C9.978 36.7356 -0.0164608 64.7344 1.68065 67.0082C3.19393 68.7469 4.70884 68.1538 6.22232 67.2717C6.97145 61.3379 12.8176 35.3034 19.9713 37.405C19.9724 37.4053 19.9734 37.4047 19.9744 37.405C20.5767 37.6112 21.1464 37.9728 21.1773 38.5253C21.2362 39.5778 20.5567 41.2979 20.7172 42.4926C21.0891 45.2649 21.632 46.2291 22.4214 47.1963C24.3068 46.1365 26.1108 42.3155 26.4839 40.3343C28.1733 41.0741 30.889 42.7875 33.1045 49.1512C34.2627 43.1879 32.5924 38.4841 27.1093 36.3955C29.4838 35.3692 39.819 40.5626 41.0805 43.4571C42.3079 38.2377 33.6262 31.8509 26.3983 32.1903C27.784 31.8287 29.3069 32.2512 30.756 31.1841C32.7005 29.7523 34.9682 28.5191 37.0813 27.1946C29.9747 24.1035 23.4165 25.6298 22.9547 28.8292C22.5919 21.7284 17.0814 20.0741 12.1922 20.0948L12.1923 20.0947Z"
                fill="white" />
            </g>
            <defs>
              <linearGradient id="paint0_linear_2539_110" x1="20" y1="0" x2="20" y2="40" gradientUnits="userSpaceOnUse">
                <stop offset="0" stop-color="#FAAD66" />
                <stop offset="0.844644" stop-color="#F849C7" />
              </linearGradient>
              <clipPath id="clip0_2539_11">
                <rect width="40" height="40" fill="white" />
              </clipPath>
            </defs>
          </svg>
        </a>
        <div class="header__actions">
          <a class="header__city-link" href="#">
            <svg class="header__city-icon" width="17" height="21" aria-hidden="true">
              <path
                d="M8.34753 0C6.13364 0 4.01043 0.879465 2.44497 2.44492C0.87951 4.01038 4.52991e-05 6.1336 4.52991e-05 8.34749C-0.00682457 10.4248 0.767922 12.4287 2.17039 13.9612L7.95103 20.6861C8.00001 20.7434 8.06081 20.7894 8.12926 20.8209C8.19771 20.8524 8.27217 20.8688 8.34753 20.8688C8.42289 20.8688 8.49736 20.8524 8.56581 20.8209C8.63426 20.7894 8.69506 20.7434 8.74404 20.6861L14.5247 13.9612C15.9271 12.4287 16.7019 10.4248 16.695 8.34749C16.695 6.1336 15.8156 4.01038 14.2501 2.44492C12.6846 0.879465 10.5614 0 8.34753 0ZM13.7317 13.2829L8.34753 19.5488L2.9634 13.2882C2.00548 12.2432 1.37235 10.942 1.14122 9.54341C0.910088 8.14478 1.09095 6.70912 1.66176 5.41152C2.23256 4.11392 3.16863 3.01047 4.3558 2.23574C5.54297 1.46101 6.92994 1.04849 8.34753 1.04849C9.76513 1.04849 11.1521 1.46101 12.3393 2.23574C13.5264 3.01047 14.4625 4.11392 15.0333 5.41152C15.6041 6.70912 15.785 8.14478 15.5539 9.54341C15.3227 10.942 14.6896 12.2432 13.7317 13.2882V13.2829Z"
                fill="white" />
              <path
                d="M8.34758 4.69543C7.62528 4.69543 6.9192 4.90962 6.31863 5.31091C5.71805 5.7122 5.24997 6.28257 4.97355 6.94989C4.69714 7.61721 4.62482 8.35151 4.76573 9.05994C4.90665 9.76836 5.25447 10.4191 5.76521 10.9298C6.27596 11.4406 6.92669 11.7884 7.63511 11.9293C8.34353 12.0702 9.07783 11.9979 9.74515 11.7215C10.4125 11.4451 10.9828 10.977 11.3841 10.3764C11.7854 9.77585 11.9996 9.06976 11.9996 8.34746C11.9996 7.37888 11.6148 6.44998 10.93 5.76509C10.2451 5.0802 9.31616 4.69543 8.34758 4.69543ZM8.34758 10.956C7.83165 10.956 7.32731 10.8031 6.89833 10.5164C6.46935 10.2298 6.135 9.82238 5.93756 9.34572C5.74012 8.86907 5.68846 8.34457 5.78912 7.83855C5.88977 7.33253 6.13821 6.86773 6.50303 6.50291C6.86785 6.13809 7.33266 5.88965 7.83867 5.78899C8.34469 5.68834 8.86919 5.74 9.34585 5.93744C9.82251 6.13488 10.2299 6.46923 10.5165 6.89821C10.8032 7.32719 10.9562 7.83153 10.9562 8.34746C10.9562 9.0393 10.6813 9.70281 10.1921 10.192C9.70293 10.6812 9.03943 10.956 8.34758 10.956Z"
                fill="white" />
            </svg>
            <span class="header__city-text">Вылет из&nbsp;<span class="header__city-point">Новосибирска</span></span>
          </a>
          <button class="header__favorite-btn" type="button" aria-label="Избранное">
            <svg class="header__favorite-icon" width="22" height="20" aria-hidden="true">
              <path
                d="M11 20C10.6868 20 10.3848 19.8841 10.1495 19.6734C9.26077 18.8794 8.40392 18.1331 7.64793 17.4749L7.64407 17.4714C5.42766 15.5415 3.5137 13.8747 2.18201 12.2329C0.693375 10.3974 0 8.65708 0 6.75591C0 4.90876 0.619858 3.20464 1.74527 1.95726C2.88411 0.695126 4.44676 0 6.14587 0C7.4158 0 8.57881 0.410249 9.60251 1.21926C10.1191 1.62762 10.5874 2.1274 11 2.71036C11.4127 2.1274 11.8809 1.62762 12.3977 1.21926C13.4214 0.410249 14.5844 0 15.8543 0C17.5532 0 19.1161 0.695126 20.2549 1.95726C21.3803 3.20464 22 4.90876 22 6.75591C22 8.65708 21.3068 10.3974 19.8182 12.2327C18.4865 13.8747 16.5727 15.5413 14.3566 17.4711C13.5993 18.1304 12.7411 18.8778 11.8503 19.6738C11.6152 19.8841 11.313 20 11 20ZM6.14587 1.31685C4.81099 1.31685 3.5847 1.86121 2.6926 2.84979C1.78723 3.85329 1.28856 5.24046 1.28856 6.75591C1.28856 8.35489 1.87015 9.78493 3.17415 11.3927C4.43451 12.9467 6.30919 14.5791 8.47978 16.4693L8.48381 16.4727C9.24265 17.1336 10.1029 17.8827 10.9982 18.6826C11.8988 17.8812 12.7604 17.1308 13.5207 16.469C15.6911 14.5788 17.5657 12.9467 18.826 11.3927C20.1299 9.78493 20.7114 8.35489 20.7114 6.75591C20.7114 5.24046 20.2128 3.85329 19.3074 2.84979C18.4155 1.86121 17.189 1.31685 15.8543 1.31685C14.8764 1.31685 13.9786 1.63448 13.1859 2.26083C12.4794 2.81926 11.9873 3.52519 11.6987 4.01914C11.5504 4.27315 11.2892 4.42476 11 4.42476C10.7108 4.42476 10.4496 4.27315 10.3013 4.01914C10.0129 3.52519 9.52077 2.81926 8.81413 2.26083C8.02139 1.63448 7.12358 1.31685 6.14587 1.31685Z"
                fill="white" />
            </svg>
          </button>
          <button class="burger" type="button" aria-label="Открыть меню">
            <span class="burger__line"></span>
            <span class="burger__line"></span>
          </button>
        </div>
      </div>
      <nav class="header__menu" aria-label="Категории отдыха">
        <ul class="header__menu-list">
          <li class="header__menu-item"><a class="header__menu-link" href="#">Пляжный отдых</a></li>
          <li class="header__menu-item"><a class="header__menu-link" href="#">Отдых с&nbsp;детьми</a></li>
          <li class="header__menu-item"><a class="header__menu-link" href="#">Свадебное путешествие</a></li>
          <li class="header__menu-item"><a class="header__menu-link" href="#">Спокойный отдых</a></li>
          <li class="header__menu-item"><a class="header__menu-link" href="#">Экскурсионные туры</a></li>
          <li class="header__menu-item"><a class="header__menu-link" href="#">На&nbsp;берегу океана</a></li>
          <li class="header__menu-item"><a class="header__menu-link" href="#">Отдых в&nbsp;первый раз</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <div class="breadcrumbs">
      <div class="container">
        <ul class="breadcrumbs__list">
          <li class="breadcrumbs__item">
            <a class="breadcrumbs__link" href="#" aria-label="Ссылка на главную страницу">Главная</a>
          </li>
          <li class="breadcrumbs__item">
            <span class="breadcrumbs__link breadcrumbs__link--active">Галерея</span>
          </li>
        </ul>
      </div>
    </div>

    <!-- Галерея фотографий -->
    <section class="gallery">
      <div class="container">
        <h1 class="visually-hidden">Галерея фотографий направлений</h1>
        <div class="gallery__content">
          <div class="gallery__main">
            <div class="gallery__grid">
              <figure class="gallery-card gallery-card--pos-1">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/galata_stambul.jpg" width="500" height="300"
                    alt="Галатская башня над кварталами Стамбула">
                </a>
                <figcaption class="gallery-card__caption">Галата, Стамбул</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-2">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/rice_bali.jpg" width="365" height="300"
                    alt="Зелёные рисовые террасы среди пальм">
                </a>
                <figcaption class="gallery-card__caption">Рисовые террасы, Тегалаланг, Бали</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-3">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/night_stambul.jpg" width="365" height="410"
                    alt="Ночная подсветка мечети и&nbsp;огни на&nbsp;воде Босфора">
                </a>
                <figcaption class="gallery-card__caption">Волшебные арабские ночи в&nbsp;Стамбуле</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-4">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/nusa_penida.jpg" width="240" height="240"
                    alt="Бирюзовая вода и&nbsp;скалы у&nbsp;пляжа">
                </a>
                <figcaption class="gallery-card__caption">Пляж и&nbsp;скалы в&nbsp;Нуса Пенида</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-5">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/sunset_maldive.jpg" width="240" height="240"
                    alt="Пальмы на&nbsp;фоне розового закатного неба">
                </a>
                <figcaption class="gallery-card__caption">Закат, Мальдивы</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-6">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/abu-dabi.jpg" width="500" height="300"
                    alt="Белоснежная мечеть с&nbsp;золотой подсветкой арок">
                </a>
                <figcaption class="gallery-card__caption">Архитектура, Абу-Даби</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-7">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/dubai.jpg" width="365" height="490"
                    alt="Вид сверху на&nbsp;отель-парус и&nbsp;искусственные острова">
                </a>
                <figcaption class="gallery-card__caption">Дубай</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-8">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/fanom_tailand.jpg" width="240" height="320"
                    alt="Обезьяна среди стеблей бамбука">
                </a>
                <figcaption class="gallery-card__caption">Район Фаном, Сураттхани, Таиланд</figcaption>
              </figure>
              <figure class="gallery-card gallery-card--pos-9">
                <a class="gallery-card__link" href="#">
                  <img class="gallery-card__image" src="images/park_tailand.jpg" width="240" height="320"
                    alt="Лодка на&nbsp;изумрудном озере среди карстовых скал">
                </a>
                <figcaption class="gallery-card__caption">Национальный парк Као&nbsp;Сок, Таиланд</figcaption>
              </figure>
            </div>
            <button class="btn btn--outline" type="button">Показать ещё</button>
          </div>

          <nav class="gallery-nav" aria-label="Навигация по странам">
            <ul class="gallery-nav__list">
              <li class="gallery-nav__item">
                <a class="gallery-nav__link gallery-nav__link--active" href="#" aria-current="true">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 11 17" aria-hidden="true">
                    <path
                      d="M7.91665 4.3L1.25 1.41667V0.625C1.25 0.283333 0.966667 0 0.625 0C0.283333 0 0 0.283333 0 0.625V16.0417C0 16.3833 0.283333 16.6667 0.625 16.6667C0.966667 16.6667 1.25 16.3833 1.25 16.0417V12.7417L8.09998 9.35833C8.09998 9.35833 8.09998 9.35833 8.10832 9.35833C9.49165 8.64167 10.2333 7.71667 10.1916 6.74167C10.15 5.76667 9.34165 4.9 7.91665 4.3Z"
                      fill="#9E5FC4" />
                  </svg>
                  Все
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_211" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_211)">
                      <path
                        d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_211" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_211)">
                        <path d="M0 5.71429H8.57143V0H0V5.71429Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#083D7A" />
                        <path d="M11.4285 14.2857H19.9999V8.57141H11.4285V14.2857Z" fill-rule="evenodd"
                          clip-rule="evenodd" fill="#083D7A" />
                        <path d="M0 14.2857H8.57143V8.57141H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#DF1E35" />
                        <path d="M11.4285 5.71429H19.9999V0H11.4285V5.71429Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#DF1E35" />
                        <mask id="mask2_2616_211" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="8" y="6"
                          width="4" height="3">
                          <path
                            d="M8.98993 6.13269C8.43207 6.69058 8.43207 7.59513 8.98993 8.15298C9.54785 8.71091 10.4524 8.71091 11.0103 8.15298C11.5681 7.59513 11.5681 6.69058 11.0103 6.13269"
                            fill-rule="evenodd" clip-rule="evenodd" fill="white" />
                        </mask>
                        <g mask="url(#mask2_2616_211)">
                          <path
                            d="M8.65311 5.79596C7.90925 6.53982 7.90925 7.74583 8.65311 8.48969L9.32654 7.81626C8.95461 7.44433 8.95461 6.84132 9.32654 6.4694L8.65311 5.79596ZM8.65311 8.48969C9.39696 9.23355 10.603 9.23355 11.3469 8.48969L10.6735 7.81626C10.3015 8.18819 9.69847 8.18819 9.32654 7.81626L8.65311 8.48969ZM11.3469 8.48969C12.0908 7.74583 12.0908 6.53982 11.3469 5.79596L10.6735 6.4694C11.0454 6.84132 11.0454 7.44433 10.6735 7.81626L11.3469 8.48969Z"
                            fill="#0F6D1A" />
                        </g>
                        <path
                          d="M10.0001 7.61909C10.2631 7.61909 10.4763 7.40587 10.4763 7.14287C10.4763 6.87989 10.2631 6.66669 10.0001 6.66669C9.73714 6.66669 9.52393 6.87989 9.52393 7.14287C9.52393 7.40587 9.73714 7.61909 10.0001 7.61909Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="#042F60" />
                      </g>
                    </g>
                  </svg>
                  Доминикана
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_232" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_232)">
                      <path
                        d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_232" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_232)">
                        <path d="M19.9999 0H13.3333V14.2857H19.9999V0Z" fill="#E43D4C" />
                        <path d="M0 14.2857H6.66666V0H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#1BB65D" />
                      </g>
                    </g>
                  </svg>
                  Италия
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_194" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_194)">
                      <path
                        d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_194" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178589H1.42847C0.738111 0.178589 0.178467 0.738233 0.178467 1.42859V12.8572C0.178467 13.5475 0.738111 14.1072 1.42847 14.1072H18.5713C19.2617 14.1072 19.8213 13.5475 19.8213 12.8572V1.42859C19.8213 0.738233 19.2617 0.178589 18.5713 0.178589Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_194)">
                        <path d="M0 2.85714H20V0H0V2.85714Z" fill-rule="evenodd" clip-rule="evenodd" fill="#0B389F" />
                        <path d="M0 8.57144H20V5.71429H0V8.57144Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#0B389F" />
                        <path d="M0 14.2857H20V11.4286H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#0B389F" />
                        <path d="M0 0L9.52379 7.14286L0 14.2857V0Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#E12A43" />
                        <path
                          d="M3.33326 7.87336L2.21367 8.68386L2.63852 7.36857L1.52173 6.55425L2.90389 6.55188L3.33326 5.2381L3.76264 6.55188L5.1448 6.55425L4.028 7.36857L4.45285 8.68386L3.33326 7.87336Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="white" />
                      </g>
                    </g>
                  </svg>
                  Куба
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_247" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_247)">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                      <mask id="mask1_2616_247" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="0" y="0"
                        width="20" height="15">
                        <path
                          d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                          fill="white" />
                      </mask>
                      <g mask="url(#mask1_2616_247)">
                        <path
                          d="M20 0H9.52379V0.952379H20V0ZM20 1.90476H9.52379V2.85714H20V1.90476ZM9.52379 3.80952H20V4.76191H9.52379V3.80952ZM20 5.71429H9.52379V6.66666H20V5.71429ZM0 7.61907H20V8.57143H0V7.61907ZM20 9.52379H0V10.4762H20V9.52379ZM0 11.4286H20V12.3809H0V11.4286ZM20 13.3334H0V14.2857H20V13.3334Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="#E1244A" />
                        <path d="M11.4286 0H0V7.61907H11.4286V0Z" fill="#0C3F8E" />
                        <path
                          d="M4.76193 6.66668C5.43701 6.66668 6.0574 6.43256 6.54634 6.04107C6.28733 6.13768 6.00699 6.19049 5.71431 6.19049C4.39934 6.19049 3.33336 5.1245 3.33336 3.80954C3.33336 2.49457 4.39934 1.42859 5.71431 1.42859C6.00699 1.42859 6.28733 1.48139 6.54634 1.57801C6.0574 1.18652 5.43701 0.952393 4.76193 0.952393C3.18397 0.952393 1.90479 2.23158 1.90479 3.80954C1.90479 5.38749 3.18397 6.66668 4.76193 6.66668ZM6.79262 5.52567L7.6191 4.59049L8.44553 5.52567L8.22967 4.29646L9.4761 4.23339L8.38046 3.63576L9.10824 2.62194L7.95788 3.10592L7.6191 1.90478L7.28024 3.10592L6.12986 2.62194L6.8577 3.63576L5.76206 4.23339L7.00849 4.29646L6.79262 5.52567Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="#FFD34F" />
                      </g>
                    </g>
                  </svg>
                  Малайзия
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_302" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_302)">
                      <path
                        d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_302" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_302)">
                        <path d="M0 2.85714H20V0H0V2.85714Z" fill-rule="evenodd" clip-rule="evenodd" fill="#F12532" />
                        <path d="M0 14.2857H20V11.4286H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#F12532" />
                        <path d="M0 9.52378H20V4.7619H0V9.52378Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#322B6C" />
                      </g>
                    </g>
                  </svg>
                  Таиланд
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_287" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_287)">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                      <mask id="mask1_2616_287" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="0" y="0"
                        width="20" height="15">
                        <path
                          d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                          fill="white" />
                      </mask>
                      <g mask="url(#mask1_2616_287)">
                        <path d="M20 0H0V14.2857H20V0Z" fill="#E92434" />
                        <path
                          d="M13.5863 7.69171L12.7114 8.75236L12.7711 7.37871L11.4919 6.87445L12.8167 6.50664L12.9011 5.13428L13.6603 6.28062L14.9915 5.93673L14.1359 7.01301L14.8744 8.17286L13.5863 7.69171Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="white" />
                        <path
                          d="M12.4305 9.77415C11.6463 10.781 10.4225 11.4286 9.04743 11.4286C6.6805 11.4286 4.76172 9.50979 4.76172 7.14286C4.76172 4.77593 6.6805 2.85715 9.04743 2.85715C10.4225 2.85715 11.6463 3.50471 12.4305 4.51151C11.8253 4.07157 11.0644 3.80951 10.2378 3.80951C8.26536 3.80951 6.66637 5.3019 6.66637 7.14285C6.66637 8.98379 8.26536 10.4761 10.2378 10.4761C11.0644 10.4761 11.8254 10.2141 12.4305 9.77415Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="white" />
                      </g>
                    </g>
                  </svg>
                  Турция
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_273" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_273)">
                      <path
                        d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_273" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_273)">
                        <path d="M0 9.52378H20V4.7619H0V9.52378Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#0C47B7" />
                        <path d="M0 14.2857H20V9.52377H0V14.2857Z" fill-rule="evenodd" clip-rule="evenodd"
                          fill="#E53B35" />
                      </g>
                    </g>
                  </svg>
                  Россия
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_262" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_262)">
                      <path d="M20 0H0V14.2857H20V0Z" fill="url(#paint0_linear_2616_262)" />
                      <path d="M19.9999 0H9.52368V14.2857H19.9999V0Z" fill="url(#paint1_linear_2616_262)" />
                      <path d="M6.66666 0H0V14.2857H6.66666V0Z" fill="url(#paint2_linear_2616_262)" />
                      <path d="M13.3334 0H6.66675V14.2857H13.3334V0Z" fill="url(#paint3_linear_2616_262)" />
                    </g>
                    <defs>
                      <linearGradient id="paint0_linear_2616_262" x1="10" y1="0" x2="10" y2="14.2857"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="white" />
                        <stop offset="1" stop-color="#F0F0F0" />
                      </linearGradient>
                      <linearGradient id="paint1_linear_2616_262" x1="14.7618" y1="0" x2="14.7618" y2="14.2857"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="#F44653" />
                        <stop offset="1" stop-color="#EE2A39" />
                      </linearGradient>
                      <linearGradient id="paint2_linear_2616_262" x1="3.33334" y1="0" x2="3.33334" y2="14.2857"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="#1035BB" />
                        <stop offset="1" stop-color="#042396" />
                      </linearGradient>
                      <linearGradient id="paint3_linear_2616_262" x1="10.0001" y1="0" x2="10.0001" y2="14.2857"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="white" />
                        <stop offset="1" stop-color="#F0F0F0" />
                      </linearGradient>
                    </defs>
                  </svg>
                  Франция
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" width="20" height="20" viewBox="0 0 20 15" aria-hidden="true">
                    <mask id="mask0_2616_316" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="0"
                      width="20" height="15">
                      <path
                        d="M18.5714 0H1.42857C0.639593 0 0 0.639593 0 1.42857V12.8571C0 13.6461 0.639593 14.2857 1.42857 14.2857H18.5714C19.3604 14.2857 20 13.6461 20 12.8571V1.42857C20 0.639593 19.3604 0 18.5714 0Z"
                        fill="white" />
                    </mask>
                    <g mask="url(#mask0_2616_316)">
                      <path
                        d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                        fill="white" stroke-width="14.2857" stroke="#F5F5F5" />
                      <mask id="mask1_2616_316" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="-7" y="-7"
                        width="34" height="29">
                        <path
                          d="M18.5713 0.178558H1.42847C0.738111 0.178558 0.178467 0.738202 0.178467 1.42856V12.8571C0.178467 13.5475 0.738111 14.1071 1.42847 14.1071H18.5713C19.2617 14.1071 19.8213 13.5475 19.8213 12.8571V1.42856C19.8213 0.738202 19.2617 0.178558 18.5713 0.178558Z"
                          fill="white" stroke-width="14.2857" stroke="white" />
                      </mask>
                      <g mask="url(#mask1_2616_316)">
                        <path
                          d="M9.99983 11.4285C12.3668 11.4285 14.2855 9.50976 14.2855 7.14283C14.2855 4.77589 12.3668 2.85712 9.99983 2.85712C7.6329 2.85712 5.71411 4.77589 5.71411 7.14283C5.71411 9.50976 7.6329 11.4285 9.99983 11.4285Z"
                          fill-rule="evenodd" clip-rule="evenodd" fill="url(#paint0_linear_2616_316)" />
                      </g>
                    </g>
                    <defs>
                      <linearGradient id="paint0_linear_2616_316" x1="5.71411" y1="2.85712" x2="5.71411" y2="11.4285"
                        gradientUnits="userSpaceOnUse">
                        <stop stop-color="#D81441" />
                        <stop offset="1" stop-color="#BB0831" />
                      </linearGradient>
                    </defs>
                  </svg>
                  Япония
                </a>
              </li>
            </ul>
            <button class="btn btn--primary" type="button">Подобрать туры</button>
          </nav>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container">
      <div class="footer__content">
        <a class="footer__logo-link" href="#" aria-label="Ссылка на главную">
          <svg width="140" height="40" fill="none" aria-hidden="true">
            <path d="M139.568 14.27V26H136.984V14.27H139.568Z" fill="white" />
            <path
              d="M131.1 14.27V23.042C131.1 23.3253 131.179 23.5406 131.338 23.688C131.496 23.8353 131.723 23.909 132.018 23.909H136.115L136.234 25.864C135.429 25.9546 134.585 26.0056 133.701 26.017C132.828 26.0396 131.955 26.051 131.083 26.051C130.233 26.051 129.587 25.8243 129.145 25.371C128.714 24.9063 128.499 24.317 128.499 23.603V14.27H131.1Z"
              fill="white" />
            <path
              d="M123.716 14.27C123.932 14.27 124.119 14.3323 124.277 14.457C124.447 14.5816 124.561 14.746 124.617 14.95L128.017 26H125.365L122.968 17.381C122.923 17.1883 122.878 16.9956 122.832 16.803C122.787 16.599 122.747 16.4063 122.713 16.225H122.254C122.22 16.4063 122.181 16.599 122.135 16.803C122.101 16.9956 122.056 17.1883 121.999 17.381L119.602 26H116.933L120.35 14.95C120.407 14.746 120.515 14.5816 120.673 14.457C120.843 14.3323 121.036 14.27 121.251 14.27L123.716 14.27ZM125.518 20.951V22.906H119.432V20.951H125.518Z"
              fill="white" />
            <path
              d="M112.366 14.134C113.386 14.134 114.196 14.2246 114.797 14.406C115.409 14.576 115.851 14.882 116.123 15.324C116.395 15.766 116.531 16.3893 116.531 17.194C116.531 18.0326 116.367 18.673 116.038 19.115C115.721 19.5456 115.194 19.795 114.457 19.863V19.965C115.364 20.0443 115.998 20.3503 116.361 20.883C116.724 21.4043 116.905 22.1353 116.905 23.076C116.905 23.8806 116.763 24.504 116.48 24.946C116.208 25.388 115.777 25.6996 115.188 25.881C114.61 26.051 113.851 26.136 112.91 26.136C112.151 26.136 111.488 26.1303 110.921 26.119C110.366 26.119 109.85 26.1076 109.374 26.085C108.898 26.0623 108.411 26.034 107.912 26L108.167 24.198C108.439 24.2093 108.96 24.2206 109.731 24.232C110.513 24.2433 111.42 24.249 112.451 24.249C112.927 24.249 113.301 24.2036 113.573 24.113C113.845 24.0223 114.032 23.858 114.134 23.62C114.247 23.3706 114.304 23.0193 114.304 22.566C114.304 22.0786 114.247 21.7103 114.134 21.461C114.021 21.2003 113.822 21.019 113.539 20.917C113.267 20.815 112.887 20.7583 112.4 20.747H108.15V19.098H112.366C112.785 19.0866 113.114 19.0413 113.352 18.962C113.601 18.8826 113.777 18.7296 113.879 18.503C113.981 18.2763 114.032 17.959 114.032 17.551C114.032 17.1316 113.975 16.8143 113.862 16.599C113.76 16.3723 113.579 16.2193 113.318 16.14C113.057 16.0606 112.695 16.021 112.23 16.021C111.595 16.021 111.034 16.021 110.547 16.021C110.06 16.021 109.623 16.0266 109.238 16.038C108.853 16.038 108.496 16.0493 108.167 16.072L107.912 14.27C108.365 14.2246 108.802 14.1963 109.221 14.185C109.652 14.1623 110.116 14.151 110.615 14.151C111.114 14.1396 111.697 14.134 112.366 14.134ZM110.462 14.27V26H107.912V14.27H110.462Z"
              fill="white" />
            <path
              d="M103.096 14.27C103.311 14.27 103.498 14.3323 103.657 14.457C103.827 14.5816 103.94 14.746 103.997 14.95L107.397 26H104.745L102.348 17.381C102.302 17.1883 102.257 16.9956 102.212 16.803C102.166 16.599 102.127 16.4063 102.093 16.225H101.634C101.6 16.4063 101.56 16.599 101.515 16.803C101.481 16.9956 101.435 17.1883 101.379 17.381L98.9817 26H96.3127L99.7297 14.95C99.7864 14.746 99.8941 14.5816 100.053 14.457C100.223 14.3323 100.415 14.27 100.631 14.27L103.096 14.27ZM104.898 20.951V22.906H98.8117V20.951H104.898Z"
              fill="white" />
            <path
              d="M95.8252 14.27V25.065C95.8252 25.6883 95.5135 26 94.8902 26H93.4622C93.1789 26 92.9635 25.9376 92.8162 25.813C92.6689 25.677 92.5329 25.4786 92.4082 25.218L89.1612 19.064C89.0252 18.8033 88.8892 18.5143 88.7532 18.197C88.6285 17.8796 88.5209 17.5736 88.4302 17.279H88.2432C88.2772 17.585 88.3055 17.8966 88.3282 18.214C88.3509 18.52 88.3622 18.826 88.3622 19.132V26H85.8972V15.205C85.8972 14.5816 86.2145 14.27 86.8492 14.27H88.2602C88.5322 14.27 88.7362 14.338 88.8722 14.474C89.0195 14.5986 89.1612 14.7913 89.2972 15.052L92.4422 21.019C92.5782 21.2796 92.7199 21.5686 92.8672 21.886C93.0146 22.2033 93.1562 22.532 93.2922 22.872H93.4962C93.4622 22.532 93.4339 22.2033 93.4112 21.886C93.3999 21.5573 93.3942 21.2343 93.3942 20.917L93.3772 14.27H95.8252Z"
              fill="white" />
            <path d="M84.2144 14.27V26H81.6304V14.27H84.2144Z" fill="white" />
            <path
              d="M75.746 14.27V23.042C75.746 23.3253 75.8254 23.5406 75.984 23.688C76.1427 23.8353 76.3694 23.909 76.664 23.909H80.761L80.88 25.864C80.0754 25.9546 79.231 26.0056 78.347 26.017C77.4744 26.0396 76.6017 26.051 75.729 26.051C74.879 26.051 74.233 25.8243 73.791 25.371C73.3604 24.9063 73.145 24.317 73.145 23.603V14.27H75.746Z"
              fill="white" />
            <path
              d="M68.3626 14.27C68.5779 14.27 68.7649 14.3323 68.9236 14.457C69.0936 14.5816 69.2069 14.746 69.2636 14.95L72.6636 26H70.0116L67.6146 17.381C67.5693 17.1883 67.5239 16.9956 67.4786 16.803C67.4333 16.599 67.3936 16.4063 67.3596 16.225H66.9006C66.8666 16.4063 66.8269 16.599 66.7816 16.803C66.7476 16.9956 66.7023 17.1883 66.6456 17.381L64.2486 26H61.5796L64.9966 14.95C65.0533 14.746 65.1609 14.5816 65.3196 14.457C65.4896 14.3323 65.6823 14.27 65.8976 14.27L68.3626 14.27ZM70.1646 20.951V22.906H64.0786V20.951H70.1646Z"
              fill="white" />
            <path
              d="M62.7439 14.27L59.5479 25.286C59.4912 25.49 59.3779 25.66 59.2079 25.796C59.0492 25.932 58.8566 26 58.6299 26H56.2499C56.0119 26 55.8079 25.932 55.6379 25.796C55.4792 25.66 55.3772 25.49 55.3319 25.286L52.1189 14.27H54.8049L56.9469 22.736C56.9922 22.9513 57.0376 23.1723 57.0829 23.399C57.1396 23.6143 57.1849 23.8296 57.2189 24.045H57.6609C57.6949 23.8296 57.7346 23.6086 57.7799 23.382C57.8366 23.1553 57.8932 22.9343 57.9499 22.719L60.0749 14.27H62.7439Z"
              fill="white" />
            <g clip-path="url(#clip0_2539_11_footer)">
              <rect width="40" height="40" fill="url(#paint0_linear_2539_110_footer)" />
              <path
                d="M12.1923 20.0947C9.34323 20.1069 6.70322 20.6851 5.41602 21.088C5.41602 21.088 17.0925 23.0695 18.0638 31.1301C9.19089 18.3372 -0.487305 33.8089 -0.487305 33.8089C1.53054 33.2796 7.30863 31.7084 11.167 32.3712C13.8068 32.8247 16.3802 35.218 16.2691 35.1878C9.978 36.7356 -0.0164608 64.7344 1.68065 67.0082C3.19393 68.7469 4.70884 68.1538 6.22232 67.2717C6.97145 61.3379 12.8176 35.3034 19.9713 37.405C19.9724 37.4053 19.9734 37.4047 19.9744 37.405C20.5767 37.6112 21.1464 37.9728 21.1773 38.5253C21.2362 39.5778 20.5567 41.2979 20.7172 42.4926C21.0891 45.2649 21.632 46.2291 22.4214 47.1963C24.3068 46.1365 26.1108 42.3155 26.4839 40.3343C28.1733 41.0741 30.889 42.7875 33.1045 49.1512C34.2627 43.1879 32.5924 38.4841 27.1093 36.3955C29.4838 35.3692 39.819 40.5626 41.0805 43.4571C42.3079 38.2377 33.6262 31.8509 26.3983 32.1903C27.784 31.8287 29.3069 32.2512 30.756 31.1841C32.7005 29.7523 34.9682 28.5191 37.0813 27.1946C29.9747 24.1035 23.4165 25.6298 22.9547 28.8292C22.5919 21.7284 17.0814 20.0741 12.1922 20.0948L12.1923 20.0947Z"
                fill="white" />
            </g>
            <defs>
              <linearGradient id="paint0_linear_2539_110_footer" x1="20" y1="0" x2="20" y2="40"
                gradientUnits="userSpaceOnUse">
                <stop offset="0" stop-color="#FAAD66" />
                <stop offset="0.844644" stop-color="#F849C7" />
              </linearGradient>
              <clipPath id="clip0_2539_11_footer">
                <rect width="40" height="40" fill="white" />
              </clipPath>
            </defs>
          </svg>
        </a>
        <div class="footer__info">
          <a class="footer__info-tel" href="tel:8800000000">8 800 000-00-00</a>
          <p class="footer__info-description">ежедневно с&nbsp;10:00 до&nbsp;21:00</p>
        </div>
        <ul class="social">
          <li class="social__list">
            <a class="social__link" href="#" aria-label="Ссылка на youtube">
              <svg width="20" height="20" fill="none" aria-hidden="true">
                <path
                  d="M18.9906 5.49952C18.7745 4.69629 18.1412 4.06315 17.3381 3.84686C15.8708 3.44531 10.0018 3.44531 10.0018 3.44531C10.0018 3.44531 4.13284 3.44531 2.66557 3.83155C1.87793 4.0477 1.2292 4.69643 1.01305 5.49952C0.626953 6.96664 0.626953 10.0093 0.626953 10.0093C0.626953 10.0093 0.626953 13.0673 1.01305 14.5191C1.22934 15.3222 1.86248 15.9555 2.66571 16.1718C4.14829 16.5733 10.0019 16.5733 10.0019 16.5733C10.0019 16.5733 15.8708 16.5733 17.3381 16.1871C18.1413 15.971 18.7745 15.3377 18.9908 14.5346C19.3769 13.0673 19.3769 10.0248 19.3769 10.0248C19.3769 10.0248 19.3923 6.96664 18.9906 5.49952Z"
                  fill="#9E5FC4" />
                <path d="M8.13477 12.82L13.0152 10.0091L8.13477 7.19812V12.82Z" fill="white" />
              </svg>
            </a>
          </li>
          <li class="social__list">
            <a class="social__link" href="#" aria-label="Ссылка на вконтакте">
              <svg width="20" height="20" aria-hidden="true">
                <path fill-rule="evenodd" clip-rule="evenodd"
                  d="M18.7447 4.95695C18.8722 4.50164 18.7447 4.16699 18.1382 4.16699H16.1325C15.6225 4.16699 15.3875 4.45605 15.26 4.77489C15.26 4.77489 14.24 7.43872 12.795 9.16908C12.3276 9.66997 12.1151 9.82916 11.8601 9.82916C11.7326 9.82916 11.5481 9.66998 11.5481 9.21467V4.95695C11.5481 4.41046 11.4001 4.16699 10.975 4.16699H7.82325C7.50463 4.16699 7.31295 4.42059 7.31295 4.66098C7.31295 5.17908 8.03528 5.29851 8.10977 6.75561V9.9205C8.10977 10.6144 7.99287 10.7402 7.73786 10.7402C7.05794 10.7402 5.40411 8.06427 4.42305 5.00254C4.23079 4.40739 4.03796 4.16699 3.52537 4.16699H1.51969C0.946641 4.16699 0.832031 4.45605 0.832031 4.77489C0.832031 5.3441 1.5121 8.16743 3.99814 11.9014C5.65568 14.4512 7.99058 15.8337 10.1154 15.8337C11.3905 15.8337 11.5481 15.5266 11.5481 14.9978V13.0705C11.5481 12.4565 11.6688 12.334 12.0724 12.334C12.3701 12.334 12.88 12.4933 14.0701 13.7228C15.4299 15.1797 15.654 15.8337 16.419 15.8337H18.4247C18.9977 15.8337 19.2843 15.5266 19.1189 14.9207C18.9381 14.3168 18.2889 13.4409 17.4273 12.4023C16.9598 11.8102 16.2586 11.1727 16.0462 10.854C15.7487 10.4441 15.8336 10.2621 16.0462 9.89794C16.0462 9.89794 18.4897 6.20943 18.7447 4.9571V4.95695Z"
                  fill="#9E5FC4" />
              </svg>
            </a>
          </li>
        </ul>
      </div>
    </div>
  </footer>
</body>

</html>
```

### `net_structure.md`
```md
## Механика сетки

Строка `10px` — это **не ряд макета, а линейка**. `row-gap: 0`, поэтому зазор между карточками живёт внутри её собственной ячейки. Высокие карточки могут пересекаться по строкам с соседями из других столбцов.

### Формула

span = (высота_картинки + 40) / 10

где `40 = 10 (margin-bottom ссылки) + 15 (line-height подписи) + 15 (зазор до следующей карточки)`

| Картинка | Блок | Span |
| -------- | ---- | ---- |
| 300      | 340  | 34   |
| 410      | 450  | 45   |
| 240      | 280  | 28   |
| 490      | 530  | 53   |
| 320      | 360  | 36   |

## Колонки

Контейнер `1160 − 40 = 1120`. Галерея `1120 − 215 − 20 = 885`.
7 колонок: `(885 − 6×20) / 7 = 109.286px`

| Span      | Расчёт | Макет | Δ   |
| --------- | ------ | ----- | --- |
| 2 колонки | 238.6  | 240   | 1.4 |
| 3 колонки | 367.9  | 365   | 2.9 |
| 4 колонки | 497.1  | 500   | 2.9 |

Старты колонок: `0 · 129.3 · 258.6 · 387.9 · 517.1 · 646.4 · 775.7`

## Карточки

Линия строки `N` = `y = (N−1) × 10`.

| №   | Фото          | column | row    | y-диапазон | Макет top    |
| --- | ------------- | ------ | ------ | ---------- | ------------ |
| 1   | Галата        | 1/5    | 1/35   | 0–340      | 183 → 0 ✓    |
| 2   | Рисовые       | 5/8    | 1/35   | 0–340      | 183 → 0 ✓    |
| 3   | Ночи Стамбула | 1/4    | 35/80  | 340–790    | 523 → 340 ✓  |
| 4   | Нуса Пенида   | 4/6    | 35/63  | 340–620    | 523 → 340 ✓  |
| 5   | Закат         | 6/8    | 35/63  | 340–620    | 523 → 340 ✓  |
| 6   | Абу-Даби      | 4/8    | 63/97  | 620–960    | 803 → 620 ✓  |
| 7   | Дубай         | 1/4    | 80/133 | 790–1320   | 973 → 790 ✓  |
| 8   | Фаном         | 4/6    | 97/133 | 960–1320   | 1143 → 960 ✓ |
| 9   | Као Сок       | 6/8    | 97/133 | 960–1320   | 1143 → 960 ✓ |

## Почему пересечения законны

- Стамбул: строки **35–80**, колонки **1–3**
- Абу-Даби: строки **63–97**, колонки **4–7**

Строки накладываются (63–80), колонки — нет. Grid разрешает это без конфликта.

Итого сетка: `132 строки × 10 = 1320px`, видимый контент заканчивается на `1305`.

Проверка кнопки: `1320 + 28 = 1348` от верха галереи → `183 + 1348 = 1531` — совпадает с макетом. Низ кнопки `1577` + `margin-bottom: 80` = `1657`, футер в макете `~1655` (Δ2).

## Разметка карточки

`figure > a > img` + `figcaption` — `figcaption` остаётся прямым потомком `figure` (требование HTML-валидатора), ссылка обёртывает только изображение и получает доступное имя из `alt`.

## Ручки подгонки

| Что двигать            | Эффект                      | Ограничение                        |
| ---------------------- | --------------------------- | ---------------------------------- |
| `margin-bottom` ссылки | Вертикаль подписи           | `0…25px`, span не меняется         |
| `grid-row` start       | Сдвиг карточки по вертикали | Кратно 10px                        |
| `grid-auto-rows`       | Шаг линейки                 | `5px` даст точность 5, но spans ×2 |
| `column-gap`           | Ширина колонок              | Пересчитать spans не нужно         |
| Высота картинки        | —                           | Требует пересчёта span             |

Ключевое: **span задаёт ячейку, контент просто должен влезть**.

## Глобальные сбросы

В `reboot.css` централизованы: `box-sizing`, обнуление `margin` у `h1/h2/p/figure/ul/ol`, сброс списков, `img`/`svg` в `block`, сброс `a` и `button` (включая `font: inherit`), скроллбар в палитре проекта. Блоки этих свойств не дублируют.

```

### `css/style.css`
```css
/* Global */
/* ------------------------------------ */
@import "global/fonts.css";
@import "global/reboot.css";
@import "global/visually-hidden.css";
@import "global/container.css";

/* Blocks */
/* ------------------------------------ */
@import "blocks/btn.css";
@import "blocks/header.css";
@import "blocks/burger.css";
@import "blocks/breadcrumbs.css";
@import "blocks/gallery.css";
@import "blocks/gallery-card.css";
@import "blocks/gallery-nav.css";
@import "blocks/footer.css";
@import "blocks/social.css";
```

### `css/blocks/breadcrumbs.css`
```css
.breadcrumbs {
  padding: 15px 0 0;
  margin: 0 0 30px 0;
}

.breadcrumbs__list {
  display: flex;
  gap: 24px;
  padding: 0;
  margin: 0;
  list-style: none;
}

.breadcrumbs__item {
  position: relative;
}

.breadcrumbs__link {
  display: block;
  font-size: 14px;
  line-height: 18px;
  position: relative;
}

.breadcrumbs__link--active {
  color: #a1a1a1;
}

.breadcrumbs__link:not(span)::after {
  content: "";
  width: 3px;
  height: 3px;
  background-color: #a1a1a1;
  border-radius: 50%;
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  right: -14px;
}
```

### `css/blocks/btn.css`
```css
.btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    padding: 13px;
    border: 1px solid transparent;
    background: none;
    font: inherit;
    color: inherit;
    cursor: pointer;
    border-radius: 60px;
    font-size: 14px;
    font-weight: 500;
    line-height: 18px;
}

.btn--outline {
    border-color: #9e5fc4;
    color: #9e5fc4;
}

.btn--primary {
    background-color: #9e5fc4;
    color: #ffffff;
}
```

### `css/blocks/burger.css`
```css
.burger {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 10px;
    padding: 0;
    border: none;
    background: none;
    font: inherit;
    color: inherit;
    cursor: pointer;
    width: 40px;
    height: 40px;
}

.burger__line {
    display: block;
    width: 36px;
    height: 2px;
    background-color: #ffffff;
}
```

### `css/blocks/footer.css`
```css
.footer {
  background-color: #000000;
  padding: 40px 0;
}

.footer__content {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  align-items: center;
  gap: 20px;
}

.footer__info {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.footer__info-tel {
  color: #ffffff;
  font-size: 32px;
  font-weight: 700;
  line-height: 36px;
  letter-spacing: -0.02em;
}

.footer__info-description {
  color: rgba(255, 255, 255, 0.50);
  font-size: 14px;
  line-height: 18px;
  margin: 0;
}
```

### `css/blocks/gallery-card.css`
```css
.gallery-card {
    margin: 0;
}

.gallery-card__link {
    display: block;
    margin-bottom: 5px;
    border-radius: 8px;
}

.gallery-card__image {
    width: 100%;
    border-radius: 8px;
}

.gallery-card__caption {
    color: rgba(36, 36, 36, 0.5);
    text-align: right;
    font-size: 13px;
    line-height: 15px;
}

.gallery-card--pos-1 {
    grid-column: 1 / 5;
    grid-row: 1;
}

.gallery-card--pos-2 {
    grid-column: 5 / 8;
    grid-row: 1;
}

.gallery-card--pos-3 {
    grid-column: 1 / 4;
    grid-row: 2 / span 2;
}

.gallery-card--pos-4 {
    grid-column: 4 / 6;
    grid-row: 2;
}

.gallery-card--pos-5 {
    grid-column: 6 / 8;
    grid-row: 2;
}

.gallery-card--pos-6 {
    grid-column: 4 / 8;
    grid-row: 3 / span 2;
}

.gallery-card--pos-7 {
    grid-column: 1 / 4;
    grid-row: 4 / span 2;
}

.gallery-card--pos-8 {
    grid-column: 4 / 6;
    grid-row: 5;
}

.gallery-card--pos-9 {
    grid-column: 6 / 8;
    grid-row: 5;
}

.gallery-card--pos-1 .gallery-card__image,
.gallery-card--pos-2 .gallery-card__image,
.gallery-card--pos-6 .gallery-card__image {
    height: 300px;
}

.gallery-card--pos-3 .gallery-card__image {
    height: 410px;
}

.gallery-card--pos-4 .gallery-card__image,
.gallery-card--pos-5 .gallery-card__image {
    height: 240px;
}

.gallery-card--pos-7 .gallery-card__image {
    height: 490px;
}

.gallery-card--pos-8 .gallery-card__image,
.gallery-card--pos-9 .gallery-card__image {
    height: 320px;
}
```

### `css/blocks/gallery-nav.css`
```css
.gallery-nav {
    background-color: #ffffff;
    border-radius: 16px;
    padding: 25px 20px 20px;
}

.gallery-nav__list {
    padding: 0;
    margin: 0 0 25px 0;
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

.gallery-nav__link {
    display: flex;
    align-items: center;
    gap: 10px;
    color: #242424;
    font-size: 16px;
    line-height: 20px;
}

.gallery-nav__link--active {
    color: #9e5fc4;
    font-weight: 700;
}

.gallery-nav__icon {
    display: block;
    width: 20px;
    height: 20px;
    flex-shrink: 0;
}
```

### `css/blocks/gallery.css`
```css
.gallery {
    margin: 0 0 80px;
}

.gallery__content {
    display: grid;
    grid-template-columns: 1fr 215px;
    gap: 20px;
    align-items: start;
}

.gallery__grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    column-gap: 20px;
    row-gap: 20px;
    margin-bottom: 40px;
}
```

### `css/blocks/header.css`
```css
.header {
    background: linear-gradient(180deg, #6e48db 0%, #9e5fc4 100%);
    padding-top: 15px;
}

.header__top {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: center;
    padding-bottom: 15px;
    border-bottom: 2px solid rgba(255, 255, 255, 0.2);
}

.header__nav {
    justify-self: start;
}

.header__nav-list,
.header__menu-list {
    padding: 0;
    margin: 0;
    list-style: none;
    display: flex;
    flex-wrap: wrap;
}

.header__nav-list {
    gap: 30px;
}

.header__menu-list {
    gap: 29px;
    padding: 15px 0;
}

.header__nav-link,
.header__city-link,
.header__menu-link {
    color: #ffffff;
    font-size: 15px;
    font-weight: 500;
    line-height: 20px;
}

.header__city-point {
    text-decoration: underline;
}

.header__logo-link {
    display: block;
    justify-self: center;
}

.header__logo {
    display: block;
}

.header__actions {
    display: flex;
    align-items: center;
    gap: 25px;
    justify-self: end;
}

.header__city-link {
    display: flex;
    align-items: center;
    gap: 8px;
}

.header__city-icon {
    display: block;
}

.header__favorite-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    border: none;
    background: none;
    font: inherit;
    color: inherit;
    cursor: pointer;
    width: 40px;
    height: 40px;
    border-radius: 8px;
}

.header__favorite-icon {
    display: block;
}
```

### `css/blocks/social.css`
```css
.social {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  justify-content: flex-end;
  gap: 15px
}

.social__link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 1px solid rgba(158, 95, 196, 0.50);
}

.social__link svg {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
}
```

### `css/global/container.css`
```css
.container {
    max-width: 1160px;
    width: 100%;
    margin: 0 auto;
    padding: 0 20px;
}
```

### `css/global/fonts.css`
```css
@font-face {
  font-family: "Exo-2";
  src: url("../../fonts/Exo2-Regular.woff2") format("woff2"),
    url("../../fonts/Exo2-Regular.woff") format("woff");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Exo-2";
  src: url("../../fonts/Exo2-Medium.woff2") format("woff2"),
    url("../../fonts/Exo2-Medium.woff") format("woff");
  font-weight: 500;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Exo-2";
  src: url("../../fonts/Exo2-Bold.woff2") format("woff2"),
    url("../../fonts/Exo2-Bold.woff") format("woff");
  font-weight: 600;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Exo-2";
  src: url("../../fonts/Exo2-SemiBold.woff2") format("woff2"),
    url("../../fonts/Exo2-SemiBold.woff") format("woff");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

### `css/global/reboot.css`
```css
* {
  box-sizing: border-box;
}

body {
  font-family: "Exo-2", "Arial", sans-serif;
  color: #242424;
  margin: 0;
  padding: 0;
  background-color: #f4f4f5;
}

img {
  display: block;
  max-width: 100%;
  object-fit: cover;
  height: auto;
}

a {
  color: #242424;
  text-decoration: none;
}
```

### `css/global/visually-hidden.css`
```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  white-space: nowrap;
  border: 0;
  clip: rect(0 0 0 0);
  clip-path: inset(100%);
}
```
