# webpack-project

Учебный проект: сборка модульного приложения на Webpack.

## Структура

- `src/js/domain.js` — модуль Domain (логика предметной области)
- `src/js/game.js` — модуль Game (работа приложения)
- `src/js/app.js` — модуль App (запуск)
- `src/index.js` — entry point Webpack
- `src/index.html` — шаблон HTML

## Запуск

```bash
npm install     # установка зависимостей
npm run build   # сборка бандла в dist
npm run serve   # запуск HTTP-сервера для dist
