# FÁCIL AI

**Orders, stock, schedule and finances for small businesses — local-first, offline, one-time payment.**

FÁCIL AI is a desktop-browser application I designed and built for small business owners (food makers, craft sellers, service providers) who run everything on notebooks and WhatsApp and need a simple, private tool instead of a monthly subscription.

> Status: working product in development. The source code is private; this page describes what the project does and the technologies behind it.

## What it does
- **Quick order entry** — customer, items, delivery date and deposit on a single screen, with templates for frequent orders
- **Daily production board** — orders move through stages (start → ready → delivered), with late orders highlighted
- **Agenda** — daily, weekly and monthly views with alerts and schedule-conflict detection
- **Inventory** — entries, exits and adjustments with full history, low-stock alerts and a configurable deduction mode
- **Finances** — revenue vs. received vs. expenses vs. estimated profit, receivables and payment methods
- **Local insights** — late orders, unconfirmed orders, best sellers, low-margin products, recurring customers
- **Backups** — one-click export/restore with optional password (AES-256), integrity check and a safety copy before restoring

## Design decisions
- **Local-first and private:** all data stays on the user's computer; no cloud, no telemetry, no outgoing network requests (strict Content-Security-Policy)
- **Works offline** and ships as a single HTML file that opens with a double click
- **Money handled in integer cents** to avoid floating-point errors
- **Payments stored as records**, not as an editable "paid" flag, so revenue, cash received and profit never get mixed up
- **Layered architecture:** pure business-rule engines, separate from the database and the UI, covered by automated tests

## Tech stack
TypeScript · React · Vite · Tailwind CSS · SQLite (sql.js) · Recharts · Vitest

## Screenshots
_All screenshots use fictional demo data._

![Dashboard](screenshot-01-dashboard.png)
![Orders](screenshot-02-orders.png)
![Finances](screenshot-03-finances.png)
![Products](screenshot-04-products.png)

## Author
Andrew Garcez — Software Engineering student (graduating Jun/2027) · [LinkedIn](https://www.linkedin.com/in/andrewgarcez)
