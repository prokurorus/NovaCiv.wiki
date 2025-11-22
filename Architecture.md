# Architecture / Архитектура

NovaCiv построена на простой, масштабируемой архитектуре.

## Frontend
- React 18
- TypeScript
- Vite
- Tailwind CSS
- Multilingual pages (Manifesto, Charter, etc.)
- Client-side forum (LocalStorage)

## Backend (минимальный)
- Netlify Functions:
  - send-email.js (SendGrid)
  - telegram-notify.js (Telegram Bot API)

## Integration
- SendGrid email API
- Telegram Bot API
- Netlify serverless

## Philosophy / Философия
Прозрачность → Простота → Масштабируемость.
Transparency → Simplicity → Scalability.
