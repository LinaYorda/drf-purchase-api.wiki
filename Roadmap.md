## Done

- Django + DRF backend: countries, purchases (with nested items), shipping status lookup
- Session-based login/logout with CSRF protection
- Role-based permissions (Managers / Employees)
- Vue 3 frontend: routing, guarded routes, collapsible sidebar, paginated tables, expandable purchase rows
- Dashboard home page

## Planned

- Backend search/filtering on the tables (currently UI-only)
- Show country names instead of raw IDs on the Purchases table
- A `/api/stats/` endpoint with real aggregate numbers (total spend, counts) for the dashboard, replacing the placeholder figures
- A management command or migration to create the `Managers`/`Employees` groups automatically, instead of requiring manual setup (see [Setup and installation](Setup-and-installation))
- A frontend page for purchased items (backend endpoint already exists)

## Later

- Dockerizing the app
- GitHub Actions for CI (build/test on push)
- Deployment: the Vue build to GitHub Pages, the Django API to a separate host (Pages only serves static files)