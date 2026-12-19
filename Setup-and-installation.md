**Prerequisites:** Python 3.13, [uv](https://docs.astral.sh/uv/), Node.js

## Backend

```bash
git clone https://github.com/LinaYorda/drf-purchase-api.git
cd drf-purchase-api
uv sync
cp .env.example .env    # fill in your own SECRET_KEY
python manage.py migrate
python manage.py createsuperuser   # follow the prompts to set your own admin login
python manage.py mock_data_simulator      # optional: seeds countries/purchases/purchased items
python manage.py seed_shipping_mock_data  # optional: generates fake shipping tracking data
python manage.py create_groups --manager-username <name> --manager-password <pass> --employee-username <name> --employee-password <pass>  # optional: creates Managers/Employees groups + demo accounts in each
python manage.py runserver                # http://localhost:8000
```

## Frontend

```bash
cd frontend
npm install
npm run dev      # http://localhost:5173
```

The frontend calls the API at http://localhost:8000, so the backend must be running for any page to load data.

## CORS

The browser only lets the frontend call the API because `CORS_ALLOWED_ORIGINS` includes `http://localhost:5173` by default. If you run the frontend on a different port, set the `CORS_ALLOWED_ORIGINS` (and `CSRF_TRUSTED_ORIGINS`) environment variable to match, or requests will fail with a CORS error — see [Troubleshooting](Troubleshooting).

## Environment variables

Set these in `.env` (see `.env.example`):

| Variable | Description |
|---|---|
| `SECRET_KEY` | Required. Django will not start without it. Generate one with `python -c "from django.core.management.utils import get_random_secret_key as g; print(g())"`. |
| `DEBUG` | `True` for local development. Defaults to `False`. |
| `ALLOWED_HOSTS` | Comma-separated list, e.g. `localhost,127.0.0.1`. |
| `CORS_ALLOWED_ORIGINS` | Comma-separated list of origins allowed to call the API. Defaults to `http://localhost:5173`. |
| `CSRF_TRUSTED_ORIGINS` | Comma-separated list of origins trusted for CSRF-protected requests. Defaults to `http://localhost:5173`. |

## Set up permission groups before logging in

The app checks two Django groups, Managers and Employees (see [User roles](User-roles)), but nothing creates them until you run a command or do it by hand.

**Option A — management command (recommended):**
```bash
python manage.py create_groups --manager-username <name> --manager-password <pass> --employee-username <name> --employee-password <pass>
```
Run with no arguments to just create the empty groups without demo accounts. Safe to run more than once — it won't duplicate groups or error on existing ones.

**Option B — manual, via Django admin:**
1. Go to http://localhost:8000/admin/ and log in.
2. Under Authentication and Authorization → Groups, add Managers and Employees.
3. Assign your user(s) to the appropriate group.

Without one of these, every logged-in user gets a 403 on Shipping Status, since `IsManager` finds no matching group for anyone.
