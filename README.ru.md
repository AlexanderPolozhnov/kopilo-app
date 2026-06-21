# Kopilo — Твой финансовый второй пилот 🚀

<p align="center">
  <a href="./README.md">🇺🇸 English</a> | <b>🇷🇺 Русский</b>
</p>

<div align="center">

**Управляйте личными и совместными финансами прямо в Telegram с ИИ-ассистентом, общими бюджетами и сканированием чеков — без скачивания приложений.**

[![Telegram Mini App](https://img.shields.io/badge/Telegram_Mini_App-Kopilo-blue?style=for-the-badge&logo=telegram)](https://t.me/KopiloAppBot/app)
[![Telegram Channel](https://img.shields.io/badge/News_Channel-@KopiloApp-2CA5E0?style=for-the-badge&logo=telegram)](https://t.me/KopiloApp)
[![Live Demo](https://img.shields.io/badge/Website-kopilo.xyz-violet?style=for-the-badge&logo=vercel)](https://kopilo.xyz)
[![Java](https://img.shields.io/badge/Java-21-red?style=for-the-badge&logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-green?style=for-the-badge&logo=springboot)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react)](https://react.dev/)

> **Статус:** Активная разработка · Доступно на [kopilo.xyz](https://kopilo.xyz) & [@KopiloAppBot](https://t.me/KopiloAppBot)

</div>

⚠️ **Относительно Open Source:** Основной исходный код приложения (Frontend, Backend и ИИ-инфраструктура) в данный момент находится в приватных репозиториях в целях безопасности и коммерческой тайны. Этот репозиторий служит публичной документацией, архитектурным обзором и баг-трекером для интеграции с экосистемой TON.

## 🌟 Ключевые возможности

Kopilo — это премиальный, современный нативный **Telegram Mini App (TMA)** для личного и совместного ведения финансов, сочетающий в себе передовые технологии ИИ-ассистента, удобство социальных механик и великолепный дизайн с эффектом жидкого стекла (Liquid Glass).

* 💳 **Интерактивные 3D-счета:** Управляйте картами, наличными и криптой в 50+ валютах с помощью красивых 3D-карточек с анимациями Framer Motion.
* 👥 **Совместные финансы (Spaces):** Создавайте общие бюджеты с семьёй или партнёром. Включает гранулярные права доступа, быстрое разделение счетов (Split Bill) и систему друзей в Telegram.
* 🤖 **ИИ-Ассистент и сканирование чеков (OCR):** Общайтесь с финансовым советником (на базе **Gemini 3.1 Flash**) в формате чата. Фотографируйте бумажные чеки для автоматического распознавания товаров и цен.
* 📊 **Умные бюджеты и цели:** Устанавливайте лимиты на категории с наглядным прогрессом. Получайте мгновенные уведомления в Telegram-бот при превышении 80% и 100% лимита.
* 💸 **Трекер долгов:** Удобная система учёта "кто кому должен", с синхронизацией между друзьями и автоматическими тактичными напоминаниями через бота.
* 🌍 **Полная локализация:** Поддержка 14 языков с автоматическим определением через `initData` Telegram и поддержка RTL-интерфейсов.
* 💳 **Продвинутая монетизация:** Гибкие тарифы с 7-дневным Trial-периодом. Поддержка оплаты через **Telegram Stars**, **Stripe**, **YooKassa** и **CryptoBot** (USDT, TON, BTC).

## 🛠 Технологический стек и архитектура

* **Frontend:** React 19, Vite 6, Tailwind CSS v4, Framer Motion, Zustand, TanStack Query v5, Recharts. Безопасная интеграция через `@telegram-apps/sdk-react`.
* **Backend:** Модульный монолит на Java 21 LTS и Spring Boot 3.3. Использует Spring Security с JWT и HMAC-SHA256 валидацией подписи Telegram. Ограничение запросов через Bucket4j.
* **Базы данных:** PostgreSQL 16 (с миграциями Flyway) и Redis 7 для кэширования и управления сессиями.
* **ИИ:** Нативная интеграция с Vertex AI / Gemini API через Server-Sent Events (SSE) для потоковых ответов в чате.
* **Инфраструктура:** Docker-контейнеры на VPS, защищенные Cloudflare (Strict SSL) и балансировщиком Nginx Upstream. Обновления без простоев (Zero-downtime) через Watchtower Rolling Restarts. Мониторинг на базе Prometheus и Grafana.

## 🖼️ Скриншоты интерфейса

<p align="center">
  <img src="./assets/ru/panel-1-home.png" width="32%" alt="Дашборд и 3D-счета">
  <img src="./assets/ru/panel-2-budgets.png" width="32%" alt="Умные бюджеты">
  <img src="./assets/ru/panel-3-analytics.png" width="32%" alt="Аналитика">
</p>
<p align="center">
  <img src="./assets/ru/panel-4-spaces.png" width="32%" alt="Совместные пространства">
  <img src="./assets/ru/panel-5-ai.png" width="32%" alt="ИИ-чат и Распознавание чеков">
  <img src="./assets/ru/panel-6-payments.png" width="32%" alt="Тарифы и Монетизация">
</p>

## 🗺 История разработки (Completed Roadmap)

Проект Kopilo создавался систематически, проходя через интенсивные фазы разработки. Вот масштаб проделанной работы перед релизом:

- [x] **Фаза 1: Ядро и Счета** — Авторизация через Telegram (initData), JWT и 3D-карточки счетов.
- [x] **Фаза 2: Транзакции и Категории** — Продвинутая мультивалютность, автоплатежи по Cron, импорт из CSV.
- [x] **Фаза 3: Аналитика и Бюджеты** — Настройка лимитов, графики Recharts/D3 и Telegram push-уведомления.
- [x] **Фаза 4: Совместный учёт (Spaces)** — Общие бюджеты, разделение чеков (Split Bill), гранулярные права доступа и WebSocket-синхронизация в реальном времени.
- [x] **Фаза 5: ИИ-Ассистент и OCR** — Потоковая (SSE) интеграция чата с Gemini, автокатегоризация и сканирование бумажных чеков.
- [x] **Фаза 6 & 7: Монетизация** — Оплата через Telegram Stars, Stripe, YooKassa и CryptoBot. Логика Trial-периодов и промокодов.
- [x] **Фаза 8 & 9: Масштабирование и Запуск** — Поддержка PWA, локализация на 14 языков (в т.ч. RTL), защита Cloudflare и бесшовный деплой без простоев (Watchtower).

---
© 2026 Kopilo. Все права защищены.
