# Troubleshooting

Real problems hit while building this project, and how they were solved.

## "Access-Control-Allow-Origin" / CORS errors

**Symptom:** the browser console shows `Origin http://localhost:XXXX is not allowed by Access-Control-Allow-Origin`, and pages fail to load data.

**Cause:** the frontend must run on `http://localhost:5173` — that's the only origin listed in `CORS_ALLOWED_ORIGINS` (`config/settings.py`). If another process is already using port 5173, Vite silently starts on 5174 (or another port) instead, and the browser is then talking to the API from an origin Django doesn't trust.

**Fix:**
```bash
lsof -i :5173,5174 -sTCP:LISTEN
```
Find whichever process shouldn't be there and stop it (`Ctrl+C` in its terminal, or `kill <PID>`), then restart `npm run dev` so it claims port 5173.

**A trickier version of this:** port 5173 can also be occupied by a *completely different project's* dev server (e.g. another Vite app you have open elsewhere). Check what's actually running there:
```bash
lsof -i :5173 -sTCP:LISTEN   # note the PID
ps -p <PID> -o pid,command
lsof -p <PID> | grep cwd     # shows which project's folder it's running from
```

## "Failed to load resource: 401" on `/api/me/`

This is expected, not a bug. Every page load calls `GET /api/me/` to check whether you're logged in. If you're not, Django correctly answers 401, and the browser's dev tools log every non-2xx response automatically — that's just how the console works, not an error thrown by the app.

## Logged in, but kicked back to the login page on one specific page

**Cause:** a 403 (permission denied — e.g. a non-Manager opening Shipping Status) looks identical to a 401 (not logged in) at first glance, but they mean different things. The frontend's `apiFetch` (in `frontend/src/api.js`) checks `/api/me/` before deciding whether a 403 means "your session is gone" or "you're logged in but not allowed here." If you see this, check your user's group membership (see [User roles](User-roles)).

## `git commit` fails with "there was a problem with the editor 'vi'"

Use `git commit --no-edit` to accept Git's default merge message, or set a friendlier editor once: `git config --global core.editor "code --wait"`.

## A Tailwind or daisyUI class does nothing

Usually a typo in the class name — e.g. `ml-auto-right` (doesn't exist; the class is `ml-auto`), `bnt-ghost` (should be `btn-ghost`), or `menu-compact` (renamed to `menu-sm` in daisyUI 5). An unknown class name is silently ignored, so nothing breaks, it just has no visible effect. Check the exact spelling against [daisyui.com](https://daisyui.com) or [tailwindcss.com](https://tailwindcss.com/docs).

## Merge conflicts between feature branches

Happens when two branches edit the same lines (e.g. both add a URL to `config/urls.py`, or both change the same line in a serializer). Resolve by keeping both sides' intent, not by blindly picking one — see the commit history around the `frontend-vue` → `dev` merge for a worked example.