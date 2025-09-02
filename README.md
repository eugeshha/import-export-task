# Import/Export Task

Домашнее задание к лекции «Модули» - работа с ES6 модулями.

## Структура проекта

```
src/
├── domain.js    # Модуль предметной области
├── game.js      # Модуль игры
└── app.js       # Главный модуль приложения
```

## Запуск

```bash
npm start
```

## Описание

Проект демонстрирует:
- Экспорт класса Character как default из модуля domain
- Импорт Character в модуле game
- Экспорт Game как default, а также именованные экспорты из модуля game
- Импорт с переименованием функций в модуле app

### Модули:

- **domain.js**: Содержит класс Character (default export)
- **game.js**: Содержит классы Game, GameSavingData и функции readGameSaving, writeGameSaving
- **app.js**: Главный модуль, импортирует все необходимые компоненты
