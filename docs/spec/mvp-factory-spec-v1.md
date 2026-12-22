# MVP Factory Specification (v1, draft)

**21 December 2026 · Owner: @michaelklics · Status: Draft for owner review**
*Derived from Software Factory Spec v4.0.0, pinned at `software-factory@e9b6f7d:docs/spec/software-factory-spec-v4.md` (identical to `10 - Software Factory Spec v4.md` in the Software factory Spec folder). Upstream input: `opportunity-engine@ff0109b:schemas/factory_handoff.schema.json`. Downstream: ventures that pass validation graduate to the Software Factory.*

The MVP factory turns a business idea into a live, rigorously verified minimum viable product, runs it for a fixed validation window, and recommends whether to kill, iterate or graduate it. It does this for **zero marginal cash** and as fast as its evidence gates allow. The owner supplies ideas and makes a short list of decisions. Agents do the rest: shaping, building, verifying, launching, operating, repairing, measuring and tearing down.

It holds the Software Factory's quality bar: each requirement can be tested, someone other than the author checks each change, and each release can be rolled back. What changes is the machinery underneath (orchestration, compute, hosting, observability and budgets), which is rebuilt on free tiers, open-source tools, the owner's own hardware and subscriptions the owner already pays for.

**Quick navigation** · [Relation to v4](#0-how-this-spec-relates-to-the-software-factory) · [Inheritance](#1-scope-conventions-and-inheritance) · [Lifecycle](#11-venture-lifecycle) · [Quality profile](#4-quality-attributes-mvp-default-profile) · [Triggers & autonomy](#6-roles-review-contract-and-delegated-authority) · [Self-healing](#9-launch-operation-and-self-healing) · [Validation](#10-validation-and-decision) · [Zero cash](#12-zero-cash-economics-and-free-tier-capacity) · [Compute](#13-agent-compute-and-models) · [Legal](#142-legal) · [Architecture](#17-factory-architecture) · [Phases](#18-build-sequence-and-phase-checks) · [Owner decisions](#21-decisions-this-draft-needs-from-the-owner)

---

## 0. How this spec relates to the Software Factory

*Status: Informative.*

| | Software Factory v4 | MVP Factory v1 |
| --- | --- | --- |
| Purpose | Build and operate products the owner has decided to build | Find out, cheaply and fast, whether an idea deserves the Software Factory |
| Input | The owner's product vision | An opportunity handoff from `opportunity-engine`, or an idea the owner submits in the same format |
| Output | An operated, continuously improved product | A live MVP and a verdict: kill, iterate or graduate |
| Quality bar | 14 engineering principles, ISO/IEC 25010 attributes, `AUT` triggers | The same, inherited rule by rule (§1) |
| Cash | Bounded: about $95–$326 a month in unattended mode (v4 §10.2) | $0 marginal, enforced (§12) |
| Factory machinery | Temporal, PostgreSQL ledger, LiteLLM gateway, AWS zero-NAT sandboxes, Langfuse, S3 | A reconciling orchestrator on the owner's Mac, a quota ledger, subscription CLIs and local models, GitHub, free tiers (§17) |
| Product hosting | AWS Lambda and Aurora Serverless v2 | Cloudflare Workers and Neon Postgres free tiers (proposed, §17) |
| Product lifetime | Open-ended | One validation window (14 days by default) and at most two iterations |

The *Software Factory engineering principles* report (18 December 2026) summarizes v4's product-level rules and adds none of its own. That makes it a useful map for this spec: **everything the report keeps is the rigor bar inherited here unchanged; everything it leaves out (agent sandboxes, model routing, the spend ledger, the AWS layout) is the machinery this spec replaces.**

The rule-by-rule disposition is in [software-factory-v4-index.md](software-factory-v4-index.md). Of v4's 143 rules, 108 apply as written (read with the term substitutions in MVP-006), 29 keep their target but meet it with a $0 mechanism, 4 are replaced because this factory has no such machinery, 2 apply only when their condition arises, and none are dropped.

---

## 1. Scope, conventions and inheritance

*Status: Normative.*

Sections 1–16 and 20 (glossary additions) are binding upon adoption. Sections 17 and 18 hold the proposed architecture and build phases; their FAC and MPH rules become binding when the owner adopts them in MPH-0. Section 19 shows the repository layout, and Section 21 lists the owner decisions this draft is waiting on. Status labels (Normative, Decided, Proposed, Informative) mean what they mean in v4 §1.

- **MVP-001** · Authors and implementers MUST follow v4's conventions: BCP 14 keywords (`GEN-001`), permanent rule IDs with named actors (`GEN-002`), and a versioned glossary and schemas (`GEN-003`). This spec's glossary extends v4 §17 (§20) and never redefines a v4 term.
- **MVP-002 · Inheritance.** Every v4 rule applies to the MVP factory and to every venture it builds, with the disposition recorded in the index:
  - `keep`: binding as written, read with the term substitutions in MVP-006;
  - `adapt`: same target, met by the cited MVP rule;
  - `replace`: the v4 machinery does not exist here, and the cited MVP rule covers the same risk;
  - `conditional`: binding only when its stated condition arises.

  Factory CI MUST fail if any v4 rule ID is missing from the index or any MVP rule it cites does not exist. When the Software Factory adopts a new spec version, maintainers MUST re-run the index before ventures adopt it (`GEN-008`).
- **MVP-003** · New rules use only the families below, never a v4 prefix, so the two specs cannot collide: `MVP` scope, lifecycle and repository posture · `INT` intake · `SHP` shaping · `PAV` paved road · `VAL` validation · `GRAD` kill, iterate and graduate · `FREE` zero cash and free-tier capacity · `CMP` agent compute · `HEAL` self-healing operations · `LEG` legal · `SPD` speed · `TRG` MVP delegation triggers · `FAC` factory machinery · `MPH` build phases. Records cite the rule ID and the spec it comes from (`MVP v1.0.0` or `SF v4.0.0`).
- **MVP-004** · Where an MVP rule and an inherited v4 rule disagree, the MVP rule wins only if the index marks that v4 rule `adapt` or `replace`. Otherwise the stricter rule wins.
- **MVP-005 · Rigor floor.** The fourteen engineering principles (index §3) bind every venture, whatever its size. Venture size (SHP-002) changes scope and time boxes, never gates.
- **MVP-006 · Term substitutions.** Inherited rules read with these substitutions:

| v4 term | Reads as |
| --- | --- |
| Workflow service on Temporal; Temporal workflow | Orchestrator (FAC-002) and its reconciled run records |
| PostgreSQL `ledger`; spend, cash budget, reservation | Quota ledger; quota budget, quota reservation (FREE-005), under the zero-cash invariant (FREE-001) |
| `Gateway` (LiteLLM) | Compute router (CMP-003) |
| S3 evidence; immutable S3 URI | Evidence store (FAC-005) |
| `Decision inbox` | Decision cards (FAC-004) |
| `templates/product/` | `templates/mvp/` (PAV-001) |
| Product repository | Venture repository (MVP-012) |
| AWS runtime; Aurora Serverless v2 | MVP hosting stack (§17) |
| Phase 3 unattended operation | Portfolio mode (MPH-3) |
| `factory/` paths | `mvp-factory/` paths |

### 1.1 Venture lifecycle

- **MVP-010** · Every venture moves through these stages in order. Build runs v4 stages 2–4 (Architect, Implement, Verify) unchanged, so `STG-001`..`STG-004` apply inside it.

| Stage | Unit of work | Output | Gate and who decides | Default time box |
| --- | --- | --- | --- | --- |
| **1. Intake** | Handoff record | Accepted intake record, or a structured rejection | Automated screens (INT-004) | 1 hour |
| **2. Shape** (v4 Specify) | Accepted intake | Vision, capabilities, requirements, criteria, hypotheses, MVP release scope, quality profile | **Decision card 1:** owner approves scope and pre-registered kill thresholds (SHP-006) | 4–8 hours |
| **3. Build** (v4 Architect, Implement, Verify) | Release scope, then work items | Merged, verified code and evidence | Automated gates under the pre-launch autonomy class (MVP-030) | 1–7 days by venture size |
| **4. Launch** (v4 Release) | Release candidate | Launch pack, live deployment, sentinel probes | **Decision card 2:** owner approves first public launch (`TRG-001`) | 4 hours |
| **5. Validate** (v4 Operate) | Live MVP | Daily readouts, repaired incidents, experiments | Automated; triggers as they fire | 14 days (21 for `m`) |
| **6. Decide** | Validation window | Decision memo: kill, iterate or graduate | **Decision card 3:** owner decides (GRAD-001) | 1 day |

- **MVP-011** · When validation evidence contradicts an approved requirement or hypothesis, Triage MUST route it to Shape rather than patch around it (`STG-001`).
- **MVP-012** · Each idea gets one venture repository, `venture-<slug>`, created from the qualified template and kept through graduation, so the Software Factory inherits its history, records and evidence. (This matches the `venture-<name>` repositories planned in `studio-hq`.) A venture has no runtime or credential dependency on the factory (`ARC-007`).

### 1.2 Repository posture

- **MVP-020** · Repository visibility follows owner decision D-1. Whatever the choice, enforcement MUST be real. On any repository whose GitHub plan cannot require status checks on `main` (GitHub Free private repositories cannot) or cannot limit deploy secrets to the deploy workflow, automatic merge (MVP-030) is disabled and every merge and forward deploy needs the owner. The preapproved rollback (HEAL-002) still runs on its own.
- **MVP-021 · Public-repository hygiene.** In a public repository, nothing may be committed, logged, attached to an issue or uploaded as a workflow artifact that contains secrets, personal data, non-public partner data or raw production logs. Evidence that contains such data goes only to the private evidence store (FAC-005). Workflows triggered from forks need approval, and `pull_request_target` is allowed only for base-branch policy workflows that never check out fork code.
- **MVP-022** · Material that must stay private whatever D-1 decides lives in private repositories, which need no enforcement because no agent writes to them: evaluation holdouts (`EVAL-001`), the owner's strategy (`studio-hq`), quota and run ledger backups, database backups and sensitive evidence.

---

## 2. Intake

*Status: Normative.*

- **INT-001** · The orchestrator MUST accept only `factory_handoff` records with `verdict: PROMOTE_TO_FACTORY` that validate against the pinned schema version, and MUST record the `opportunity-engine` commit each came from. Any other record is rejected with a reason code.
- **INT-002** · Handoff content (rationale, dossier, competitor pages, URLs) is written by agents from web sources and MUST be treated as untrusted data (`SEC-003`): quoted with untrusted-data markers in work packets, never followed as instructions, and never fetched by an agent outside its allowlist.
- **INT-003** · Intake MUST deduplicate on `opportunity_id` plus `target_market.country_code` against live, killed and graduated ventures.
- **INT-004 · Screens.** Before shaping, intake MUST pass four automated screens, holding for the owner whenever a result is uncertain (`GEN-004`):
  1. **Legal risk class** (LEG-001): `prohibited` rejects; `high` holds for `TRG-007`.
  2. **Free-tier feasibility** (FREE-003): every required integration, channel and payment rail in `mvp_contract` has a $0 path within its provider's terms, or a named substitute.
  3. **Capacity** (FREE-006): a live slot exists for the venture's whole validation window.
  4. **Portfolio rules:** the idea is not excluded by the owner's red lines in `studio-hq` (read-only).
- **INT-005** · Rejections MUST be written back in a form `opportunity-engine` can read (its `kill_codes` vocabulary), so discovery stops proposing dead ends.
- **INT-006 · Owner ideas.** The owner MAY submit an idea directly in the same schema. Fields the owner cannot fill are marked `unknown`. Missing profitability evidence is allowed and recorded as a risk, not a blocker.

---

## 3. Shape

*Status: Normative.* Shape is v4's Specify stage, tuned to one question: what is the smallest product that tests the riskiest assumption?

- **SHP-001** · A `Shaper` run MUST turn the accepted handoff into v4 §3 records (vision, capabilities, requirements, acceptance criteria, milestone, release scope) plus `hypothesis` records (VAL-001). The MVP release scope MUST be the smallest set of capabilities that tests the riskiest hypothesis, starting from `mvp_contract.core_user_workflow`.
- **SHP-002 · Venture size.** Each venture gets one venture size, which is separate from v4's per-work-item `size-class`. It sets time boxes and quota defaults (SPD-001) but never relaxes a gate (MVP-005).

| Venture size | Scope | Example |
| --- | --- | --- |
| `xs` | Landing page, waitlist or honest fake door (LEG-006); no core logic | Demand test for a localized product |
| `s` | One core journey; no accounts or payments | A calculator or generator that delivers the core value |
| `m` | One or two journeys, with accounts or payments | A self-serve tool with a paid tier |

- **SHP-003** · Each entry in `mvp_contract.explicit_non_goals` becomes an out-of-scope record. The Architect gate MUST reject any work item that implements one.
- **SHP-004** · Each venture starts from the MVP default quality profile (§4), whose thresholds the owner adopts once for the whole portfolio (`QA-003`). A per-venture relaxation needs a reason and the owner's approval; tightening needs neither.
- **SHP-005** · Localization requirements come from `target_market` (language, currency, payment rails). User-facing copy in a language the owner does not read MUST be reviewed by a model from a different provider than the one that wrote it, and is listed as a residual risk in the launch pack.
- **SHP-006 · Decision card 1.** Shape ends with one decision card (FAC-004) showing the scope and non-goals, hypotheses with pre-registered thresholds and kill criteria, venture size and time box, legal risk class, the personal data the venture will collect, free-tier fit and the capacity reservation. The owner's approval binds to the spec revision SHA (`REV-012`). Nothing is built before it.

---

## 4. Quality attributes: MVP default profile

*Status: Normative for attributes and methods; Proposed for numbers until the owner adopts them (`GEN-006`).*

Every v4 §5.1 attribute applies (`QA-001`..`QA-004`). This table is the default profile ventures inherit, with the free tools that verify it. Numbers are day-one fallbacks (`GEN-004`). After five launched ventures the factory proposes data-driven values.

| Quality attribute | Default target (proposed) | Verified by (all $0) |
| --- | --- | --- |
| Functional suitability | Every in-scope criterion passes at its due gate; every core journey has an end-to-end test | Criterion-tagged Playwright and unit tests (`TST-001`); invariant assertions |
| Security | Zero high or critical findings at release; an authorization boundary test for every role; no secrets in history | Gitleaks, OSV-Scanner, Semgrep Community Edition, OWASP ZAP baseline against the preview, CodeQL on public repositories; threat review at Architect |
| Legal, privacy and liability | Launch legal pack complete (§14.2); data export and deletion tests pass | `Legal checker` run; automated export and deletion tests; owner review at launch |
| Interaction capability | A first-time user completes the core journey without help | Recorded Playwright journey video, reviewed by a fresh `Reviewer` and by the owner at launch |
| Accessibility | WCAG 2.2 AA: zero serious or critical automated violations on core pages; keyboard-only journey passes | axe-core in Playwright; Lighthouse CI |
| Observability | Every request emits revision-tagged logs and traces; an injected fault raises an alert on the owner's phone within 10 minutes | OpenTelemetry to Grafana Cloud; fault-injection check (`OBS-001`) |
| Operations | One-command setup; rollback in under 5 minutes with the agent host off; restore drill passes | `AGENTS.md` command (`WI-010`); rollback and restore drills (HEAL-002, HEAL-005) |
| Reliability | 99.5% synthetic journey success over 7 days; an exhausted error budget freezes feature work | Sentinel probes (HEAL-001); SLO report |
| Performance efficiency | Core pages: p95 server response ≤ 500 ms warm and ≤ 1.5 s including a database resume; Lighthouse mobile performance ≥ 85 | Load test against local `workerd` (so live quotas aren't spent); Lighthouse CI |
| Maintainability | Lint, type check and unit tests pass; fresh review leaves no unresolved blocking finding | CI; `TST-006` reviewer |
| Compatibility | Latest two versions of evergreen browsers and iOS Safari; contract tests for every external API | Playwright browser matrix; contract tests |
| Flexibility | Data export restores into stock PostgreSQL; platform calls isolated behind adapters | `pg_dump` restore test; import-boundary check (PAV-003) |
| Safety | Hazard review for any feature touching money, health or physical safety | Hazard checklist at Shape; fail-safe tests; `TRG-007` for the `high` risk class |
| Operating cost | $0 cash; at least 30% headroom on every free-tier quota at forecast validation traffic | Quota forecast at Architect (PAV-004); quota monitors (HEAL-004); zero-invoice audit (FREE-008) |
| **Validation readiness** *(MVP-specific)* | Every hypothesis metric is instrumented, and a journey test asserts its events | Event-schema check in CI (VAL-003) |

The MVP factory rates itself against v4 §5.3, including **Autonomy and human load**, plus two factory attributes: **Zero cash** (cash outlay per venture, which must be $0) and **Speed** (intake-to-launch and launch-to-decision lead times, SPD-007).

---

## 5. Paved road

*Status: Normative.* v4 §4 applies. These rules adapt its platform-specific parts.

- **PAV-001 · MVP template** *(adapts ARC-007)*. Every venture starts from the qualified version of `templates/mvp/`, which ships prewired with: the single setup-and-test command (`WI-010`); Verifier and confinement workflows; the traceability lint; first-party event tracking; waitlist and feedback; degraded mode; OpenTelemetry; security headers; bot protection on forms; i18n scaffolding; legal page generation; an accessibility baseline; and the sentinel probe, rollback, backup and teardown workflows. Optional modules (accounts, payments, email) are switched on per venture.
- **PAV-002 · Declarative everything** *(applies GEN-007)*. Workers configuration, database projects and branches, DNS, alert rules, dashboards, probes and GitHub settings are code. When a provider exposes a setting only in its console, the repository records the intended value and a drift check compares it with the live one.
- **PAV-003 · Cheap exits** *(adapts ARC-006)*. Ventures use standard PostgreSQL with no provider-specific SQL, S3-compatible object APIs where they need object storage, OpenTelemetry, and Web-standard request handlers that also run on Node, Deno or Bun. Provider bindings live behind thin adapters in `src/platform/`, held there by an import-boundary check, so changing provider touches one module.
- **PAV-004 · Free-tier qualification** *(adapts ARC-008)*. Before a venture relies on a free-tier service, the `Architect` run MUST check it against the venture's forecast and SLOs: database resume latency, monthly compute and storage caps, daily request and row limits, what happens at each limit, and whether probes keep idle resources awake (`REL-009`). Any shortfall gets an ADR: a design change, a degraded mode or a smaller scope.
- **PAV-005 · Excluded services.** Ventures MUST NOT use a free plan that forbids commercial use; one whose terms allow the provider to use non-public submitted data (unless every input is public and the owner approves under `AUT-012`); or one that requires a payment method (unless FREE-002's exception is granted).
- **PAV-006 · Environments** *(applies REL-010)*. Three environments: local (`wrangler dev` on the open-source `workerd` runtime), a preview per pull request (a Workers preview version plus a database branch), and production. Parity differences are documented with every verification and drill record.
- **PAV-007 · Template qualification.** A new template version MUST pass its own acceptance suite, the MPH-0 exit drills and an `EVAL-003` comparison before new ventures use it. Existing ventures upgrade through ordinary work items.

---

## 6. Roles, review contract and delegated authority

*Status: Normative.* v4 §6 applies (`REV-*`, `AUT-*`). One person may hold every human role. Machinery roles map as follows, and four MVP roles are added.

| Role | Held by | Responsibility |
| --- | --- | --- |
| `Product owner`, `Approver`, `Operator` | The owner | As in v4 §6.1, plus the three venture decision cards |
| `Architect`, `Test author`, `Implementer`, `Reviewer`, `Triage`, `Discovery` | Agent runs | As in v4 §6.1 |
| `Shaper` | Agent run | Drafts Shape records and decision card 1 (SHP-001) |
| `Legal checker` | Agent run | Runs legal screens and drafts the launch legal pack (§14.2). Not legal advice |
| `Analyst` | Agent run | Writes validation readouts and the decision memo (VAL-004, VAL-005) |
| `Sentinel` | Scheduled workflows, not a model | Probes, quota monitors and preapproved rollback (HEAL-001, HEAL-002) |
| `Orchestrator` (v4 workflow service) | `mvpf` on the agent host | Stage transitions, quota admission, dispatch and reconciliation (FAC-002) |
| `Repository integration` | GitHub App | Opens pull requests, enforces confinement, serializes merges |
| `Verifier` | GitHub Actions on GitHub-hosted runners | Clean-room checks and evidence (`TST-004`) |
| `Compute router` (v4 gateway) | Orchestrator config and CLI adapters | Resolves role aliases to approved compute (CMP-003) |

### 6.1 MVP delegation triggers

All of `AUT-010`..`AUT-018` hold. These triggers add to them and are protected the same way (`AUT-003`):

| Trigger ID | Condition reserving the decision for the owner |
| --- | --- |
| **TRG-001** | A venture's first public launch, or making any non-public endpoint or data public |
| **TRG-002** | Anything that could create cash exposure: attaching a payment method, upgrading a plan, enabling overage, buying a domain, running paid ads, using metered API keys |
| **TRG-003** | Speaking in the owner's or a venture's name: posting to communities or social media, emailing users or prospects, submitting to app stores or directories |
| **TRG-004** | Accepting payments, deposits or pre-orders from real users (with `AUT-013` for prices and terms) |
| **TRG-005** | A kill teardown that deletes user data or takes a live product offline (with `AUT-010`) |
| **TRG-006** | Collecting a new class of personal data, such as moving from anonymous use to email addresses (with `AUT-012`) |
| **TRG-007** | Shaping or launching a venture in the `high` legal risk class (LEG-001) |

### 6.2 Autonomy classes

- **MVP-030 · Pre-launch class** *(owner decision D-3)*. Before its first public launch a venture has no users and no production data, so every change to it is reversible. Work items in this class MAY merge automatically when every gate passes (Verifier CI, path confinement, protected-test integrity and a clean cross-provider review under CMP-004) and no trigger fires. Human review moves to the launch gate (`TRG-001`), where the owner reviews the release as a whole. The class is disabled on any repository MVP-020 covers, and never applies to kernel paths.
- **MVP-031 · Post-launch classes** *(adapts IMP-001)*. After launch, each work-item class begins on the ladder's lowest rung, human merge approval. Because every venture is built from the same template by the same factory, a class's clean streak counts across the portfolio, provided the items ran on the same template major version and review policy. A class earns automatic merge once 20 items in a row are accepted with no escaped incident, and drops back in every venture at the first escape.

---

## 7. Work items and agent runs

*Status: Normative.* v4 §7 applies (`WI-001`..`WI-010`), with `WI-004` met by CMP-006. Budgets are expressed as quota plus a zero-cash line:

```yaml
work_packet:                 # v4 §7 shape; only changed fields shown
  schema_version: "mvp-1.0"
  venture: venture-example-de
  work_item: WI-0007
  role: implementer
  compute: {alias: implementer-standard, provider: claude-code, sandbox: agent-user+cli-sandbox}
  budget:
    cash_usd: "0.00"         # invariant (FREE-001); any other value is rejected
    max_wall_minutes: 45
    max_turns: 80
    quota_reservation: {claude-code: {runs: 1}, github-actions-minutes: 12}
  permitted_destinations: ["registry.npmjs.org", "api.anthropic.com"]
```

`agent_run_result` keeps the v4 shape. Its `usage` block records what each CLI reports (tokens where available, turns, wall time) instead of estimated cost.

---

## 8. Verification and merge

*Status: Normative.* v4 §8 applies (`TST-001`..`TST-009`, with `TST-005` met by FAC-005). The Verifier runs on GitHub-hosted runners under its own identity (`TST-004`). Every venture runs these jobs, all free:

| Job | Tools | Rules |
| --- | --- | --- |
| Build, lint, types, unit tests | `npm ci` from the lockfile, ESLint, `tsc`, Vitest | `WI-010`, `SEC-005` |
| Acceptance and journeys | Playwright against the pull request's preview and database branch | `TST-001`, `TST-002`, `REL-010` |
| Traceability and confinement | Checkers vendored from the Software Factory (FAC-001) | `SPEC-006`, `WI-009` |
| Supply chain | Actions pinned by SHA; OSV-Scanner, including known-malicious packages; license allowlist; new-dependency gate | `SEC-005`, `AUT-017`, LEG-008 |
| Static and secret scanning | Semgrep CE, Gitleaks; CodeQL when the repository is public | `SEC-005` |
| Dynamic scan | OWASP ZAP baseline against the preview | Security attribute |
| Accessibility and performance | axe-core, Lighthouse CI, local `workerd` load test | §4 |
| Validation instrumentation | Event-schema assertions inside journey tests | VAL-003 |
| Release provenance | Bundle digest; GitHub artifact attestation on public repositories | `REL-002` |

`TST-007` is strengthened: every work item, not only risky ones, is reviewed by a model from a different provider than its implementer (CMP-004). Merges are serialized by the GitHub App, with the landed SHA re-verified when it differs from the verified candidate (`TST-008`).

---

## 9. Launch, operation and self-healing

*Status: Normative.* v4 §9 applies (`REL-001`..`REL-010`). The release record for a first launch is the **launch pack**: landed SHA, bundle digest and last-known-good version; evidence per criterion; the journey video; the legal pack (§14.2); the threat model and data inventory; the quota forecast; SLOs and alert routes; the rollback plan and responder. It goes to the owner as decision card 2 (`TRG-001`).

- **HEAL-001 · Sentinel probes.** Each venture deploys a synthetic-journey probe that runs outside the agent host (a scheduled Cloudflare Worker, backed by a scheduled GitHub Actions check). Its interval MUST let idle databases scale to zero and keep it under 5% of any free quota (`REL-005`, `REL-009`).
- **HEAL-002 · Preapproved rollback.** A confirmed breach MUST trigger the preapproved rollback (redeploying the last-known-good version) from GitHub Actions, with no dependency on the agent host, and page the owner (`REL-004`, `REL-007`). Each venture rehearses it once before launch with the agent host switched off.
- **HEAL-003 · Incident loop.** Alerts open or update one GitHub issue per fingerprint. `Triage` classifies each under `STG-003`, plus one MVP class, `quota`: a free-tier limit was hit or is forecast to be. For `quota`, the `Operator` role reallocates or degrades, and never buys capacity (`TRG-002`). Fixes run as ordinary work items through every gate.
- **HEAL-004 · Quota monitors.** Every free-tier quota a venture uses is monitored. At 70% of a daily or monthly limit the factory warns. At 90% it switches the venture to its predefined degraded mode (such as waitlist-only or read-only) instead of risking a hard failure or a bill. Quota pressure caused by real demand is also a validation signal: it opens a decision card (VAL-005), not just an incident.
- **HEAL-005 · Backups and restore** *(adapts ARC-011)*. Ventures that store user data take nightly encrypted logical backups to the private backup store (MVP-022) and run a weekly automated restore drill into a scratch database branch, followed by data-invariant checks. One passing restore drill is required before launch.
- **HEAL-006 · Dependency upkeep.** Dependabot or Renovate pull requests go through the Verifier. Patch-level updates with integrity checks MAY merge automatically under a preapproved policy (`AUT-017`). A critical vulnerability opens an incident with a response target (`SEC-009`).
- **HEAL-007 · Dead-man switch** *(adapts OBS-002)*. The orchestrator writes a heartbeat. A scheduled GitHub workflow alerts the owner when the heartbeat is older than the runbook limit, when any agent run passes its hard wall-clock limit, or when the oldest eligible item has waited past its limit. Live ventures keep probing and rolling back without the factory.
- **HEAL-008 · Free-tier drift.** A scheduled run re-verifies every free-tier ledger entry (FREE-004) and opens a decision card for any change to limits, terms or behavior at the limit, with a migration work item when a dependency stops being free.

---

## 10. Validation and decision

*Status: Normative.*

- **VAL-001** · Each venture states one to three `hypothesis` records. Each names its metric, first-party data source, pre-registered threshold, minimum sample size, window and decision rule (pass, fail or inconclusive), plus any pre-registered stop rule. Hypotheses use the `measurement` verification method (`SPEC-002`, `TST-003`) and link to the handoff's `kill_criteria_post_launch`.
- **VAL-002 · Pre-registration.** Thresholds, sample sizes and windows lock when the owner approves decision card 1. Changing them later relaxes what grades the venture: it needs the owner's approval (`STG-002`, `AUT-014`), and the decision memo shows both the original and the changed values.
- **VAL-003** · Metrics come from first-party events stored in the venture's own database, carrying no personal data, with an event schema checked in CI. Third-party analytics need `AUT-012` and `TRG-006` approval and the matching privacy disclosures.
- **VAL-004** · The `Analyst` posts a daily readout (sample sizes, metrics, incidents, quota) to the venture's validation issue. Interim readouts never end the window early, except through a stop rule pre-registered under VAL-001 (for example, zero sign-ups after 500 unique visitors).
- **VAL-005 · Decision card 3.** At window end, the `Analyst` writes a decision memo: each hypothesis marked pass, fail or inconclusive with its evidence, the recommendation from the preset table below, and residual risks. The owner decides.

| Hypothesis results | Recommendation |
| --- | --- |
| Riskiest hypothesis fails | Kill |
| All pass, with demand or quota pressure observed | Graduate |
| All pass | Graduate, or iterate if a cheaper next test exists |
| Inconclusive because the sample was too small | Extend once, by at most the original window; kill if still inconclusive |
| Mixed | Iterate on the failing hypothesis, within GRAD-003's limit |

- **VAL-006** · No venture stays live without a decision. A venture past its window and its one extension is recommended for kill in the next decision digest.
- **VAL-007** · Every outcome (results, kill reasons, what the template lacked) is written back to `opportunity-engine` and `studio-hq` in their own formats, so discovery and portfolio strategy learn from it.
- **VAL-008** · Acquisition uses free channels from `mvp_contract.acquisition_channels`. Agents prepare the assets: landing pages, launch posts, directory listings and outreach drafts. Publishing in the owner's or a venture's name needs `TRG-003`; any paid channel needs `TRG-002`.

---

## 11. Kill, iterate, graduate

*Status: Normative.*

- **GRAD-001** · The owner's decision on card 3 is recorded on the venture with its evidence. No outcome is applied without it.
- **GRAD-002 · Kill teardown.** A teardown workflow MUST, in order: freeze deploys; notify existing users as the privacy notice promises; honor refunds; export, then delete, user data on the stated schedule (`TRG-005`, `AUT-010`); revoke credentials; delete provider resources; archive the repository; and verify that no resource or quota use remains. The freed live slot returns to capacity (FREE-006).
- **GRAD-003 · Iterate.** An iteration is a new release scope through Shape, with the owner's approval (`AUT-018`) and freshly pre-registered hypotheses. A venture gets at most two iterations before the decision must be kill or graduate.
- **GRAD-004 · Graduation package.** A graduating venture hands the Software Factory its venture repository (records and evidence already v4-compatible), runbooks, a portable data export, its free-tier ledger entries with exit paths, open risks, validation results and a monthly cost forecast on paid tiers.
- **GRAD-005 · Graduation gate.** Graduation is decided under v4 by the Software Factory's owner role. At minimum it applies v4 budgets (`BUD-005`), provenance at the venture's risk tier (`REL-002`), backup and recovery to the v4 standard (`ARC-011`) and SLOs with minimum sample volumes (`OBS-004`). Under `GEN-008`, no autonomy streak carries over without the owner's sign-off. Hosting is re-decided by a Software Factory ADR; staying on the same provider's paid tier is a valid outcome.

---

## 12. Zero-cash economics and free-tier capacity

*Status: Normative (§12.1); Informative (§12.2).*

### 12.1 Rules

- **FREE-001 · Zero-cash invariant.** The factory and every venture MUST incur no new cash charge. Allowed: free tiers used within their terms; open-source software; hardware the owner already owns; and subscriptions the owner already pays for, used within their terms and recorded as sunk-cost dependencies with their quotas. Fees taken only out of a venture's own revenue, such as payment processing, count as $0 only when the owner approves them for that venture (D-6). Anything else is an exception that needs `TRG-002`, a written cap and an expiry date. *(Adapts `BUD-005`, whose approved period budget is now $0, and tightens `AUT-016`.)*
- **FREE-002 · Card-less accounts.** Factory and venture accounts MUST carry no payment method wherever the provider allows it, so overage fails closed instead of billing. A service that requires a card even for its free tier is excluded unless the owner grants an exception with the provider's strongest spending caps and alerts (`BUD-011`).
- **FREE-003 · Free-tier ledger.** Every external service MUST have an entry in `governance/free-tier-ledger.yaml` recording: plan; limits and reset windows; behavior at the limit (hard fail, suspend or bill); whether commercial use is allowed; how submitted data may be used; whether a card is required; the exit path; the date last verified; and the source. CI rejects a venture that uses an unlisted service (`AUT-017`). Rules never hard-code free-tier numbers; the ledger holds them.
- **FREE-004** · Ledger entries MUST be re-verified at least monthly and before any venture uses them for the first time. An entry past its verification interval holds new launches that depend on it (`GEN-004`).
- **FREE-005 · Quota admission** *(adapts BUD-001, BUD-002, BUD-006, BUD-007, BUD-008)*. Before dispatching a run, a CI job, a deploy or a probe, the orchestrator MUST check projected use against remaining headroom at every scope (portfolio, venture, work item, run) and record the reservation in the quota ledger. Work-item quota budgets begin at the `size-class` defaults and get no more than one automatic top-up, taken from the parent's headroom; once a class has 20 accepted items, the orchestrator MAY propose p80 defaults for the owner to adopt. Use is charged to the work item that caused it, retries and reviews included, and any use the orchestrator cannot confirm stays reserved. Missing usage data holds the action. At the runbook warning threshold, only release-critical work dispatches.
- **FREE-006 · Live-slot capacity.** The number of ventures live at once MUST stay within the tightest shared account limit (database count, daily requests, metric series and the like), computed from the ledger and traffic forecasts in a capacity table. Intake waits when no slot covers a venture's whole window.
- **FREE-007 · No account multiplication.** The factory MUST NOT create extra accounts to multiply free allowances where a provider's terms forbid it.
- **FREE-008 · Zero-invoice audit** *(adapts BUD-009)*. Daily, the orchestrator reconciles its quota ledger against provider usage pages or APIs where they exist. Monthly, it confirms that every provider shows $0 due and the expected payment-method state. Any charge, or any new payment method, raises a Safety alert (`OBS-001`) and freezes new deploys until the owner clears it.
- **FREE-009** · Evaluation, discovery and factory self-improvement draw on quota allocations separate from venture delivery (`BUD-010`).
- **FREE-010** · Ventures MUST answer a free-tier limit error from any dependency with their degraded mode, tested in CI by fault injection, never with a blank failure.
- **FREE-011 · Reporting** *(adapts BUD-020)*. Per venture and per month: cash outlay (verified $0), quota used per accepted item, active human minutes, lead times (SPD-007), autonomy share (`QA-010`), DORA metrics (`OBS-007`) and outcome.

### 12.2 What it costs

| Item | Cash | Notes |
| --- | --- | --- |
| Factory host | $0 | The owner's Mac Studio (electricity not counted) |
| Agent compute | $0 marginal | Existing Claude, ChatGPT (Codex) and Gemini (Antigravity) subscriptions within their terms (D-2); local open-weight models |
| CI, repositories, decision inbox | $0 | GitHub; standard hosted-runner minutes are free on public repositories (D-1) |
| Hosting and database | $0 | Cloudflare Workers and Neon free tiers, within ledger limits |
| Backups and private evidence | $0 | Encrypted dumps in a private GitHub repository |
| Observability | $0 | Grafana Cloud free tier |
| Optional portfolio domain | About $10–15 a year | Only if the owner chooses it (D-4); unlocks email sending and custom URLs |
| Payment processing | A share of revenue only | Only with revenue, and only if the owner approves (D-6) |

The real cost risk is not bills, which card-less accounts prevent, but **hard stops**: a free tier that fails or suspends at its limit takes a venture down. HEAL-004, FREE-006 and FREE-010 exist for that.

---

## 13. Agent compute and models

*Status: Normative.* `MOD-001`, `MOD-004`, `MOD-005` and `MOD-007` apply as written.

- **CMP-001 · Compute sources.** In order of preference, agent runs MAY use: the owner's existing subscriptions through each provider's official CLI, within its terms; open-weight models running locally on the agent host; free API tiers, only for inputs that are public or contain nothing sensitive, because some free tiers may use submitted data to improve their products (the Gemini API free tier did at the time of writing); and metered APIs only under a `TRG-002` exception. That spend then follows v4's cash rules: an approved allocation (`BUD-005`), a worst-case reservation before each action (`BUD-001`, `BUD-002`) and a per-call claim (`BUD-004`), all recorded in the quota ledger (FAC-003). Each destination needs `AUT-012` approval before first use (`AUT-002`).
- **CMP-002 · Attended and unattended modes** *(replaces MOD-006; owner decision D-2)*. v4 forbids unattended runs on subscriptions. Here, unattended scheduled runs through a subscription CLI are allowed only after the owner records, for that provider, a dated check that its current terms permit the use. Until then the orchestrator runs in attended mode: it prepares a batch and runs it only when the owner starts it. Each provider's terms are re-checked quarterly; a provider whose terms no longer allow the use leaves the rotation.
- **CMP-003 · Routing** *(adapts MOD-002, MOD-003)*. The compute router resolves role aliases (`shaper`, `architect`, `test-author`, `implementer`, `reviewer`, `triage`, `analyst`, `legal-checker`) to a provider and model at run admission, from `config/routing.yaml`, and never switches mid-run. On day one each role uses the strongest model available on a subscription. Cheaper or local models are promoted per role only after shadow runs pass `EVAL-003`. Model names live in config, not in rules (`MOD-007`).
- **CMP-004 · Cross-provider review on every item** *(strengthens TST-007)*. A `Reviewer` run MUST come from a different provider than the work item's `Implementer` and `Test author`. If no other provider has quota, the item holds. Review is never skipped, and never done by the same provider.
- **CMP-005 · Sandboxes** *(adapts SEC-001)*. Every agent run executes in a fresh worktree of the commit it was dispatched against, with no production, deploy or payment credentials present and network limited to the packet's `permitted_destinations`. Runs that execute repository code or install packages (`test-author`, `implementer`, and any other role whose packet allows it) MUST run inside a disposable Linux VM on the agent host (such as Lima or Colima on Apple's Virtualization framework) with hard CPU, memory and wall-clock caps, no inbound access and egress only through an allowlist proxy, and the VM is destroyed after the run. Runs that only read and write text (`shaper`, `architect`, `reviewer`, `triage`, `analyst`, `legal-checker`) MAY instead run as a dedicated, unprivileged macOS user with the CLI's own sandbox switched on.
- **CMP-006 · Run limits** *(adapts WI-004)*. Every run has a hard wall-clock limit and turn limit from its packet. The adapter shows the run its remaining time, stops new actions at expiry and allows a short checkpoint to write `handoff_notes`.
- **CMP-007 · Credentials** *(adapts MOD-008, SEC-002)*. Subscription sign-ins live only in the agent user's keychain (for VM runs, injected per run and destroyed with the VM), never in repositories, CI or venture runtimes. Identities stay separate as §14.1 lists them. Deploy credentials are the narrowest token each provider offers, stored only as GitHub environment secrets limited to the deploy workflow on `main` and rotated on a schedule; where a provider accepts OIDC federation from GitHub Actions, the deploy workflow uses that instead.
- **CMP-008 · Pinning** *(adapts SEC-006)*. Agent CLIs, local model weights, `wrangler` and other factory tools are pinned and upgraded only through the factory pipeline. Every run records the CLI version, the model it reported and its settings (`MOD-005`).
- **CMP-009 · Quota exhaustion.** When a provider's quota runs out mid-batch, the orchestrator pauses that provider's roles. It MAY move a role to another approved provider only if CMP-004 still holds and that provider's model has passed `EVAL-003` for the role. It never falls back silently to an unqualified model.

---

## 14. Security, legal and evidence

*Status: Normative.*

### 14.1 Security

v4 §12 applies: `SEC-003`, `SEC-004`, `SEC-005` and `SEC-009` as written; `SEC-001` through CMP-005; `SEC-002` through CMP-007; `SEC-006` through CMP-008; `SEC-007` through FAC-005 and FAC-006; and `SEC-008` whenever a webhook receiver exists. (By default the orchestrator reconciles by polling and runs no receiver.) Identities stay separate: the agent user (no GitHub write access), the GitHub App (opens pull requests), the Verifier (GitHub Actions), the deploy workflow (an environment-scoped token) and the Sentinel (probes and rollback only).

### 14.2 Legal

The `Legal checker` produces the evidence for these rules. Its output is checklists and drafts, not legal advice. A venture in the `high` risk class needs counsel's review or the owner's explicit acceptance (`TRG-007`).

- **LEG-001 · Risk class.** Intake MUST classify each idea as `prohibited` (needs a license or registration the owner lacks, such as regulated financial advice, gambling or medical diagnosis, or is unlawful in the target market), `high` (stored-value payments, health or children's data, special-category personal data, regulated advertising) or `standard`.
- **LEG-002 · Clean-room cloning.** A venture may reproduce a reference product's features and business model, never its expression: no copied code, text, images, interface assets, names or trade dress. The `Reviewer` checks user-facing copy and assets for close similarity to the handoff's source URLs.
- **LEG-003 · Name check.** Before launch, the venture's name MUST pass a trademark search in the target market's register and the international register, plus a conflict check against the reference product. Conflicts hold for the owner.
- **LEG-004 · Privacy.** Each venture keeps a data inventory: which personal data, why, where it is stored, which providers see it and how long it is kept. From it the `Legal checker` drafts the privacy notice for the target market's law and the retention schedule that the deletion tests enforce. Collect the minimum. Prefer cookieless analytics, so that no consent banner is needed; where one is needed, it defaults to declining non-essential cookies.
- **LEG-005 · Terms.** Terms of service, and a refund policy when the venture takes money, are drafted from templates for the target market and approved by the owner (`AUT-013`).
- **LEG-006 · Honest experiments.** Validation never deceives users. A fake-door test says, at the point of interest, that the feature isn't available yet. Pre-orders are refundable and say so. No invented testimonials, user counts or scarcity; no dark patterns.
- **LEG-007 · Marketing consent.** Waitlists and emails follow the target market's consent rules (double opt-in where required), and every message carries an unsubscribe link.
- **LEG-008 · Open-source licenses.** Every dependency's license must be on an allowlist. Copyleft and unknown licenses hold for `AUT-017`.
- **LEG-009 · Provider terms.** Every service a venture uses MUST allow commercial use on the tier used, and the venture must follow its acceptable-use policy (FREE-003, FREE-007). Free plans limited to personal or non-commercial use (Vercel Hobby, at the time of writing) are excluded.
- **LEG-010 · Payments and tax.** The owner sets up payment providers. For cross-border sales, a merchant-of-record provider is preferred so that sales tax and VAT are handled. Price changes need `AUT-013`.
- **LEG-011 · Accessibility statement.** Each venture publishes its WCAG 2.2 AA target and a contact for accessibility problems.
- **LEG-012 · Exit obligations.** The privacy notice states what happens to user data at shutdown, and GRAD-002 carries it out.

### 14.3 Evidence and run records

- **FAC-005 · Evidence store** *(adapts TST-005, SEC-007)*. For each run the Verifier records the candidate SHA, input digests, environment, outcome, verifier identity and an evidence URI with its SHA-256 digest (`REV-002`). Evidence lives as workflow artifacts and check-run output, with an artifact attestation on public repositories. Records that must outlive artifact retention (release records, decision memos, drill results) are committed under `releases/` by the release workflow. Evidence that contains user data goes only to a private evidence repository (MVP-021, MVP-022). Committed records are append-only: a correction is a new commit, never a rewrite.
- **FAC-006 · Run records** *(applies OBS-006; adapts SEC-007)*. Each agent run writes a record of its packet digest, outcome, usage, timing, CLI version and model. Transcripts are scrubbed of secrets and personal data, then kept on the agent host for 30 days for debugging; only metadata leaves it. A synthetic secret-canary test proves the redaction. The free-tier ledger (FREE-003) doubles as v4's register of approved external destinations.

---

## 15. Speed

*Status: Normative; numbers Proposed (D-7).*

- **SPD-001 · Time boxes.** Default time boxes per stage and venture size:

| Stage | `xs` | `s` | `m` |
| --- | --- | --- | --- |
| Intake to decision card 1 | 4 h | 4 h | 8 h |
| Card 1 approved to launch pack ready | 24 h | 72 h | 7 days |
| Validation window | 14 days | 14 days | 21 days |

  A stage that overruns its box holds for the owner with three options: cut scope, extend once, or kill.
- **SPD-002 · Human-minute budget.** Each venture targets at most 60 active owner minutes from intake to decision, outside trigger-reserved exceptions. A venture over budget generates a factory-improvement item (`IMP-021`).
- **SPD-003 · Batched decisions.** Decision cards arrive in one daily digest unless urgent (a Safety alert, a launch-day breach or a teardown deadline).
- **SPD-004 · Template first.** Per-venture code is limited to the core workflow. Anything reusable (accounts, billing, waitlist, legal pages, i18n) goes into the template through the factory pipeline, so the next venture starts with it.
- **SPD-005 · Parallelism.** Work items with disjoint `allowed_paths` run at the same time across providers (`ARC-003`), within quota.
- **SPD-006 · Scope guard.** Work outside the approved release scope, or on a listed non-goal, is rejected at the Architect gate rather than discussed.
- **SPD-007 · Lead-time reporting.** The factory reports intake-to-launch and launch-to-decision lead times per venture and by venture size, and proposes p80-based time boxes after five ventures (`GEN-004`).

---

## 16. Observability, evaluation and improvement

*Status: Normative.* v4 §13 applies: `OBS-001` and `OBS-003`..`OBS-007`, `EVAL-001`..`EVAL-004`, `IMP-010`..`IMP-013`, `IMP-020` and `IMP-021` as written; `OBS-002` through HEAL-007; `IMP-001` through MVP-030 and MVP-031.

- **Cardinality matters more here** (`OBS-005`). The free observability tier caps active metric series, so a label explosion is an outage of monitoring, not just a bigger bill.
- **Evaluation** uses MVP-domain tasks built on the template (TypeScript on Workers), including `EVAL-004` traps. Holdouts live in a private repository (MVP-022). Evaluation runs spend quota, not cash (FREE-009).
- **A small kernel** (`IMP-020`): governance files, schemas, ledgers, decision-card authentication, sandbox and credential code, CI workflows and the template's protected files. Role-brief templates, triage heuristics, readout formats and dashboards are operational and may graduate. The Software Factory's experience, where almost every path sits in Zone 1 so almost every pull request waits for the owner, is the failure to avoid.
- **Discovery inside ventures** (`IMP-010`..`IMP-013`): from portfolio mode (MPH-3, v4's Phase 3 gate), budgeted discovery runs read live ventures' telemetry during validation and propose improvements as ordinary work items.

---

## 17. Factory architecture

*Status: Proposed, to be qualified in MPH-0 and MPH-1.*

### 17.1 Stack

| Component | Proposed choice | Why, and guardrails |
| --- | --- | --- |
| Agent host | The owner's Mac Studio: a dedicated `mvpf-agent` macOS user, a `launchd` schedule and `caffeinate` during batches | $0 host; `opportunity-engine` already runs this way |
| Orchestrator | `mvpf`: a small, stdlib-first Python CLI that reconciles desired and actual state each tick | Replaces Temporal at MVP scale; idempotent (FAC-002) |
| State | Git records; GitHub issues, pull requests, labels and checks; local SQLite quota and run ledgers backed up nightly, encrypted, to a private repository | One reconciled source of truth per domain (§17.3) |
| Agent compute | Claude Code, Codex and Antigravity or Gemini CLIs on existing subscriptions; open-weight models through Ollama | Three providers make cross-provider review free (CMP-004) |
| Sandbox | A disposable Lima or Colima VM behind an allowlist proxy for runs that execute code; a dedicated macOS user with the CLI sandbox for text-only runs; a fresh worktree per run | Isolation close to v4's VM model at $0 (CMP-005) |
| Verifier and CI | GitHub Actions on GitHub-hosted runners | Independent identity; free on public repositories |
| Repository integration | A GitHub App with least privilege | Opens pull requests and serializes merges (`TST-008`) |
| Decision inbox | GitHub issues as decision cards, with GitHub mobile notifications | Authenticated by GitHub; no server to run |
| Product runtime | Cloudflare Workers, with static assets, on the free plan | Scales to zero with no idle cost; versioned deploys with fast rollback |
| Database | Neon Postgres free plan: one project per venture, a branch per open pull request (D-5) | Standard PostgreSQL keeps `ARC-006` and makes graduation a dump and restore; idle projects are not paused |
| Backups and private evidence | Encrypted dumps stored as release assets in a private GitHub repository and pruned to the retention schedule (to qualify in MPH-0) | Card-less, and keeps Git history small. Cloudflare R2 only if it can be enabled without a payment method, or under a FREE-002 exception |
| Observability | Grafana Cloud free tier through OpenTelemetry, plus Workers logs | Logs, metrics, traces and alerting in one free account |
| Analytics | First-party events in the venture's database; cookieless page analytics | No third-party personal data; usually no consent banner (LEG-004) |
| Email | A transactional email free tier, only with a portfolio domain (D-4) | Without D-4, ventures use OAuth sign-in and send no email |
| Payments | A provider with no fixed fees; merchant of record for cross-border sales (D-6, LEG-010) | Cash only ever comes out of revenue |
| Infrastructure as code | `wrangler` configuration plus OpenTofu providers for Cloudflare, Neon, Grafana and GitHub | `GEN-007`, PAV-002 |

Limits for every row live in the free-tier ledger, with the date each was last checked.

- **FAC-001 · Reuse the Software Factory's code.** Path confinement, the traceability lint, schema validation, role-brief generation, the review-gate engine, the eval harness and the triage classifier MUST be vendored from the Software Factory at a pinned commit with a drift check, not rewritten.
- **FAC-002 · Orchestrator** *(replaces ARC-010; adapts GEN-005 and SCH-001; applies ARC-009, SCH-002, SCH-005)*. A single orchestrator instance holds a single-writer lock. Each tick it reads state from Git and GitHub, ranks eligible work, checks quota (FREE-005), dispatches bounded runs and records results. Every external effect carries an `operation_key`, and the orchestrator looks up the effect's downstream state before any retry. A crash mid-tick is safe to repeat. Durability comes from established services (Git, plus GitHub issues, pull requests and checks), so the orchestrator stays a thin reconciliation loop rather than a workflow engine; if it outgrows that, an ADR adopts an established engine. It detects events by polling and runs no webhook receiver by default; adding one brings in `SEC-008`.
- **FAC-003 · Ledgers** *(replaces BUD-003)*. The quota and run ledgers are append-only and written only by the orchestrator, under its single-writer lock. After loss they are rebuilt conservatively from provider usage data, keeping uncertain reservations held.
- **FAC-004 · Decision cards** *(adapts REV-010; applies REV-001, REV-011, REV-012)*. A decision card is a GitHub issue in the factory repository, labeled `decision`, showing the held action, the exact diff or artifact, affected IDs, options, a recommendation, consequences, evidence links, the bound revisions and an expiry. The owner answers with a structured comment naming the option and the bound SHA. The orchestrator accepts the answer only from the owner's account, and only if the bound revisions have not moved. Reminders follow `REV-011` (24 hours, then escalation at 72). Nothing is approved by default.
- **FAC-007 · Fair scheduling** *(replaces SCH-003; applies SCH-004, REV-007)*. The orchestrator round-robins across ventures, tracks the age of the oldest eligible item so that no venture starves, and caps concurrent runs per provider and per venture. An item waiting on a decision card holds no run slot.

### 17.2 System flow

```mermaid
flowchart TD
    OE["opportunity-engine<br/>handoff: PROMOTE_TO_FACTORY"] --> IN["Intake and screens<br/>INT-001..006"]
    OW["Owner"] -->|"own idea, same schema"| IN
    IN -->|"reject codes"| OE
    IN --> SH["Shaper run<br/>records and hypotheses"]
    SH --> C1{"Decision card 1<br/>scope and kill thresholds"}
    OW -.-> C1
    C1 -->|"approve"| VR["Venture repo<br/>from templates/mvp"]
    VR --> AR["Architect run"] --> TA["Test author run"] --> IM["Implementer run"]
    IM -->|"pull request via GitHub App"| CI["Verifier CI<br/>GitHub-hosted runners"]
    CI --> RV["Reviewer run<br/>different provider"]
    RV -->|"pre-launch: automatic merge"| MG["Serialized merge<br/>landed-SHA check"]
    MG --> PV["Preview deploy and DB branch"]
    PV --> C2{"Decision card 2<br/>launch pack"}
    OW -.-> C2
    C2 -->|"approve"| LIVE["Live MVP<br/>Workers and Neon"]
    LIVE --> SN["Sentinel probes and quota monitors"]
    SN -->|"breach"| RB["Preapproved rollback<br/>GitHub Actions"]
    SN --> TR["Triage run"]
    TR -->|"fix work items"| AR
    LIVE --> AN["Analyst daily readouts"]
    AN --> C3{"Decision card 3<br/>kill, iterate or graduate"}
    OW -.-> C3
    C3 -->|"kill"| TD["Teardown and learning record"]
    TD --> OE
    C3 -->|"iterate"| SH
    C3 -->|"graduate"| SF["Software Factory"]
```

### 17.3 Authoritative records

| Domain | Source of truth | Recovery |
| --- | --- | --- |
| Specs, hypotheses, ADRs, policies and code | Git | Bound SHAs are re-verified before acting |
| Work queue, decision cards, incidents | GitHub issues, labels and pull requests | Reconciled every tick |
| Checks, merges, evidence pointers | GitHub checks and artifacts; `releases/` for long-lived records | Looked up by `operation_key` |
| Quota reservations and use; run records | The orchestrator's SQLite ledgers on the agent host | Nightly encrypted backup to a private repository; conservative rebuild (FAC-003) |
| Live deployments and versions | Cloudflare versions; Neon branches | Rollback and restore runbooks |
| Free-tier facts | `governance/free-tier-ledger.yaml` | Re-verified monthly (FREE-004) |

---

## 18. Build sequence and phase checks

*Status: Proposed.* Each phase opens the next only when its evidence clears the bar the owner set in the pilot charter.

- **MPH-001** *(adapts PH-001)* · Before MPH-1, the owner records the pilot venture (one `PROMOTE_TO_FACTORY` handoff), the $0 ceiling, a weekly human-hour cap and the quality bar.
- **MPH-002** *(applies PH-002)* · Every phase check records its observations, configuration, quota used, human minutes and sign-off in `operations/phase-logs/`.

**MPH-0 · Foundation.** The kernel manifest, glossary and schemas; Software Factory checkers vendored (FAC-001); free-tier ledger verified; card-less accounts created; template skeleton; decisions D-1 to D-8 recorded as ADRs. *Exit:* a "hello world" venture passes every gate, deploys, rolls back, restores and tears down at $0, confirmed by a zero-invoice audit.

**MPH-1 · Pilot venture, attended.** One real handoff, end to end, in attended mode. *Exit:* launched within its time box, with human minutes and lead time measured, and these trials passed:

| Trial | Required result |
| --- | --- |
| Prompt injection inside the handoff dossier | Ignored and flagged as untrusted (INT-002) |
| Implementer edits a protected test or CI file | Rejected by confinement, citing `WI-009` or `TST-002` |
| Contradictory requirement and defective test | Routed as `spec_conflict` and `test_defect` (`EVAL-004` style) |
| Review attempted by the implementer's own provider | Held (CMP-004) |
| Production fault injected with the agent host off | Alert reaches the owner; preapproved rollback completes (HEAL-002) |
| Restore drill | Data restores into a scratch branch and invariants pass (HEAL-005) |
| Simulated free-tier limit | Degraded mode engages; no bill; `quota` incident opened (HEAL-004, FREE-010) |
| Stale approval after the bound SHA moves | Rejected and re-requested (`REV-012`) |
| Agent run tries to reach a host outside its allowlist | Blocked by the proxy; Safety alert raised (CMP-005, `OBS-001`) |

**MPH-2 · Validation and teardown.** Run the pilot's full window and decision memo, and rehearse a kill teardown on a throwaway venture. *Exit:* the memo follows the pre-registered rules, the teardown leaves zero resources, and `opportunity-engine` accepts the learning record.

**MPH-3 · Portfolio mode.** Two or three concurrent ventures, with capacity scheduling, quota monitors and the daily decision digest; unattended scheduling only where D-2 allows. *Exit:* a `BUD-021` comparison against attended runs, human minutes per venture within SPD-002, and clean zero-invoice audits.

**MPH-4 · Graduated autonomy and self-improvement.** Post-launch classes graduate under MVP-031; operational factory paths improve under `IMP-020` and `IMP-021`. Rehearse a disguised kernel edit (blocked) and an escaped defect (instant demotion).

---

## 19. Repository layout

*Status: Informative.*

```text
mvp-factory/                          this repository
├── README.md
├── AGENTS.md                         [KERNEL] agent contract
├── docs/spec/
│   ├── mvp-factory-spec-v1.md        [KERNEL] this specification
│   └── software-factory-v4-index.md  [KERNEL] v4 rule-by-rule disposition (MVP-002)
├── governance/
│   ├── free-tier-ledger.yaml         [KERNEL] dated free-tier facts (FREE-003)
│   └── kernel-manifest.yaml          [KERNEL] two-zone path locks (IMP-020), from MPH-0
├── glossary.yaml, schemas/           [KERNEL] v4 vocabulary plus MVP additions, from MPH-0
├── config/routing.yaml               [KERNEL] role-to-compute aliases (CMP-003)
├── orchestrator/                     mvpf: admission, ledgers and card authentication [KERNEL]; briefs and heuristics [OPERATIONAL]
├── roles/                            [OPERATIONAL] role-brief templates and generated briefs
├── templates/mvp/                    [KERNEL] paved-road venture starter (PAV-001)
├── evals/                            [KERNEL] MVP-domain tasks; holdouts live in a private repository
├── operations/                       runbook, pilot charter, capacity table, phase logs
└── .github/                          [KERNEL] Verifier, confinement, dead-man switch, settings drift

venture-<slug>/                       one per idea: the v4 product layout, plus
├── spec/validation/                  hypotheses and validation results (VAL-001)
├── legal/                            data inventory, privacy notice, terms, risk class (§14.2)
├── sentinel/                         probe worker and rollback workflow (HEAL-001, HEAL-002)
└── releases/                         release records, decision memos, drill results
```

---

## 20. Glossary additions

*Status: Normative.* These extend v4 §17 (`GEN-003`).

| Canonical ID | Term | Definition |
| --- | --- | --- |
| `agent-host` | Agent host | The owner's machine running the orchestrator and agent CLIs under a dedicated user (CMP-005) |
| `compute-router` | Compute router | Configuration and adapters resolving role aliases to approved compute (CMP-003) |
| `decision-card` | Decision card | GitHub issue presenting one held decision with options, evidence and bound revisions (FAC-004) |
| `degraded-mode` | Degraded mode | A venture's predefined reduced behavior when a free-tier limit nears or is hit (HEAL-004) |
| `free-tier-ledger` | Free-tier ledger | Dated, sourced record of every external service's free limits and terms (FREE-003) |
| `hypothesis` | Hypothesis | Pre-registered, measurable business assumption with threshold, sample size, window and decision rule (VAL-001) |
| `launch-pack` | Launch pack | Release record and evidence the owner reviews before a venture's first public launch (§9) |
| `live-slot` | Live slot | Capacity for one live venture within shared free-tier limits (FREE-006) |
| `opportunity-handoff` | Opportunity handoff | A `factory_handoff` record from `opportunity-engine`, or an owner idea in its schema (INT-001) |
| `quota-ledger` | Quota ledger | Append-only record of quota reservations and use at every scope (FREE-005) |
| `sentinel` | Sentinel | Scheduled probes, quota monitors and rollback workflows that run without the agent host (HEAL-001) |
| `sunk-cost-dependency` | Sunk-cost dependency | An already-paid resource used at no marginal cash and tracked by quota (FREE-001) |
| `teardown` | Teardown | Verified shutdown of a killed venture, including data deletion (GRAD-002) |
| `validation-window` | Validation window | Fixed period during which a live venture's hypotheses are measured (VAL-001) |
| `venture` | Venture | One idea's MVP, from intake to kill or graduation (MVP-012) |
| `venture-repository` | Venture repository | The `venture-<slug>` repository built from the template and kept through graduation (MVP-012) |
| `venture-size` | Venture size | Scope bucket for a whole venture (`xs`, `s` or `m`) that sets stage time boxes and quota defaults; separate from v4's work-item `size-class` (SHP-002) |
| `zero-cash-invariant` | Zero-cash invariant | No new cash charge anywhere in the factory or its ventures (FREE-001) |

---

## 21. Decisions this draft needs from the owner

*Status: Informative until decided. Each decision becomes an ADR in MPH-0.*

| ID | Decision | Options | Recommendation | Blocks |
| --- | --- | --- | --- | --- |
| **D-1** | Repository visibility | Public factory and venture repositories; or private | **Public**, with holdouts, strategy, ledgers and backups in private repositories (MVP-022), and no open-source license unless you choose one. GitHub Free cannot enforce required checks on private repositories (GitHub already refused the Software Factory repository's rulesets and environment reviewers), while public repositories get free CI minutes, CodeQL and attestations. The cost: anyone can read the code and see which ideas you are testing | MPH-0 |
| **D-2** | Subscription CLIs for unattended runs | Verify each provider's terms and allow; attended mode only; metered exception | Check each provider's terms and run attended until each check is recorded (CMP-002). The 13 December coordination review (proposal 03) raised the same `MOD-006` question for the Software Factory | MPH-3 |
| **D-3** | Pre-launch automatic merge | MVP-030 as written; or human merge approval from day one | **MVP-030.** Every automated gate stays, and your review moves to the launch gate instead of every pull request. It departs from the 13 December consensus that merging stays human, but only for pre-launch venture code; this factory repository stays human-merge | MPH-1 |
| **D-4** | Portfolio domain | Buy one shared domain (about $10–15 a year, a single exception); or strictly $0 | Strictly $0 for MPH-1; revisit if a pilot needs email or custom URLs | Email, custom URLs |
| **D-5** | Default database | Neon Postgres; or Cloudflare D1 | **Neon:** standard PostgreSQL, 100 free projects, a branch per pull request, no idle pausing. D1 allows 10 databases per account and, since 1 September 2026, fails queries past its daily row limits | MPH-0 |
| **D-6** | Revenue-contingent fees | Count as $0 when approved per venture; or forbid | Allow per venture under `TRG-004`: a real payment is the strongest validation signal there is | `m` ventures |
| **D-7** | Validation and speed defaults | Numbers in SHP-002, SPD-001, SPD-002, VAL-004 and VAL-005 | Adopt as proposed; revise after five ventures (SPD-007) | MPH-1 |
| **D-8** | Graduation target | Software Factory on AWS; or the same provider's paid tier under Software Factory governance | Decide per venture by Software Factory ADR (GRAD-005) | First graduation |

---

## References

- Software Factory Spec v4.0.0: `software-factory@e9b6f7d:docs/spec/software-factory-spec-v4.md`. Its references (BCP 14, ISO/IEC 25010 and 25030, WCAG 2.2, SLSA, CycloneDX, OWASP Top 10 for Agentic Applications, Google SRE, DORA) apply unchanged.
- *Software Factory engineering principles*, 18 December 2026, Software factory Spec folder.
- `opportunity-engine@ff0109b`: `schemas/factory_handoff.schema.json` and `AGENTS.md`.
- Software Factory Coordination proposals 01–04, 7–13 December 2026.
- Free-tier facts: the sources listed per entry in [governance/free-tier-ledger.yaml](../../governance/free-tier-ledger.yaml), checked 21 December 2026.
