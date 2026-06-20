# Vue.js 3 Components Fundamentals — практические задания

Решения практических упражнений курса
[Vue.js 3 Components Fundamentals With the Options API](https://vueschool.io/courses/vue-js-3-components-fundamentals)
от [Vue School](https://vueschool.io/).

Курс посвящён основам компонентов Vue.js 3 на **Options API**: props,
custom events, регистрация компонентов, lifecycle hooks, слоты. В разделе
**Vue.js 3 Component Exercises** даны два практических задания — их решения
находятся в этом репозитории.

Формат полностью повторяет формат упражнений курса: одиночные HTML-файлы,
**Vue 3** и **Semantic UI** подключены через CDN, без сборки и без npm —
достаточно открыть файл в браузере.

## Как открыть

Самый простой способ — открыть `index.html` напрямую в браузере (двойной
клик по файлу), оттуда есть ссылки на оба упражнения.

Либо открыть каждое упражнение по отдельности:

- [`github-profile/index.html`](./github-profile/index.html)
- [`notification-message/index.html`](./notification-message/index.html)

Если открываете в VS Code — удобно установить расширение **Live Server**
и запускать файлы через "Go Live" / "Open with Live Server", чтобы `fetch`
к GitHub API в первом упражнении точно работал (некоторые браузеры
блокируют запросы со страниц, открытых по протоколу `file://`).

## Задание 1 — GitHub User Profile Component

**Папка:** [`github-profile/`](./github-profile/)

Компонент `github-profile` отображает профиль пользователя GitHub: аватар,
имя, дату регистрации, био и количество подписчиков. Данные запрашиваются
с реального API `https://api.github.com/users/<username>`.

Что демонстрирует:

- **Prop** `username` — компонент получает имя пользователя от родителя
- **Custom event** `profile-loaded` — компонент сообщает родителю, что
  данные загрузились (родитель показывает уведомление об этом)
- `watch` с `immediate: true` — перезагружает профиль при смене `username`
- Условный рендеринг состояний: загрузка / ошибка / готовый профиль
- Карточка оформлена через `ui card` из Semantic UI

В демо можно ввести любое имя пользователя GitHub в поле вверху страницы
и нажать «Загрузить профиль» (или Enter), чтобы увидеть, как компонент
реагирует на изменение prop.

## Задание 2 — Notification Component

**Папка:** [`notification-message/`](./notification-message/)

Компонент `notification-message` — переиспользуемое уведомление на основе
[Semantic UI Message](https://semantic-ui.com/collections/message.html).

Что демонстрирует:

- **Props** `message`, `header`, `type` — содержимое и тип уведомления
  (`info`, `warning`, `error`, `success`) передаются родителем
- `validator` у prop `type`, ограничивающий допустимые значения
- **Custom event** `close` — по клику на крестик компонент не удаляет себя
  сам, а просит родителя об этом (родитель хранит список и управляет им)
- `v-for` со списком уведомлений и условный рендеринг заголовка (`v-if`)

В демо четыре уведомления разных типов; каждое можно закрыть, а кнопка
«Показать уведомления снова» появляется, когда список пуст.

## Технологии

- [Vue.js 3](https://vuejs.org/) (Options API, через CDN `unpkg.com/vue@3`)
- [Semantic UI](https://semantic-ui.com/) (через CDN `cdnjs.cloudflare.com`)
- [GitHub REST API](https://docs.github.com/en/rest/users/users) (упражнение 1)

## Структура репозитория

```
vue-exercises/
├── index.html                       # витрина со ссылками на оба упражнения
├── github-profile/
│   └── index.html                   # Задание 1
└── notification-message/
    └── index.html                   # Задание 2
```

## Источник заданий

- [Build a Github User Profile Vue Component](https://vueschool.io/lessons/vue-3-build-a-github-user-profile-vue-component)
- [Build a Notification Vue Component](https://vueschool.io/lessons/vue-3-build-a-notification-vue-component)
- [Официальный boilerplate курса на GitHub](https://github.com/vueschool/vuejs-3-component-fundamentals)
