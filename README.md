# Kopilo — Your Money's Copilot 🚀

<p align="center">
  <b>🇺🇸 English</b> | <a href="./README.ru.md">🇷🇺 Русский</a>
</p>

<div align="center">

**Manage personal and shared finances inside Telegram with an AI assistant, joint budgets, and receipt scanning — no app downloads required.**

[![Telegram Mini App](https://img.shields.io/badge/Telegram_Mini_App-Kopilo-blue?style=for-the-badge&logo=telegram)](https://t.me/KopiloAppBot/app)
[![Telegram Channel](https://img.shields.io/badge/News_Channel-@KopiloApp-2CA5E0?style=for-the-badge&logo=telegram)](https://t.me/KopiloApp)
[![Live Demo](https://img.shields.io/badge/Website-kopilo.xyz-violet?style=for-the-badge&logo=vercel)](https://kopilo.xyz)
[![Java](https://img.shields.io/badge/Java-21-red?style=for-the-badge&logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-green?style=for-the-badge&logo=springboot)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react)](https://react.dev/)

> **Status:** Active development · Deployed at [kopilo.xyz](https://kopilo.xyz) & [@KopiloAppBot](https://t.me/KopiloAppBot)

</div>

⚠️ **Note on Open Source:** The core application source code (Frontend, Backend, and AI Parsing Infrastructure) is currently hosted in private repositories for security and commercial compliance. This repository serves as the public documentation, architectural overview, and issue tracker for the TON Ecosystem integration.

## 🌟 Key Features

Kopilo is a premium, modern native **Telegram Mini App (TMA)** for personal and collaborative finance management, combining cutting-edge AI technologies with social mechanics and a gorgeous "Liquid Glass" design.

* 💳 **Interactive 3D Accounts:** Track your cards, cash, and crypto in any of 50+ currencies using beautiful 3D cards with CSS perspective transform and Framer Motion.
* 👥 **Shared Spaces & Social:** Create joint budgets with your family, partner, or friends. Features granular role-based access, instant bill splitting, and a built-in friend system via Telegram.
* 🤖 **AI Copilot & Receipt OCR:** Chat with our financial advisor (powered by **Gemini 3.1 Flash / Vertex AI**) in natural language. Snap photos of paper receipts to automatically extract items, prices, and categories using Cloud OCR.
* 📊 **Smart Budgets & Goals:** Set monthly limits per category with visual progress bars. Receive instant push and Telegram bot notifications when approaching your limits (80% and 100%).
* 💸 **Debt Tracker:** A convenient "who owes whom" tracker that supports partial repayments, synchronization between friends, and gentle automated reminders sent directly via the Telegram bot.
* 🌍 **Native Localization:** Built-in support for 14 languages with automatic detection via Telegram's `initData` and RTL layout support.
* 💳 **Advanced Monetization & Payments:** Tiered subscriptions (Free, Plus, Pro, Family) with 7-day trials. Seamless payments via **Telegram Stars**, **Stripe Checkout**, **YooKassa**, and **CryptoBot** (USDT, TON, BTC).

## 🛠 Tech Stack & Architecture

* **Frontend:** React 19, Vite 6, Tailwind CSS v4, Framer Motion, Zustand, TanStack Query v5, Recharts. Connected securely via `@telegram-apps/sdk-react`.
* **Backend:** Modular monolith running on Java 21 LTS and Spring Boot 3.3. Uses Spring Security with JWT and Telegram HMAC-SHA256 validation. Rate limiting via Bucket4j.
* **Database & Cache:** PostgreSQL 16 (with Flyway migrations) and Redis 7 for caching and session management.
* **AI Layer:** Native integration with Vertex AI / Gemini API via Server-Sent Events (SSE) for streaming chat responses.
* **Infrastructure:** Dockerized setup deployed on a VPS, fronted by Cloudflare (Strict SSL) and Nginx Upstream Load Balancer. Zero-downtime deployments via Watchtower Rolling Restarts. Monitored with Prometheus & Grafana.

## 🖼️ Interface Preview

<p align="center">
  <img src="./assets/en/panel-1-home.png" width="32%" alt="Dashboard & 3D Accounts">
  <img src="./assets/en/panel-2-budgets.png" width="32%" alt="Smart Budgets">
  <img src="./assets/en/panel-3-analytics.png" width="32%" alt="Analytics">
</p>
<p align="center">
  <img src="./assets/en/panel-4-spaces.png" width="32%" alt="Shared Spaces">
  <img src="./assets/en/panel-5-ai.png" width="32%" alt="AI Chat & OCR Parsing">
  <img src="./assets/en/panel-6-payments.png" width="32%" alt="Monetization & Paywall">
</p>

## 🗺 Development Journey & Completed Roadmap

Kopilo was built systematically through multiple intensive development phases. Here is a brief look at the milestones achieved:

- [x] **Phase 1: Core & Accounts** — Telegram initData Auth, JWT, and 3D Account cards.
- [x] **Phase 2: Transactions & Categories** — Multi-currency handling, recurring payments, CSV imports.
- [x] **Phase 3: Analytics & Budgets** — Category limit controls, D3/Recharts analytics, and push notifications.
- [x] **Phase 4: Spaces & Social (Joint Accounting)** — Joint budgets, bill splitting, granular user permissions, and real-time WebSocket updates.
- [x] **Phase 5: AI Copilot & OCR** — Gemini API SSE chat integration, auto-categorization of expenses, and paper receipt scanning.
- [x] **Phase 6 & 7: Advanced Monetization** — Subscriptions via Telegram Stars, Stripe, YooKassa, and CryptoBot, with 7-day trials and promo code logic.
- [x] **Phase 8 & 9: Production & Global Scale** — PWA support, localization into 14 languages, RTL support, strict Cloudflare security, and Watchtower zero-downtime CI/CD.

---
© 2026 Kopilo. All rights reserved.
