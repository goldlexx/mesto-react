<div align="center">

# Mesto · React-клиент

**Клиентская версия фотоленты с профилем, карточками мест и диалогами редактирования.**

![React](https://img.shields.io/badge/React-18-087EA4?logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![Create React App](https://img.shields.io/badge/Create%20React%20App-5-09D3AC?logo=createreactapp&logoColor=white)

[Открыть клиент](https://goldlexx.github.io/mesto-react/) · [Полная версия Mesto](https://github.com/goldlexx/react-mesto-api-full)

</div>

![Диалог добавления нового места](docs/interface.jpg)

## О проекте

Mesto React — версия фотоленты, в которой интерфейс и повторно используемые элементы реализованы React-компонентами. Пользователь редактирует профиль и аватар, добавляет карточки мест, открывает фотографии и взаимодействует с лайками.

В этой версии нет экранов регистрации и входа: клиент загружает профиль и карточки из совместимого API.

## Возможности

- Загрузка профиля и списка карточек.
- Редактирование имени и описания профиля.
- Обновление аватара.
- Добавление карточки по названию и URL изображения.
- Просмотр фотографии в увеличенном виде.
- Установка и снятие лайков.
- Удаление собственных карточек.
- Отображение состояния текущего пользователя через React Context.

## Технологии

- React 18.
- JavaScript и React Context.
- Create React App / React Scripts.
- CSS и компонентная архитектура.
- React Testing Library и Jest.

## Конфигурация API

Клиент использует переменную `REACT_APP_API_BASE_URL`. Для локальной настройки создайте `.env.local` на основе `.env.example`.

По умолчанию указан исторический API Практикума. Для сохранения данных нужен доступный совместимый сервис, который поддерживает ожидаемый формат карточек, владельцев и списка лайков. Не помещайте секретные ключи в переменные frontend.

## Установка и запуск

```sh
npm ci
npm start
```

Для production-сборки:

```sh
npm run build
```

Для запуска тестов:

```sh
npm test -- --watchAll=false
```

Тесты проверяют запрос обновления профиля и обработку ответа с ошибкой.

## Связанные проекты

- [Mesto с авторизацией](https://github.com/goldlexx/react-mesto-auth).
- [Mesto Full-stack](https://github.com/goldlexx/react-mesto-api-full).
- [Express API](https://github.com/goldlexx/express-mesto-gha).

## Статус

Клиентский учебный проект. Для работы с реальными профилями и карточками требуется совместимый API; собственный backend в этом репозитории отсутствует.
