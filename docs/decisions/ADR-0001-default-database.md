# ADR-0001: Neon Postgres is the default database

**Status:** Accepted by the owner on 23 December 2026 · **Decides:** D-5 ([spec §21](../spec/mvp-factory-spec-v1.md#21-decisions-this-draft-needs-from-the-owner)) · **Rules:** MVP v1.0.0 PAV-003, HEAL-004, FREE-012

## Context

Every venture needs a database that costs nothing, and ventures that succeed move to the Software Factory, which runs on PostgreSQL. The factory also runs many small products, so it needs room for many separate databases.

Three free services were compared. This was not a survey of every free PostgreSQL host.

| Service | Result |
| --- | --- |
| Neon | Standard PostgreSQL, 100 free projects, no credit card, and projects are not paused for inactivity |
| Supabase | Excluded: at most two active projects, which pause after a week without use |
| Cloudflare D1 | Excluded: not PostgreSQL, and queries fail once a daily limit is reached |

## Decision

Ventures use Neon's Free plan, with one project per venture. The owner made one condition: the factory must warn before a monthly limit shuts a database down.

## Consequences

- **Shutdown risk.** Each project gets 100 compute-hours a month, which is about 400 hours awake at the 0.25 size, and 5 GB of transfer. When either runs out, the database is off until the next billing period or an upgrade. Neon's pages describe no compute or transfer warning on the Free plan, so HEAL-004 has the factory forecast the shutdown date and warn the owner.
- **Upgrading affects every venture.** Neon's plans apply to a whole organization, so upgrading for one venture moves every project in that organization to paid rates. An upgrade is always the owner's decision (FREE-012), and the warning shows its full cost.
- **Sleep.** A database sleeps after five idle minutes, and the next request waits a few hundred milliseconds for it.
- **Backups.** Built-in restore history covers six hours, so the factory keeps its own backups (HEAL-005). They count toward the transfer limit.
- **Leaving.** Ventures use standard PostgreSQL only (PAV-003), so moving is a dump and a restore.

## Still to verify

Neon's pages checked on 23 December do not say whether the Free plan allows commercial use, or whether its data processing agreement covers Free accounts. No venture can launch until both are settled (FREE-003). If either answer is no, a new ADR replaces this one.

Facts, sources and check dates are in the [free-tier ledger](../../governance/free-tier-ledger.yaml), under `neon-free`.
