Welcome to the drf-purchase-api wiki!

A full-stack purchase management app for a small book shop: a **Django REST Framework** API backing a **Vue.js 3 + TypeScript** frontend, styled with **Tailwind CSS** and **daisyUI**.

This project was built as a learning project while picking up Vue.js and Django REST Framework — the commit history and this wiki reflect that step-by-step process, including the mistakes and fixes along the way.

## What it does

- Browse **countries**, **purchases** (with their line items) and **purchased items** (a flat, searchable catalog across all purchases), and look up **shipping status** by tracking number, all in paginated, searchable tables.
- Search and structured filtering on Purchases (by country, price range, purchase date range) and Countries, on top of the existing text search.
- **Session-based login**, with Django handling authentication and CSRF protection, and a Vue Router guard keeping unauthenticated visitors out of the dashboard.
- **Role-based permissions**: two user groups, *Employees* and *Managers*. Everyone who's logged in can browse countries and purchases; only Managers can look up shipping status or edit/delete purchases.
- A collapsible sidebar (icon-only or expanded) built with daisyUI's drawer component, plus a dark/light theme toggle.
- Full observability: Prometheus metrics, structured JSON logs shipped to Loki, and two Grafana dashboards — one for infra health, one ("Business Metrics") querying the app's own database directly for revenue/purchases/top products.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Django, Django REST Framework, SQLite |
| Auth | Django sessions, CSRF, DRF permission classes |
| Frontend | Vue 3 (Vite), Vue Router, TanStack Table, TypeScript |
| Styling | Tailwind CSS, daisyUI |
| Data | Faker-generated mock data (countries, purchases, shipments) |
| Observability | Prometheus, Grafana, Loki + Promtail, structured JSON logging |
| Infra/CI | Docker Compose (observability stack), GitHub Actions (CI) |
| Tooling | uv (Python), npm (frontend) |

## Project structure

- `purchases/`, `countries/`, `shipping/` — Django apps for each domain
- `seeding/` — management commands that generate demo data with Faker, plus `create_groups` for the Managers/Employees groups
- `config/` — Django settings, URL routing, and the custom session-auth views (`auth_views.py`)
- `frontend/src/` — the Vue app, entirely TypeScript: `views/` (pages — Home, Countries, Purchases, Purchased Items, Shipping, Profile, Login, Logout), `components/` (Header, Sidebar, Footer), `router/` (routes and the auth guard), `api.ts`/`auth.ts` (the shared fetch wrapper and login state)

## Where to go from here

- **[Setup and installation](Setup-and-installation)** — clone, install, and run instructions, including the new `create_groups` command.
- **[Troubleshooting](Troubleshooting)** — real problems hit while building this (port conflicts, CORS errors, session vs. permission errors) and how they were solved.
- **[User roles](User-roles)** — what Managers and Employees can each do, and how to assign them.
- **[API reference](API-Reference)** — example requests and responses for each endpoint, including search/filter query params.
- **[Roadmap](Roadmap)** — what's built, and what's planned next.

## Screenshots

See [Screenshots](Screenshots) for a look at the login page, dashboard, data tables, and Grafana dashboards.
