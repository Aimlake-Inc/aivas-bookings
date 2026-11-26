# AIVAS Agentic Bookings — MCP

MCP server: `apps/mcp-server`  
Same authenticated service layer as the REST API.

## Defaults

- Read-only by default
- Explicit auth for writes, deletes, exports, and sensitive actions
- Structured JSON tool results

## Tools (initial)

| Tool | Risk | Description |
|---|---|---|
| `aivas.bookings.list_services` | read | List bookable services |
| `aivas.bookings.get_availability` | read | Check available time slots |
| `aivas.bookings.create_booking` | write | Create a booking (idempotent) |
| `aivas.bookings.cancel_booking` | high | Cancel a booking |
| `aivas.bookings.reschedule_booking` | write | Reschedule a booking |
| `aivas.bookings.list_staff` | read | List staff and locations |

## Aimlake Cloud + AIVAS Agent

On Aimlake Cloud, these tools are registered for **AIVAS Agent**.

- Using the Agent chat / MCP gateway requires an active **AIVAS Agent** subscription ($49 CAD/month).
- The Forms / Tasks / Bookings applications themselves remain free (fair-use) on Aimlake Cloud.
- Self-hosted deployments may attach any MCP client with bring-your-own AI keys — no Aimlake Agent required.
