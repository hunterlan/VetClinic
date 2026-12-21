# ADR-0001: Keep the whole system in one repository

- Status: Accepted
- Date: 2026-12-21
- Deciders: hunterlan (owner)
- Issue: #12

## Context

One developer builds this system. A modular monolith (milestone M2) will be split into services one at a time (M3). The services share contracts, CI and docs. A repository per service was rejected: it would multiply setup work, and a change across services would span several repositories.

## Decision

Everything lives in this one repository, with one folder per service: all services, shared contracts, docs, deployment files and the playbook. Services stay independently deployable: each has its own build and container image, CI uses path filters so a change only builds, tests and deploys what it touches, services share code only through their Contracts projects, and each service owns its database.

## Consequences

- One change can update a service and its contract together.
- Issues, CI and docs live in one place.
- CI needs path filters, or every change rebuilds everything.
- Services are easy to couple by accident, so architecture tests guard the boundaries (issue #39).

## Revisit when

- A service needs its own team or release cadence.
- PR CI time exceeds 15 minutes despite path filters.
