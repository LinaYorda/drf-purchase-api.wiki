## Dashboard

The home page after login: a greeting, quick stats, quick-access cards to Countries, Purchases and Shipping Status, and an FAQ section.

![Dashboard after login](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-user-dashboard.png)

## Login

Session-based login, with CSRF protection and a router guard keeping the dashboard behind authentication.

![Login page](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-login.png?v=2)


## Countries

A paginated, searchable table of reference data.

![Purchases table](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-countries-table.png?v=2)


## Purchases

Purchases with expandable rows showing the items in each one. Searchable by city/address/country/product name, and filterable by country and price range.

![Purchases table](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-purchases-table.png)

## Purchased Items

A flat, searchable catalog of every product sold across all purchases — independent of which order it came from, unlike the nested items view on the Purchases table above.

![Purchased items table](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-purchased-items-table.png)

## Shipping status

A tracking-number lookup, restricted to users in the Managers group — see [User roles](User-roles).

![Shipping status lookup](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-shipping-status-table.png)

## Dark mode

A theme toggle in the header switches between daisyUI's light and dark themes, persisted across reloads via `localStorage`.

![Dark mode](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-dark-mode.png)

## Grafana Dashbords

Two Grafana dashboards: 'Django Observability' (Prometheus + Loki — request rate, latency, error rate, live logs) for infra health, and 'Business Metrics' (SQLite data source via frser-sqlite-datasource) querying the app's own database directly for application-level data — revenue and purchase volume per day, top countries and products, and average order value.

<img width="1632" height="959" alt="django-observability" src="https://github.com/user-attachments/assets/0499c3b7-f58f-4b3e-a987-5ab709484d93" />


<img width="1662" height="951" alt="business-metrics-sql-dashboard" src="https://github.com/user-attachments/assets/e9033838-9d80-4ec8-9c5f-d72299f7aebe" />



