# Self-hosting — AIVAS Agentic Bookings

## Guarantees

- Apache 2.0
- No mandatory Aimlake account
- No licensing phone-home
- No feature locks for self-hosted core
- No install analytics without opt-in (`TELEMETRY_OPT_IN=false` by default)

## Quick start

```bash
git clone https://github.com/Aimlake-Inc/aivas-bookings.git
cd aivas-bookings
cp .env.example .env
docker compose up -d
```

API and dashboard containers will be enabled as implementation lands. Postgres + Valkey are available now.
