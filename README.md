# Telegram Client Requests · Portfolio Demo

A browser simulation of a Telegram bot for service requests. The original Python/aiogram project sends confirmed requests to Google Sheets and notifies the owner. This public repository contains only the standalone HTML demo, not the original bot or its credentials.

**[Відкрити демо / Try the live demo](https://serega250480-lgtm.github.io/telegram-client-requests-demo/)**

## Try it locally

1. [Download index.html](https://raw.githubusercontent.com/serega250480-lgtm/telegram-client-requests-demo/main/index.html) (save the file).
2. Open it in your browser and choose **Заповнити демо-заявку** (Fill a demo request).
3. Confirm the request. The simulated table and owner notification appear next to the chat.

You can also complete the form manually, try an invalid number, cancel, or check the status of the latest request in your session.

## Українською

Демо показує шлях **заявка → перевірка → підтвердження → рядок у таблиці та сповіщення власнику**. Працює без встановлення й без підключення до Telegram або Google Sheets. Використовуй вигадані дані: після оновлення сторінки вони зникають.

## Verified in the browser

- Manual intake and one-click sample autofill.
- Phone input rejects punctuation-only entries.
- Requests appear in the simulated table only after confirmation; cancel leaves it unchanged.
- Status shows the latest request in the current session, not a lookup by someone else’s phone number.
- Reset clears the conversation and demo rows.
