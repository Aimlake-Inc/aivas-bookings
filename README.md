# AIVAS Agentic Bookings

**Schedule. Connect. Automate.**

The free, open-source alternative to Calendly — developer-first scheduling infrastructure with MCP.

Part of **Aimlake Developer**: https://developer.aimlake.com/bookings/  
Client Space (managed): https://app.aimlake.com/aivas-bookings

Apache 2.0 · Free forever self-hosted · Optional Aimlake Cloud · Agentic features via AIVAS Agent ($49 CAD/month)

## Mission

Ship genuinely useful open-source business infrastructure that runs independently and integrates natively with AIVAS Agent, REST APIs and MCP — without locking core features behind a paywall.

## Business model

| Surface | Cost |
|---|---|
| Self-hosted software (this repo) | Free · Apache 2.0 |
| Aimlake Cloud fair-use hosting | Free (fair-use limits) |
| AIVAS Agent orchestration / MCP on Aimlake Cloud | **$49 CAD/month** (existing Agent plan) |
| Enterprise support / managed services | Optional commercial agreement |

The open-source core stays unrestricted. Aimlake monetizes convenience, managed infrastructure, and **premium intelligence** (AIVAS Agent) — not the right to run the software.

See [`docs/BUSINESS_MODEL.md`](docs/BUSINESS_MODEL.md).

## Status

Plan locked; **build as needed**.

- [`docs/PLAN.md`](docs/PLAN.md)
- [`docs/API.md`](docs/API.md)
- [`docs/MCP.md`](docs/MCP.md)
- [`docs/SELF_HOSTING.md`](docs/SELF_HOSTING.md)
- [`docs/SECURITY_PRIVACY.md`](docs/SECURITY_PRIVACY.md)
- [`docs/BUSINESS_MODEL.md`](docs/BUSINESS_MODEL.md)

## Monorepo

| Path | Role |
|---|---|
| `apps/` | api, worker, dashboard, mcp-server |
| `packages/` | booking-engine, availability-engine, shared-types |
| `sdk/` | javascript, python |
| `infrastructure/` | docker, aws |
| `tests/` | unit + integration |

Stack: FastAPI · PostgreSQL · Celery · Valkey · Next.js · Docker Compose · OpenAPI 3.1. Modular monolith first.

## Core features

- Unlimited booking types when self-hosted
- Personal and team scheduling
- Public booking pages
- Staff availability management
- Multiple business locations
- Time-zone detection and DST-safe scheduling
- Custom durations and buffer times
- Google Calendar and Outlook integration
- Confirmations, reminders, cancel/reschedule
- Round-robin and group appointments
- Website embedding and custom questions
- Optional Stripe payment integration
- REST API, webhooks and MCP server
- Double-booking prevention at the database level
- Idempotent booking requests

## Agentic capabilities

Require **AIVAS Agent** on Aimlake Cloud ($49 CAD/month). Self-hosted deployments can connect any MCP-compatible agent with your own keys.

Examples:
- "Set up a 30-minute consultation booking page for next week."
- "Show my availability for Friday afternoon."
- "Cancel tomorrow's 2pm booking and notify the client."
- "Create round-robin sales meeting slots for the team."

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).

GitHub: https://github.com/Aimlake-Inc/aivas-bookings
