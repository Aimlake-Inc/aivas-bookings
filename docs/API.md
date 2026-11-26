# AIVAS Agentic Bookings — REST API

Base path: `/v1`  
Public managed base: `https://api.aimlake.com/bookings/v1`

## Platform

- `GET /health`
- `GET /ready`
- `GET /openapi.json`
- `GET /v1/version`
- `GET /v1/capabilities`

## Resources

- `GET /v1/availability`
- `GET /v1/services`
- `POST /v1/bookings`
- `GET /v1/bookings/{id}`
- `PATCH /v1/bookings/{id}`
- `POST /v1/bookings/{id}/cancel`
- `GET /v1/staff`
- `POST /v1/webhooks`

## Conventions

- OpenAPI 3.1
- Cursor/offset pagination
- Scoped API keys (managed) or local auth (self-host)
- Idempotency-Key on create/cancel where relevant
- Structured error envelope
- Rate limits on managed cloud

## Webhooks

`POST /v1/webhooks` — register HTTPS endpoints. Deliveries are HMAC-signed with timestamp + replay protection.
