# ADR-0003: The factory and venture repositories are public

**Status:** Accepted by the owner on 22 December 2026, recorded on 23 December 2026 · **Decides:** D-1 ([spec §21](../spec/mvp-factory-spec-v1.md#21-decisions-this-draft-needs-from-the-owner)) · **Rules:** MVP v1.0.0 MVP-020, MVP-021, MVP-022

## Context

The factory relies on GitHub itself to enforce required checks, merge approval and limits on deploy secrets. GitHub's Free plan does that only for public repositories, which also get free CI minutes and attestations. The alternative was private repositories, where those controls cost money.

## Decision

The MVP Factory repository and every venture repository are public.

## Consequences

- Anyone can read the code and see which ideas are being tested.
- Secrets, personal data, threat models and details of unfixed vulnerabilities never go into these repositories (MVP-021).
- The decision inbox, holdouts, strategy, ledgers and backups stay in private repositories (MVP-022).
- A venture that has to be private holds until a $0 setup passes the same enforcement tests (MVP-020).
