# Project Setup — Как развернуть NovaCiv локально

Эта инструкция помогает любому человеку развернуть NovaCiv на своём компьютере. Проект использует минимальное количество зависимостей и запускается за 1–2 минуты.

---

## 🚀 1. Требования

Перед началом нужно установить:

- Node.js 18+
- npm (идёт в комплекте с Node)
- Любой редактор кода (VS Code, WebStorm)

Проверить версии:

node -v
npm -v

---

## 📦 2. Клонирование репозитория

git clone https://github.com/prokurorus/NovaCiv.git
cd NovaCiv

---

## 📁 3. Установка зависимостей

npm install

Проект работает на Node 18+ и Node 20.

---

## 🔧 4. Настройка переменных окружения

В корне проекта создать файл `.env`:

SENDGRID_API_KEY=ВАШ_КЛЮЧ
TELEGRAM_BOT_TOKEN=ВАШ_ТОКЕН
TELEGRAM_CHAT_ID=ВАШ_CHAT_ID
OPENAI_API_KEY=ВАШ_КЛЮЧ

Эти ключи НЕ обязательны для локального запуска.  
Они нужны только для:

- отправки email (SendGrid),
- Telegram-уведомлений,
- ИИ-домового.

---

## ▶️ 5. Локальный запуск проекта

npm run dev

После запуска сайт будет доступен по адресу:

http://localhost:5173

---

## 🏗 6. Структура проекта

NovaCiv/
│
├── public/                 — статические файлы
├── src/
│   ├── components/         — UI-компоненты
│   ├── pages/              — страницы сайта
│   ├── locales/            — переводы (RU/EN/DE/ES…)
│   ├── forum/              — форум на localStorage
│   └── ai/                 — ИИ-домовой
│
├── netlify/
│   └── functions/          — серверные функции (email, Telegram)
│
├── README.md               — описание проекта
├── package.json            — зависимости
└── vite.config.js          — настройки Vite

---

## 🌐 7. Деплой на Netlify

1. Создать новый сайт на Netlify  
2. Подключить GitHub-репозиторий  
3. В Build settings установить:

   Build command: npm run build  
   Publish directory: dist  

4. В Site Settings → Environment variables добавить:  
   - SENDGRID_API_KEY  
   - TELEGRAM_BOT_TOKEN  
   - TELEGRAM_CHAT_ID  
   - OPENAI_API_KEY (если нужно)

5. Домен novaciv.space можно подключить вручную или через Netlify DNS.

---

## 🤝 8. Как внести вклад

Любой человек может:

- отправить pull request,
- предложить улучшение,
- участвовать в Issues,
- улучшать дизайн,
- добавлять языки,
- расширять возможности ИИ-домового,
- развивать форум.

NovaCiv — открытая, честная, свободная цифровая платформа.  
Каждый вклад важен.

---

