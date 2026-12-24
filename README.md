# AstraTrade Cloud Starter (demo-only)

This is a small backend scaffold for the AstraTrade mobile dashboard and a future MT4 Expert Advisor.

## Safety limits in this starter
- Trading is hard-disabled: API responses always report `trading_enabled: false`.
- `/v1/signals/next` never returns an executable signal.
- Account telemetry accepts only `account_mode: "demo"`.
- All `/v1/*` endpoints require the `X-AstraTrade-Key` header.
- `/health` is intentionally public for basic uptime checks.

## Run locally
Requires Python 3.12+.

1. Create a long random secret (at least 32 random bytes).
2. Copy `.env.example` to `.env` and set `ASTRATRADE_API_KEY`.
3. In a terminal, set the environment variable, then run:

   `pip install -r requirements.txt`

   `uvicorn app.main:app --host 127.0.0.1 --port 8000`

For a quick local test, set the environment variable directly in your shell. Do not commit `.env`.

## API endpoints
- `GET /health` — public service health.
- `POST /v1/mt4/heartbeat` — authenticated MT4 heartbeat.
- `POST /v1/mt4/account` — authenticated demo-only account telemetry.
- `GET /v1/status` — authenticated latest status.
- `GET /v1/signals/next` — authenticated; returns no signal.

Authentication header: `X-AstraTrade-Key: <secret>`

## Important limitations
This is a development scaffold, not a production trading service. The in-memory status is lost on restart. It has no user login, database, TLS termination, rate limiting, audit log, push notifications, broker integration, or MT4 EA. Deploy only behind HTTPS, add persistent storage and proper user authentication before exposing it publicly. Never put the API secret in browser-side JavaScript or the mobile app.

No real or demo trades can be placed by this package.
