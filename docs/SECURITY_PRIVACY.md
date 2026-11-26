# Security & privacy — AIVAS Agentic Bookings

Phase-one requirements:

- Workspace/tenant isolation with automated cross-tenant tests
- Scoped, hashed API keys; short-lived tokens where used
- Encrypt in transit (TLS) and at rest
- Granular RBAC and API scopes
- Audit logs for human and agent actions
- Field-level controls for sensitive inputs
- Data export, deletion, consent, configurable retention
- Dependency scanning and SBOM
- Approval gates for high-risk agent actions

Build toward PIPEDA, PHIPA, GDPR, SOC 2 and ISO 27001 where applicable. Features alone do not equal certification.
