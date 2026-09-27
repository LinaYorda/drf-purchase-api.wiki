# User roles

Access is controlled with two Django groups. **These groups don't exist until someone creates them** — see [Setup and installation](Setup-and-installation).

| Group | Can browse Countries | Can browse Purchases | Can create/edit/delete Purchases | Can look up Shipping Status |
|---|---|---|---|---|
| *(no group, just logged in)* | ✅ | ✅ | ❌ | ❌ |
| **Employees** | ✅ | ✅ | ❌ | ❌ |
| **Managers** | ✅ | ✅ | ✅ | ✅ |

Anyone not logged in at all gets a 403 on every endpoint.

## How permissions are enforced

- `countries` and the read side of `purchases` require only `IsAuthenticated` — any logged-in user.
- Writing to `purchases` (create/update/delete) and `shipping-status` additionally require `IsManager`, a custom permission (`purchases/permissions.py`) that checks `request.user.groups.filter(name='Managers').exists()`.
- A Django superuser (`is_superuser=True`) is **not** automatically a Manager — group membership is checked explicitly, so even the account made with `createsuperuser` needs to be added to the `Managers` group to use Shipping Status.

## Assigning a user to a group

1. `http://localhost:8000/admin/` → **Users** → select the user.
2. Under "Groups", move `Managers` (or `Employees`) to the right-hand box.
3. Save. The change takes effect on their next request — no need to log out and back in.