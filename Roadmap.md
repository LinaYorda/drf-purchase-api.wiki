## Done

- Django + DRF backend: countries, purchases (with nested items), shipping status lookup
- Session-based login/logout with CSRF protection
- Role-based permissions (Managers / Employees)
- Vue 3 frontend: routing, guarded routes, collapsible sidebar, paginated tables, expandable purchase rows
- Dashboard home page with real `/api/stats/` aggregate numbers
- Country names shown instead of raw IDs on the Purchases table
- Backend search (DRF `SearchFilter`) on Purchases and Countries, plus structured filtering (`django-filter`) on Purchases — exact country match and price/date ranges
- A `create_groups` management command that creates the `Managers`/`Employees` groups (and optionally a demo user in each), instead of requiring manual setup via admin
- A frontend page for purchased items — a flat, searchable catalog of every product sold, independent of which purchase it's in
- `CORS_ALLOWED_ORIGINS`/`CSRF_TRUSTED_ORIGINS` read from environment variables instead of being hardcoded to localhost
- Structured JSON logging (`python-json-logger`), so Loki queries can filter on fields like log level or status code instead of grepping raw text
- A "Business Metrics" Grafana dashboard, querying `db.sqlite3` directly via the `frser-sqlite-datasource` plugin — revenue/purchases per day, top countries/products, average order value
- TypeScript across the entire frontend
- Observability stack (Prometheus, Grafana, Loki + Promtail) via Docker Compose
- GitHub Actions CI (test suite on push)
- Dark mode toggle (daisyUI theme switch, persisted via `localStorage`)

## Planned

- Multi-language support (i18n via `vue-i18n`) — bigger lift than other items here, since it touches nearly every component; deferred to its own session
- Deployment: the Vue build to GitHub Pages, the Django API to a separate host — considered optional polish for a portfolio project rather than a blocker, see [Setup and installation](Setup-and-installation)

## Later

- Dockerizing the app itself (currently only the observability sidecar stack is containerized, not Django/Vue)
- OpenSearch as a Grafana data source — evaluated and intentionally skipped for now; the SQLite data source already covers business-data querying needs at this project's scale
