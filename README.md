# PartiuMenu — Production AI Delivery Platform

PartiuMenu is a delivery and digital-menu platform for restaurants, built from zero by Alisson Costa. It combines customer ordering, merchant operations, POS, payments, marketplace integrations and AI agents in one production system.

Product: https://partiumenu.com.br

> This repository is a public case study. The production codebase remains private; no customer data, credentials or proprietary source code are published here.

## What it does

- Digital menu and customer ordering
- WhatsApp ordering agent with text and audio understanding
- Virtual manager for merchants inside the admin panel
- POS for counter and table operations
- Payments and order lifecycle management
- iFood and 99Food integration work
- Merchant, driver and waiter Android apps published on Google Play
- CRM and prospecting workflow for restaurant acquisition

## AI agents in production

PartiuMenu has two different agents, with different permissions:

### Customer WhatsApp agent

Helps customers find products, build a cart, check delivery fees, create orders, follow order status and transfer to a human when needed. Audio messages are transcribed before the agent acts. The agent uses a small, controlled tool set instead of direct database access.

### Merchant virtual manager

Helps the restaurant owner operate the business from the admin panel. It can read operational data and prepare write actions, but consequential changes wait for merchant confirmation. The model proposes; deterministic backend rules decide.

## Architecture

```mermaid
flowchart LR
    Customer[Customer on WhatsApp or digital menu] --> Agent[WhatsApp AI agent]
    Merchant[Merchant admin and POS] --> Manager[Virtual manager]
    Agent --> Tools[Controlled tools and internal APIs]
    Manager --> Tools
    Tools --> Core[Orders, catalog, payments and stores]
    Core --> Outbox[Transactional outbox]
    Outbox --> Queue[RabbitMQ with DLQ]
    Queue --> Workers[Notifications, printing, tracking and integrations]
    Core --> Marketplaces[iFood and 99Food]
    Core --> Apps[Merchant, driver and waiter apps]
```

The core order, payment and notification flows use transactional outbox, RabbitMQ, dead-letter queues and idempotency so retries do not duplicate orders or payments. Other parts of the system are intentionally synchronous where that is simpler and safer.

## Stack

- Go for high-throughput services, WhatsApp flow, orders, payments, notifications and tracking
- PHP/Laravel for catalog, stores, billing and business APIs
- Python/FastAPI/LangGraph for the merchant copilot and RAG workflows
- Node.js/TypeScript and React for web experiences
- C#/.NET for desktop POS work
- Java/Spring Boot for POS-related services
- PostgreSQL, Redis, RabbitMQ, Docker and Kubernetes

## Engineering decisions

- **Human confirmation before consequential writes:** AI can prepare an action, but the merchant approves it.
- **Tools instead of database access:** agents call authenticated internal APIs with narrow permissions.
- **Idempotency on critical paths:** repeated webhooks and confirmations must not create duplicate orders or payments.
- **Outbox before events:** state change and event publication are kept consistent.
- **Deterministic money rules:** prices, fees, totals and commissions come from backend rules, never from free-form model text.
- **Separate agents, separate permissions:** customer ordering and merchant management do not share the same authority.

## Published apps

- Merchant app: https://play.google.com/store/apps/details?id=br.com.partiumenu.lojista
- Waiter app: https://play.google.com/store/apps/details?id=br.com.partiumenu.garcom

## About the builder

Built by Alisson Costa, AI Engineer, Software Engineer and Senior Full-Stack Developer with almost 10 years of experience, including international team work.

LinkedIn: https://www.linkedin.com/in/alisson-costa-pereira/
