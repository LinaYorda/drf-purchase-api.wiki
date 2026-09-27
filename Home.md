Welcome to the drf-purchase-api wiki!

A full-stack purchase management app for a small book shop: a **Django REST Framework** API backing a **Vue.js 3** frontend, styled with **Tailwind CSS** and **daisyUI**.

This project was built as a learning project while picking up Vue.js and Django REST Framework — the commit history and this wiki reflect that step-by-step process, including the mistakes and fixes along the way.

## What it does

- Browse **countries**, **purchases** (with their line items) and look up **shipping status** by tracking number, all in paginated, searchable tables.
- **Session-based login**, with Django handling authentication and CSRF protection, and a Vue Router guard keeping unauthenticated visitors out of the dashboard.
- **Role-based permissions**: two user groups, *Employees* and *Managers*. Everyone who's logged in can browse countries and purchases; only Managers can look up shipping status or edit/delete purchases.
- A collapsible sidebar (icon-only or expanded) built with daisyUI's drawer component.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Django, Django REST Framework, SQLite |
| Auth | Django sessions, CSRF, DRF permission classes |
| Frontend | Vue 3 (Vite), Vue Router, TanStack Table |
| Styling | Tailwind CSS, daisyUI |
| Data | Faker-generated mock data (countries, purchases, shipments) |

## Project structure

- `purchases/`, `countries/`, `shipping/` — Django apps for each domain
- `seeding/` — management commands that generate demo data with Faker
- `config/` — Django settings, URL routing, and the custom session-auth views (`auth_views.py`)
- `frontend/src/` — the Vue app: `views/` (pages), `components/` (Header, Sidebar, Footer), `router/` (routes and the auth guard), `api.js`/`auth.js` (the shared fetch wrapper and login state)

## Where to go from here

- **[Setup and installation](../blob/main/README.md)** — clone, install, and run instructions live in the main README.
- **[Troubleshooting](Troubleshooting)** — real problems hit while building this (port conflicts, CORS errors, session vs. permission errors) and how they were solved.
- **[User roles](User-roles)** — what Managers and Employees can each do, and how to assign them.
- **[API reference](API-reference)** — example requests and responses for each endpoint.
- **[Roadmap](Roadmap)** — what's built, and what's planned next.

## Screenshots

See the [README](../blob/main/README.md#screenshots) for a look at the login page, dashboard, and data tables.

