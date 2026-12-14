# Крестики-нолики: Новая Эра

**Игра на двоих и против бота · браузерная демоверсия**

[Играть в браузере](https://laubakhmilena.github.io/Krestik-nolik-new-era/) · [Запуск](#запуск) · [Портфолио](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/README.md)

Я разделила перезапуск партии и сброс общего счёта. Это позволяет сыграть серию на одном устройстве и сразу начать следующий раунд.

![Локальная партия вдвоём](docs/screenshots/03-local-multiplayer.webp)

## Игровое решение

Игроки по очереди ставят знаки на поле 3×3. Три в ряд приносят победу, заполненное поле без линии завершает партию вничью. Помимо локальной игры есть бот с тремя уровнями сложности.

<details>
<summary>Другие экраны исходной версии</summary>

![Главное меню Новой Эры в Chromium](docs/screenshots/start.webp)

![Выбор режима: бот или друг](docs/screenshots/02-mode-selection.webp)

![Партия с ботом на сложном уровне](docs/screenshots/04-hard-bot-game.webp)

</details>

## Управление

Выберите режим, затем нажимайте или касайтесь свободной клетки.

## Проверка 14 декабря 2026 года

Codex разыграл победу за пять ходов. После перезапуска поле очистилось, счёт 1–0 сохранился. Предыдущий набор из 16 браузерных проверок включает эмуляцию телефона.

[Отчёт проекта](qa/TEST_SUMMARY.md) · [Общий отчёт](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/projects/QA.md)

Проверки интерфейса запускаются командами `npm ci`, `npx playwright install chromium` и `npm test`.

## Запуск

В корне репозитория выполните `python -m http.server 8000` и откройте `http://localhost:8000/`. Для запуска без платформенного SDK используйте [ветку демоверсии](https://github.com/laubakhmilena/Krestik-nolik-new-era/tree/portfolio-demo). В ней прогресс хранится в браузере. Интеграции Яндекс Игр в демо отключены.

## Файлы проекта

`index.html`, `style.css`, `script.js` — игра; `scripts/` — локальный сервер и проверки; `tests/e2e/` — тесты; `qa/` — документация; `.github/workflows/` — CI.

## Автор и лицензия

[Милена Лаубах (laubakhmilena)](https://github.com/laubakhmilena). Отдельная лицензия не указана.
