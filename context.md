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
├── gallery.html
└── net_structure.md
```

## Содержимое файлов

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
              <a class="header__nav-link header__nav-link--active" href="#">Галерея</a>
            </li>
          </ul>
        </nav>
        <a class="header__logo-link" href="#" aria-label="Ссылка на главную">
          <svg width="140" height="40" aria-hidden="true">
            <use href="images/sprite.svg#logo"></use>
          </svg>
        </a>
        <div class="header__actions">
          <a class="header__city-link" href="#">
            <svg class="header__city-icon" width="17" height="21" aria-hidden="true">
              <use href="images/sprite.svg#location"></use>
            </svg>
            <span class="header__city-text">Вылет из&nbsp;<span
                class="header__city-text--underline">Новосибирска</span></span>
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
      <nav class="header__menu" aria-label="Меню категорий отдыха">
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
    <section class="breadcrumbs" aria-label="Хлебные крошки">
      <div class="container">
        <ul class="breadcrumbs__list">
          <li class="breadcrumbs__item">
            <a class="breadcrumbs__link" href="#">Главная</a>
          </li>
          <li class="breadcrumbs__item">
            <span class="breadcrumbs__link breadcrumbs__link--active" aria-current="page">Галерея</span>
          </li>
        </ul>
      </div>
    </section>

    <!-- Галерея фотографий -->
    <section class="gallery">
      <div class="container">
        <h2 class="visually-hidden">Галерея фотографий направлений</h2>
        <div class="gallery__content">
          <div class="gallery__main">
            <div class="gallery__grid">
              <figure class="card card--pos-1">
                <img class="card__image" src="images/galata_stambul.jpg" width="500" height="300"
                  alt="Галатская башня над кварталами Стамбула">
                <figcaption class="card__caption">Галата, Стамбул</figcaption>
              </figure>
              <figure class="card card--pos-2">
                <img class="card__image" src="images/rice_bali.jpg" width="365" height="300"
                  alt="Зелёные рисовые террасы среди пальм">
                <figcaption class="card__caption">Рисовые террасы, Тегалаланг, Бали</figcaption>
              </figure>
              <figure class="card card--pos-3">
                <img class="card__image" src="images/night_stambul.jpg" width="365" height="410"
                  alt="Ночная подсветка мечети и огни на воде Босфора">
                <figcaption class="card__caption">Волшебные арабские ночи в&nbsp;Стамбуле</figcaption>
              </figure>
              <figure class="card card--pos-4">
                <img class="card__image" src="images/nusa_penida.jpg" width="240" height="240"
                  alt="Бирюзовая вода и скалы у пляжа">
                <figcaption class="card__caption">Пляж и&nbsp;скалы в&nbsp;Нуса Пенида</figcaption>
              </figure>
              <figure class="card card--pos-5">
                <img class="card__image" src="images/sunset_maldive.jpg" width="240" height="240"
                  alt="Пальмы на фоне розового закатного неба">
                <figcaption class="card__caption">Закат, Мальдивы</figcaption>
              </figure>
              <figure class="card card--pos-6">
                <img class="card__image" src="images/abu-dabi.jpg" width="500" height="300"
                  alt="Белоснежная мечеть с золотой подсветкой арок">
                <figcaption class="card__caption">Архитектура, Абу-Даби</figcaption>
              </figure>
              <figure class="card card--pos-7">
                <img class="card__image" src="images/dubai.jpg" width="365" height="490"
                  alt="Вид сверху на отель-парус и искусственные острова">
                <figcaption class="card__caption">Дубай</figcaption>
              </figure>
              <figure class="card card--pos-8">
                <img class="card__image" src="images/fanom_tailand.jpg" width="240" height="320"
                  alt="Обезьяна среди стеблей бамбука">
                <figcaption class="card__caption">Район Фаном, Сураттхани, Таиланд</figcaption>
              </figure>
              <figure class="card card--pos-9">
                <img class="card__image" src="images/park_tailand.jpg" width="240" height="320"
                  alt="Лодка на изумрудном озере среди карстовых скал">
                <figcaption class="card__caption">Национальный парк Као Сок, Таиланд</figcaption>
              </figure>
            </div>
            <button class="btn btn--outline gallery__show-more" type="button">Показать ещё</button>
          </div>

          <aside class="gallery-nav" aria-label="Навигация по галерее">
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
          </aside>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container">
      <div class="footer__content">
        <a class="footer__logo-link" href="#" aria-label="Ссылка на главную">
          <svg width="140" height="40" aria-hidden="true">
            <use href="images/sprite.svg#logo"></use>
          </svg>
        </a>
        <div class="footer__info">
          <a class="footer__info-tel" href="tel:8800000000">8&nbsp;800&nbsp;000-00-00</a>
          <p class="footer__info-description">ежедневно с&nbsp;10:00 до&nbsp;21:00</p>
        </div>
        <ul class="social">
          <li class="social__list">
            <a class="social__link" href="#" aria-label="Ссылка на YouTube">
              <svg aria-hidden="true">
                <use href="images/sprite.svg#youtube"></use>
              </svg>
            </a>
          </li>
          <li class="social__list">
            <a class="social__link" href="#" aria-label="Ссылка на ВКонтакте">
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

Строка `10px` — это **не ряд макета, а линейка**. `row-gap: 0`, поэтому зазор между карточками живёт _внутри_ её собственной ячейки. Каждая карточка получает ячейку ровно своей высоты, и высокие карточки могут пересекаться по строкам с соседями из других столбцов.

### Формула

```
span = (высота_картинки + 40) / 10
```

где `40 = 10 (margin подписи) + 15 (line-height) + 15 (зазор до следующей карточки)`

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

| .Span     | Расчёт | Макет | Δ   |
| --------- | ------ | ----- | --- |
| 2 колонки | 238.6  | 240   | 1.4 |
| 3 колонки | 367.9  | 365   | 2.9 |
| 4 колонки | 497.1  | 500   | 2.9 |

Старты колонок (от левого края галереи): `0 · 129.3 · 258.6 · 387.9 · 517.1 · 646.4 · 775.7`

Проверка по макету: Нуса Пенида `left 545 → 385` против колонки 4 `387.9` (Δ2.9). Закат `805 → 645` против колонки 6 `646.4` (Δ1.4). Всё в допуске 10px.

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

Строки накладываются (63–80), колонки — нет. Grid разрешает это без конфликта. Именно этого не умели все предыдущие варианты с крупными строками.

Итого сетка: `132 строки × 10 = 1320px`, видимый контент заканчивается на `1305`.

Проверка кнопки: сетка `1320` + `28` = `1348` от верха галереи → `183 + 1348 = 1531` — совпадает с макетом. Низ кнопки `1577` + `margin-bottom: 80` = `1657`, футер в макете `~1655` (Δ2).

## Ручки подгонки

| Что двигать          | Эффект                      | Ограничение                        |
| -------------------- | --------------------------- | ---------------------------------- |
| `margin-top` подписи | Вертикаль текста            | `0…25px`, span не меняется         |
| `grid-row` start     | Сдвиг карточки по вертикали | Кратно 10px                        |
| `grid-auto-rows`     | Шаг линейки                 | `5px` даст точность 5, но spans ×2 |
| `column-gap`         | Ширина колонок              | Пересчитать spans не нужно         |
| Высота картинки      | —                           | Требует пересчёта span             |

Ключевое: **span задаёт ячейку, контент просто должен влезть**. Поэтому подпись можно двигать свободно, не ломая сетку.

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
  gap: 24px;
  padding: 0;
  margin: 0;
  list-style: none;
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
button {
    padding: 0;
    border: none;
    background: none;
    font-family: inherit;
    cursor: pointer;
}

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
    transition: background-color 0.2s ease, color 0.2s ease, box-shadow 0.2s ease;
}

.btn:focus-visible {
    outline: 2px solid #6e48db;
    outline-offset: 3px;
}

.btn--outline {
    border: 1px solid #9e5fc4;
    color: #9e5fc4;
}

.btn--outline:hover {
    background-color: rgba(158, 95, 196, 0.08);
}

.btn--primary {
    background-color: #9e5fc4;
    color: #ffffff;
}

.btn--primary:hover {
    background-color: #8b4bb0;
    box-shadow: 0 8px 20px rgba(158, 95, 196, 0.35);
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
    padding: 25px 25px 20px;
}

.gallery-nav__list {
    list-style: none;
    margin: 0 0 25px 0;
    padding: 0;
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
    text-decoration: none;
    transition: color 0.2s ease;
}

.gallery-nav__link:hover,
.gallery-nav__link:focus-visible {
    color: #9e5fc4;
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
    width: 100%;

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
    margin-bottom: 28px;
}

.card {
    margin: 0;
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

.card__image {
    width: 100%;
    border-radius: 8px;
    margin-bottom: 10px;
    transition: filter 0.25s ease, box-shadow 0.25s ease;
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

.card:hover .card__image {
    filter: brightness(1.06) saturate(1.08);
    box-shadow: 0 10px 28px rgba(110, 72, 219, 0.28);
}

.card__caption {
    color: rgba(36, 36, 36, 0.5);
    text-align: right;
    font-size: 13px;
    line-height: 15px;
    transition: color 0.25s ease;
}

.card:hover .card__caption {
    color: rgba(36, 36, 36, 0.85);
}

.gallery__show-more {
    width: 100%;
}

@media (max-width: 1000px) {
    .gallery__content {
        grid-template-columns: 1fr;
    }

    .gallery__grid {
        grid-template-columns: repeat(2, 1fr);
        grid-auto-rows: auto;
        row-gap: 20px;
    }

    .card {
        grid-column: auto;
        grid-row: auto;
    }

    .card .card__image {
        height: auto;
        aspect-ratio: 4 / 3;
    }
}

@media (max-width: 600px) {
    .gallery__grid {
        grid-template-columns: 1fr;
    }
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
    padding-bottom: 15px;
}

.header__nav-list,
.header__menu-list {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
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
.header__city-text--underline {
    text-decoration: underline;
}

.header__logo-link {
    display: flex;
    margin: 0 165px;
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
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  justify-content: flex-end;
  gap: 15px;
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
  font-weight: 700;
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
