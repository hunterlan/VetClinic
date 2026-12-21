<!--
Copy to .github/pull_request_template.md in VetClinic.
Title: Conventional Commit format, e.g. "feat(scheduling): prevent double-booking with an exclusion constraint" —
it becomes the squash commit and the changelog line.
-->

## Why

<!-- The problem or goal. Link the issue. -->
Closes #

## What changed

<!-- The approach in a few bullets; note anything surprising for a reviewer. -->
-

## Decision

<!-- Link the ADR if this PR implements one, or explain a small decision inline. Delete if none. -->
ADR:

## Evidence

<!-- Test output, trace link, dashboard screenshot, k6 numbers, migration dry-run… -->
-

## Risk & rollback

- **Risk:** low | medium | high — <why>
- **Rollback:** <"revert is safe" | steps | point of no return>
- **Data / schema changes:** none | expand-only | contract (requires …)
- **Breaking changes:** none | <API / event / config — versioned how, migration notes>

## Checklist

- [ ] Acceptance criteria met and covered by tests
- [ ] Telemetry for new paths (span / metric / log); no personal data in logs
- [ ] Authorization checked; input validated; no secrets
- [ ] Docs updated (OpenAPI / AsyncAPI / runbook / service passport / README)
- [ ] Self-reviewed the diff on GitHub
