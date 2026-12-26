# ADR-0003: Use trunk-based development with squash merges

- Status: Accepted
- Date: 2026-12-21
- Deciders: hunterlan (owner)
- Issue: #13

## Context

One developer works on this repo, but every change should still go through a
reviewable pull request. Releases are built from the commit history on `main`,
so that history must be clean.

## Decision

Work on short-lived branches (`<type>/<issue>-<slug>`, at most a few days),
merge them into `main` by PR with a squash merge, then delete the branch.
The PR title must be a Conventional Commit, because it becomes the commit
message. A ruleset protects `main`: PRs only, checks must pass, no force pushes.

GitFlow was rejected: its extra long-lived branches help teams, not one person.
Committing straight to `main` was rejected: nothing to review, nothing for CI to gate.

## Consequences

- One commit per PR on `main`, easy to read and to revert.
- Commits inside a branch are lost on merge; the PR still has them.
- Big changes must be split into small PRs or hidden behind a feature flag.

## Revisit when

- Someone else starts contributing regularly.
- Branches often live longer than a week.
