## Dashboard

The home page after login: a greeting, quick stats, quick-access cards to Countries, Purchases and Shipping Status, and an FAQ section.

![Dashboard after login](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-user-dashboard.png)

## Login

Session-based login, with CSRF protection and a router guard keeping the dashboard behind authentication.

![Login page](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/blob/frontend-vue/docs/screenshots/drf-purchase-api-countries-table.png)

## Countries

A paginated, searchable table of reference data.

![Countries table](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-countries-table.png)

## Purchases

Purchases with expandable rows showing the items in each one.

![Purchases table](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-purchases-table.png)

## Shipping status

A tracking-number lookup, restricted to users in the Managers group — see [User roles](User-roles).

![Shipping status lookup](https://raw.githubusercontent.com/LinaYorda/drf-purchase-api/main/docs/screenshots/drf-purchase-api-shipping-status-table.png)