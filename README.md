# Team31 POS — AI-assisted Ordering & Reporting

An AI-enhanced fullstack point-of-sale and management system for a café/restaurant. Provides cashier and kiosk interfaces, inventory management, order reporting, and natural-language report/query support powered by the project's Gemini integration.

Live Demo: https://team31-project-3.vercel.app

> "Show me today's top-selling drinks and which items need restocking." — Ask it in plain English.

---

## What Makes It Different

This project combines a production-style POS frontend (cashier, kiosk, manager views) with a backend that supports rich SQL reports and an AI translation layer that converts natural-language questions into actionable queries and reports. It focuses on practical store workflows (orders, modifiers, inventory, reports) and developer-friendly SQL scripts for seeding and custom reports.

---

## Features

- Natural-language reporting / query interface (Gemini integration)
- Cashier & Kiosk UIs for order entry
- Inventory management and search
- Manager dashboards and custom reports
- Employee and customer endpoints
- Database population scripts and many example SQL reports

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Database | PostgreSQL (plain SQL scripts provided) |
| AI / NL | Google Gemini (NL-to-SQL — project integration named `gemni`) |
| Scripting | Python (database populate scripts) |

---

## Architecture

```
User (Cashier / Kiosk / Manager)
        ↓
React Frontend (Vite)
        ↓
Backend API (Express) — routes: auth, orders, products, inventory, reports, gemniAi
        ↓
PostgreSQL (SQL schema + populate scripts)
        ↓
Optional: Gemini API (NL → SQL) + Reranking / enrichment
```

---

## Project Structure

```
team31-project-3/
├── backend/
│   ├── api/                ← serverless endpoints / SQL queries
│   ├── server/             ← Express server + DB connection
│   ├── queries/            ← SQL scripts & custom reports
│   └── package.json
├── frontend/
│   ├── src/                ← React app (pages, hooks, config)
│   └── package.json
└── README.md
```

Relevant files:

- [backend/server/server.js](backend/server/server.js)
- [backend/queries](backend/queries) — SQL reports and population scripts
- [frontend/src/pages](frontend/src/pages) — app views (Cashier, Kiosk, Manager, Inventory, Reports)

---

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.8+ (for optional DB population scripts)
- PostgreSQL (or a compatible Postgres service)

### Environment Variables

Create a `.env` in `backend/` (example variables used by this project):

```
DATABASE_URL=postgres://user:pass@localhost:5432/your_db
GEMINI_API_KEY=your_gemini_api_key
PORT=3000
```

Create a `.env` in `frontend/` if needed (or edit `frontend/src/config/apiBaseUrl.js`):

```
VITE_API_URL=http://localhost:3000
```

### Run Locally

**Backend:**

```powershell
cd backend
npm install
npm run dev    # or `node server/server.js` depending on scripts
```

Backend defaults to `http://localhost:3000` (see `PORT`).

**Frontend:**

```bash
cd frontend
npm install
npm run dev
```

Frontend typically runs at `http://localhost:5173`.

---

## Useful Scripts & SQL

- Database seeding and schema scripts are in `backend/queries/` (e.g. `schema.sql`, `populate_menu_data.sql`, `populate_orders.sql`).
- Custom reports live in `backend/queries/custom_reports/` (inventory status, revenue reports, X/Z reports, etc.).

---

## API Endpoints (high-level)

```
POST  /api/auth/login
POST  /api/auth/register
GET   /api/orders
POST  /api/orders
GET   /api/products
GET   /api/inventory
POST  /api/reports/gemni      ← natural-language → SQL/report (Gemini-powered)
```

Check the backend `routes/` files for full details and exact routes.

---

## Key Decisions

- Postgres and plain SQL were chosen to make reports explicit and auditable.
- The project exposes raw SQL reports and helpers so instructors and maintainers can inspect and extend queries quickly.

---

## Authors

This project is a team effort. All contributors listed in the GitHub repository's contributors page should be credited as authors.

---

## License

See the repository license (or add one) to clarify reuse and contribution rules.
