# AV.dev — Портфолио и Telegram-система приёма заявок

Сайт-визитка студии разработки **AV.dev** с интегрированным Telegram-ботом и Mini App калькулятором для быстрой оценки проектов и приёма заявок.

## Что внутри

- **Лендинг (`frontend/index.html`)** — адаптивный одностраничный сайт на Tailwind CSS с блоком услуг, кейсов и формой обратной связи.
- **Telegram Mini App (`miniapp.html`)** — интерактивный калькулятор стоимости и сроков разработки (выбор типа проекта и дополнительных опций).
- **Telegram-бот (`bot_miniapp.py`)** — приём заявок из Mini App, сохранение в SQLite, уведомления администратору и встроенная админ-панель (`/admin`) с просмотром последних заявок, статистикой, выгрузкой в CSV и очисткой БД.
- **Backend API (`backend/main.py`)** — серверная часть на FastAPI для обработки заявок с сайта и интеграции с Telegram.

## Стек

- **Backend:** Python 3.12, FastAPI, pyTelegramBotAPI (TeleBot), python-dotenv
- **База данных:** SQLite (`leads.db`)
- **Frontend:** HTML5, Tailwind CSS, Telegram WebApp API

## Структура проекта

```text
avdev_site/
├── backend/
│   └── main.py          # FastAPI бэкенд
├── frontend/
│   └── index.html       # Основной лендинг AV.dev
├── bot_miniapp.py       # Telegram-бот с админ-панелью
├── miniapp.html         # Telegram Mini App (калькулятор)
├── requirements.txt     # Зависимости Python
├── .env                 # Локальные переменные окружения (в .gitignore)
└── .gitignore
