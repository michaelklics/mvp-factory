# MVP Factory

Give it a business idea, or a spec you already have. It shapes the idea into the smallest product that tests the riskiest assumption, builds and verifies that product, launches it, keeps it running, measures it for a fixed window, and then recommends whether to kill it, iterate on it, keep it live or graduate it. It does all of this for **zero marginal cash**: free tiers, open-source tools, the owner's own Mac and subscriptions the owner already pays for.

The quality bar comes from the Software Factory: each requirement can be tested, someone other than the author checks each change, and each release can be rolled back. The MVP factory keeps that bar and rebuilds the machinery underneath it for cost and speed. In one line: **same rigor bar, different machinery**, apart from two security gaps that the spec states openly and asks the owner to accept or close (D-10).

**Status:** draft specification, revision 7, 23 December 2026. Revision 3 followed an adversarial review by Codex and Antigravity and their later checks ([review round 1](docs/reviews/2026-12-22-review-round-1.md)); revisions 4 and 5 add the owner's decisions on the database and code reuse, and a warning before a free limit shuts a database down; revision 6 lets it take ideas from any source, and revision 7 lets a proven product stay live here until it needs to move. There is no code yet. Implementation starts in phase MPH-0, once the owner merges the spec and opens that phase. The three decisions that blocked it are recorded: public repositories (D-1, [ADR-0003](docs/decisions/ADR-0003-public-repositories.md)), Neon as the database (D-5, [ADR-0001](docs/decisions/ADR-0001-default-database.md)) and publishing six Software Factory tools for reuse (D-9, [ADR-0002](docs/decisions/ADR-0002-reuse-software-factory-tools.md)) ([spec §21](docs/spec/mvp-factory-spec-v1.md#21-decisions-this-draft-needs-from-the-owner)).

## How it fits with the other repositories

```mermaid
flowchart LR
    SRC["Any source<br/>you, a research tool, an existing spec"] -->|"idea brief"| MF["mvp-factory<br/>this repository"]
    MF -->|"builds, launches, runs"| V["venture-&lt;slug&gt;<br/>one repository per idea"]
    V -->|"graduates, if it needs to move"| SF["software-factory<br/>long-term products"]
```

- **Ideas can come from anywhere.** Every source uses the same format, the idea brief, which this repository defines. The owner can also submit a rough idea or a finished spec through an intake decision card. The factory records what happened to each brief, and never writes to a source's repository.
- **software-factory** is where the rigor bar comes from, and where a proven venture goes if it outgrows this one. Its v4 spec is inherited rule by rule, not copied.
- **venture-&lt;slug&gt;** repositories, one per idea, are created from the MVP template and used until teardown or graduation.

## Read in this order

1. [The spec](docs/spec/mvp-factory-spec-v1.md): §0 (how it relates to the Software Factory), §1.1 (venture lifecycle), then §21 (the decisions it needs from you).
2. [The Software Factory v4 index](docs/spec/software-factory-v4-index.md): what happens to each of v4's 143 rules (105 apply as written, 32 are met a cheaper way, 4 are replaced, 2 are conditional, none dropped), and how the fourteen engineering principles are covered.
3. [The free-tier ledger](governance/free-tier-ledger.yaml): the dated, sourced facts about every free service the design relies on, and which are still unverified.
4. [Review round 1](docs/reviews/2026-12-22-review-round-1.md): what two outside AI reviewers found, what changed because of it, and what is still open.

## What the owner does

The owner feeds ideas, answers decision cards (issues in a private inbox) and approves pull requests until a type of change earns automatic merge on its own record. Cards and pull requests arrive in one daily digest. Each venture needs three decisions: approve the scope and kill thresholds, approve the first public launch, and decide kill, iterate, keep or graduate. A kept venture also gets a short review every 90 days. Anything that could cost money, speak in the owner's name, take payments or delete user data also waits for the owner. The goal is at most 60 active minutes of owner time per venture, approvals included.

## Repository layout today

```text
mvp-factory/
├── README.md
├── AGENTS.md                         contract for agents working here
├── docs/spec/
│   ├── mvp-factory-spec-v1.md        the specification (draft)
│   └── software-factory-v4-index.md  v4 rule-by-rule disposition
├── docs/decisions/
│   ├── ADR-0001-default-database.md  why Neon is the default database
│   ├── ADR-0002-reuse-software-factory-tools.md  publishing six tools for reuse
│   └── ADR-0003-public-repositories.md  why the repositories are public
├── docs/reviews/
│   └── 2026-12-22-review-round-1.md  review findings and how each was handled
└── governance/
    └── free-tier-ledger.yaml         dated free-tier facts
```

The full target layout, including the orchestrator, the venture template and evals, is in [spec §19](docs/spec/mvp-factory-spec-v1.md#19-repository-layout).
