# AIVAS Agentic Bookings — Plan

Implement **as needed**. This document is the source of truth for product scope.

## Positioning

- Product on **Aimlake Developer** (not a separate company brand)
- First-class AIVAS application at `app.aimlake.com/aivas-bookings`
- Independently deployable Apache 2.0 repository
- Agentic orchestration on Aimlake Cloud requires **AIVAS Agent** ($49 CAD/month)

## Repository structure

```text
aivas-bookings/
├── apps/          api, worker, dashboard, mcp-server
├── packages/      booking-engine, availability-engine, shared-types
├── sdk/           javascript, python
├── infrastructure/ docker, aws
├── tests/
├── docs/
├── LICENSE (Apache 2.0)
└── docker-compose.yml
```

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

## REST API (`/v1`)

Public base: `https://api.aimlake.com/bookings/v1`

- `GET /v1/availability`
- `GET /v1/services`
- `POST /v1/bookings`
- `GET /v1/bookings/{id}`
- `PATCH /v1/bookings/{id}`
- `POST /v1/bookings/{id}/cancel`
- `GET /v1/staff`
- `POST /v1/webhooks`

Cross-cutting: pagination, filtering, scoped auth, idempotency, structured errors, versioning, rate limits. OpenAPI 3.1 at `/openapi.json`. Platform: `/health`, `/ready`.

## Webhooks

HMAC-signed events, retries, delivery logs, dedupe, secret rotation, SSRF protection.

## MCP

Same service layer as REST. Read-only by default. Explicit elevation for writes, deletes, exports, and sensitive data.

On Aimlake Cloud, MCP tools are exposed through **AIVAS Agent** and require an active Agent subscription.

## Self-hosting

- Apache 2.0 core
- No mandatory Aimlake account, licensing server, or feature locks
- `docker compose` + `.env.example`
- Works without AWS / OpenAI

## Security

Tenant/workspace isolation · encryption in transit/rest · RBAC + API scopes · audit logs · export/deletion · configurable retention · SBOM / dependency scanning.

## OSS release quality

README · PLAN · API · MCP · SELF_HOSTING · SECURITY · CONTRIBUTING · CoC · CHANGELOG · ROADMAP · CI.
