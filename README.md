# W1NESWORLD — сайт сервера

- Исходник: `sites/w1nesworld/index.html` (плюс `hero.jpg` и `fonts/` рядом)
- Готовый одиночный файл: `w1nesworld.html` в корне чата (картинка и шрифты встроены, открывается офлайн)
- Контент: лавки, цены, варпы и факты — из `tradehall.sk` / конфигов сервера (декабрь 2026)
- Тема: Minecraft — пиксельные панели, кнопки в стиле MC; текст набран Rubik (400..700, OFL), заголовки — Press Start 2P, мелкие акценты — Pixelify Sans (оба OFL с кириллицей)
- Картинки — `img/` (спавн, деревня, друзья, рыбалка, шахта, база, клан, торговый ряд, античит-баннер), шириной 1100px, вшиваются при сборке бандла

## Пересборка и проверка

Из корня чата:

```text
multitool-node --skill websites site.cjs bundle sites/w1nesworld/index.html w1nesworld.html
multitool-node --skill websites site.cjs check w1nesworld.html
multitool-node --skill websites verify.cjs w1nesworld.html --actions actions-website.json
```

Проверка исходника: `multitool-node --skill websites site.cjs check sites/w1nesworld/index.html`
(для исходника ожидаемо ругается на невстроенный `hero.jpg` — это нормально, он встраивается при сборке бандла).

## Правки

- Контент (лавки, цены) — массив `SHOPS` в `<script>` в `index.html`.
- Стили — `<style>` в начале файла; палитра в `:root` (`--gold`, `--green`, `--aqua`, `--panel`).
- Шрифты: `fonts/rubik-{lat,cyr}.woff2` (Rubik 400..700 — основной, читаемый), `fonts/press-{lat,cyr}.woff2` (Press Start 2P — заголовки), `fonts/pixelify-{lat,cyr}.woff2` (Pixelify Sans — подписи); лицензии OFL — `fonts/Rubik-OFL.txt`, `fonts/PixelSans-OFL.txt`.
- Блоки «У нас дружелюбно» (`#friendly` + галерея), «О сервере» (`#server`), «Чем круче» (`#why`), «Правила» (`#rules`), «Донат-ранги» (`#donate`), «Обо мне» (`#about`) — статичный HTML, править прямо там.
- Раздел «Донат-ранги» (`#donate`): 10 карточек рангов (`.ranks .rank`, цвета через `--rc`) и раскрывающиеся подробности (`#rank-details-<id>`, класс `.rank-details`) — те же 10 рангов, что и в игре (`/donate`), цены в рублях.
