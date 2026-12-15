# Проект: Valinabali

## Структура проекта
```text
Valinabali/
├── css/
│   ├── blocks/
│   │   ├── breadcrumbs.css
│   │   ├── btn.css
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
│   └── sprite/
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

```

### `CHANGES.md`
```md
# Внесённые изменения

Журнал изменений проекта Valinabali относительно исходной версии.

## Точка отсчёта

- Исходная версия: `base/original`, тег `original-source`.
- SHA тега 3987ac63df3a3520c57b76502decb4f0a3a758da
- Доработка: `develop`.

## Файлы

| Файл                                | Статус   | Что произошло                                  |
| ----------------------------------- | -------- | ---------------------------------------------- |
| `css/blocks/breadcrumbs.css`        | Изменён  | Изменены стили блока хлебных крошек.           |
| `css/blocks/btn.css`                | Добавлен | Добавлен файл стилей кнопки.                   |
| `css/blocks/footer.css`             | Изменён  | Изменены стили подвала.                        |
| `css/blocks/gallery-nav.css`        | Добавлен | Добавлены стили навигации галереи.             |
| `css/blocks/gallery.css`            | Добавлен | Добавлены стили галереи.                       |
| `css/blocks/header.css`             | Добавлен | Добавлены стили шапки проекта.                 |
| `css/blocks/social.css`             | Изменён  | Изменены стили блока социальных ссылок.        |
| `css/global/container.css`          | Добавлен | Добавлен утилитарный класс `container`.        |
| `css/global/fonts.css`              | Изменён  | Изменены стили шрифтов.                        |
| `css/global/reboot.css`             | Изменён  | Изменены базовые стили.                        |
| `css/global/visually-hidden.css`    | Изменён  | Изменён стиль `visually-hidden`.               |
| `css/style.css`                     | Изменён  | Обновлён основной файл стилей.                 |
| `gallery.html`                      | Изменён  | Обновлена страница галереи фотографий.         |
| `images/abu-dabi.jpg`               | Добавлен | Добавлена фотография Абу-Даби.                 |
| `images/dubai.jpg`                  | Добавлен | Добавлена фотография Дубая.                    |
| `images/fanom_tailand.jpg`          | Добавлен | Добавлена фотография с именем `fanom_tailand`. |
| `images/galata_stambul.jpg`         | Добавлен | Добавлена фотография Галаты в Стамбуле.        |
| `images/night_stambul.jpg`          | Добавлен | Добавлена фотография Стамбула ночью.           |
| `images/nusa_penida.jpg`            | Добавлен | Добавлена фотография Нуса-Пениды.              |
| `images/park_tailand.jpg`           | Добавлен | Добавлена фотография парка в Таиланде.         |
| `images/rice_bali.jpg`              | Добавлен | Добавлена фотография рисовых полей Бали.       |
| `images/sprite.svg`                 | Добавлен | Добавлен SVG-спрайт проекта.                   |
| `images/sprite/burger.svg`          | Добавлен | Добавлена иконка меню.                         |
| `images/sprite/flag.svg`            | Добавлен | Добавлена иконка флага.                        |
| `images/sprite/flag_cuba.svg`       | Добавлен | Добавлен флаг Кубы.                            |
| `images/sprite/flag_dominicana.svg` | Добавлен | Добавлен флаг Доминиканы.                      |
| `images/sprite/flag_france.svg`     | Добавлен | Добавлен флаг Франции.                         |
| `images/sprite/flag_italy.svg`      | Добавлен | Добавлен флаг Италии.                          |
| `images/sprite/flag_japan.svg`      | Добавлен | Добавлен флаг Японии.                          |
| `images/sprite/flag_malasiya.svg`   | Добавлен | Добавлен флаг с именем `malasiya`.             |
| `images/sprite/flag_russia.svg`     | Добавлен | Добавлен флаг России.                          |
| `images/sprite/flag_tailand.svg`    | Добавлен | Добавлен флаг с именем `tailand`.              |
| `images/sprite/flag_turkey.svg`     | Добавлен | Добавлен флаг Турции.                          |
| `images/sprite/heart.svg`           | Добавлен | Добавлена иконка сердца.                       |
| `images/sprite/location.svg`        | Добавлен | Добавлена иконка местоположения.               |
| `images/sprite/logo.svg`            | Добавлен | Добавлен логотип проекта.                      |
| `images/sprite/vk.svg`              | Добавлен | Добавлена иконка VK.                           |
| `images/sprite/youtube.svg`         | Добавлен | Добавлена иконка YouTube.                      |
| `images/sunset_maldive.jpg`         | Добавлен | Добавлена фотография заката на Мальдивах.      |

## Что доработано

- **Изображения:** добавлены фотографии (`style: add images`).
- **Путь к стилям:** исправлен путь сервера к `style.css` (`fix: server path for style.css`).
- **Контейнер:** создан утилитарный класс `container` (`feat: добавлен утилитарный класс container`).
- **SVG-спрайт и иконки:** создан спрайт и подключены иконки; добавлены иконки для шапки и флаги (`feat: создан SVG-спрайт и подключены иконки`, `feat: добавлены иконки для шапки`, `feat: adding flags to sprite`).
- **Шапка:** добавлена шапка проекта с навигацией (`feat: добавлена шапка проекта с навигацией`).
- **Галерея:** добавлена галерея фотографий с сеткой и навигацией по странам; для сетки указано `grid-auto-rows: 10px` (`feat: галерея фотографий с сеткой и навигацией по странам`, `feat: галерея фотографий — сетка на тонких строках (grid-auto-rows: 10px)`).
- **Документация:** `net_structure.md` перемещён в `docs`, `context.md` удалён (`docs: move net_structure.md to docs`, `docs: delete context.md`).

## Раунды правок по замечаниям заказчика

Секция-заготовка. Сведения о раундах и замечаниях в предоставленных данных отсутствуют.

| Раунд | Замечание заказчика | Внесённые изменения |
| ----- | ------------------- | ------------------- |
| —     | Требует уточнения   | —                   |

## Как проверить дельту

Сравнить исходную версию и доработку: `compare/original-source...develop`.

## TODO / требует уточнения

- Указать SHA тега `original-source`.
- Заполнить раунды правок по замечаниям заказчика.
- Уточнить расшифровку имён файлов `fanom_tailand`, `malasiya` и `tailand`, если требуются нормализованные названия.

```

### `README.md`
```md
# Valinabali

Статический проект на HTML и CSS с галереей фотографий.  
В галерее есть сетка фотографий и навигация по странам.

## Демо

[Репозиторий проекта](https://github.com/romiusricco/Valinabali.git)

## Быстрый старт

Откройте `gallery.html` через Live Server.

## Стек

- HTML
- CSS

## Возможности

- Галерея фотографий с сеткой и навигацией по странам.
- Шапка проекта с навигацией.
- SVG-спрайт с иконками и флагами.
- Утилитарный класс `container`.

## Структура проекта

```text
css/
├── blocks/
│   ├── breadcrumbs.css
│   ├── btn.css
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
├── Exo2-Bold.woff
├── Exo2-Bold.woff2
├── Exo2-Medium.woff
├── Exo2-Medium.woff2
├── Exo2-Regular.woff
├── Exo2-Regular.woff2
├── Exo2-SemiBold.woff
└── Exo2-SemiBold.woff2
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
├── sunset_maldive.jpg
├── sprite.svg
└── sprite/
    ├── burger.svg
    ├── flag.svg
    ├── flag_cuba.svg
    ├── flag_dominicana.svg
    ├── flag_france.svg
    ├── flag_italy.svg
    ├── flag_japan.svg
    ├── flag_malasiya.svg
    ├── flag_russia.svg
    ├── flag_tailand.svg
    ├── flag_turkey.svg
    ├── heart.svg
    ├── location.svg
    ├── logo.svg
    ├── vk.svg
    └── youtube.svg
```

## О доработке

Исходник находится в `base/original` (тег `original-source`).  
Детали изменений — в [CHANGES.md](./CHANGES.md).  
Сравнение: `compare/original-source...main`.

## Лицензия

Лицензия в предоставленных данных не указана.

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
  <title>Галерея фотографий — Valinabali</title>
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
          <svg width="140" height="40" aria-hidden="true">
            <use href="images/sprite.svg#logo"></use>
          </svg>
        </a>
        <div class="header__actions">
          <a class="header__city-link" href="#">
            <svg class="header__city-icon" width="17" height="21" aria-hidden="true">
              <use href="images/sprite.svg#location"></use>
            </svg>
            <span class="header__city-text">Вылет из&nbsp;<span class="header__city-point">Новосибирска</span></span>
          </a>
          <button class="header__favorite-btn" type="button" aria-label="Избранное">
            <svg width="22" height="20" aria-hidden="true">
              <use href="images/sprite.svg#heart"></use>
            </svg>
          </button>
          <button class="burger header__burger-btn" type="button" aria-label="Открыть меню">
            <svg class="burger__icon" width="40" height="40" aria-hidden="true">
              <use href="images/sprite.svg#burger"></use>
            </svg>
          </button>
        </div>
      </div>
      <div class="header__divider"></div>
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
    <section class="breadcrumbs">
      <div class="container">
        <h2 class="visually-hidden">Хлебные крошки</h2>
        <nav class="breadcrumbs__nav" aria-label="Хлебные крошки">
          <ul class="breadcrumbs__list">
            <li class="breadcrumbs__item">
              <a class="breadcrumbs__link" href="#">Главная</a>
            </li>
            <li class="breadcrumbs__item">
              <span class="breadcrumbs__link breadcrumbs__link--active" aria-current="page">Галерея</span>
            </li>
          </ul>
        </nav>
      </div>
    </section>

    <!-- Галерея фотографий -->
    <section class="gallery">
      <div class="container">
        <h1 class="visually-hidden">Галерея фотографий направлений</h1>
        <div class="gallery__content">
          <div class="gallery__main">
            <div class="gallery__grid">
              <figure class="card card--pos-1">
                <a class="card__link" href="#">
                  <img class="card__image" src="images/galata_stambul.jpg" width="500" height="300"
                    alt="Галатская башня над кварталами Стамбула">
                </a>
                <figcaption class="card__caption">Галата, Стамбул</figcaption>
              </figure>
              <figure class="card card--pos-2">
                <a class="card__link" href="#">
                  <img class="card__image" src="images/rice_bali.jpg" width="365" height="300"
                    alt="Зелёные рисовые террасы среди пальм">
                </a>
                <figcaption class="card__caption">Рисовые террасы, Тегалаланг, Бали</figcaption>
              </figure>
              <figure class="card card--pos-3">
                <a class="card__link" href="#">
                  <img class="card__image" src="images/night_stambul.jpg" width="365" height="410"
                    alt="Ночная подсветка мечети и&nbsp;огни на&nbsp;воде Босфора">
                </a>
                <figcaption class="card__caption">Волшебные арабские ночи в&nbsp;Стамбуле</figcaption>
              </figure>
              <figure class="card card--pos-4">
                <a class="card__link" href="#">
                  <img class="card__image" src="images/nusa_penida.jpg" width="240" height="240"
                    alt="Бирюзовая вода и&nbsp;скалы у&nbsp;пляжа">
                </a>
                <figcaption class="card__caption">Пляж и&nbsp;скалы в&nbsp;Нуса Пенида</figcaption>
              </figure>
              <figure class="card card--pos-5">
                <a class="card__link" href="#">
                  <img class="card__image" src="images/sunset_maldive.jpg" width="240" height="240"
                    alt="Пальмы на&nbsp;фоне розового закатного неба">
                </a>
                <figcaption class="card__caption">Закат, Мальдивы</figcaption>
              </figure>
              <figure class="card card--pos-6">
                <a class="card__link" href="#">
                  <img class="card__image" src="images/abu-dabi.jpg" width="500" height="300"
                    alt="Белоснежная мечеть с&nbsp;золотой подсветкой арок">
                </a>
                <figcaption class="card__caption">Архитектура, Абу-Даби</figcaption>
              </figure>
              <figure class="card card--pos-7">
                <a class="card__link" href="#">
                  <img class="card__image" src="images/dubai.jpg" width="365" height="490"
                    alt="Вид сверху на&nbsp;отель-парус и&nbsp;искусственные острова">
                </a>
                <figcaption class="card__caption">Дубай</figcaption>
              </figure>
              <figure class="card card--pos-8">
                <a class="card__link" href="#">
                  <img class="card__image" src="images/fanom_tailand.jpg" width="240" height="320"
                    alt="Обезьяна среди стеблей бамбука">
                </a>
                <figcaption class="card__caption">Район Фаном, Сураттхани, Таиланд</figcaption>
              </figure>
              <figure class="card card--pos-9">
                <a class="card__link" href="#">
                  <img class="card__image" src="images/park_tailand.jpg" width="240" height="320"
                    alt="Лодка на&nbsp;изумрудном озере среди карстовых скал">
                </a>
                <figcaption class="card__caption">Национальный парк Као&nbsp;Сок, Таиланд</figcaption>
              </figure>
            </div>
            <button class="btn btn--outline gallery__show-more" type="button">Показать ещё</button>
          </div>

          <nav class="gallery-nav" aria-labelledby="gallery-nav-title">
            <ul class="gallery-nav__list">
              <li class="gallery-nav__item">
                <a class="gallery-nav__link gallery-nav__link--active" href="#" aria-current="true">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#flag"></use>
                  </svg>
                  Все
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#dominicana"></use>
                  </svg>
                  Доминикана
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#italy"></use>
                  </svg>
                  Италия
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#cuba"></use>
                  </svg>
                  Куба
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#malasiya"></use>
                  </svg>
                  Малайзия
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#tailand"></use>
                  </svg>
                  Таиланд
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#turkey"></use>
                  </svg>
                  Турция
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#russia"></use>
                  </svg>
                  Россия
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#france"></use>
                  </svg>
                  Франция
                </a>
              </li>
              <li class="gallery-nav__item">
                <a class="gallery-nav__link" href="#">
                  <svg class="gallery-nav__icon" aria-hidden="true">
                    <use href="images/sprite.svg#japan"></use>
                  </svg>
                  Япония
                </a>
              </li>
            </ul>
            <button class="btn btn--primary gallery-nav__btn" type="button">Подобрать туры</button>
          </nav>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container">
      <div class="footer__content">
        <a class="footer__logo-link" href="#" aria-label="Valinabali — на главную">
          <svg width="140" height="40" aria-hidden="true">
            <use href="images/sprite.svg#logo"></use>
          </svg>
        </a>
        <div class="footer__info">
          <a class="footer__info-tel" href="tel:8800000000">8&nbsp;800&nbsp;000-00-00</a>
          <p class="footer__info-description">ежедневно с&nbsp;10:00 до&nbsp;21:00</p>
        </div>
        <ul class="social">
          <li class="social__item">
            <a class="social__link" href="#" aria-label="Мы на YouTube">
              <svg aria-hidden="true">
                <use href="images/sprite.svg#youtube"></use>
              </svg>
            </a>
          </li>
          <li class="social__item">
            <a class="social__link" href="#" aria-label="Мы во ВКонтакте">
              <svg aria-hidden="true">
                <use href="images/sprite.svg#vk"></use>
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
@import "blocks/breadcrumbs.css";
@import "blocks/gallery.css";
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
  flex-wrap: wrap;
  gap: 24px;
}

.breadcrumbs__link {
  display: block;
  position: relative;
  font-size: 14px;
  line-height: 18px;
}

.breadcrumbs__link--active {
  color: #a1a1a1;
}

.breadcrumbs__link:not(span)::after {
  content: "";
  position: absolute;
  top: 50%;
  right: -14px;
  width: 3px;
  height: 3px;
  background-color: #a1a1a1;
  border-radius: 50%;
  transform: translateY(-50%);
}
```

### `css/blocks/btn.css`
```css
.btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    height: 46px;
    padding: 0 28px;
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
  color: rgba(255, 255, 255, 0.5);
  font-size: 14px;
  line-height: 18px;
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
    display: flex;
    flex-direction: column;
    gap: 15px;
    margin-bottom: 25px;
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
    width: 20px;
    height: 20px;
    flex-shrink: 0;
}

.gallery-nav__btn {
    width: 165px;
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

.card--pos-1 {
    grid-column: 1 / 5;
    grid-row: 1 / 35;
}

.card--pos-2 {
    grid-column: 5 / 8;
    grid-row: 1 / 35;
}

.card--pos-3 {
    grid-column: 1 / 4;
    grid-row: 35 / 80;
}

.card--pos-4 {
    grid-column: 4 / 6;
    grid-row: 35 / 63;
}

.card--pos-5 {
    grid-column: 6 / 8;
    grid-row: 35 / 63;
}

.card--pos-6 {
    grid-column: 4 / 8;
    grid-row: 63 / 97;
}

.card--pos-7 {
    grid-column: 1 / 4;
    grid-row: 80 / 133;
}

.card--pos-8 {
    grid-column: 4 / 6;
    grid-row: 97 / 133;
}

.card--pos-9 {
    grid-column: 6 / 8;
    grid-row: 97 / 133;
}

.card__link {
    display: block;
    margin-bottom: 5px;
    border-radius: 8px;
}


.card__image {
    width: 100%;
    border-radius: 8px;
}

.card--pos-1 .card__image,
.card--pos-2 .card__image,
.card--pos-6 .card__image {
    height: 300px;
}

.card--pos-3 .card__image {
    height: 410px;
}

.card--pos-4 .card__image,
.card--pos-5 .card__image {
    height: 240px;
}

.card--pos-7 .card__image {
    height: 490px;
}

.card--pos-8 .card__image,
.card--pos-9 .card__image {
    height: 320px;
}

.card__caption {
    color: rgba(36, 36, 36, 0.5);
    text-align: right;
    font-size: 13px;
    line-height: 15px;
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
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding-bottom: 15px;
}

.header__nav-list,
.header__menu-list {
    display: flex;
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

.header__nav-link--active,
.header__city-point {
    text-decoration: underline;
}

.header__logo-link {
    display: block;
}

.header__actions {
    display: flex;
    align-items: center;
    gap: 30px;
}

.header__city-link {
    display: flex;
    align-items: center;
    gap: 8px;
}

.header__favorite-btn,
.burger {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    border-radius: 8px;
}

.header__burger-btn {
    margin-left: -10px;
}

.header__divider {
    height: 2px;
    background: rgba(255, 255, 255, 0.2);
}

.header__menu-link {
    white-space: nowrap;
}
```

### `css/blocks/social.css`
```css
.social {
  display: flex;
  justify-content: flex-end;
  gap: 15px;
  margin-right: 10px;
}

.social__link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 1px solid rgba(158, 95, 196, 0.5);
}


.social__link svg {
  width: 18px;
  height: 18px;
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

html {
  scrollbar-color: #9e5fc4 #ece9f5;
  scrollbar-width: thin;
}

body {
  font-family: "Exo-2", "Arial", sans-serif;
  color: #242424;
  margin: 0;
  background-color: #f4f4f5;
}

h1,
h2,
p,
figure,
ul,
ol {
  margin: 0;
}

ul,
ol {
  padding: 0;
  list-style: none;
}

section {
  scroll-margin-top: 130px;
}

img {
  display: block;
  max-width: 100%;
  height: auto;
  object-fit: cover;
}

svg {
  display: block;
}

a {
  color: #242424;
  text-decoration: none;
}

button {
  padding: 0;
  border: none;
  background: none;
  font: inherit;
  color: inherit;
  cursor: pointer;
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
