# Runbook: <alert name or operation>

<!--
For someone tired, at 03:00, with five minutes. Short, ordered, copy-pasteable.
Keep in docs/runbooks/ in VetClinic and link it from the alert's annotations and the service passport.
Guidance: SeniorProject/07-operability.md › Runbooks
-->

- **Service:** <name>   **Alert:** `<AlertName>`   **Severity:** page | ticket
- **SLO affected:** <link>   **Dashboard:** <link>
- **Last reviewed:** YYYY-MM-DD   **Last used:** YYYY-MM-DD (<incident link>)

## What it means

<One or two sentences: what condition fired, and what users are experiencing right now.>

## Impact if ignored

<What gets worse, how fast. E.g. "budget exhausted in ~6 h at the current burn rate".>

## First five minutes

1. Open <dashboard link>; check <panel> — is it all endpoints or one?
2. Check recent changes: last deployment (<how to see it>), last config change, Windows Update.
3. Check dependencies: PostgreSQL, RabbitMQ, identity provider — <how>.

## Diagnosis

| If you see | It probably means | Go to |
|---|---|---|
| <symptom> | <cause> | Mitigation A |
| <symptom> | <cause> | Mitigation B |

Useful commands/queries:

```bash
# <what this shows>
<command>
```

## Mitigation

### A. <e.g. Roll back the last deployment>
1. <step>
2. <verify: what should change on the dashboard, within how long>

### B. <e.g. Restart the consumer / drain the dead-letter queue>
1. <step>

## Escalation

<For a solo project: when to stop firefighting and accept downtime; what to write down; who to tell (status page / README banner).>

## Afterwards

- [ ] Note the timeline while it's fresh
- [ ] Postmortem if: SLO budget > <x> % consumed, data affected, or something surprised you
- [ ] Update this runbook with anything that was missing
