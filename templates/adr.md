# ADR-NNNN: <Short title — a decision, not a topic>

<!--
Copy to docs/adr/NNNN-short-title.md in VetClinic. One decision per ADR.
Never edit the Decision of an Accepted ADR — supersede it with a new one.
Guidance: SeniorProject/02-decisions.md
-->

- **Status:** Proposed | Accepted | Deprecated | Superseded by [ADR-NNNN](NNNN-title.md)
- **Date:** YYYY-MM-DD
- **Deciders:** <you; anyone you consulted>
- **Issue / PR:** #<issue>, #<pr>
- **Supersedes:** — | [ADR-NNNN](NNNN-title.md)

## Context

<What forces are at play: the problem, the requirements, the constraints ($0 budget, 8 GB laptop, Windows home server), the quality attributes involved. Plain language — a reader in two years should understand it without opening the issue tracker. Separate facts (cite them) from assumptions (say how you'd verify them).>

## Decision drivers

- <quality attribute or constraint, e.g. "must run on the laptop in < 300 MB">
- <…>

## Considered options

1. <Option A>
2. <Option B>
3. <Option C — including "do nothing / defer" where it's a real option>

## Decision

We will <decision>, because <the one or two reasons that tipped it>.

## Comparison

| Driver | Option A | Option B | Option C |
|---|---|---|---|
| <driver 1> | | | |
| <driver 2> | | | |
| Reversibility | | | |
| Licence / maintenance | | | |

<Why each verdict — a sentence each, not just ✅/❌.>

## Consequences

**Good**
- <what becomes easier>

**Bad**
- <what becomes harder; the cost we accept>

**Neutral / follow-ups**
- <new work this creates — link the issues>

## Risks

- <risk> — likelihood / impact — mitigation, or "accepted" with the reason

## Revisit triggers

Reconsider this decision if:
- <a measurable condition, e.g. "p95 booking latency > 300 ms at 20 req/s">
- <a dependency condition, e.g. "the library's licence changes or releases stop for 6 months">

## Validation

<How we'll know the decision is working: a test, a metric, a review date tied to a milestone.>

## Links

- <docs, benchmarks, spikes, related ADRs>
