# Service passport: <service name>

<!--
One page that answers "what is this, who depends on it, and how do I operate it?".
Keep it in the service's folder as README.md (or docs/services/<name>.md) and update it in the PR that changes any of these facts.
-->

| | |
|---|---|
| **Purpose** | <one sentence: what business capability it owns> |
| **Bounded context** | <context> — <core / supporting / generic> |
| **Owner** | <you> |
| **Status** | <module in monolith / extracted (date) / deprecated> |
| **Repository path** | `src/Services/<name>` |
| **Why it's a separate service** | [ADR-NNNN](../adr/NNNN.md) — <the forces in one line> |

## Interfaces

**Provides**
- HTTP: <base path> — OpenAPI: <link>
- Events published: <`EventName` v1, …> — AsyncAPI: <link>

**Consumes**
- HTTP: <service → endpoint, why, timeout, fallback>
- Events: <`EventName` from <service>, idempotency key>

## Data

- **Store:** <PostgreSQL database/schema>; **owns:** <entities>
- **Replicas it keeps:** <data copied from other services, staleness tolerated>
- **Personal data:** <fields, classification, retention, erasure handling>
- **Backups:** <how, RPO/RTO>

## Dependencies & resilience

| Dependency | Type | Timeout | Retries | Circuit breaker | When it's down |
|---|---|---|---|---|---|
| <PostgreSQL> | sync | | | | <service unavailable> |
| <RabbitMQ> | async | | | | <outbox buffers; no user impact> |

## Operability

- **SLOs:** <availability / latency targets> — <dashboard link>
- **Alerts & runbooks:** <alert → runbook links>
- **Health checks:** `/health/live`, `/health/ready` — what "ready" checks
- **Resources:** requests/limits <CPU / memory>; measured idle RAM <MB>
- **Scaling:** <stateless? limits? what saturates first?>

## Security

- **AuthN:** <user tokens / client credentials; audience>
- **AuthZ:** <policies; who may call what>
- **Secrets:** <which, where stored, rotation>

## Run it

```bash
# run locally (laptop profile)
<command>
# tests
<command>
```

## History

- YYYY-MM-DD — <extracted / major change> — <link>
