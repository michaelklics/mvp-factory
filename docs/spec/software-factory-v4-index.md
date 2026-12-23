# Software Factory v4 index for the MVP Factory

**22 December 2026, revision 2 (after review round 1) · Owner: @michaelklics · Status: Draft, normative once the spec is adopted (MVP-002)**

This index covers every normative rule in Software Factory Spec v4.0.0, pinned at `software-factory@e9b6f7d:docs/spec/software-factory-spec-v4.md`. For each rule it says how the rule binds the MVP factory and its ventures, and which MVP rule carries it. It summarizes the rules; it does not restate them. The pinned v4 text is authoritative. This repository does not copy v4, because this repository is public (D-1) and the Software Factory repository is private. A changed row is checked against the pinned v4 text by someone other than its author (MVP-002), because an ID check cannot see a summary that drops a condition.

| Disposition | Meaning | Rules |
| --- | --- | --- |
| `keep` | Binding as written, read with the term substitutions in MVP-006 | 108 |
| `adapt` | Same target, met by the cited MVP rule with a $0 mechanism | 29 |
| `replace` | The v4 machinery does not exist here; the cited MVP rule covers the same risk | 4 |
| `conditional` | Binding only when its stated condition arises | 2 |
| **Total** | Every v4 rule ID appears exactly once below; none is dropped | **143** |

Factory CI (MVP-002) fails if a v4 rule is missing here, appears twice, or cites an MVP rule the spec does not define. A dash in the MVP column means the rule binds as written and needs no MVP-specific rule.

---

## 1. Rule-by-rule disposition

### v4 §1 · Scope and conventions (`GEN`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| GEN-001 | Read MUST, SHOULD and MAY under BCP 14; numbered rules and their tables are normative | keep | MVP-001 | |
| GEN-002 | Every rule has a named actor and a permanent ID; records cite rule ID and spec version | keep | MVP-001, MVP-003 | New families never reuse a v4 prefix |
| GEN-003 | Glossary, records and schemas are versioned together; CI rejects unknown versions and dangling IDs | keep | MVP-001 | MVP glossary extends v4 §17 and redefines nothing |
| GEN-004 | Data-dependent rules state a day-one fallback and the evidence that switches them; missing safety, budget or approval inputs hold | keep | FREE-004, SPD-007 | |
| GEN-005 | Use established tools for commodity functions; keep custom code to the core | adapt | FAC-001, FAC-002 | Durability comes from Git and GitHub, with a thin reconciler instead of a workflow engine; v4 components are reused from a public release (D-9) |
| GEN-006 | Version numeric thresholds in the runbook or review policies; illustrative numbers need adoption | keep | — | Default profile numbers await adoption (D-7) |
| GEN-007 | Infrastructure, configuration and policy are declarative code; console-only settings get a desired state and a drift check | keep | PAV-002 | |
| GEN-008 | Spec upgrades validate versions together; streaks and approvals don't carry over without sign-off | keep | MVP-002, GRAD-005 | |

### v4 §2 · Development stages (`STG`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| STG-001 | Return a defect to the earliest stage that owns it; tell product failures from environment failures | keep | MVP-011 | Validation evidence routes to Shape |
| STG-002 | Edits to approved requirements or criteria go back through Specify; narrowing or relaxing needs a human | keep | VAL-002 | Pre-registered thresholds are covered too |
| STG-003 | Triage classifies failures from evidence, not self-report, and routes by failure class | keep | HEAL-003 | Adds a `quota` class |
| STG-004 | Changed bound inputs invalidate downstream decisions and evidence before dependents advance | keep | — | |

### v4 §3 · Specification model (`SPEC`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| SPEC-001 | Permanent IDs for every product and delivery record; CI validates link and endpoint types | keep | SHP-001 | |
| SPEC-002 | Every criterion has an observable outcome, scope and verification method, written as EARS or Given/When/Then | keep | VAL-001 | Hypotheses use the `measurement` method |
| SPEC-003 | Approved vision changes are traced to affected work before it resumes | keep | — | |
| SPEC-004 | Architect runs split approved scope into bounded work items; new capabilities go back to Specify | keep | SHP-003, SPD-006 | |
| SPEC-005 | Size each work item for one reviewable pull request | keep | — | |
| SPEC-006 | CI enforces stage-appropriate traceability | keep | FAC-001 | Vendored traceability lint |
| SPEC-007 | Bind each work packet to exact spec, commit, contract, policy and schema revisions | keep | — | |

### v4 §4 · Architecture model (`ARC`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| ARC-001 | Record material decisions as ADRs before dependent work; implementers halt on unrecorded ones | keep | — | |
| ARC-002 | The Architect gate checks trust boundaries, journeys, data ownership, failure semantics, cost, paths and methods | keep | PAV-004 | Operating cost is read as the quota forecast |
| ARC-003 | Work items with disjoint scopes may run concurrently | keep | SPD-005 | |
| ARC-004 | Ambiguous or contradictory requirements return `spec_conflict` to Specify | keep | — | |
| ARC-005 | The gate may advance reversible internal ADRs; triggers hold for the Approver | keep | — | |
| ARC-006 | Keep cheap exits: standard handlers, PostgreSQL, S3 APIs, OpenTelemetry, isolated provider code | adapt | PAV-003 | Web-standard handlers on Workers; provider bindings behind adapters |
| ARC-007 | New products start from the qualified template with no runtime or credential dependency on the factory; sharing resources first needs an owner-approved ADR on its blast radius and cost | adapt | PAV-001, PAV-008, MVP-012 | `templates/mvp/`; one sharing ADR covers the portfolio's accounts |
| ARC-008 | Qualify a scale-to-zero database (pause, cold start, limits) before relying on it | adapt | PAV-004 | Widened to every free-tier service |
| ARC-009 | The adapter exposes operation-keyed start and lookup, and looks up downstream state before retrying | keep | FAC-002 | |
| ARC-010 | Keep Temporal workflows deterministic and replay histories before upgrades | replace | FAC-002 | No Temporal; a crash-safe reconciliation loop |
| ARC-011 | Daily encrypted off-host backups, a verified restore, and rollback rehearsed with the factory stopped | adapt | HEAL-005, HEAL-002 | Required before launch; restores go into a fresh database and re-apply deletions; the factory itself is drilled too |

### v4 §5 · Quality attributes (`QA`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| QA-001 | Set a quality-attribute applicability profile per product or capability | keep | SHP-004 | MVP default profile in spec §4 |
| QA-002 | Gates check the product attributes plus approved domain extensions | keep | — | Adds validation readiness |
| QA-003 | Set numeric thresholds for the product's own context before gates rely on them | keep | SHP-004 | Portfolio defaults (D-7), confirmed or revised for each venture at Shape |
| QA-004 | Version a check catalog mapping attributes to checks, owners and due stages | keep | — | Spec §4 and §8 seed it |
| QA-010 | Classify autonomy cohorts before dispatch and report autonomy measures | keep | FREE-011 | |
| QA-011 | Judge autonomy together with acceptance, escapes, lead time, human minutes and cash per item | keep | FREE-011 | Cash per item is $0, so quota per item is reported too |

### v4 §6 · Roles, review contract and delegated authority (`REV`, `AUT`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| REV-001 | Record item, stage, actor, time and bound revisions at every gate | keep | FAC-004 | |
| REV-002 | The Verifier records criterion, outcome, evidence URI, digest, issuer and bound subjects | keep | FAC-005 | |
| REV-003 | Every gate emits exactly one outcome: advance, hold or return | keep | — | |
| REV-004 | Hold on pending evidence or human decisions; return defective output to its author stage; evidence can wait only with an approved method, owner and due gate, and release prerequisites never past deployment | keep | — | Launch-pack items are release prerequisites (spec §9) |
| REV-005 | Changed inputs invalidate decisions; re-attest only diffs proven disjoint | keep | — | |
| REV-006 | Checks settle measurable criteria, fresh reviewers judge, the Approver decides triggers | keep | — | |
| REV-007 | Held items release their slots while independent work keeps flowing | keep | FAC-007 | |
| REV-010 | The decision inbox authenticates the Approver and shows action, diff, options and evidence | adapt | FAC-004 | Issues in the private inbox as decision cards, answered by decision ID and digest |
| REV-011 | Remind at 24 hours, escalate at 72, never auto-approve on timeout | keep | FAC-004, SPD-003 | |
| REV-012 | Reject stale, replayed or out-of-scope approvals when bound revisions move | keep | FAC-004, SHP-006 | |
| AUT-001 | Advance without a person only if reversible, inside scope and authorized for the class | keep | MVP-030, MVP-031 | Every class starts at the owner's merge approval (D-3) |
| AUT-002 | Get human authorization before first sending anything to a new external vendor | keep | CMP-001, FAC-006 | Approvals are recorded in the destination register |
| AUT-003 | Protect the triggers in the kernel manifest; relaxing one needs prior sign-off | keep | — | TRG-001..007 are protected the same way |
| AUT-004 | Log every fired trigger and bind approvals to exact actions and digests | keep | FAC-004 | |
| AUT-010 | Trigger: deleting or irreversibly changing production data | keep | GRAD-002 | Teardown also fires TRG-005 |
| AUT-011 | Trigger: widening permissions, credentials or network exposure | keep | — | |
| AUT-012 | Trigger: code, prompts or user data reaching a vendor, provider, tenant, purpose or region for the first time | keep | CMP-001, VAL-003, FAC-006 | |
| AUT-013 | Trigger: changing prices, terms, SLAs, refunds or user promises | keep | LEG-005, LEG-010 | |
| AUT-014 | Trigger: relaxing an SLO, performance target, criterion or evidence tier | keep | VAL-002 | |
| AUT-015 | Trigger: changing safeguards, required tests, CI, triggers or kernel paths | keep | — | |
| AUT-016 | Trigger: top-ups beyond delegation, paid subscriptions or APIs, fixed-cost infrastructure | keep | TRG-002, FREE-001, FREE-012 | Tightened: any new cash charge at all, and only as a paid exception |
| AUT-017 | Trigger: adding a dependency or outside service that affects licensing, the build or security | keep | FREE-003, LEG-008, HEAL-006 | |
| AUT-018 | Trigger: changing what the product can do, what a release covers, or the vision | keep | GRAD-003 | |

### v4 §7 · Work items and agent runs (`WI`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| WI-001 | A minimal, authenticated, schema-versioned work packet with scoped excerpts, paths, destinations, budgets and expiry | keep | — | Budget is quota plus `cash_usd: "0.00"` (spec §7) |
| WI-002 | Validate every run result against its schema; returning a patch grants no authority | keep | — | |
| WI-003 | Implementers separate `spec_conflict` from `test_defect`, with evidence | keep | — | |
| WI-004 | Show remaining model allowance and time; stop at expiry after a short checkpoint | adapt | CMP-006 | Allowance shown where the provider exposes it; the orchestrator writes the handoff notes when a CLI cannot |
| WI-005 | Generate versioned role briefs from the rule-to-role map | keep | FAC-001 | Generated from this spec and index; adds shaper, analyst and legal-checker briefs |
| WI-006 | Cap attempts and wall time; identical repeated failures escalate | keep | — | |
| WI-007 | At exhaustion, hold the item with spend, evidence and options | keep | FAC-004 | Spend is reported as quota |
| WI-008 | Several items failing on one requirement flag it for Specify | keep | — | |
| WI-009 | Enforce path and manifest confinement across the full diff | keep | FAC-001 | Vendored confinement checker |
| WI-010 | A protected `AGENTS.md` and one deterministic setup-and-test command | keep | PAV-001 | |

### v4 §8 · Verification and merge (`TST`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| TST-001 | New tests link to their method; a test of new behavior must fail on the base commit for the expected reason, and a regression guard must catch a seeded fault | keep | — | Checked by the Verifier before the implementer starts (spec §8) |
| TST-002 | Acceptance tests, runner config and fixtures are immutable to implementers | keep | — | |
| TST-003 | Measurement, drill and review criteria state procedure, threshold, environment, owner and due gate | keep | VAL-001 | |
| TST-004 | The Verifier rebuilds from pinned inputs in a clean environment, as a separate identity; risk-tagged items should also face hidden holdouts | keep | — | Read-only candidate jobs and a separate scoring job; holdouts run on the agent host out of the candidate's reach (spec §8) |
| TST-005 | The Verifier records SHA, digests, environment, outcome, identity and an immutable evidence URI; jobs running untrusted tests get read-only access | adapt | FAC-005 | A protected `evidence` branch and attestations replace S3 |
| TST-006 | A fresh reviewer inspects the exact diff without the author's context | keep | — | |
| TST-007 | Cross-provider review for factory, trigger and risk-tagged items | keep | CMP-004 | Strengthened: every item |
| TST-008 | Serialize merges and re-verify the landed SHA | keep | — | The GitHub App serializes merges after the owner's approval; only repositories where GitHub enforces the checks are used (MVP-020) |
| TST-009 | Flaky checks get an owner, a deadline and a repair; quarantine is a trigger, and its criterion counts as unverified until other evidence passes or Specify changes it | keep | — | |

### v4 §9 · Release and operation (`REL`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| REL-001 | Validate a release record before deploying | keep | — | The deploy workflow validates the launch pack, a venture's first release record (spec §9) |
| REL-002 | Promote the exact verified bytes, with provenance tiered by risk | keep | — | Digest, SBOM and attestation verified at deploy (spec §8); attestations are free on public repositories |
| REL-003 | Pause rollout when health signals are missing, late or inconclusive | keep | — | |
| REL-004 | Run the preapproved rollback automatically on a confirmed breach and page the responder | keep | HEAL-002 | |
| REL-005 | Predefined synthetic journey checks for sparse-traffic rollouts | keep | HEAL-001 | |
| REL-006 | Monitor live SLOs, invariants and architecture and cost assumptions | keep | HEAL-004 | Quota assumptions included |
| REL-007 | Triage breaches into work items; rehearse rollback with the factory stopped | keep | HEAL-002, HEAL-003 | |
| REL-008 | Remediation stays inside the preapproved recovery plan | keep | — | |
| REL-009 | Keep probes from waking scale-to-zero resources; verify idle billing | keep | HEAL-001 | Also protects free compute quotas |
| REL-010 | Document environment parity differences with every verification | keep | PAV-006 | |

### v4 §10 · Budgets and cost (`BUD`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| BUD-001 | Reserve worst-case cash before any billable action | adapt | FREE-005 | Worst-case quota in each provider's own units, reserved in one transaction |
| BUD-002 | Enforce a nested budget invariant at every scope | adapt | FREE-005 | |
| BUD-003 | A PostgreSQL ledger with fixed-precision decimals and row-locking transactions | replace | FAC-003 | Single-writer, append-only SQLite ledger |
| BUD-004 | The gateway atomically claims each model call's worst-case cost | conditional | FREE-012 | Only for metered calls under a paid exception, through a local gateway |
| BUD-005 | The Approver authorizes period budgets before paid dispatch | adapt | FREE-001, FREE-012 | The approved period budget is $0; each paid exception gets its own capped budget |
| BUD-006 | Work-item budgets start from size-class defaults with one automatic top-up, and more is a trigger; p80 proposals later report failed and abandoned spend | adapt | FREE-005 | Quota defaults |
| BUD-007 | At the warning threshold only release-critical work dispatches; exhaustion stops discretionary runs | adapt | FREE-005 | |
| BUD-008 | Charge retries and reviews to the owning item; keep unknown exposure reserved | adapt | FREE-005 | |
| BUD-009 | Map usage to runs and reconcile daily and monthly | adapt | FREE-008 | Zero-invoice audit |
| BUD-010 | Isolate non-delivery budgets from delivery | adapt | FREE-009 | |
| BUD-011 | Configure and test provider billing caps and alerts | adapt | FREE-002 | Card-less accounts fail closed |
| BUD-020 | Report acceptance, cash per item, human minutes and lead time | adapt | FREE-011, SPD-007 | |
| BUD-021 | Compare the pilot with the manual and subscription baseline on matched tasks before Phase 3 | keep | — | An entry condition for MPH-3, against the MPH-001 baseline (spec §18) |

### v4 §11 · Model selection and scheduling (`MOD`, `SCH`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| MOD-001 | Select and promote models empirically on the eval suite | keep | CMP-003 | |
| MOD-002 | Start with one strong baseline model; promote cheaper ones once unpublished shadow runs pass the evals and match supervised results | adapt | CMP-003 | |
| MOD-003 | Resolve role aliases at admission and never switch mid-run; a fallback is a new, separately authorized attempt | adapt | CMP-003, CMP-009 | |
| MOD-004 | Commercial routers may be benchmarked, and adopted only if they beat the baseline on cash and owner minutes per accepted item at equal quality | keep | — | Any paid option is a paid exception (FREE-012) |
| MOD-005 | Record requested and returned model IDs, snapshots, harness digests and settings | keep | CMP-008 | |
| MOD-006 | Unattended runs use metered API keys; subscriptions only with a human at the keyboard | replace | CMP-002 | Supervised sessions only, until the owner records each provider's dated terms check (D-2) |
| MOD-007 | Include an open-weight contender in evals; model names live in config | keep | CMP-003 | |
| MOD-008 | Keys sit behind LiteLLM with per-run virtual keys; OpenRouter optional | adapt | CMP-007, FREE-012 | Subscription sign-ins stay in the agent user's keychain and are copied into one VM run at a time; metered keys only behind a local gateway |
| SCH-001 | Event-driven scheduling backed by a periodic reconciliation poll | adapt | FAC-002 | Polling only; no webhook receiver by default |
| SCH-002 | Rank candidates before reserving capacity; generation-numbered leases | keep | FAC-002, FREE-005 | |
| SCH-003 | Temporal task-queue priority and fairness | replace | FAC-007 | |
| SCH-004 | Concurrency limits at admission; human waits free slots; generation fencing | keep | FAC-007, FREE-005 | |
| SCH-005 | A deterministic operation key for every external action | keep | FAC-002 | |

### v4 §12 · Security and evidence handling (`SEC`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| SEC-001 | Disposable zero-NAT VMs with an allowlist egress proxy | adapt | CMP-005 | Every run gets a disposable local VM; the host enforces the egress and DNS proxy outside the guest |
| SEC-002 | Separate short-lived identities; OIDC-bound deploys; sandboxes hold no production secrets | adapt | CMP-007 | Narrowest provider tokens where OIDC isn't offered; the sign-in copy in a VM is a residual risk accepted with D-2 |
| SEC-003 | Enforce policy outside the model; treat all external text as untrusted | keep | INT-002 | |
| SEC-004 | Deny unknown adapter actions; validate scope before the pull request and before merge | keep | — | |
| SEC-005 | Approved registries, SHA-pinned actions, lockfile hashes, vulnerability scans, a new-dependency gate | keep | — | Spec §8 supply-chain job |
| SEC-006 | Pin and review upgrades to factory infrastructure | adapt | CMP-008 | Agent CLIs, VM images, the proxy, local models and `wrangler` instead of LiteLLM and Temporal |
| SEC-007 | Keep a destination register; scrub secrets and personal data; protect evidence | adapt | FAC-005, FAC-006, MVP-022 | `governance/destinations.yaml`; append-only evidence, private stores and redacted run logs; venture classes that need delete-proof retention hold |
| SEC-008 | Verify webhook signatures and deduplicate deliveries | conditional | FAC-002 | Only if a webhook receiver is added |
| SEC-009 | Vulnerability intake, response targets, dependency lookup, revocation drills | keep | HEAL-006 | |

### v4 §13 · Observability, evaluation and improvement (`OBS`, `EVAL`, `IMP`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| OBS-001 | Alerts with named responders in five categories, delivered from outside the factory host | keep | FREE-008, HEAL-007 | |
| OBS-002 | Alert on missed heartbeats, hard timeouts and queue age | adapt | HEAL-007 | Heartbeat evaluated and paged by Grafana Cloud, with a scheduled GitHub workflow as backup |
| OBS-003 | Track queue wait, runtime, human wait and active human minutes separately | keep | FREE-011 | |
| OBS-004 | SLIs, windows, minimum samples and error-budget actions set before Phase 3 | keep | GRAD-005 | In every launch pack (spec §9); an entry condition for MPH-3 |
| OBS-005 | Low-cardinality metrics; identifiers stay in traces and logs | keep | — | Critical under free-tier series caps (spec §16) |
| OBS-006 | Redacted, debuggable traces in approved stores; metadata only elsewhere | keep | FAC-006 | |
| OBS-007 | Report DORA's five metrics plus approval-to-release time, cash per item and autonomy share | keep | FREE-011 | |
| EVAL-001 | 20–50 stratified benchmark items with access-restricted holdouts, scored where the candidate can neither read nor write | keep | MVP-022 | Holdouts live in a private repository and run in a separate VM on the agent host (spec §8) |
| EVAL-002 | Seed from pilot tasks and fold in real regressions | keep | — | |
| EVAL-003 | Compare any change against the incumbent on the trusted pre-change suite | keep | CMP-003, PAV-007 | |
| EVAL-004 | Seed contradictory requirements and defective tests | keep | — | MPH-1 trials (spec §18) |
| IMP-001 | Start at human merge approval; a class graduates on 20 clean items within an owner-approved boundary, observation window and rollback owner, and drops back on an escape, a breached invariant or lost monitoring | adapt | MVP-030, MVP-031 | Merge approval from day one for every class (D-3); streaks per venture, pooled across ventures only for template-only classes |
| IMP-010 | Budgeted discovery runs once Phase 3 controls pass | keep | — | From portfolio mode (MPH-3) |
| IMP-011 | Discovery stops when evidence is found or leads dry up | keep | — | |
| IMP-012 | Discovery deduplicates and proposes reproducible work items through standard gates | keep | — | |
| IMP-013 | Discovery is capped and pauses when review burden is high or yield is low | keep | FREE-009 | |
| IMP-020 | Two zones: a protected kernel and graduatable operational code | keep | — | Keep the kernel small (spec §16) |
| IMP-021 | Factory discovery proposes evidence-backed factory improvements | keep | SPD-002 | |

### v4 §15 · Build sequence (`PH`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| PH-001 | Record the pilot product, baseline, cash ceiling, weekly hour cap and quality bar | adapt | MPH-001 | The cash ceiling is $0; the baseline is measured on matched tasks |
| PH-002 | Record phase observations and sign-offs; early phases run one bounded grant at a time, without unattended parallel retries or automatic top-ups | keep | MPH-002 | Grants are quota grants |

---

## 2. Section map

| v4 section | MVP section | What changed |
| --- | --- | --- |
| §1 Scope and conventions | §1 Scope, conventions and inheritance | Inheritance by disposition; term substitutions (MVP-006) |
| §2 Development stages | §1.1 Venture lifecycle | v4's five stages sit inside a six-stage venture lifecycle; Build runs v4 stages 2–4 unchanged |
| §3 Specification model | §3 Shape, §10 Validation | Adds pre-registered `hypothesis` records and venture sizes |
| §4 Architecture model | §5 Paved road | Free-tier qualification replaces Aurora qualification |
| §5 Quality attributes | §4 Quality attributes | Same attributes, one default profile for the portfolio, plus validation readiness |
| §6 Roles, review and authority | §6 Roles, review contract and delegated authority | Four roles and seven triggers added; every class starts at the owner's merge approval |
| §7 Work items and agent runs | §7 Work items and agent runs | Quota budgets and a zero-cash line |
| §8 Verification and merge | §8 Verification and merge | A free tool for every job; cross-provider review on every item |
| §9 Release and operation | §9 Launch, operation and self-healing | Launch pack, containment state, outside probes, quota monitors, restore drills |
| §10 Budgets and cost | §12 Zero-cash economics | Quota ledger, card-less accounts, zero-invoice audit; cash only as a paid exception (FREE-012) |
| §11 Model selection and scheduling | §13 Agent compute; §17 (FAC-007) | Subscriptions and local models; attended mode until D-2 |
| §12 Security and evidence | §14 Security, legal and evidence | A local VM for every run; an evidence branch and private stores; a destination register; a legal section |
| §13 Observability, evaluation, improvement | §16; §6.2 for the autonomy ladder | Free observability within a telemetry budget; an autonomy ladder that starts at merge approval |
| §14 Factory architecture | §17 Factory architecture | No AWS, Temporal, PostgreSQL ledger or LiteLLM |
| §15 Build sequence | §18 Build sequence | Five MVP phases with fault-injection trials |
| §16 Repository layout | §19 Repository layout | Factory repository, one `venture-<slug>` repository per idea, and private repositories for the inbox, holdouts, backups and sensitive evidence |
| §17 Glossary | §20 Glossary additions | Additions only |
| — | §2 Intake, §11 Kill, iterate, graduate, §14.2 Legal, §15 Speed, §21 Decisions | New in the MVP factory |

---

## 3. Engineering principles coverage

The *Software Factory engineering principles* report (18 December 2026) distills v4 into fourteen principles. MVP-005 makes all fourteen binding on every venture, whatever its size.

| # | Principle | v4 rules | MVP status | How the MVP factory meets it |
| --- | --- | --- | --- | --- |
| 1 | Testable requirements | SPEC-002 | kept | Every criterion has a method; business hypotheses are measurement criteria with pre-registered thresholds (VAL-001) |
| 2 | End-to-end traceability | SPEC-001, SPEC-006 | kept | Vendored traceability lint (FAC-001); each venture traces back to its opportunity handoff (INT-001) |
| 3 | Separate what from when | v4 §3 | kept | Shape records keep the product model apart from release scope (SHP-001) |
| 4 | Decide before you build | ARC-001 | kept | ADRs, including every free-tier shortfall (PAV-004) |
| 5 | Never weaken what grades you | STG-002, AUT-014 | kept | Validation thresholds lock at decision card 1; any change needs the owner (VAL-002) |
| 6 | Independent verification | TST-001, TST-002, TST-004, TST-006 | kept and strengthened | Every item is reviewed by a different vendor's model than its author's (CMP-004); the scoring job never runs candidate code (spec §8) |
| 7 | Changed inputs void old evidence | STG-004, REV-005 | kept | Approvals bind to a decision digest and are rejected when a bound revision moves (SHP-006, FAC-004) |
| 8 | Fix at the source | STG-001, STG-003 | kept | Contradicting validation evidence routes to Shape (MVP-011); a `quota` failure class (HEAL-003) |
| 9 | Reversible by default | AUT-001 | kept | Every class starts at the owner's merge approval (MVP-030); a first launch rolls back to its containment state (spec §9); seven added triggers (TRG-001..007) |
| 10 | Ship the verified bytes and keep a way back | REL-001 to REL-004 | kept | Preapproved rollback runs without the agent host, from the venture's recovery allowance (HEAL-002, FREE-005) |
| 11 | Everything as code | GEN-007 | kept | PAV-002 |
| 12 | Day-one fallbacks | GEN-004 | kept | Default profile numbers now; data-driven time boxes after five ventures (SPD-007) |
| 13 | Buy commodity, build core, keep exits cheap | GEN-005, ARC-006 | adapted | Free established services; v4 components reused from a public release (FAC-001, D-9); a thin reconciler instead of a workflow engine (FAC-002); adapters isolate providers (PAV-003) |
| 14 | Earn autonomy with evidence | IMP-001 | adapted | Merge approval from day one (MVP-030, decision D-3); a class earns automatic merge on 20 clean items of its own, pooled across ventures only for template-only changes (MVP-031) |
