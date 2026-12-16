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

## Ссылки на ветки репозитория Valinabali

### Ветки

| Ветка           | URL                                                          |
| --------------- | ------------------------------------------------------------ |
| `main`          | https://github.com/romiusricco/Valinabali/tree/main          |
| `develop`       | https://github.com/romiusricco/Valinabali/tree/develop       |
| `portfolio`     | https://github.com/romiusricco/Valinabali/tree/portfolio     |
| `release/1.0.1` | https://github.com/romiusricco/Valinabali/tree/release/1.0.1 |

### Теги

| Тег               | URL                                                            |
| ----------------- | -------------------------------------------------------------- |
| `original-source` | https://github.com/romiusricco/Valinabali/tree/original-source |
| `v1.0.1`          | https://github.com/romiusricco/Valinabali/tree/v1.0.1          |

### Сравнения (diff)

| Что сравниваем           | URL                                                                               |
| ------------------------ | --------------------------------------------------------------------------------- |
| Исходник → develop       | https://github.com/romiusricco/Valinabali/compare/original-source...develop       |
| Исходник → release/1.0.1 | https://github.com/romiusricco/Valinabali/compare/original-source...release/1.0.1 |
| develop → release/1.0.1  | https://github.com/romiusricco/Valinabali/compare/develop...release/1.0.1         |
| main → develop           | https://github.com/romiusricco/Valinabali/compare/main...develop                  |

### GitHub Pages (portfolio)

https://romiusricco.github.io/Valinabali/

### Релизный архив

https://github.com/romiusricco/Valinabali/archive/refs/tags/v1.0.1.zip
