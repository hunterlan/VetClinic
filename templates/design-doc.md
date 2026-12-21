# Design: <title>

<!--
For changes too big for an ADR alone: extractions (E7-4…E7-7), the Compose → Kubernetes migration (E10-10),
the adoption saga (E11-3), erasure across services (E8-8). The ADRs record the decisions; this records the plan.
Keep it in docs/design/ in VetClinic.
-->

- **Status:** Draft | In review | Approved | Done | Abandoned
- **Author:** <you>   **Reviewers:** <anyone, even a friend>
- **Date:** YYYY-MM-DD   **Issue:** #<issue>   **ADRs:** <links>

## Summary

<Three to five sentences: what, why now, and the expected outcome.>

## Goals

- <measurable goal>

## Non-goals

- <what this explicitly won't do — prevents scope creep>

## Background

<What exists today, with a diagram (Mermaid / C4). Link the context map and service passports.>

## Proposal

<The design. Diagrams, sequence diagrams for the main flows, API and event contracts (or links to them), data model changes.>

### Data

<Ownership, migration, backfill, consistency, retention, personal data.>

### Failure modes

| Failure | Effect | Detection | Mitigation |
|---|---|---|---|
| <dependency down> | | <alert/metric> | |

### Security & privacy

<Trust boundaries crossed, authN/authZ changes, threat-model updates.>

### Observability

<New spans, metrics, logs, dashboards, alerts, SLO impact.>

## Alternatives considered

<Each with why it lost. Link ADRs for the big ones.>

## Rollout plan

| Step | What | Verification | Rollback |
|---|---|---|---|
| 1 | <deploy dark> | <check> | <how to undo> |
| 2 | <shift reads> | | |
| 3 | <shift writes> | | |
| 4 | <remove old path> | | <point of no return?> |

**Success criteria:** <numbers that say "done", e.g. "zero contract-test failures, p95 unchanged ±10 %, no data mismatches after reconciliation">

## Open questions

- <question> — owner, by when

## Outcome (fill in afterwards)

<What actually happened vs the plan, surprises, lessons. Link the retro/postmortem.>
