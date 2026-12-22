# MVP Factory

Give it a business idea. It shapes the idea into the smallest product that tests the riskiest assumption, builds and verifies that product, launches it, keeps it running, measures it for a fixed window, and then recommends whether to kill it, iterate on it or graduate it. It does all of this for **zero marginal cash**: free tiers, open-source tools, the owner's own Mac and subscriptions the owner already pays for.

The quality bar comes from the Software Factory: each requirement can be tested, someone other than the author checks each change, and each release can be rolled back. The MVP factory keeps that bar and rebuilds the machinery underneath it for cost and speed. In one line: **same rigor bar, different machinery.**

**Status:** draft specification, 21 December 2026. There is no code yet. Implementation starts in phase MPH-0, after the owner records decisions D-1 to D-8 ([spec §21](docs/spec/mvp-factory-spec-v1.md#21-decisions-this-draft-needs-from-the-owner)).

## How it fits with the other repositories

```mermaid
flowchart LR
    OE["opportunity-engine<br/>finds and screens ideas"] -->|"handoff: PROMOTE_TO_FACTORY"| MF["mvp-factory<br/>this repository"]
    MF -->|"builds, launches, runs"| V["venture-&lt;slug&gt;<br/>one repository per idea"]
    MF -->|"rejections and learning records"| OE
    V -->|"graduates"| SF["software-factory<br/>long-term products"]
    HQ["studio-hq<br/>portfolio strategy"] -.->|"red lines, read-only"| MF
    MF -->|"outcomes"| HQ
```

- **opportunity-engine** supplies ideas as `factory_handoff` records (`schemas/factory_handoff.schema.json`). The owner can also submit an idea in the same format.
- **software-factory** is where the rigor bar comes from, and where validated ventures go next. Its v4 spec is inherited rule by rule, not copied.
- **studio-hq** holds portfolio strategy. The MVP factory reads its red lines and writes outcomes back.
- **venture-&lt;slug&gt;** repositories, one per idea, are created from the MVP template and kept through graduation.

## Read in this order

1. [The spec](docs/spec/mvp-factory-spec-v1.md): §0 (how it relates to the Software Factory), §1.1 (venture lifecycle), then §21 (the decisions it needs from you).
2. [The Software Factory v4 index](docs/spec/software-factory-v4-index.md): what happens to each of v4's 143 rules (108 apply as written, 29 are met a cheaper way, 4 are replaced, 2 are conditional, none dropped), and how the fourteen engineering principles are covered.
3. [The free-tier ledger](governance/free-tier-ledger.yaml): the dated, sourced facts about every free service the design relies on, and which are still unverified.

## What the owner does

The owner feeds ideas and answers decision cards (GitHub issues), batched into one daily digest. Each venture needs three decisions: approve the scope and kill thresholds, approve the first public launch, and decide kill, iterate or graduate. Anything that could cost money, speak in the owner's name, take payments or delete user data also waits for the owner. The target is at most 60 active minutes of owner time per venture.

## Repository layout today

```text
mvp-factory/
├── README.md
├── AGENTS.md                         contract for agents working here
├── docs/spec/
│   ├── mvp-factory-spec-v1.md        the specification (draft)
│   └── software-factory-v4-index.md  v4 rule-by-rule disposition
└── governance/
    └── free-tier-ledger.yaml         dated free-tier facts
```

The full target layout, including the orchestrator, the venture template and evals, is in [spec §19](docs/spec/mvp-factory-spec-v1.md#19-repository-layout).
