# На одной волне

Адаптивный учебный лендинг для сервиса совместного выбора фильмов. Пользователь создаёт демонстрационную комнату, отмечает понравившиеся фильмы, а сервис показывает совпадение вкусов.

## Запуск

```bash
npm install
npm run dev
```

Production build и локальный preview:

```bash
npm run build
npm run preview
```

## Стек

- React 19 + TypeScript + Vite
- CSS Modules
- `one-wave-ui@0.1.1` - Button, Input, Checkbox, MovieCard, Accordion и Modal
- Manrope и Unbounded через стили библиотеки
- Локальные данные без backend, авторизации и внешних API

## Реализовано

- Hero, процесс в три шага, интерактивный каталог, FAQ, финальный CTA, шапка и подвал.
- Поиск, фильтрация по жанрам, выбор/лайки фильмов и модальные окна деталей и комнаты.
- Светлая и тёмная темы с сохранением выбора в `localStorage`.
- Адаптация для мобильных, планшетов и десктопов.

## Ссылки

- [NPM: one-wave-ui](https://www.npmjs.com/package/one-wave-ui)
- [GitHub библиотеки](https://github.com/LeraaZima/one-wave-ui)
- [Storybook библиотеки](https://one-wave-ui.vercel.app/)

## Размещение

В проект добавлен [vercel.json](./vercel.json) с настройками Vite. Для публикации подключите репозиторий в Vercel и используйте стандартную команду `npm run build`.

## Опубликованный проект

- Лендинг: https://one-wave-landing-p3yj.vercel.app/
- GitHub: https://github.com/LeraaZima/one-wave-landing
