# PartiuMenu — Production AI Delivery, POS & Restaurant Operations Platform

PartiuMenu is an end-to-end delivery, digital menu, POS, fiscal, and AI operations platform for restaurants, architected and built from zero by **Alisson Costa**. It runs in production across web, mobile (3 Android apps on Google Play), desktop/local bridges, and polyglot backend microservices.

- **Product:** https://partiumenu.com.br
- **Google Play Apps:** [Merchant](https://play.google.com/store/apps/details?id=br.com.partiumenu.lojista) · [Driver](https://play.google.com/store/apps/details?id=br.com.partiumenu.driver) · [Waiter](https://play.google.com/store/apps/details?id=br.com.partiumenu.garcom)

> **Note:** This repository is a public engineering case study. The production monorepo remains private; no customer data, credentials, infrastructure secrets, or proprietary source code are published here.

---

## Product Surface

- **Customer Digital Menu & Checkout:** Mobile-first storefront with delivery area validation, dynamic channel pricing, Pix/card checkout, coupons, order origin tracking, and real-time order status.
- **Merchant Admin, KDS & Table Management:** Live order queue, Kitchen Display System (KDS), table/tab management, channel-specific pricing (dine-in, own delivery, iFood, 99Food), CRM campaigns, and growth analytics.
- **Counter POS & Cash Register:** Fast counter checkout, cash drawer sessions (open/supply/bleed/close with live variance calculation), split receipts, ESC/POS thermal printing, and Windows TEF card-terminal bridge.
- **Brazilian Fiscal Compliance (NFC-e / SEFAZ):** Single and batch NFC-e issuance, A1 digital certificate handling, and SEFAZ DF-e document distribution.
- **Live Delivery Tracking:** Background GPS streaming from the Driver Android app into the Go orders service, pushed to customers via Server-Sent Events (SSE).
- **Marketplace Integrations:** Bi-directional order lifecycle, menu publishing, real-time item/option availability sync, and financial reconciliation with **iFood** and **99Food**.
- **Inventory & Purchasing:** Ingredient stock control and automated supplier invoice/purchase import.
- **3 Published Mobile Apps (Google Play):** Dedicated **Merchant**, **Driver**, and **Waiter** apps built with React Native / Expo.

---

## AI in Production

PartiuMenu runs **separate AI workflows with strict permission boundaries** — LLMs propose actions or generate content, while deterministic backend services enforce pricing, state transitions, and authorization.

### 1. Customer WhatsApp Ordering Agent
- Handles inbound text and **voice notes (transcribed before reasoning)**.
- Searches the store catalog, checks delivery fees, builds carts, creates orders, answers live order-status questions, and escalates to a human operator when needed.
- Calls a narrow, authenticated tool set — never queries databases directly.

### 2. Merchant Virtual Manager (Copilot + RAG)
- Embedded inside the merchant dashboard using **Python / FastAPI / LangGraph**.
- Reads live operational metrics, orders, and store configuration to answer business questions and prepare operational changes.
- **Human-in-the-loop by design:** consequential writes are staged for explicit merchant approval before execution.

### 3. Catalog & Operations AI
- **Batch Menu Description Enhancer:** Improves product copy at scale with before/after review while programmatically preserving critical measurements (weights, volumes, portion sizes).
- **Purchase & Invoice Import:** Assists merchants in turning supplier invoices into structured inventory entries.

---

## System Architecture

```mermaid
flowchart TD
    subgraph Clients["Clients & Channels"]
        WebMenu["Customer Web Menu (React)"]
        WAUser["Customer on WhatsApp"]
        MerchantUI["Merchant Admin, KDS & Apps (React / Expo)"]
        DriverApp["Driver App (Background GPS)"]
    end

    subgraph AI["AI Layer"]
        WAAgent["WhatsApp Ordering Agent (Go)"]
        Copilot["Virtual Manager & RAG (FastAPI / LangGraph)"]
    end

    subgraph Core["Core Microservices"]
        Orders["Orders & Live Tracking (Go + SSE)"]
        Laravel["Catalog, Stores, CRM & Fiscal (Laravel)"]
        POS["POS & Cash Register (Java / Spring Boot)"]
        Payments["Payments (Go — Pix & Card)"]
    end

    subgraph Bus["Event-Driven Backbone"]
        MQ["RabbitMQ Event Bus (Transactional Outbox + Idempotent Consumers + DLQ)"]
    end

    subgraph Edge["Workers, Local Bridges & External APIs"]
        Workers["Notifications, Inventory & Sync Workers (Go / Laravel)"]
        LocalBridge["Local Print Agent (ESC/POS) & C# .NET TEF / DF-e Bridge"]
        External["External APIs (iFood · 99Food · Meta WhatsApp · Pagar.me · SEFAZ)"]
    end

    WebMenu --> Orders
    WebMenu --> Laravel
    WAUser --> WAAgent --> Orders
    DriverApp --> Orders
    MerchantUI --> Laravel
    MerchantUI --> Orders
    MerchantUI --> POS
    MerchantUI --> Copilot --> Laravel
    Copilot --> Orders

    Orders <--> MQ
    Laravel <--> MQ
    Payments <--> MQ
    POS <--> MQ

    MQ --> Workers
    POS --> LocalBridge
    Workers --> LocalBridge
    Workers --> External
    Payments --> External
    Laravel --> External
    External --> Orders
```

---

## Service Ownership & Polyglot Boundaries

Each language and runtime was chosen for its operational fit rather than dogma:

| Layer / Service | Stack | Responsibility |
| :--- | :--- | :--- |
| **Orders, Tracking & Webhooks** (`orders`) | Go, PostgreSQL, Redis | Source of truth for orders, shared state machine, SSE live streams, driver GPS tracking, marketplace webhooks |
| **Payments** (`payments`) | Go | Pix & card charge orchestration with deterministic idempotency keys and circuit breakers |
| **WhatsApp & Notifications** (`whatsapp`, `notifications`) | Go, RabbitMQ | High-throughput WhatsApp messaging, audio transcription pipeline, transactional notifications |
| **Shared Go Kit** (`kit`) | Go | Correlation IDs (`X-Correlation-ID`), retries, timeouts, and circuit breakers shared across Go services |
| **Core Business & Catalog API** (`backend`) | PHP / Laravel, PostgreSQL, Redis | Stores, catalog, channel pricing, billing, CRM, fiscal orchestration, iFood & 99Food catalog/finance sync |
| **AI Copilot, RAG & Purchase Import** (`copilot`, `rag`, `purchase-import`) | Python, FastAPI, LangGraph | Merchant virtual manager, retrieval-augmented context, supplier invoice parsing |
| **POS Engine & Cloud Sync** (`pos`) | Java / Spring Boot | Counter POS workflows, local-to-cloud synchronization |
| **TEF & SEFAZ DF-e Bridge** (`tef`) | C# / .NET 10, SQLite | Windows loopback bridge for card terminals (TEF) and SEFAZ DF-e queries with A1 certificates |
| **Thermal Printing** (`print`) | Local Print Agent | Network/USB ESC/POS receipt and kitchen ticket printing |
| **Web Apps** (`admin-dashboard`, `customer-app`, `landingpage`, `crm`) | TypeScript, React, Tailwind CSS | Merchant panel, customer digital menu, marketing site, and sales CRM |
| **Mobile Apps** (`merchant-app`, `driver-app`, `waiter-app`) | React Native, Expo, TypeScript | Dedicated Android apps for store owners, delivery drivers (background GPS), and table waiters |

---

## Key Engineering Decisions

- **Contract-first across PHP and Go:** Cross-service HTTP payloads, events, and the order state machine (`order-status-transitions.v1.json`) live in a shared `contracts/` directory with JSON Schemas and parity tests on both sides.
- **Transactional Outbox + Idempotent Consumers:** Every domain event is written in the same database transaction as the state change, published to RabbitMQ, deduplicated by `event_id`, and routed to dead-letter queues after bounded retries.
- **Idempotent Payments & Resilience:** External calls (payment gateway, iFood, 99Food, Meta) run with strict timeouts, circuit breakers, and deterministic idempotency keys (`order-{id}`, `card-order-{id}`) so retries never double-charge.
- **Deterministic Money Rules:** Prices, channel markups, delivery fees, discounts, and marketplace commissions are computed exclusively by backend rules — never trusted from client input or LLM output.
- **Zero Cross-Database Coupling:** Services never read another service's database; store metadata is replicated asynchronously via `store.snapshot_changed.v1` events.
- **Multi-Tenant Isolation:** Store-scoped authorization is enforced on every merchant route, credentials cached in memory/Redis are encrypted, and secrets are stripped from logs and events.

---

## Tech Stack

- **Backend & Microservices:** Go, PHP (Laravel), Python (FastAPI, LangGraph), Java (Spring Boot), C# (.NET 10)
- **Frontend & Mobile:** TypeScript, React, Tailwind CSS, React Native, Expo
- **Data & Messaging:** PostgreSQL (with PgBouncer), Redis, RabbitMQ, SQLite
- **Infrastructure & Edge:** Kubernetes (k3s), Docker, Cloudflare Workers, GitHub Actions, Server-Sent Events (SSE)
- **Testing & Quality:** Go race detector (`go test -race`), PHPUnit, Playwright E2E, TypeScript strict checks, load testing

---

## Published Apps (Google Play)

- **Merchant App (Lojista):** https://play.google.com/store/apps/details?id=br.com.partiumenu.lojista
- **Driver App (Entregador):** https://play.google.com/store/apps/details?id=br.com.partiumenu.driver
- **Waiter App (Garçom):** https://play.google.com/store/apps/details?id=br.com.partiumenu.garcom

---

## About the Builder

Built by **Alisson Costa** — AI Engineer, Software Engineer, and Senior Full-Stack Developer with ~10 years of experience delivering production systems, including international engineering teams.

- **LinkedIn:** https://www.linkedin.com/in/alisson-costa-pereira/
- **Product:** https://partiumenu.com.br
