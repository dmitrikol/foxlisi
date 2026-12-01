# FOXLISI

**EN** — A calm, private web app that helps you understand how you feel and find a short practice that fits the moment.

**RU** — Спокойное приватное веб-приложение, которое помогает понять своё состояние и найти короткую практику, подходящую именно сейчас.

FOXLISI is built around one idea: you do not need more advice, you need a small, precise next step. Five quick questions lead to three practices chosen for your state, your goal, and the time you actually have.

FOXLISI построен вокруг одной идеи: вам не нужен ещё один поток советов — нужен маленький точный следующий шаг. Пять коротких вопросов приводят к трём практикам, подобранным под ваше состояние, цель и реально доступное время.

> **EN** — The source code lives in a private repository. This repository is the public description of the product: no application code is published here.
>
> **RU** — Исходный код находится в приватном репозитории. Этот репозиторий — публичное описание продукта: код приложения здесь не публикуется.

## How it works · Как это работает

1. **Check in · Чек-ин.** Answer five questions about mood, energy, tension, your goal, and available time. · Пять вопросов о настроении, энергии, напряжении, цели и доступном времени.
2. **Get your map · Получите карту.** One primary practice and two alternatives, each with a short explanation of why it was chosen. · Одна основная практика и две альтернативы — с объяснением, почему они выбраны.
3. **Practice · Практика.** A timed, step-by-step guided session with a countdown timer, pause and resume, and optional browser narration. · Пошаговая сессия с таймером, паузой и необязательной озвучкой в браузере.
4. **Reflect · Отметьте результат.** Share how you feel afterwards and see a gentle before/after summary. · Расскажите, как вы себя чувствуете после, и посмотрите мягкое сравнение «до → после».
5. **Notice patterns · Замечайте закономерности.** Activity, a calendar of completed practices, experience charts, and plain-language insights. · Активность, календарь практик, графики состояния и простые наблюдения.

## What is inside · Что внутри

- **Nine practices · Девять практик** across three directions: BREATH, BODY, and MIND. · Три направления: BREATH, BODY, MIND.
- **Deterministic recommendations · Детерминированные рекомендации** — the same answers always produce the same result, with no hidden randomness. · Одинаковые ответы всегда дают одинаковый результат, без скрытой случайности.
- **Text Mode by default · Текстовый режим по умолчанию**, with optional narration through the browser's Web Speech API. No audio files, no speech sent to a server. · Плюс необязательная озвучка через Web Speech API: без аудиофайлов и без отправки речи на сервер.
- **Honest feedback · Честная обратная связь:** subjective before/after values, never a claim that a practice caused a change. · Субъективные значения «до/после», без утверждений, что практика стала причиной изменений.
- **Personal history · Личная история:** activity, calendar, charts, preferences, and insights that appear only when there is enough data. · Активность, календарь, графики, предпочтения и инсайты — только когда данных достаточно.
- **Real accounts · Настоящие аккаунты:** email and password sign up and sign in, optional anonymous use, automatic merging of earlier anonymous history, password change, sign out, and permanent account deletion. · Регистрация и вход по email и паролю, анонимный режим, автоматическое слияние прежней анонимной истории, смена пароля, выход и полное удаление аккаунта.
- **Plain-language Privacy and Terms · Понятные страницы Privacy и Terms**, written for a real person, not a lawyer. · Написаны для человека, а не для юриста.
- **Premium preview · Превью Premium:** a description of what a future plan could add. Nothing is sold, and no prices or dates are promised. · Описание того, что мог бы добавить будущий тариф. Ничего не продаётся, цены и даты не обещаются.

## Privacy stance · Приватность

- **EN** — Anonymous use is the default; no account is required to start. Personal answers never appear in the address bar. No advertising, no third-party analytics, no tracking pixels. Nothing is sold; the app collects no payment details.
- **RU** — Анонимный режим по умолчанию: для старта аккаунт не нужен. Личные ответы не попадают в адресную строку. Нет рекламы, сторонней аналитики и трекинг-пикселей. Ничего не продаётся, платёжные данные не собираются.

## Screens · Экраны

| Landing · Лендинг | Check-in · Чек-ин |
| --- | --- |
| ![Landing page on desktop](screenshots/landing-desktop.jpg) | ![Check-in on desktop](screenshots/checkin-desktop.jpg) |
| ![Landing page on mobile](screenshots/landing-mobile.jpg) | ![Check-in on mobile](screenshots/checkin-mobile.jpg) |

| Practice player · Плеер практик | Progress · Прогресс | Account · Аккаунт |
| --- | --- | --- |
| ![Practice player during Slow Breathing](screenshots/practice-desktop.jpg) | ![Progress screen with activity, calendar and charts](screenshots/progress-desktop.jpg) | ![Account screen with profile and password change](screenshots/account-desktop.jpg) |

## Technology · Технологии

Next.js App Router, React, TypeScript, Tailwind CSS, Supabase (Postgres and Auth), Vitest and React Testing Library. Server-only data access, httpOnly session cookies, and row-level security.

Next.js App Router, React, TypeScript, Tailwind CSS, Supabase (Postgres и Auth), Vitest и React Testing Library. Доступ к данным только на сервере, httpOnly cookie сессии и row-level security.

## Status · Статус

The prototype covers the full journey: landing, check-in, personal map, practice player with narration, feedback, accounts, account deletion, progress, legal pages, and the Premium preview. Payments and a larger practice library are deliberately out of scope for now.

Прототип покрывает весь путь: лендинг, чек-ин, персональная карта, плеер практик с озвучкой, обратная связь, аккаунты, удаление аккаунта, прогресс, юридические страницы и превью Premium. Платежи и расширение библиотеки практик сознательно отложены.

## Contributors welcome · Приглашаем разработчиков

**EN** — FOXLISI is built by a small team, and we are looking for people who care about calm, honest, privacy-first products. Contribution starts with a short conversation: write to [@dmitrikol](https://github.com/dmitrikol) or open an issue describing what you would like to work on. Active contributors get push access to the private repository, and we are happy to walk through the architecture first.

Who we need:

- **Developers (frontend and backend)** — Next.js, React, TypeScript, Supabase, tests. Fixing bugs, improving reliability, accessibility and performance.
- **Designers (UI and UX)** — the frontend still has rough edges. Help with visual hierarchy, mobile layouts, the design system, states and motion, and making long forms feel calm.
- **Practice specialists** — people who actually teach or practise meditation, breathwork or gentle movement. Help write and adapt the scripts so they match the product's tone and safety rules: no medical claims, no breath retention, nothing that asks anyone to push through pain.
- **Mobile developers (future)** — we plan iOS and Android apps. Experience with React Native or native development is welcome for the later phases.

What helps us most right now: accessibility reviews, test coverage, Russian and English copy editing, and the design and practice roles above.

**RU** — FOXLISI делает небольшая команда, и мы рады людям, которым близки спокойные, честные продукты с приоритетом приватности. Участие начинается с короткого разговора: напишите мейнтейнеру в GitHub ([@dmitrikol](https://github.com/dmitrikol)) или откройте issue в этом репозитории и расскажите, чем хотели бы заняться. Активным участникам мы выдаём доступ к приватному репозиторию с правом пуша и можем сначала провести экскурсию по архитектуре.

Кто нам нужен:

- **Разработчики (фронтенд и бэкенд)** — Next.js, React, TypeScript, Supabase, тесты. Поиск и исправление ошибок, надёжность, доступность, производительность.
- **Дизайнеры (UI и UX)** — фронтенду ещё далеко до идеала. Нужна помощь с визуальной иерархией, мобильными макетами, дизайн-системой, состояниями и анимациями, а также с тем, чтобы длинные формы ощущались спокойными.
- **Специалисты по практикам** — люди, которые реально преподают или практикуют медитацию, дыхательные практики или мягкое движение. Помогите писать и адаптировать сценарии под тон продукта и правила безопасности: без медицинских обещаний, без задержек дыхания, без «терпите боль».
- **Мобильные разработчики (на будущее)** — мы планируем приложения для iOS и Android. Опыт с React Native или нативными технологиями пригодится на следующих этапах.

Что особенно полезно сейчас: аудит доступности, покрытие тестами, редактура русских и английских текстов, а также дизайн и работа со сценариями практик.

## Access · Доступ

**EN** — The code is private by design. If you are interested in the implementation, collaboration, or a walkthrough, contact the maintainer through GitHub.

**RU** — Код закрыт осознанно. Если вам интересна реализация, сотрудничество или экскурсия по проекту — напишите мейнтейнеру в GitHub.
