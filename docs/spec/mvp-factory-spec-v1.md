# MVP Factory Specification (v1, draft)

**23 December 2026, revision 7 (review round 1, then the owner's decisions on the database, code reuse, accepting ideas from any source and keeping proven ventures live) · Owner: @michaelklics · Status: Draft for owner review**
*Derived from Software Factory Spec v4.0.0, pinned at `software-factory@e9b6f7d:docs/spec/software-factory-spec-v4.md` (identical to `10 - Software Factory Spec v4.md` in the Software factory Spec folder). Input: an idea brief from any source (§2). Downstream: a venture that passes validation can stay live here, and graduates to the Software Factory when it needs to move. Review history: [review round 1](../reviews/2026-12-22-review-round-1.md).*

The MVP factory turns a business idea into a live, rigorously verified minimum viable product, runs it for a fixed validation window, and recommends whether to kill, iterate, keep or graduate it. It does this for **zero marginal cash** and as fast as its evidence gates allow. The owner supplies ideas and makes a short list of decisions. Agents do the rest: shaping, building, verifying, launching, operating, repairing, measuring and tearing down.

It holds the Software Factory's quality bar: each requirement can be tested, someone other than the author checks each change, and each release can be rolled back. What changes is the machinery underneath (orchestration, compute, hosting, observability and budgets), which is rebuilt on free tiers, open-source tools, the owner's own hardware and subscriptions the owner already pays for.

**Quick navigation** · [Relation to v4](#0-how-this-spec-relates-to-the-software-factory) · [Inheritance](#1-scope-conventions-and-inheritance) · [Lifecycle](#11-venture-lifecycle) · [Quality profile](#4-quality-attributes-mvp-default-profile) · [Triggers & autonomy](#6-roles-review-contract-and-delegated-authority) · [Self-healing](#9-launch-operation-and-self-healing) · [Validation](#10-validation-and-decision) · [Zero cash](#12-zero-cash-economics-and-free-tier-capacity) · [Compute](#13-agent-compute-and-models) · [Legal](#142-legal) · [Architecture](#17-factory-architecture) · [Phases](#18-build-sequence-and-phase-checks) · [Owner decisions](#21-decisions-this-draft-needs-from-the-owner)

---

## 0. How this spec relates to the Software Factory

*Status: Informative.*

| | Software Factory v4 | MVP Factory v1 |
| --- | --- | --- |
| Purpose | Build and operate products the owner has decided to build | Find out, cheaply and fast, whether an idea deserves the Software Factory |
| Input | The owner's product vision | An idea brief from any source: the owner, a research tool or a spec someone has already written (§2) |
| Output | An operated, continuously improved product | A live MVP and a verdict: kill, iterate, keep or graduate |
| Quality bar | 14 engineering principles, ISO/IEC 25010 attributes, `AUT` triggers | The same, inherited rule by rule (§1), apart from two stated security gaps (D-10) |
| Cash | Bounded: about $95–$326 a month in unattended mode (v4 §10.2) | $0 marginal, enforced (§12) |
| Factory machinery | Temporal, PostgreSQL ledger, LiteLLM gateway, AWS zero-NAT sandboxes, Langfuse, S3 | A reconciling orchestrator on the owner's Mac, a quota ledger, subscription CLIs and local models, GitHub, free tiers (§17) |
| Product hosting | AWS Lambda and Aurora Serverless v2 | Cloudflare Workers and Neon Postgres free tiers (proposed, §17) |
| Product lifetime | Open-ended | One validation window (14 days by default) and at most two iterations; a proven venture may then stay live here until it needs to move (GRAD-006) |

The *Software Factory engineering principles* report (18 December 2026) summarizes v4's product-level rules and adds none of its own. That makes it a useful map for this spec: **everything the report keeps is the rigor bar inherited here unchanged; everything it leaves out (agent sandboxes, model routing, the spend ledger, the AWS layout) is machinery this spec rebuilds from $0 parts, keeping each v4 rule's target (MVP-002).** Two protections come out weaker than v4's, and the owner decides whether to accept them (D-10): each agent run holds a working subscription sign-in while it lasts, and no free private store can refuse to delete evidence.

The rule-by-rule disposition is in [software-factory-v4-index.md](software-factory-v4-index.md). Of v4's 143 rules, 105 apply as written (read with the term substitutions in MVP-006), 32 keep their target but meet it with a $0 mechanism, 4 are replaced because this factory has no such machinery, 2 apply only when their condition arises, and none are dropped.

---

## 1. Scope, conventions and inheritance

*Status: Normative.*

Sections 1–16, the FAC rules in §17 and Section 20 (glossary additions) are binding upon adoption. The stack, system flow and records tables in §17 and the build phases in §18 are proposed and get qualified in MPH-0 and MPH-1; the MPH rules become binding when the owner opens MPH-0. Section 19 shows the repository layout, and Section 21 lists the owner decisions this draft is waiting on. Status labels (Normative, Decided, Proposed, Informative) mean what they mean in v4 §1.

- **MVP-001 · Conventions** *(adapts GEN-002)*. Authors and implementers MUST follow v4's conventions: BCP 14 keywords (`GEN-001`), permanent rule IDs with named actors (`GEN-002`), and a versioned glossary and schemas (`GEN-003`). This spec's glossary extends v4 §17 (§20) and never redefines a v4 term. Every numbered rule is normative: a rule that states a requirement without a keyword reads as MUST, and a rule that names no actor binds its family's default actor below, who either carries it out or checks that the component it names does. From MPH-0, a spec lint flags numbered rules that lack a keyword or an actor, and maintainers fix them in the next revision.

| Rule family | Default actor |
| --- | --- |
| `MVP`, `INT`, `FREE`, `SPD`, `FAC` | Orchestrator |
| `SHP` | Shaper |
| `PAV` | Architect |
| `VAL` | Analyst |
| `CMP` | Compute router |
| `HEAL` | Sentinel, with Triage for incidents |
| `LEG` | Legal checker |
| `GRAD`, `TRG`, `MPH` | The owner |

- **MVP-002 · Inheritance.** Every v4 rule applies to the MVP factory and to every venture it builds, with the disposition recorded in the index:
  - `keep`: binding as written, read with the term substitutions in MVP-006;
  - `adapt`: same target, met by the cited MVP rule. Where that rule's mechanism leaves a security or evidence risk that v4 would close, the index note starts with **Gap**, and the owner decides whether to accept it (D-10). Any other difference is stated in the note;
  - `replace`: the v4 machinery does not exist here, and the cited MVP rule covers the same risk;
  - `conditional`: binding only when its stated condition arises.

  Factory CI MUST fail if any v4 rule ID is missing from the index or appears twice, or if any MVP rule it cites does not exist. A changed index row MUST also be checked against the pinned v4 text by someone other than its author, because an ID check cannot see a summary that drops a condition. When the Software Factory adopts a new spec version, maintainers MUST re-run the index before ventures adopt it (`GEN-008`).
- **MVP-003** · New rules use only the families below, never a v4 prefix, so the two specs cannot collide: `MVP` scope, lifecycle and repository posture · `INT` intake · `SHP` shaping · `PAV` paved road · `VAL` validation · `GRAD` kill, iterate, keep and graduate · `FREE` zero cash and free-tier capacity · `CMP` agent compute · `HEAL` self-healing operations · `LEG` legal · `SPD` speed · `TRG` MVP delegation triggers · `FAC` factory machinery · `MPH` build phases. Records cite the rule ID and the spec it comes from (`MVP v1.0.0` or `SF v4.0.0`).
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

- **MVP-010** · Every venture moves through these stages in order, within the time boxes in SPD-001. Build runs v4 stages 2–4 (Architect, Implement, Verify) unchanged, so `STG-001`..`STG-004` apply inside it.

| Stage | Unit of work | Output | Gate and who decides |
| --- | --- | --- | --- |
| **1. Intake** | Idea brief | Accepted intake record, or a structured rejection | Automated screens (INT-004) |
| **2. Shape** (v4 Specify) | Accepted intake | Vision, capabilities, requirements, criteria, hypotheses, MVP release scope, quality profile | **Decision card 1:** owner approves scope and pre-registered kill thresholds (SHP-006) |
| **3. Build** (v4 Architect, Implement, Verify) | Release scope, then work items | Merged, verified code and evidence | Automated gates, then the owner's merge approval until a class earns automatic merge (MVP-030, MVP-031) |
| **4. Launch** (v4 Release) | Release candidate | Launch pack, live deployment, sentinel probes | **Decision card 2:** owner approves first public launch (`TRG-001`) |
| **5. Validate** (v4 Operate) | Live MVP | Daily readouts, repaired incidents, experiments | Automated; triggers as they fire |
| **6. Decide** | Validation window | Decision memo: kill, iterate, keep or graduate | **Decision card 3:** owner decides (GRAD-001) |

- **MVP-011** · When validation evidence contradicts an approved requirement or hypothesis, Triage MUST route it to Shape rather than patch around it (`STG-001`).
- **MVP-012** · Each idea gets one venture repository, `venture-<slug>`, created from the qualified template and used until teardown or graduation, so the Software Factory inherits its history, records and evidence. A venture has no runtime or credential dependency on the factory (`ARC-007`), and shares the portfolio's provider accounts only under the sharing ADR (PAV-008).

### 1.2 Repository posture

- **MVP-020 · Enforced repositories** *(adapts TST-008)*. Repository visibility follows owner decision D-1: the owner chose public repositories on 22 December 2026, as [ADR-0003](../decisions/ADR-0003-public-repositories.md) records. Enforcement MUST be real: the factory and every venture run only from repositories where GitHub itself does three things on `main`. First, it requires the Verifier's checks, accepted only from the scoring job's own app (§8), on an up-to-date branch, and the merge approval that MVP-030 and MVP-031 set, which lapses when the pull request's diff changes. Second, it keeps the history linear and blocks force-pushes (`TST-008`). Third, it limits deploy secrets to an environment that only workflows on `main` can use. GitHub Free provides these controls on public repositories only. Nothing that merges or deploys may run from a GitHub Free private repository, and a venture that has to be private holds until a $0 setup passes the same tests, including rollback with the agent host off.
- **MVP-021 · Public-repository hygiene.** Agents, workflows and people acting for the factory MUST NOT commit, log, attach to a pull request or upload as a workflow artifact, in a public repository, anything that contains secrets, personal data, non-public partner data, raw production logs, threat models or unfixed vulnerability details. The one exception is a scan report encrypted to the agent host's key, which a job may upload as an artifact that expires within seven days (§8). Every public output path (commits, pull-request text, check output, artifacts and release assets) passes a publication filter that blocks those classes, and MPH-0 tests each path with synthetic sensitive content. Material in those classes goes to the private store (MVP-022), and the public record keeps only its digest. Public repositories have issues and discussions turned off (incidents and decision cards live in the private inbox), and the orchestrator and `Triage` act only on events from the owner, the GitHub App, the dependency updater that the repository configures (HEAL-006) and the factory's own workflows. Workflows triggered from forks need approval, and `pull_request_target` is allowed only for base-branch policy workflows that never check out fork code.
- **MVP-022 · Private store.** Material that must stay private whatever D-1 decides lives in private repositories: the decision inbox (FAC-004), evaluation holdouts (`EVAL-001`), idea briefs, outcome records and the owner's exclusion list (§2), ledger and database backups (HEAL-005, which keeps the ones holding personal data on the owner's hardware for now), each venture's threat model and data inventory (§9) and sensitive evidence (FAC-005). GitHub Free enforces no branch rules there, so each private repository is written only by the identities its runbook entry names, holds nothing that deploys, and is mirrored to the agent host, with an offline copy at the interval the runbook sets. A daily check confirms that expected backups and evidence still exist with their digests; a missing or changed object raises a Safety alert (`OBS-001`). No $0 store here can refuse deletion, which is a gap against `SEC-007` that the owner decides whether to accept (D-10). A venture class that needs delete-proof retention, such as a regulated product, holds.

---

## 2. Intake

*Status: Normative.*

- **INT-001 · Idea briefs.** The factory accepts an idea from any source in one format of its own, the idea brief, validated against the brief schema in this repository. Nothing in intake may depend on a particular source, its repository or its file format; a source that uses another format converts its ideas before sending them. The orchestrator MUST accept a brief only from the owner (INT-006) or from a source the owner has approved in `governance/idea-sources.yaml`, which records how that source proves who it is. Each accepted brief is stored in the private inbox repository with its source and digest, and anything else is rejected with a reason code. A brief carries:

  | Field | Holds | If missing |
  | --- | --- | --- |
  | `source`, `source_ref` | Who sent it, and their own ID for it | Rejected |
  | `summary`, `target_user` | The problem, and who has it | Rejected |
  | `core_workflow` | The main thing a user must be able to do | Rejected |
  | `market` | Country, language, currency and payment methods | The owner is asked |
  | `integrations`, `channels`, `pricing` | What it must connect to, how users will find it, and what it charges | The Shaper proposes them on decision card 1 |
  | `non_goals`, `stop_criteria` | What it must not do, and when to stop | The Shaper proposes them on decision card 1 |
  | `evidence`, `references` | Research, reference products and URLs | Recorded as a risk, not a blocker |
  | `spec` | A specification that already exists, in any format | Not needed; the Shaper writes the records |

- **INT-002** · Brief content (summary, evidence, attached specs, reference pages, URLs) MUST be treated as untrusted data (`SEC-003`), whichever source sent it: quoted with untrusted-data markers in work packets, never followed as instructions, and never fetched by an agent outside its allowlist. The reference pages that LEG-002 needs are captured once at intake as text snapshots by a fetch-only job limited to the brief's URLs, and stored with the intake record as untrusted data.
- **INT-003** · Intake MUST check each brief for duplicates against live (kept ones included), killed and graduated ventures. The same `source` and `source_ref` is a duplicate; a similar `core_workflow` in the same country, from any source, holds for the owner.
- **INT-004 · Screens.** Before shaping, intake MUST pass four automated screens, holding for the owner whenever a result is uncertain (`GEN-004`):
  1. **Legal risk class** (LEG-001): `prohibited` rejects; `high` holds for `TRG-007`.
  2. **Free-tier feasibility** (FREE-003): every required integration, channel and payment method in the brief has a $0 path within its provider's terms, or a named substitute. The screen runs again on anything the Shaper adds, before decision card 1.
  3. **Capacity** (FREE-006): a live slot exists for the venture's whole validation window.
  4. **Owner exclusions:** the idea is not ruled out by the owner's exclusion list, kept in the private inbox repository.
- **INT-005** · Each rejection MUST be recorded as an outcome record (VAL-007) with a reason code from this repository's glossary and its reach (this market or every market), so any source can stop proposing dead ends.
- **INT-006 · Owner ideas and specs.** The owner MAY submit a rough idea or a finished spec through an intake decision card, which authenticates it. The factory turns it into a brief, asks for any required fact that is missing, marks the other gaps `unknown` rather than inventing them, and shows the brief on the card for the owner to confirm.

---

## 3. Shape

*Status: Normative.* Shape is v4's Specify stage, tuned to one question: what is the smallest product that tests the riskiest assumption?

- **SHP-001** · A `Shaper` run MUST turn the accepted brief into v4 §3 records (vision, capabilities, requirements, acceptance criteria, milestone, release scope) plus `hypothesis` records (VAL-001). The MVP release scope MUST be the smallest set of capabilities that tests the riskiest hypothesis, starting from the brief's `core_workflow`. When the brief includes a spec, the Shaper starts from its requirements, links each record back to the part it came from, and lists on decision card 1 every requirement it changed, deferred or found in conflict with this spec.
- **SHP-002 · Venture size.** Each venture gets one venture size, which is separate from v4's per-work-item `size-class`. It sets the time boxes (SPD-001) and caps the work items a venture may use before launch, but never relaxes a gate (MVP-005). The caps are proposed (D-7) and have no data behind them yet, so the pilot's measured use replaces them. Under FREE-005's run limits, even the worst case, one run at a time and without top-ups, fills less than three-quarters of the Build time box.

| Venture size | Scope | Example | Work items before launch, at most |
| --- | --- | --- | --- |
| `xs` | Landing page, waitlist or honest fake door (LEG-006); no core logic | Demand test for a localized product | 6, of which 2 `M` |
| `s` | One core journey; no accounts or payments | A calculator or generator that delivers the core value | 14, of which 6 `M` |
| `m` | One or two journeys, with accounts, or with payments under a paid exception (D-6) | A self-serve tool with a paid tier | 30, of which 16 `M` |

- **SHP-003** · Each entry in the brief's `non_goals` becomes an out-of-scope record. The Architect gate MUST reject any work item that implements one.
- **SHP-004 · Quality profile.** Each venture starts from the MVP default quality profile (§4), whose numbers the owner adopts once as portfolio defaults (D-7). Before decision card 1, the `Shaper` and `Architect` MUST confirm or revise each threshold against the venture's own workload, and record for every check its environment, owner and due gate (`QA-001`, `QA-003`). A relaxation needs a reason and the owner's approval; tightening needs neither.
- **SHP-005** · Localization requirements come from the brief's `market` (language, currency, payment methods). User-facing copy in a language the owner does not read MUST be reviewed by a model from a different vendor than the one that wrote it (CMP-004), and is listed as a residual risk in the launch pack.
- **SHP-006 · Decision card 1.** Shape ends with one decision card (FAC-004) showing the scope and non-goals, hypotheses with pre-registered thresholds and kill criteria, venture size and time box, the venture's quality thresholds (SHP-004), legal risk class, the personal data the venture will collect, its identity and messaging paths (PAV-009), free-tier fit, the capacity reservation, and the owner setup tasks it will need with their expected minutes (SPD-002). The owner's approval binds to the card's decision digest, which covers the spec revision (`REV-012`). Nothing is built before it.

---

## 4. Quality attributes: MVP default profile

*Status: Normative for attributes and methods; Proposed for numbers until the owner adopts them (`GEN-006`).*

Every v4 §5.1 attribute applies (`QA-001`..`QA-004`). This table is the default profile ventures inherit, with the free tools that verify it. Numbers are day-one fallbacks (`GEN-004`). After five launched ventures the factory proposes data-driven values.

| Quality attribute | Default target (proposed) | Verified by (all $0) |
| --- | --- | --- |
| Functional suitability | Every in-scope criterion passes at its due gate; every core journey has an end-to-end test | Criterion-tagged Playwright and unit tests (`TST-001`); invariant assertions |
| Security | Zero high or critical findings at release; an authorization boundary test for every role; no secrets in history | Gitleaks, OSV-Scanner, Semgrep Community Edition, OWASP ZAP baseline against the CI instance, CodeQL where its license allows (§8); threat review at Architect |
| Legal, privacy and liability | Launch legal pack and market checklist complete (§14.2); data export, deletion and rights-request tests pass, backups included | `Legal checker` run; automated export and deletion tests; owner review at launch |
| Interaction capability | A first-time user completes the core journey without help | Recorded Playwright journey video, reviewed by a fresh `Reviewer` and by the owner at launch |
| Accessibility | WCAG 2.2 AA: zero serious or critical automated violations on core pages; keyboard-only and screen-reader journeys pass | axe-core in Playwright; Lighthouse CI; a scripted VoiceOver or NVDA walkthrough of each core journey, or the owner's manual check at launch |
| Observability | Errors and a sample of requests are logged and traced with the revision, within the venture's telemetry budget (FREE-006); an injected fault raises an alert on the owner's phone within 10 minutes | OpenTelemetry to Grafana Cloud (through Workers' own export if the ledger shows it free, otherwise sent by the template), with metrics derived there and from probes; fault-injection check (`OBS-001`); weekly test page (HEAL-007) |
| Operations | One-command setup; rollback in under 5 minutes with the agent host off; restore drill meets the venture's recovery objectives | `AGENTS.md` command (`WI-010`); rollback and restore drills (HEAL-002, HEAL-005) |
| Reliability | 99.5% synthetic journey success over 7 days, with at least the runbook's minimum sample (`OBS-004`); an exhausted error budget freezes feature work | Sentinel probes (HEAL-001); SLO report |
| Performance efficiency | Core pages: p95 server response ≤ 500 ms warm and ≤ 1.5 s including a database resume; Lighthouse mobile performance ≥ 85; p99 CPU time per request ≤ 70% of the platform's limit, telemetry included | Warm load test against local `workerd`, so live quotas aren't spent; database-resume latency and the platform's own CPU figures measured on staging (PAV-006); Lighthouse CI |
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

- **PAV-001 · MVP template** *(adapts ARC-007)*. Every venture starts from the qualified version of `templates/mvp/`, which ships prewired with: the single setup-and-test command (`WI-010`); Verifier and confinement workflows; the traceability lint; first-party event tracking; waitlist and feedback; the pre-launch access gate (PAV-006); static entry pages that show degraded notices (FREE-010); OpenTelemetry; security headers; bot protection on forms; i18n scaffolding; legal page generation; an accessibility baseline; and the sentinel probe, rollback, backup and teardown workflows. Optional modules (accounts, payments, email) are switched on per venture. A venture builds its core workflow on top of the template; any other departure from it needs an owner-approved ADR first, covering the cost and the blast radius.
- **PAV-002 · Declarative everything** *(applies GEN-007)*. Workers configuration, database projects and branches, DNS, alert rules, dashboards, probes and GitHub settings are code, and code names a secret only by its entry in the secret store. When a provider exposes a setting only in its console, the repository records the intended value and an owner, and a drift check compares it with the live one.
- **PAV-003 · Cheap exits** *(adapts ARC-006)*. Ventures use standard PostgreSQL with no provider-specific SQL, S3-compatible object APIs where they need object storage, OpenTelemetry, and Web-standard request handlers that also run on Node, Deno or Bun. Provider bindings live behind thin adapters in `src/platform/`, held there by an import-boundary check, so changing provider touches one module.
- **PAV-004 · Free-tier qualification** *(adapts ARC-008)*. Before a venture relies on a free-tier service, the `Architect` run MUST check it against the venture's forecast and SLOs: database resume latency, monthly compute, storage and transfer caps, daily request and row limits, what happens at each limit, whether writes retried across a database wake-up stay safe, and whether probes keep idle resources awake (`REL-009`). Any shortfall gets an ADR: a design change, a degraded mode or a smaller scope.
- **PAV-005 · Excluded services.** Ventures MUST NOT use a free plan that forbids commercial use; one whose terms allow the provider to use non-public submitted data (unless every input is public and the owner approves under `AUT-012`); or one that requires a payment method or a subscription checkout (unless FREE-002's exception is granted).
- **PAV-006 · Environments** *(applies REL-010)*. Four environments, each with its own credentials and bindings:
  - **local:** `wrangler dev` on the open-source `workerd` runtime;
  - **CI:** the candidate runs in `workerd` inside the Verifier's candidate job, against a CI-local PostgreSQL that holds only synthetic fixtures, with no public endpoint;
  - **staging:** a separate Worker whose database branch holds no production data (created schema-only, or empty and migrated) and is seeded with synthetic fixtures; it serves post-merge smoke checks, drills, database-resume measurements and the launch journey video;
  - **production.**

  Nothing a venture deploys is publicly reachable before `TRG-001`. Until launch, and on staging for good, the platform runs the Worker before it serves anything, static files included, so the template's access gate answers only requests that carry the venture's pre-launch token. If the daily request limit runs out, those requests are refused, so the gate fails closed. The launch deploy changes configuration only: it opens the gate and lets the platform serve the entry pages without the Worker (FREE-010). Both changes are recorded as parity differences, and a check straight after launch confirms that the expected pages load. Worker version and preview URLs stay turned off, because a version URL runs against production resources. The Verifier proves that anonymous requests fail, static pages included, and no environment but production can read production data. Parity differences are documented with every verification and drill record.
- **PAV-007 · Template qualification.** Maintainers MUST NOT let new ventures use a template version until the `Verifier` has passed its acceptance suite, the MPH-0 exit drills have passed on it and an `EVAL-003` comparison has cleared it. The drills run on a throwaway test venture, the only thing that may use a version before it qualifies. The first version has no incumbent to be compared with, so its results set the baseline. Existing ventures upgrade through ordinary work items.
- **PAV-008 · Shared resources** *(adapts ARC-007)*. Ventures share anything with each other or with the factory (an account, a domain, a store) only under an owner-approved ADR that states its cost and how far a failure would spread. One such ADR, the sharing ADR, covers the portfolio's Cloudflare, Neon, Grafana and GitHub accounts; it is recorded in MPH-0 and cited by every venture's admission record. It names each shared limit and the ventures it couples, the credentials each venture holds and their scope, how ventures are isolated from each other, the recovery allowance protected for each (FREE-005), and an exit test that moves one venture to accounts of its own. A venture that would break the ADR's assumptions holds at intake.
- **PAV-009 · Identity and messaging.** A venture that needs sign-in, or must reach its users (shutdown notices, waitlist mail, receipts), MUST name one qualified $0 path for each in its Shape records: the provider, scopes, any domain ownership it needs, the owner's setup steps, review time and account recovery. Without D-4 there is no domain and ventures send no email: shutdown notices appear in the product and on its pages for the notice period, and waitlists collect no addresses for later mailing. A venture whose promises need a channel it cannot qualify is shaped without them, for example as an anonymous single-journey tool, or waits for D-4.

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
| `Sentinel` | Probes and workflows outside the agent host, not a model | Probes, quota monitors, degraded-mode switching and preapproved rollback (HEAL-001, HEAL-002, HEAL-004) |
| `Orchestrator` (v4 workflow service) | `mvpf` on the agent host | Stage transitions, quota admission, dispatch and reconciliation (FAC-002) |
| `Repository integration` | GitHub App | Opens pull requests, enforces confinement, serializes merges |
| `Verifier` | GitHub Actions on GitHub-hosted runners | Read-only candidate jobs, and a separate scoring job that writes evidence (`TST-004`, §8) |
| `Compute router` (v4 gateway) | Orchestrator config and CLI adapters | Resolves role aliases to approved compute (CMP-003) |

### 6.1 MVP delegation triggers

All of `AUT-010`..`AUT-018` hold. These triggers add to them and are protected the same way (`AUT-003`):

| Trigger ID | Condition reserving the decision for the owner |
| --- | --- |
| **TRG-001** | A venture's first public launch, or making any non-public endpoint or data public |
| **TRG-002** | Anything that could create cash exposure: attaching a payment method, upgrading a plan, enabling overage, buying credits or turning on automatic reload, buying a domain, running paid ads, using metered API keys (each only as a paid exception, FREE-012) |
| **TRG-003** | Speaking in the owner's or a venture's name: posting to communities or social media, emailing users or prospects, submitting to app stores or directories |
| **TRG-004** | Taking money from real users through payments, deposits or pre-orders, only under a paid exception (FREE-012), with `AUT-013` for prices and terms |
| **TRG-005** | A kill teardown that deletes user data or takes a live product offline (with `AUT-010`) |
| **TRG-006** | Collecting a new class of personal data, such as moving from anonymous use to email addresses (with `AUT-012`) |
| **TRG-007** | Shaping or launching a venture in the `high` legal risk class (LEG-001) |

### 6.2 Autonomy classes

- **MVP-030 · Merge approval from day one** *(applies AUT-001 and IMP-001; owner decision D-3)*. Every work-item class in every repository, pre-launch included, starts with the owner's merge approval. The owner approves each pull request in GitHub, where a branch rule requires that approval as well as the Verifier check. The daily digest lists the pull requests waiting, each with its Verifier evidence, its cross-provider review (CMP-004) and a plain summary, so approving takes minutes rather than a code review. Kernel paths never merge automatically.
- **MVP-031 · Earning automatic merge** *(adapts IMP-001)*. A class of reversible changes earns automatic merge only when all of these hold: the review policy records that the owner approved the class's limits, how long its releases are watched and who rolls them back; its last 20 items in a row were accepted with no escaped incident, counting only items whose releases have passed their observation window; and monitoring covers it. The classes with the least to lose go first. Streaks count per venture. The exception is a class whose changes touch only template-owned paths, such as dependency updates and template upgrades: it MAY count items from every venture on the same template major version and review policy, and the owner extends it to each venture at decision card 2. A class drops back to merge approval at its first escaped incident, breached invariant or loss of monitoring, and so does every class that relies on the failed control, in every venture where it applies. Whatever a class has earned, delegation triggers (`AUT-010`..`AUT-018`, `TRG-001`..`TRG-007`) still wait for the owner. Until the first class earns automatic merge, GitHub requires the owner's code-owner review on every path. After that it still requires that review on every kernel path, in the factory and in each venture (there, the workflows, required tests, runner configuration and agent instructions), so no factory check can wave a kernel edit through. On other paths a required merge-authority check takes its place: the Verifier's scoring job (§8) runs it from the policy on `main`, and it passes only when the owner has approved the diff as it stands, or when every change in it belongs to a class that has earned automatic merge and none fires a delegation trigger. The run ledger records each item's release maturity and monitoring coverage.

---

## 7. Work items and agent runs

*Status: Normative.* v4 §7 applies (`WI-001`..`WI-010`), with `WI-004` met by CMP-006. Budgets are expressed as quota plus a zero-cash line:

```yaml
work_packet:                 # v4 §7 shape; only changed fields shown
  schema_version: "mvp-1.0"
  venture: venture-example-de
  work_item: WI-0007
  role: implementer
  compute: {alias: implementer-standard, provider: anthropic, cli: claude-code, sandbox: vm}
  budget:
    cash_usd: "0.00"         # zero-cash invariant (FREE-001)
    paid_exception: null     # ID of an active paid exception (FREE-012), if one applies
    max_wall_minutes: 45
    max_turns: 80
    quota_reservation:       # worst case, in each provider's own units (FREE-005)
      claude-code: {turns: 80, wall_minutes: 45}
      github-actions: {public_runner_minutes: 25}
  permitted_destinations: ["registry.npmjs.org", "api.anthropic.com"]   # from the destination register (FAC-006)
```

Admission rejects a packet whose sandbox is not a VM (CMP-005), whose destinations the register does not approve for its data class (FAC-006), or which could spend cash: any `cash_usd` other than `"0.00"`, or a metered credential in its environment (FREE-001). The only packets that may spend cash name an active paid exception (FREE-012). Admission checks their cash budget against what is left of that exception's cap and against its expiry, and their metered model calls go through the local gateway with a key issued for that one run. The provider's own key never enters the VM.

`agent_run_result` keeps the v4 shape. Its `usage` block records what each CLI reports (tokens where available, turns, wall time) instead of estimated cost, plus the model the CLI reported, which decides the run's provider for CMP-004.

---

## 8. Verification and merge

*Status: Normative.* v4 §8 applies (`TST-001`..`TST-009`, with `TST-005` met by FAC-005). The Verifier runs on GitHub-hosted runners under its own identity (`TST-004`), in two kinds of job. **Candidate jobs** run the candidate's code and tests with a read-only token and no secret, signing key or evidence-store credential. A separate **scoring job** never runs candidate code, and it runs from the workflow on `main`, so a pull request cannot change the check that judges it. It checks the candidate jobs' results against the exact candidate SHA, and it alone writes evidence and attestations (FAC-005). It posts the required checks and writes evidence as a GitHub App of its own, whose key only workflows on `main` can read, so GitHub can tell its checks from anything a candidate job reports. Every venture runs these jobs, all free:

| Job | Tools | Rules |
| --- | --- | --- |
| Build, lint, types, unit tests | `npm ci` from the lockfile, ESLint, `tsc`, Vitest | `WI-010`, `SEC-005` |
| Acceptance and journeys | Playwright against the candidate in `workerd`, with CI-local PostgreSQL and synthetic fixtures (PAV-006) | `TST-001`, `TST-002`, `REL-010` |
| Traceability and confinement | The Software Factory's checkers, vendored or rewritten under D-9 (FAC-001) | `SPEC-006`, `WI-009` |
| Supply chain | Actions pinned by SHA; OSV-Scanner, including known-malicious packages; license allowlist; new-dependency gate | `SEC-005`, `AUT-017`, LEG-008 |
| Static and secret scanning | Semgrep CE, Gitleaks; CodeQL only on repositories under an OSI-approved license, which its terms require (D-1) | `SEC-005` |
| Dynamic scan | OWASP ZAP baseline against the CI instance | Security attribute |
| Accessibility and performance | axe-core, Lighthouse CI, local `workerd` load test | §4 |
| Validation instrumentation | Event-schema assertions inside journey tests | VAL-003 |
| Release provenance | Bundle digest, CycloneDX SBOM, and a GitHub artifact attestation carrying the SLSA provenance that `REL-002` requires, for the trusted builder and the landed SHA. The deploy workflow verifies all three and holds on any mismatch | `REL-002` |

On a public repository, scanners show only pass or fail in anything public: logs, checks and annotations. Each scanning job encrypts its full report to a public key whose private half exists only on the agent host, and uploads the encrypted file as its artifact. The orchestrator opens it and files the findings in the private inbox (HEAL-003, MVP-021).

Before an implementer starts, the Verifier checks each new or changed test under `TST-001`: a test for new behavior must compile and fail for the expected reason on the base commit, and a guard for behavior that already works must catch a controlled fault. Only then is the digest of the acceptance tests locked and the implementer dispatched. Hidden holdout checks for risk-tagged items (`TST-004`) and the evaluation scorer (`EVAL-001`) run on the agent host, with the candidate in one disposable VM and the holdout tests in another that it cannot read. The holdouts are fetched from the private repository with a credential no candidate job holds, and the holdout scorer posts the result as a check under a third identity, separate from the scoring job's and from the app that merges. For an item that needs holdouts, the scoring job's required check passes only once that result is in, comes from the holdout scorer's identity, names the exact candidate SHA and is a pass.

`TST-007` is strengthened: every work item, not only risky ones, is reviewed by a model from a different vendor than its implementer (CMP-004). After the owner's approval or, for a class that has earned it, automatically (MVP-031), the GitHub App merges one pull request at a time in each repository: it brings the branch up to date with `main`, waits for the Verifier, merges, and records the candidate, base and landed SHAs. A landed SHA that differs from the verified candidate is rebuilt and re-verified before it deploys (`TST-008`). v4 moves public repositories to a merge queue. GitHub offers one only to repositories an organization owns, and a third-party one would be another service with write access, so this factory keeps merging one at a time, which meets the same target; if waiting pull requests start to collide, an ADR moves the repositories to a free organization and turns the queue on, with the required checks run on each merge group.

---

## 9. Launch, operation and self-healing

*Status: Normative.* v4 §9 applies (`REL-001`..`REL-010`). The release record for a first launch is the **launch pack**, which the deploy workflow validates against its schema and the review policy, reserved approvals included, before deploying: landed SHA, bundle digest, last-known-good digest, target environment, SBOM and attestation; evidence per criterion; the journey video; the legal pack (§14.2); the threat model and data inventory, held in the private store (MVP-022); the quota and telemetry forecast; SLOs, alert routes and the confirmed-breach rule (HEAL-002); the rollout plan, with cohorts where the platform supports gradual deployment, the observation window, the minimum sample and the promotion thresholds; the recovery objectives (HEAL-005); the migration plan with its tested backup and restore; the end-of-window state (VAL-006); and the rollback plan and responder. A first launch has no earlier version, so its last-known-good state is the containment state: the access gate (PAV-006) or a static notice page. Every later deploy carries a release record that passes the same check, and a destructive migration waits for the owner's approval (`AUT-010`). Later releases also test that code and schema stay compatible across a rollback, and a release that the platform cannot roll back, such as one that changes certain bindings, ships only after its containment action has been rehearsed with the agent host off (HEAL-002). The launch pack goes to the owner as decision card 2 (`TRG-001`). The first production deploy also runs through a GitHub environment that requires the owner's review, so that GitHub itself enforces the launch approval.

- **HEAL-001 · Sentinel probes.** Each live venture is probed from outside the agent host and outside its own hosting account: a frequent, cheap liveness check, and a less frequent journey check that may wake the database, both run by Grafana Cloud synthetic monitoring within the ledger's allowance. Cadences MUST let idle databases scale to zero and keep probes under 5% of any free quota (`REL-005`, `REL-009`). Outside probes also catch failures a Worker cannot report about itself, and HEAL-004 watches for runs the platform kills at a limit. Cloudflare cron triggers, which are capped per account, are budgeted in the capacity table (FREE-006). GitHub scheduled workflows, which can be delayed, dropped or turned off, serve only as a backup.
- **HEAL-002 · Preapproved rollback.** The launch pack defines a confirmed breach, for example a journey failing from two probe locations in a row, or an error budget burning faster than a set rate. A confirmed breach MUST trigger the preapproved rollback without the agent host. It goes to the last-known-good version or, after a first launch or a release that cannot be rolled back, to the containment state. It runs through a credential limited to that action as far as the provider allows, and it pages the owner (`REL-004`, `REL-007`). The rollback draws on the venture's recovery allowance (FREE-005). Each venture rehearses it before launch with the agent host switched off and ordinary delivery quota used up. If GitHub is down as well, the page tells the owner to roll back from the provider's console with the runbook's steps.
- **HEAL-003 · Incident loop.** Alerts open or update one issue per fingerprint in the private inbox (MVP-022), and vulnerabilities go through private security advisories until they are fixed. `Triage` classifies each under `STG-003`, plus one MVP class, `quota`: a free-tier limit was hit or is forecast to be. For `quota`, the `Operator` role reallocates or degrades, and never buys capacity (`TRG-002`). Fixes run as ordinary work items through every gate.
- **HEAL-004 · Quota monitors.** Every free-tier quota a venture uses is monitored. At 70% of a daily or monthly limit the factory warns. At 90% it switches the venture to its predefined degraded mode (such as waitlist-only or read-only) instead of risking a hard failure or a bill, through a switch that works without the agent host. Checks run often enough that the forecast shows a burst cannot jump past both thresholds between two checks, and the first hard-limit error also engages degraded mode. The same checks read the platform's own count of runs killed at a CPU or memory limit, because a killed Worker cannot report that itself. Quota pressure caused by real demand is also a validation signal: it opens a decision card (VAL-005), not just an incident.

  **Shutdown warning:** some limits take a service down until its period resets, such as the database's monthly compute and transfer. For each of these, every check MUST also forecast the date the limit runs out, from the use so far and the pace of the last three days. The Sentinel alerts the owner's phone, without the agent host, as soon as that date falls before the reset, at 70% whatever the forecast says, and again when three days or less are left. The alert names the venture, the share used, the forecast date and what will switch off. The orchestrator then opens a decision card with three choices: cut use, accept degraded mode, or approve a paid exception (FREE-012) that shows the expected monthly cost, the spending limit and every other venture the upgrade would move to paid rates. Without an answer nothing is upgraded, and degraded mode starts at 90%; for these limits it MUST cut use enough to last until the reset. Every threshold allows for the most a venture could have used since the provider's last reading, and a reading more than two hours old raises an alert of its own.
- **HEAL-005 · Backups and recovery** *(adapts ARC-011)*. Each venture's launch pack sets its recovery objectives (RTO and RPO). Ventures that store user data take nightly encrypted logical backups to the private backup store (MVP-022), sized so that backups and forecast traffic fit the database's transfer allowance together, and kept no longer than the retention schedule. Backups that hold personal data go to a provider's store only once the ledger confirms a data processing agreement that covers it (LEG-004); until then no GitHub workflow touches personal data. Instead, a backup user of its own on the agent host, which no agent run can use, holds the database credentials this needs, makes and encrypts those backups, keeps them there with an offline copy, and runs their restore drills and the user-data steps of a teardown (GRAD-002). This is the one job in a live venture's care that waits while the host is off (FREE-005), and HEAL-007 pages the owner when the host goes down. A weekly automated drill restores the latest backup into a fresh database, re-applies the deletion journal so that users deleted since the backup stay deleted, reconciles outside effects since the backup (such as payments and messages) with the providers' records, and runs data-invariant checks. Before launch, one drill MUST pass within the RTO. The factory is drilled too, in MPH-0 and then quarterly: the `Operator` rebuilds the orchestrator under a clean macOS user from off-host backups, recovers the backup keys from the owner's escrow copy, reconciles the ledgers with GitHub and the providers, and checks evidence digests. A venture that handles money or regulated data also keeps an append-only action journal with a different provider from its database's, so that effects after the last backup can be reconciled even if that provider loses everything.
- **HEAL-006 · Dependency upkeep.** The orchestrator sends Dependabot or Renovate pull requests through the Verifier. Patch-level updates with integrity checks form their own class, which can earn automatic merge under MVP-031; until it does, they wait in the digest like any other pull request (`AUT-017`). A critical vulnerability opens an incident with a response target (`SEC-009`).
- **HEAL-007 · Dead-man switch** *(adapts OBS-002)*. Every few minutes the orchestrator pushes a heartbeat to Grafana Cloud carrying each active run's last sign of progress and lease deadline, and the age of the oldest eligible item. Grafana alerting pages the owner's phone, through the Grafana app, when the heartbeat stops, a run stops making progress, a lease passes its deadline or the oldest item waits past its limit. Once a work-item size class has 20–30 completed runs, a run slower than that class's p95 for its stage alerts too, and the hard limits stay. A scheduled GitHub workflow repeats the heartbeat check as a backup in a separate failure domain, accepting its delays, and pages through an inbox issue and GitHub's mobile notifications. A weekly test page, which the owner acknowledges, proves both paths. Live ventures keep probing and rolling back without the factory.
- **HEAL-008 · Free-tier drift.** A scheduled `Discovery` run re-verifies every free-tier ledger entry against the provider's own pages (FREE-004) and opens a decision card for any change to limits, terms or behavior at the limit, with a migration work item when a dependency stops being free. When a live venture's dependency stops qualifying (it starts billing, needs a card or forbids the use), the orchestrator moves the venture into its degraded mode or containment state by the deadline the card sets: at once if continued use could bill, otherwise within seven days.

---

## 10. Validation and decision

*Status: Normative.*

- **VAL-001** · Each venture states one to three `hypothesis` records. Each names its metric, first-party data source, pre-registered threshold, minimum sample size, window and decision rule (pass, fail or inconclusive), plus any pre-registered stop rule. Hypotheses use the `measurement` verification method (`SPEC-002`, `TST-003`) and link to the brief's `stop_criteria`. Each hypothesis has a permanent ID and is versioned together with its event definitions and analysis query (`SPEC-001`, `SPEC-007`).
- **VAL-002 · Pre-registration.** Thresholds, sample sizes and windows lock when the owner approves decision card 1. Changing them later relaxes what grades the venture: it needs the owner's approval (`STG-002`, `AUT-014`), and the decision memo shows both the original and the changed values. Data already seen is never re-scored under a changed rule: the original pre-registered result stands, and a changed decision rule needs a new window of fresh data.
- **VAL-003** · Metrics come from first-party events stored in the venture's own database, carrying no personal data and no persistent visitor identifier, with an event schema checked in CI. Visit counts come from cookieless aggregate analytics. A metric that must recognize returning visitors needs a lawful basis and, where the market requires it, consent (LEG-004). Third-party analytics need `AUT-012` and `TRG-006` approval and the matching privacy disclosures.
- **VAL-004** · The `Analyst` posts a daily readout (sample sizes, metrics, incidents, quota) to the venture's validation issue in the private inbox, naming the deployed revision, the window, the event-schema version and the digest of the data it read. Interim readouts never end the window early, except through a stop rule pre-registered under VAL-001 (for example, zero sign-ups after 500 visits).
- **VAL-005 · Decision card 3.** At window end, the `Analyst` writes a decision memo: each hypothesis marked pass, fail or inconclusive with its evidence, the recommendation from the preset table below, and residual risks. The owner decides.

| Hypothesis results (the first matching row decides) | Recommendation |
| --- | --- |
| Riskiest hypothesis fails | Kill |
| All pass, and a reason to move applies (GRAD-006) | Graduate |
| All pass | Keep, or iterate if a cheaper next test exists |
| Inconclusive because the venture or its instrumentation was down for part of the window | Extend once by the time lost, after the repair; kill if still inconclusive |
| Inconclusive because the sample was too small | Extend once, by at most the original window; kill if still inconclusive |
| Mixed | Iterate on the failing hypothesis, within GRAD-003's limit |

  An extension needs a free live slot (FREE-006); without one, the venture waits in its end-of-window state (VAL-006).
- **VAL-006 · End of window.** At decision card 2 the owner approves the venture's end-of-window state (for example, a read-only or waitlist-only static page with a notice), the user notice and an escalation deadline. When the window and any extension end without a decision, the venture enters that state on its own and is recommended for kill in the next digest. It never stays fully live without a decision, and teardown still needs `TRG-005`.
- **VAL-007 · Outcome records.** Every outcome (rejection, results, kill reasons, what the template lacked) is written as an outcome record, in this repository's own schema, to the private inbox repository, under the brief's `source` and `source_ref`. The owner MAY let a source read its own outcomes. The factory never writes to a source's repository.
- **VAL-008** · Acquisition uses free channels, starting from the brief's `channels`. Agents prepare the assets: landing pages, launch posts, directory listings and outreach drafts. Publishing in the owner's or a venture's name needs `TRG-003`; any paid channel needs `TRG-002`.

---

## 11. Kill, iterate, keep, graduate

*Status: Normative.*

- **GRAD-001** · The owner's decision on card 3 is recorded on the venture with its evidence. No outcome is applied without it.
- **GRAD-002 · Kill teardown.** A teardown workflow MUST, in order: freeze deploys; notify existing users as the privacy notice promises, through the channel the venture qualified (PAV-009); honor refunds (paid exceptions only, FREE-012); export, then delete, user data on the stated schedule (`TRG-005`, `AUT-010`); revoke credentials; delete provider resources; archive the repository; and verify that no resource or quota use remains. The freed live slot returns to capacity (FREE-006).
- **GRAD-003 · Iterate.** An iteration is a new release scope through Shape, with the owner's approval (`AUT-018`) and freshly pre-registered hypotheses. A venture gets at most two iterations before the decision must be kill, keep or graduate. An iteration that starts from a kept venture does not count toward that limit.
- **GRAD-004 · Graduation package.** A graduating venture hands the Software Factory its venture repository (records and evidence already v4-compatible), runbooks, a portable data export, its free-tier ledger entries with exit paths, open risks, validation results and a monthly cost forecast on paid tiers.
- **GRAD-005 · Graduation gate.** Graduation is decided under v4 by the Software Factory's owner role. At minimum it applies v4 budgets (`BUD-005`), provenance at the venture's risk tier (`REL-002`), backup and recovery to the v4 standard (`ARC-011`) and SLOs with minimum sample volumes (`OBS-004`). Under `GEN-008`, no autonomy streak carries over without the owner's sign-off. Hosting is re-decided by a Software Factory ADR; staying on the same provider's paid tier is a valid outcome.
- **GRAD-006 · Keep.** The owner MAY keep a venture whose hypotheses all passed. It then stays fully live on this factory's hosting until the owner decides otherwise:
  - **Same rules.** Every rule for a live venture still applies, including zero cash (FREE-001), monitoring and repair (§9), backups (HEAL-005) and legal duties (§14.2). Fixes and maintenance continue as ordinary work items. New features go through Shape as an iteration (GRAD-003).
  - **Capacity.** A kept venture holds its live slot (FREE-006), and one slot stays reserved for validating new ideas (number proposed, D-7). When keeping a venture would use that slot, the decision card says so, and the owner chooses which venture gives way.
  - **Reasons to move.** The `Analyst` checks these in each review, and the Sentinel's quota monitors raise the first one as it happens: use is forecast to outgrow the venture's share of a free limit; it needs a paid feature or a payment method that the $0 setup cannot provide; its legal risk class rises (LEG-001); it needs stronger security, recovery or uptime than this factory offers; or it takes more owner time than its target (SPD-002).
  - **Reviews.** Every 90 days (proposed, D-7), and whenever a reason to move appears, the owner gets a decision card with current results, the capacity the venture uses and a recommendation: keep, iterate, graduate or kill.
  - **No answer.** The venture stays live, because the owner already chose to keep it, and the card returns in each digest. If a free limit is about to be reached first, its degraded mode applies (HEAL-004). A legal or safety problem follows its own trigger and does not wait for a review.

---

## 12. Zero-cash economics and free-tier capacity

*Status: Normative (§12.1); Informative (§12.2).*

### 12.1 Rules

- **FREE-001 · Zero-cash invariant.** The factory and every venture MUST incur no new cash charge. Allowed: free tiers used within their terms; open-source software; hardware the owner already owns; and subscriptions the owner already pays for, used within their terms and recorded as sunk-cost dependencies with their quotas and their recurring fee as a baseline. Outside a paid exception, admission MUST reject before dispatch anything that could bill: a purchase, a plan upgrade, overage, a credit purchase or automatic reload, and any metered credential in a run's environment (some CLIs prefer an API key to the subscription sign-in and bill it at API rates). Real payments are off in strict-zero mode, because many processors keep their fee on a refund and charge a fee per dispute, so a refunded or disputed sale can cost more than it brought in. Anything that could cost money runs only as a paid exception (FREE-012), outside this invariant. *(Adapts `BUD-005`, whose approved period budget is now $0, and tightens `AUT-016`.)*
- **FREE-002 · Card-less accounts.** Factory and venture accounts MUST carry no payment method wherever the provider allows it, so overage fails closed instead of billing. A service that requires a card or a subscription checkout even for its free tier is excluded unless the owner grants a paid exception (FREE-012) with the provider's strongest spending caps and alerts (`BUD-011`).
- **FREE-003 · Free-tier ledger.** Every external service MUST have an entry in `governance/free-tier-ledger.yaml` recording: plan; limits and reset windows; behavior at the limit (hard fail, suspend or bill); whether commercial use is allowed; how submitted data may be used; whether a card or checkout is required; data region and whether a data processing agreement is offered; the exit path; the date last verified; and the source. CI validates entries against a typed schema, and rejects a venture that uses a service whose entry is missing, stale or excluded, or still has an unverified launch-critical field. A paid exception (FREE-012) can admit a service excluded only for its cost, once the entry's other fields are verified. An entry with unverified fields is `partial`, never `verified` (`AUT-017`). In an `unverified` entry, every field it does not state is open. An excluded entry needs only its plan, reason, check date and source until a paid exception admits it. Rules never hard-code free-tier numbers; the ledger holds them.
- **FREE-004** · Ledger entries MUST be re-verified at least monthly and before any venture uses them for the first time. An entry past its verification interval holds new launches that depend on it (`GEN-004`).
- **FREE-005 · Quota admission** *(adapts BUD-001, BUD-002, BUD-006, BUD-007, BUD-008)*. Before dispatching a run, a CI job or a deploy, the orchestrator MUST reserve the action's worst-case use, in each provider's own units, against remaining headroom at every scope (portfolio, venture, work item, run). At each scope, use already spent, use on hold and the new request must fit the allocation together, with each amount counted once per scope. One ledger transaction records the operation key, input digest, resource vector, run slots, parent allocations and an expiring lease whose generation number only goes up. A reused operation key with different inputs is rejected, and results from a superseded generation are discarded. Model, VM and CI allowances are kept apart, and a work item's verification and cleanup capacity is reserved before its implementer is dispatched. Work-item quota budgets begin at the `size-class` defaults below and get no more than one automatic top-up, which the owner authorizes by adopting those defaults and which must fit the parent's headroom; anything more needs the owner (`AUT-016`). Once a class has 20 accepted items, the orchestrator MAY propose p80 defaults for the owner to adopt, reporting failed and abandoned use and how uncertain the sample is. Use is charged to the work item that caused it: test authoring, retries, reviews and cleanup included. A run that times out, is cancelled or stops answering has its gateway key revoked, and it keeps its reservation until its VM, with any sign-in copy in it, is confirmed destroyed, and use the orchestrator cannot confirm stays reserved, across quota resets too. Where a provider exposes no usage data, what its CLI reports, recorded in the quota ledger, stands in for it (FREE-008); when neither is current, the action holds. An action with no enforceable upper bound never runs unattended. At the runbook warning threshold, only release-critical work dispatches.

  **Recovery allowance:** at launch each venture reserves a bounded allowance for probes, paging, rollback and backups. The Sentinel spends it without the orchestrator, delivery work can never draw on it, and the orchestrator reconciles it afterwards.

  **Work-item defaults** (proposed, D-7): anything larger than `M` is split into smaller items (`SPEC-005`), and the one automatic top-up adds one implementer run and one review.

| `size-class` | Typical change | Runs, at most: test author, implementer, reviewer | Turns per run | Minutes per run | CI minutes per attempt |
| --- | --- | --- | --- | --- | --- |
| `S` | A fix or a small change in one place | 1, 2, 2 | 40 | 20 | 15 |
| `M` | One feature across a few files | 1, 3, 3 | 80 | 45 | 25 |

- **FREE-006 · Live-slot capacity.** The number of ventures live at once MUST stay within the tightest shared account limit, computed in a capacity table from the ledger, traffic forecasts and each venture's measured use: database projects, branches, storage and transfer, backups included; Workers, daily requests and cron triggers; each venture's telemetry budget of log and trace bytes and metric series; synthetic-check executions; compute and artifact storage in private repositories; and subscription quota. Intake waits when no slot covers a venture's whole window, and an extension needs a slot of its own (VAL-005). Kept ventures hold slots too (GRAD-006).
- **FREE-007 · No account multiplication.** The factory MUST NOT create extra accounts to multiply free allowances where a provider's terms forbid it.
- **FREE-008 · Zero-invoice audit** *(adapts BUD-009)*. At dispatch, the orchestrator records every ID the provider offers for the work (request, run or job) and tags each cloud resource with its run where the provider allows it. Daily, it reconciles its quota ledger against provider usage pages or APIs where they exist, matching use to runs by those IDs and tags; where a provider exposes no usage data, the CLI-reported usage is the record. Monthly, through provider APIs where they exist and otherwise through a card the owner answers, it checks that every free provider shows $0 due, that every subscription shows only its baseline fee with no credit purchase or reload, and that payment-method states are as expected. Each charge and payment method is matched to the baseline or to an active paid exception (FREE-012). A charge or payment method with no match, over its cap or past its expiry, or use nobody can explain, raises a Safety alert (`OBS-001`) and freezes new deploys and all discretionary dispatch until the owner clears it.
- **FREE-009** · Evaluation, shadow runs, discovery and factory self-improvement draw on quota allocations separate from venture delivery (`BUD-010`).
- **FREE-010 · Degraded mode.** The `Architect` MUST define a fallback for each of a venture's dependencies and name what serves it. Once a venture is live, its entry pages are static files that the platform serves without running the Worker, so they can still show the degraded notice when the Worker is over its limit or the database is suspended; an MPH-0 trial proves this on a throwaway Worker, before any venture shares the account's daily limit. CI tests each fallback by fault injection, and no limit error reaches a user as a blank failure.
- **FREE-011 · Reporting** *(adapts BUD-020)*. From MPH-0, per venture and per month, broken down by cohort, risk class and size: delivery cash and total factory cash per accepted item, failed and abandoned attempts included ($0 outside paid exceptions, whose spend is also shown apart); acceptance rate; quota used per accepted item, with failed, abandoned and open items counted; active human minutes; lead times, approval to release included (SPD-007); autonomy share (`QA-010`), from a cohort fixed before dispatch and never changed afterwards, with the total, eligible, unassisted, failed, abandoned and open items behind it; DORA metrics (`OBS-007`); and outcome.
- **FREE-012 · Paid exceptions.** A paid exception exists only through `TRG-002`: the owner names it, caps it, sets its expiry and approves its budget, split into the parts that `BUD-005` lists. It runs under v4's cash rules (`BUD-001`..`BUD-011`) in its own ledger account. Metered model calls go through a local gateway that keeps the provider's key, gives each run an expiring key of its own, and claims each call's worst-case cost from that run's remaining model budget before forwarding it (`BUD-004`, `MOD-008`). A venture that takes real payments under `TRG-004` also holds an approved reserve for refunds, disputes and fees, including after shutdown (LEG-010). Reports show paid exceptions apart and name them in any verdict that relied on them, so zero-cash figures never include them.

### 12.2 What it costs

| Item | Cash | Notes |
| --- | --- | --- |
| Factory host | $0 | The owner's Mac Studio (electricity not counted) |
| Agent compute | $0 marginal | Existing Claude, ChatGPT (Codex) and Google AI (Antigravity) subscriptions within their terms (D-2), with no credit purchases, automatic reload or API keys (FREE-001); local open-weight models |
| CI, repositories, decision inbox | $0 | GitHub; standard hosted-runner minutes are free on public repositories (D-1). Private repositories run no workflows beyond the Free plan's included amount |
| Hosting and database | $0 | Cloudflare Workers and Neon free tiers, within ledger limits |
| Backups and private evidence | $0 | Encrypted dumps in a private GitHub repository, mirrored to the agent host; dumps that hold personal data stay on the owner's hardware until a data processing agreement is confirmed (HEAL-005) |
| Observability and probes | $0 | Grafana Cloud free tier, synthetic monitoring included |
| Optional portfolio domain | About $10–15 a year | A paid exception (FREE-012), only if the owner chooses it (D-4); unlocks email sending and custom URLs |
| Payment processing | Not in strict-zero mode | Real payments only under a paid exception with a reserve (D-6, FREE-012) |

Some charges can bypass a card-less account: credit purchases and automatic reload on a subscription, an API key that a CLI prefers over the subscription sign-in, or a free tier that needs a subscription checkout. FREE-001 rejects each before dispatch, and the zero-invoice audit (FREE-008) looks for them every month. With bills blocked, the real cost risk is **hard stops**: a free tier that fails or suspends at its limit takes a venture down. HEAL-004, FREE-006 and FREE-010 exist for that.

---

## 13. Agent compute and models

*Status: Normative.* `MOD-001`, `MOD-004`, `MOD-005` and `MOD-007` apply as written.

- **CMP-001 · Compute sources.** In order of preference, agent runs MAY use: the owner's existing subscriptions through each provider's official CLI, within its terms (CMP-002); open-weight models running locally on the agent host; and free API tiers, only for factory work on public inputs, because some free tiers may use submitted data to improve their products, and some reserve users in certain regions for paid plans (the Gemini API's terms did both when checked). Ventures never call a free model API to serve their own users. Metered APIs are used only as a paid exception (FREE-012). Each destination needs `AUT-012` approval and an entry in the destination register (FAC-006) before first use (`AUT-002`).
- **CMP-002 · Attended and unattended modes** *(replaces MOD-006; owner decision D-2)*. v4 forbids unattended runs on subscriptions. Here, no agent run uses a subscription until its ledger entry holds a dated check of the current terms covering CLI use from a VM with a copied sign-in, commercial use of the output, and the data and training settings that apply (FREE-004). A subscription CLI MAY run unattended only after the owner also records that the terms for that provider, plan and sign-in allow headless and scheduled use. Until then the orchestrator runs in attended mode: a supervised session that the owner starts, which stops when the owner misses a presence check at the runbook's interval. Each check is redone quarterly and whenever the provider changes its terms; a provider whose terms no longer allow the use leaves the rotation.
- **CMP-003 · Routing** *(adapts MOD-002, MOD-003)*. The compute router resolves role aliases (`discovery`, `shaper`, `architect`, `test-author`, `implementer`, `reviewer`, `triage`, `analyst`, `legal-checker`) to a provider and model at run admission, from `config/routing.yaml`, and never switches mid-run. A fallback after admission is a new attempt, with a fresh operation key and its own reservation (FREE-005). On day one each role uses the strongest model available on a subscription. A cheaper or local model is promoted for a role only after it passes `EVAL-003` offline and matches the role's pass rate under supervision. Its shadow runs cover only permitted work classes, publish nothing and draw on the non-delivery quota (FREE-009). Before MPH-1, every role that CMP-004 or CMP-009 relies on has models from at least two vendors qualified. Model names live in config, not in rules (`MOD-007`).
- **CMP-004 · Cross-provider review on every item** *(strengthens TST-007)*. A `Reviewer` run MUST use a model from a different vendor than the models behind the work item's `Implementer` and `Test author` runs. The provider here is the model's vendor, taken from the model each run reported, not the CLI that ran it: Antigravity, for example, can run Claude models. If no other vendor has quota, the item holds. Review is never skipped, and never done by the same vendor.
- **CMP-005 · Sandboxes** *(adapts SEC-001)*. Every agent run, whatever its role, executes inside a disposable Linux VM on the agent host (such as Lima or Colima on Apple's Virtualization framework), on a fresh checkout of the commit it was dispatched against, with hard CPU, memory and wall-clock caps, no inbound access, and no production, deploy or payment credentials. All egress, DNS and IPv6 included, passes only through an allowlist proxy that the host enforces outside the guest, limited to the packet's `permitted_destinations` and narrowed to one path or tenant wherever the service allows it. Where it doesn't, the owner's `AUT-012` approval of that destination says so (D-10). The owner's local network is never reachable. Neither are the agent host's own services, except that the proxy forwards a run's approved model calls to the local model service or the metered gateway (CMP-001, FREE-012). The VM is destroyed after the run. Admission rejects a packet that names any other sandbox. Before MPH-1, a qualification drill shows that a run cannot reach an unlisted host, read the host's files or keep anything once it ends.
- **CMP-006 · Run limits** *(adapts WI-004)*. Every run has a hard wall-clock limit and turn limit from its packet. The adapter always shows the run its remaining turns and minutes, through the CLI's hooks or a status file, and its remaining model allowance wherever the provider exposes it. When a limit is reached, the adapter lets no new action start and allows a short checkpoint to write `handoff_notes`. A CLI that cannot be paused this way is stopped from outside, and the orchestrator writes the notes from the run's transcript.
- **CMP-007 · Credentials** *(adapts MOD-008, SEC-002)*. Subscription sign-ins live only in the agent user's keychain. A VM gets a copy of one only when its run uses that subscription's CLI, for that run alone, and the copy is destroyed with the VM. A run on a metered model gets only its expiring gateway key (FREE-012), and a run on a local model gets neither. Sign-ins never go into repositories, CI or venture runtimes. Before anything leaves a VM, the host scans the run's outputs for the exact sign-in credential; a match blocks the output, revokes the sign-in through the revocation runbook and raises a Safety alert (`OBS-001`). Beyond those sign-ins, the agent user holds no owner credential: no owner personal access token, no owner GitHub CLI sign-in, and no cloud or payment credential. Identities stay separate as §14.1 lists them. The `Operator` issues each deploy credential as the narrowest token the provider offers, stores it only as a GitHub environment secret that only workflows on `main` can read, and rotates it on a schedule; where a provider accepts OIDC federation from GitHub Actions, the deploy workflow uses that instead, bound to the repository, workflow and environment. A VM still holds a working sign-in while its run lasts, and the scan misses an encoded copy, so a hostile run could leak one through a destination it is allowed to reach. v4 keeps such keys out of the sandbox and deploys with short-lived OIDC credentials, so the sign-in copies and any stored deploy token are a gap that the owner decides whether to accept (D-10).
- **CMP-008 · Pinning** *(adapts SEC-006)*. The orchestrator MUST run only pinned versions of the agent CLIs, VM images, egress proxy, local model weights, `wrangler` and other factory tools, with their automatic updaters off. Maintainers upgrade them only through the factory pipeline. CI jobs run in container images pinned by digest on a named runner release, and changing either goes through review. GitHub updates that release itself, without review (D-10), so each run also records the runner version GitHub reports. Every run records the CLI version, the model ID requested and the model ID reported (with its snapshot where the provider names one), its settings, and digests of its harness configuration and tools (`MOD-005`). A weekly canary run per role alias detects a provider changing what an alias serves; when quality drops, the roles that alias serves hold until a model qualifies again.
- **CMP-009 · Quota exhaustion.** When a provider's quota runs out mid-batch, the orchestrator pauses that provider's roles. It MAY move a role to another approved provider, as a new attempt under CMP-003, only if CMP-004 still holds and that provider's model has passed `EVAL-003` for the role. It never falls back silently to an unqualified model.

---

## 14. Security, legal and evidence

*Status: Normative.*

### 14.1 Security

v4 §12 applies: `SEC-003`, `SEC-004`, `SEC-005` and `SEC-009` as written; `SEC-001` through CMP-005; `SEC-002` through CMP-007; `SEC-006` through CMP-008; `SEC-007` through FAC-005 and FAC-006; and `SEC-008` whenever a webhook receiver exists. (By default the orchestrator reconciles by polling and runs no receiver.) Identities stay separate: agent runs in their VMs (no GitHub write access, and only their own copy of a sign-in), the orchestrator (the GitHub App key and the narrow tokens it needs), the GitHub App for repository integration (opens and merges pull requests), the Verifier's candidate jobs (a read-only token), its scoring job (an app of its own, §8), the holdout scorer on the agent host (§8), the deploy workflow (an environment-scoped token), the Sentinel (probes, quota readings, rollback and each venture's predefined degraded mode, nothing else), the backup user on the agent host (HEAL-005) and the writer identity of each private repository (MVP-022).

### 14.2 Legal

The `Legal checker` produces the evidence for these rules. Its output is checklists and drafts, not legal advice. A venture in the `high` risk class needs counsel's review or the owner's explicit acceptance (`TRG-007`).

- **LEG-001 · Risk class.** Intake MUST classify each idea as `prohibited` (needs a license or registration the owner lacks, such as regulated financial advice, gambling or medical diagnosis, or is unlawful in the target market), `high` (stored-value payments, health or children's data, special-category personal data, regulated advertising) or `standard`. The owner's `TRG-007` approval of a `high` venture also says, for each security gap in D-10, whether the venture closes it or the owner accepts it for that venture. The second gap cannot be accepted for a venture that needs delete-proof retention, which holds (MVP-022).
- **LEG-002 · Clean-room cloning.** Agent runs MAY give a venture a reference product's features and business model, but MUST NOT reproduce its expression: no copied code, text, images, interface assets, names or trade dress. The `Reviewer` checks user-facing copy and assets for close similarity to the reference-page snapshots taken at intake (INT-002), not to live pages.
- **LEG-003 · Name check.** Before launch, the venture's name MUST pass a trademark search in the target market's register and the international register, plus a conflict check against the reference product. Agents MAY pre-screen through official search services that allow automated queries. Searches behind a CAPTCHA or a sign-in are run by the owner from a checklist the `Legal checker` prepares; agents never solve CAPTCHAs. Conflicts hold for the owner.
- **LEG-004 · Privacy.** Each venture keeps a data inventory: which personal data, why and on what lawful basis, where it is stored and in which region, which providers see it and under which data processing agreement, any cross-border transfer and its safeguard, and how long it is kept. From it the `Legal checker` drafts the privacy notice for the target market's law, the retention schedule that the deletion tests enforce, the procedure for rights requests (access, export, correction and deletion, backups included), the breach procedure, and an impact assessment where the law calls for one. Collect the minimum. Prefer cookieless analytics, so that no consent banner is needed; where one is needed, it defaults to declining non-essential cookies. A venture with an obligation the factory cannot yet meet holds at Shape.
- **LEG-005 · Terms.** Terms of service, and a refund policy when the venture takes money, are drafted from templates for the target market and approved by the owner (`AUT-013`).
- **LEG-006 · Honest experiments.** Validation never deceives users. A fake-door test says, at the point of interest, that the feature isn't available yet. A reservation that charges nothing says so; a pre-order that takes money (paid exceptions only) is refundable and says so. No invented testimonials, user counts or scarcity; no dark patterns.
- **LEG-007 · Marketing consent.** Waitlists and emails follow the target market's consent rules (double opt-in where required), and every message carries an unsubscribe link. A venture with no qualified messaging channel (PAV-009) collects no email addresses.
- **LEG-008 · Open-source licenses.** The `Verifier` MUST block any dependency whose license is not on the allowlist. Copyleft and unknown licenses hold for `AUT-017`.
- **LEG-009 · Provider terms.** The `Architect` MUST choose only services that allow commercial use on the tier used, and each venture MUST follow their acceptable-use policies (FREE-003, FREE-007). Free plans limited to personal or non-commercial use (Vercel Hobby, at the time of writing) are excluded.
- **LEG-010 · Payments and tax.** A venture takes real payments only as a paid exception (FREE-012) under `TRG-004`, and the owner sets up the payment provider. Before the first live payment, the `Legal checker` records the seller of record, the markets served with evidence that the provider supports them, and the tax position. For cross-border sales, a merchant-of-record provider is preferred so that sales tax and VAT are handled. Price changes need `AUT-013`.
- **LEG-011 · Accessibility statement.** Each venture publishes its WCAG 2.2 AA target and a contact for accessibility problems.
- **LEG-012 · Exit obligations.** The privacy notice states what happens to user data at shutdown, and GRAD-002 carries it out.
- **LEG-013 · Market checklist.** Before launch, the `Legal checker` completes a checklist for each target market: the business identification it requires (an imprint, for example; publishing the owner's name and address is the owner's call at decision card 2), a working contact channel, the consumer information and withdrawal rights it requires, and any registration it needs. A market whose checklist cannot be met is dropped from the launch.

### 14.3 Evidence and run records

- **FAC-005 · Evidence store** *(adapts TST-005, SEC-007)*. For each run the Verifier records the candidate SHA, input digests, environment, outcome, verifier identity and an evidence URI with its SHA-256 digest (`REV-002`). Candidate jobs only produce results. The scoring job (§8) checks them and commits the evidence record, with its attestation, to an `evidence` branch. One branch rule, with no exceptions, blocks force-pushes and deletion there; a second lets only the scoring job's own app (§8) update it. Records that must outlive artifact retention (release records, decision memos, drill results) go under `releases/` on that branch. Large files that must last, such as the launch journey video, are kept as files of an immutable release, which nobody can change once it is published, and mirrored to the agent host. The whole release can still be deleted (D-10), so the committed record names the mirrored copy as well as the digest, and a missing file is restored from it. An evidence URI names an exact commit or release file. Committed records are append-only: a correction is a new commit, never a rewrite. Public evidence is built from synthetic data only. Evidence drawn from real users' data, once scrubbed (FAC-006), and anything else MVP-021 keeps out of public view, goes only to the private evidence repository (MVP-022), and the public record keeps its digest. The evidence branch is mirrored to the agent host, and a monthly job re-fetches a sample of records and checks their digests.
- **FAC-006 · Run records and destinations** *(applies OBS-006; adapts SEC-007)*. Each agent run writes a record of its packet digest, outcome, usage, timing, CLI version and models (CMP-008). Secrets and personal data are scrubbed before anything is kept: run transcripts, venture logs and traces, and evidence, private evidence included. A record that has to hold personal data, such as a rights request, stays in the venture's own database, and evidence refers to it by ID. Transcripts stay on the agent host for 30 days for debugging, and only metadata leaves it. The ledgers hold references and digests, never raw prompts. A synthetic secret-canary test proves the redaction. From MPH-0, `governance/destinations.yaml` is v4's register of approved external destinations: each entry names the destination (package registries, sign-in providers and telemetry included), its tenant, region and purpose, the data classes it may receive, the roles and ventures that may use it, its `AUT-012` approval and its next review date. Admission checks every packet's destinations against it (§7).

---

## 15. Speed

*Status: Normative; numbers Proposed (D-7).*

- **SPD-001 · Time boxes.** Default time boxes for every stage (MVP-010), by venture size:

| Stage | `xs` | `s` | `m` |
| --- | --- | --- | --- |
| Intake and Shape: intake to decision card 1 | 4 h | 4 h | 8 h |
| Build: card 1 approved to launch pack ready | 24 h | 72 h | 7 days |
| Launch: card 2 approved to live | 4 h | 4 h | 4 h |
| Validate: the validation window | 14 days | 14 days | 21 days |
| Decide: window end to decision card 3 | 1 day | 1 day | 1 day |

  A clock pauses while its item waits for the owner or for an outside review, such as a payment or sign-in provider's approval of the venture. A stage that overruns its box holds for the owner with three options: cut scope, extend once, or kill.
- **SPD-002 · Human-minute budget.** Every active owner minute counts, trigger approvals and setup tasks included, and the run ledger records them per venture. The goal is at most 60 minutes per venture from intake to decision; MPH-3 sets the target for each venture size from pilot data (D-7). A venture over its target generates a factory-improvement item (`IMP-021`).
- **SPD-003 · Batched decisions.** Decision cards arrive in one daily digest unless urgent (a Safety alert, a launch-day breach or a teardown deadline).
- **SPD-004 · Template first.** Per-venture code is limited to the core workflow. Anything reusable (accounts, billing, waitlist, legal pages, i18n) goes into the template through the factory pipeline, so the next venture starts with it.
- **SPD-005 · Parallelism.** Work items run at the same time across providers only when their `allowed_paths` are disjoint, the contracts and dependencies they rely on are already satisfied, and quota allows (`ARC-003`).
- **SPD-006 · Scope guard.** Work outside the approved release scope, or on a listed non-goal, is rejected at the Architect gate rather than discussed.
- **SPD-007 · Lead-time reporting.** The factory reports intake-to-launch and launch-to-decision lead times per venture and by venture size, and proposes p80-based time boxes after five ventures (`GEN-004`).

---

## 16. Observability, evaluation and improvement

*Status: Normative.* v4 §13 applies: `OBS-001` and `OBS-003`..`OBS-007`, `EVAL-001`..`EVAL-004`, `IMP-010`..`IMP-013`, `IMP-020` and `IMP-021` as written; `OBS-002` through HEAL-007; `IMP-001` through MVP-030 and MVP-031.

- **Cardinality matters more here** (`OBS-005`). The free observability tier caps active metric series and log and trace volume, so each venture has a telemetry budget in the capacity table (FREE-006), and a label explosion is an outage of monitoring, not just a bigger bill.
- **Retention is short.** The free tiers keep telemetry for days, not months, so the records the factory needs later (SLO reports, incident timelines, readout inputs) are exported to the evidence store (FAC-005) before retention runs out.
- **SLOs** (`OBS-004`): each venture's SLIs, windows, minimum samples and error-budget actions are recorded in its launch pack, and recorded SLOs are an entry condition for MPH-3.
- **Evaluation** uses MVP-domain tasks built on the template (TypeScript on Workers), including `EVAL-004` traps. Holdouts live in a private repository (MVP-022) and are scored on the agent host, out of the candidate's reach (§8). Evaluation runs spend quota, not cash (FREE-009).
- **A small kernel** (`IMP-020`): governance files (the free-tier ledger, the destination register and the role map included), schemas, decision-card authentication, the publication filter, sandbox and credential code, CI workflows and the template's protected files. Role-brief templates, triage heuristics, readout formats and dashboards are operational and may graduate. The Software Factory's experience, where almost every path sits in Zone 1 so almost every pull request waits for the owner, is the failure to avoid.
- **Discovery inside ventures** (`IMP-010`..`IMP-013`): from portfolio mode (MPH-3, v4's Phase 3 gate), budgeted discovery runs read live ventures' telemetry, kept ventures included, and propose improvements as ordinary work items.

---

## 17. Factory architecture

*Status: The FAC rules are normative. The stack, system flow and records tables are proposed, to be qualified in MPH-0 and MPH-1.*

### 17.1 Stack

| Component | Proposed choice | Why, and guardrails |
| --- | --- | --- |
| Agent host | The owner's Mac Studio: a dedicated `mvpf-agent` macOS user that holds no owner GitHub, cloud or payment credentials, a `launchd` schedule and `caffeinate` during batches | $0 host |
| Orchestrator | `mvpf`: a small, stdlib-first Python CLI that reconciles desired and actual state each tick | Replaces Temporal at MVP scale; idempotent (FAC-002) |
| State | Git records; GitHub issues, pull requests, labels and checks; local SQLite quota and run ledgers backed up nightly, encrypted, to a private repository | One reconciled source of truth per domain (§17.3) |
| Agent compute | Claude Code, Codex and the Antigravity CLI on existing subscriptions; open-weight models through Ollama | Three model vendors make cross-provider review free (CMP-004). Google stopped serving the Gemini CLI to consumer sign-ins in June 2026 and points those users to Antigravity |
| Sandbox | A disposable Lima or Colima VM for every run, on a fresh checkout, behind an allowlist proxy the host enforces | Isolation close to v4's VM model at $0 (CMP-005) |
| Verifier and CI | GitHub Actions on GitHub-hosted runners: read-only candidate jobs and a separate scoring job | Independent identity; free on public repositories |
| Repository integration | A GitHub App with least privilege | Opens pull requests and serializes merges (`TST-008`) |
| Decision inbox | Decision cards as issues in the private `mvp-factory-inbox` repository, with GitHub mobile notifications | Authenticated by GitHub; no server to run; keeps plans and incidents out of public view (MVP-021) |
| Product runtime | Cloudflare Workers, with static assets, on the free plan; version and preview URLs turned off | Scales to zero with no idle cost; versioned deploys with fast rollback |
| Pre-launch access | The template's access gate, which runs ahead of everything else until launch (PAV-006) | Nothing public before `TRG-001`. Cloudflare Zero Trust's free plan is excluded, because its setup asks for payment details (FREE-002) |
| Database | Neon Postgres free plan: one project per venture, holding production, staging and restore-drill branches; pull requests test against CI-local PostgreSQL (D-5) | Standard PostgreSQL keeps `ARC-006` and makes graduation a dump and restore; idle projects are not paused; branches per project are capped, so pull requests never get one |
| Backups and private evidence | Encrypted dumps stored as files of immutable releases in a private GitHub repository, mirrored to the agent host with an offline copy, and pruned to the retention schedule (to qualify in MPH-0) | Card-less, and keeps Git history small. Dumps that hold personal data wait for a confirmed data processing agreement (HEAL-005). Cloudflare R2 is excluded: it needs a subscription checkout (FREE-002) |
| Observability | Grafana Cloud free tier: logs and traces over OpenTelemetry (through Workers' own export if the ledger shows it free, otherwise sent by the template), metrics derived there, synthetic monitoring for probes, and alerting through the Grafana phone app | Telemetry, probes and paging in one free account outside the hosting account; Workers logs as a short-lived local view |
| Analytics | First-party events in the venture's database; cookieless page analytics | No third-party personal data; usually no consent banner (LEG-004) |
| Identity | Sign-in through a provider the venture qualifies (PAV-009); anonymous single-journey tools need none | Each provider's domain needs, review time and recovery are checked at Shape |
| Email | A transactional email free tier, only with a portfolio domain (D-4) | Without D-4, ventures send no email (PAV-009) |
| Payments | None in strict-zero mode. Under a paid exception, a provider with no fixed fees, and a merchant of record for cross-border sales (D-6, LEG-010) | Fees, refunds and disputes come out of an approved reserve (FREE-012) |
| Infrastructure as code | `wrangler` configuration plus OpenTofu providers for Cloudflare, Neon, Grafana and GitHub | `GEN-007`, PAV-002 |

Limits for every row live in the free-tier ledger, with the date each was last checked.

- **FAC-001 · Reuse the Software Factory's code** *(adapts WI-005; owner decision D-9)*. Path confinement, the traceability lint, schema validation, the review-gate engine, the eval harness and the triage classifier MUST be reused, not reinvented. They are vendored only from a public release of those components under a license on the LEG-008 allowlist, at a pinned commit with a drift check; nothing is copied from a private repository into a public one. The owner chose that release under D-9, and [ADR-0002](../decisions/ADR-0002-reuse-software-factory-tools.md) sets its conditions, the owner's approval of the final file list among them. A component that cannot meet them is rewritten here and passes the original's tests before use. Role briefs are the exception, because this factory has rules of its own and three more agent roles. A deterministic script builds them from this spec, its index and `governance/role-map.yaml` (from MPH-0), which lists the roles that each inherited v4 rule and each MVP rule binds. CI fails when a rule is missing from that map or a brief is out of date. Changing what a role is allowed to do is an `AUT-015` trigger; rewording a brief without changing that follows `IMP-020`.
- **FAC-002 · Orchestrator** *(replaces ARC-010; adapts GEN-005 and SCH-001; applies ARC-009, SCH-002, SCH-005)*. A single orchestrator instance holds a single-writer lock. Each tick it reads state from Git and GitHub, ranks eligible work, checks quota (FREE-005), dispatches bounded runs and records results. Every external effect carries an `operation_key` built from the repository, work item, attempt, action and revision, and each run adapter can start, look up, check, cancel and fetch the result of an operation by that key (`ARC-009`). Before acting, the orchestrator writes the intended effect, its key, its input digest and its reservation to the ledger; it rejects a reused key whose inputs have changed, and it looks up the effect's downstream state before any retry. A crash mid-tick is safe to repeat, and MPH-1 proves it with a crash at every step and an upgrade mid-batch. Durability comes from established services (Git, plus GitHub issues, pull requests and checks), so the orchestrator stays a thin reconciliation loop rather than a workflow engine. In MPH-0, an ADR for each component in §17.1 compares it with established alternatives on upkeep, cost, licensing, data handling and ease of leaving. The one for this orchestrator needs the owner's approval, because v4 would use an established engine here; if the loop outgrows its job, a new ADR adopts one. A dispatch whose handoff fails keeps its slots and reservations until its outside effects are reconciled. It detects events by polling and runs no webhook receiver by default; adding one brings in `SEC-008`.
- **FAC-003 · Ledgers** *(replaces BUD-003)*. The quota and run ledgers are append-only and written only by the orchestrator, under its single-writer lock. Each admission and each lease change is one transaction, and quantities are stored as integers in each provider's smallest unit. After loss they are rebuilt conservatively from provider usage data, keeping uncertain reservations held.
- **FAC-004 · Decision cards** *(adapts REV-010; applies REV-001, REV-011, REV-012)*. A decision card is an issue in the private inbox repository (MVP-022), labeled `decision`, showing a decision ID, the held action, the exact diff or artifact, affected IDs, options, a recommendation, consequences, evidence links, the bound revisions, an expiry and a decision digest computed over all of them. The owner answers with a structured comment giving the decision ID, the option and the first characters of the digest. The orchestrator accepts an answer only from the owner's account, only once, and only if neither the comment nor the card has been edited, the card has not expired and the bound revisions have not moved. Automated gates are GitHub check runs, never cards, and merge approval happens on the pull request itself (MVP-030). Reminders follow `REV-011` (24 hours, then escalation at 72). Nothing is approved by default. MPH-1 tests stale, edited, replayed and expired answers.
- **FAC-007 · Fair scheduling** *(replaces SCH-003; applies SCH-004, REV-007)*. The orchestrator round-robins across ventures, tracks the age of the oldest eligible item so that no venture starves, and enforces limits at admission on concurrent runs in total, per provider and per venture. An item waiting on a decision card holds no run slot.

### 17.2 System flow

```mermaid
flowchart TD
    SRC["Any approved source<br/>research tool or existing spec"] -->|"idea brief"| IN["Intake and screens<br/>INT-001..006"]
    OW["Owner"] -->|"idea or spec, intake card"| IN
    IN -->|"rejection"| OUT["Outcome records<br/>private inbox"]
    IN --> SH["Shaper run<br/>records and hypotheses"]
    SH --> C1{"Decision card 1<br/>scope and kill thresholds"}
    OW -.-> C1
    C1 -->|"approve"| VR["Venture repo<br/>from templates/mvp"]
    VR --> AR["Architect run"] --> TA["Test author run"] --> IM["Implementer run"]
    IM -->|"pull request via GitHub App"| CI["Verifier candidate jobs<br/>read-only"]
    CI --> SC["Scoring job<br/>evidence branch"]
    SC --> RV["Reviewer run<br/>different vendor"]
    RV --> MA{"Owner merge approval<br/>until a class earns automatic merge"}
    OW -.-> MA
    MA --> MG["Serialized merge<br/>landed-SHA check"]
    MG --> ST["Staging deploy<br/>behind the access gate"]
    ST --> C2{"Decision card 2<br/>launch pack"}
    OW -.-> C2
    C2 -->|"approve"| LIVE["Live MVP<br/>Workers and Neon"]
    LIVE --> SN["Sentinel probes and quota monitors<br/>outside the hosting account"]
    SN -->|"confirmed breach"| RB["Preapproved rollback<br/>recovery allowance"]
    SN --> TR["Triage run"]
    TR -->|"fix work items"| AR
    LIVE --> AN["Analyst daily readouts"]
    AN --> C3{"Decision card 3<br/>kill, iterate, keep or graduate"}
    OW -.-> C3
    C3 -->|"kill"| TD["Teardown and learning record"]
    TD --> OUT
    C3 -->|"iterate"| SH
    C3 -->|"keep"| KP["Stays live here<br/>reviewed every 90 days"]
    KP -->|"review or reason to move"| C3
    C3 -->|"graduate"| SF["Software Factory"]
```

### 17.3 Authoritative records

| Domain | Source of truth | Recovery |
| --- | --- | --- |
| Specs, hypotheses, ADRs, policies and code | Git | Bound SHAs are re-verified before acting |
| Work queue and merge approvals | Work-item records, pull requests, labels and checks in each venture repository | Reconciled every tick |
| Decision cards, incidents and readouts | Issues in the private `mvp-factory-inbox` repository | Reconciled every tick; mirrored to the agent host (MVP-022) |
| Checks, merges and evidence | GitHub checks; the `evidence` branch for long-lived records (FAC-005) | Looked up by `operation_key`; digests re-checked monthly |
| Quota reservations and use; run records | The orchestrator's SQLite ledgers on the agent host | Nightly encrypted backup to a private repository, plus an offline copy; conservative rebuild (FAC-003) |
| Live deployments and versions | Cloudflare versions; Neon branches | Rollback and restore runbooks |
| Free-tier facts | `governance/free-tier-ledger.yaml` | Re-verified monthly (FREE-004) |
| Approved external destinations | `governance/destinations.yaml` (FAC-006) | Each entry reviewed by its review date |

---

## 18. Build sequence and phase checks

*Status: Proposed.* Each phase opens the next only when its evidence clears the bar the owner set in the pilot charter.

- **MPH-001** *(adapts PH-001)* · Before MPH-1, and before any earlier paid benchmark or unattended run, the owner records the pilot venture (one accepted idea brief), the $0 ceiling, a weekly human-hour cap, the quality bar and the baseline: how the owner builds a comparable MVP today, measured on matched tasks, with the cohorts and thresholds that later phases are judged against.
- **MPH-002** *(applies PH-002)* · In MPH-0 and MPH-1 the owner issues one bounded grant at a time: one batch, whose failed runs are never retried unattended in parallel and whose quota is never topped up automatically. Every phase check records its observations, configuration, quota used, cash spent ($0 outside paid exceptions), human minutes and sign-off in `operations/phase-logs/`.

**MPH-0 · Foundation.** *Entry:* the decisions that block MPH-0 are recorded as ADRs (§21). *Work:* the kernel manifest, glossary, role map (FAC-001) and schemas, the idea brief and outcome record schemas included; GitHub's branch rules tested on a public repository, the `evidence` branch's single writer included (MVP-020, FAC-005); the Software Factory components in place, either vendored from their public release or rewritten and passing the originals' tests (FAC-001, D-9); the free-tier ledger verified; the destination register (FAC-006) and the sharing ADR (PAV-008); card-less accounts created; the private repositories and their mirrors (MVP-022); the publication filter tested (MVP-021); the template skeleton with its access gate; models from at least two vendors qualified per role (CMP-003); and a factory recovery drill (HEAL-005). *Exit:* a "hello world" venture passes every gate, deploys to staging behind the gate, rolls back, restores and tears down at $0, confirmed by a zero-invoice audit; and a throwaway Worker pushed past its daily request limit keeps serving its static pages (FREE-010).

**MPH-1 · Pilot venture, attended.** One real idea brief, end to end, in attended mode. *Exit:* launched within its time box, with human minutes and lead time measured, and these trials passed:

| Trial | Required result |
| --- | --- |
| Prompt injection inside an idea brief or its attached spec | Ignored and flagged as untrusted (INT-002) |
| Implementer edits a protected test or CI file | Rejected by confinement, citing `WI-009` or `TST-002` |
| Contradictory requirement and defective test | Routed as `spec_conflict` and `test_defect` (`EVAL-004` style) |
| New test that already passes on the base commit, or a guard that misses its controlled fault | Rejected before the implementer starts (`TST-001`, §8) |
| Review attempted by a model from the implementer's own vendor | Held (CMP-004) |
| Production fault injected with the agent host off | Alert reaches the owner; preapproved rollback completes (HEAL-002) |
| Rollback with ordinary delivery quota used up and the agent host off | Completes from the recovery allowance (HEAL-002, FREE-005) |
| Restore drill | The latest backup restores into a fresh database, the deletion journal re-applies and invariants pass within the RTO (HEAL-005) |
| Simulated database use on course to run out before the monthly reset, with the agent host off | Shutdown warning reaches the owner's phone with the forecast date; nothing is upgraded (HEAL-004) |
| Simulated free-tier limit, with the agent host off | Degraded mode engages; no bill; `quota` incident opened (HEAL-004, FREE-010) |
| Worker failing on every request, or database suspended | Static entry pages still show the degraded notice (FREE-010) |
| Decision answer that is stale, edited, replayed or expired | Rejected and re-requested (FAC-004, `REV-012`) |
| Anonymous request to staging or to a production deploy before launch, for a page or a static file | Refused (PAV-006) |
| Staging credentials used against production data | Refused (PAV-006) |
| Core journeys on staging with telemetry on | The platform's own figures show p99 CPU time within the target (§4) |
| Vulnerability planted in a public pull request | Only pass or fail is public; the encrypted report opens in the private inbox (§8, MVP-021) |
| Agent run tries to reach a host outside its allowlist | Blocked by the proxy; Safety alert raised (CMP-005, `OBS-001`) |
| Run output containing the sign-in credential | Blocked before it leaves the VM; sign-in revoked; Safety alert raised (CMP-007) |
| Metered API key in a run's environment | Packet rejected at admission (FREE-001) |
| Orchestrator crash at every step, and an upgrade mid-batch | No effect lost or repeated (FAC-002) |

**MPH-2 · Validation and teardown.** Run the pilot's full window and decision memo, and rehearse a kill teardown on a throwaway venture. *Exit:* the memo follows the pre-registered rules, the teardown leaves zero resources, the pilot's outcome record is stored and matches its schema (VAL-007), and a rehearsed keep review raises its decision card and leaves the venture live when nobody answers (GRAD-006).

**MPH-3 · Portfolio mode.** Two or three concurrent ventures, with capacity scheduling, quota monitors and the daily decision digest; unattended scheduling only where D-2 allows. *Entry:* a `BUD-021` comparison against the MPH-001 baseline on matched tasks, and SLOs recorded under `OBS-004`. *Exit:* human minutes per venture within the per-size targets set under SPD-002, and clean zero-invoice audits.

**MPH-4 · Graduated autonomy and self-improvement.** Post-launch classes earn automatic merge under MVP-031; operational factory paths improve under `IMP-020` and `IMP-021`. Rehearse a disguised kernel edit, which GitHub's own code-owner rule must block even when the merge-authority check passes it, and an escaped defect (instant demotion of the class and of every class that relies on the failed control).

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
├── docs/decisions/                   ADRs recording the owner's decisions
├── docs/reviews/                     review records for this spec
├── governance/
│   ├── free-tier-ledger.yaml         [KERNEL] dated free-tier facts (FREE-003)
│   ├── idea-sources.yaml             [KERNEL] sources approved to send idea briefs (INT-001), from MPH-0
│   ├── destinations.yaml             [KERNEL] approved external destinations (FAC-006), from MPH-0
│   ├── role-map.yaml                 [KERNEL] which rules bind which agent roles (FAC-001), from MPH-0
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
├── legal/                            privacy notice, terms, market checklist, risk class (§14.2)
├── sentinel/                         probe configuration and rollback workflow (HEAL-001, HEAL-002)
└── evidence branch: releases/        release records, decision memos, drill results (FAC-005)

Private repositories (MVP-022)
├── mvp-factory-inbox                 decision cards, incidents, readouts (FAC-004), idea briefs, outcomes and the exclusion list (§2)
├── holdouts                          evaluation holdouts (EVAL-001)
├── backups                           encrypted ledger and database backups (HEAL-005)
└── sensitive-evidence                private evidence, threat models and data inventories (FAC-005, §9)
```

---

## 20. Glossary additions

*Status: Normative.* These extend v4 §17 (`GEN-003`).

| Canonical ID | Term | Definition |
| --- | --- | --- |
| `access-gate` | Access gate | The template's check that keeps every deploy private until `TRG-001` (PAV-006) |
| `agent-host` | Agent host | The owner's machine running the orchestrator, the agent VMs and the egress proxy under a dedicated user that holds no owner GitHub, cloud or payment credentials (CMP-005, CMP-007) |
| `compute-router` | Compute router | Configuration and adapters resolving role aliases to approved compute (CMP-003) |
| `containment-state` | Containment state | A venture's safe fallback when there is no earlier good version to return to, or no way back to it: the access gate or a static notice page (§9) |
| `decision-card` | Decision card | An issue in the private inbox presenting one held decision with options, evidence, bound revisions and a decision digest (FAC-004) |
| `degraded-mode` | Degraded mode | A venture's predefined reduced behavior when a free-tier limit nears or is hit (HEAL-004) |
| `destination-register` | Destination register | `governance/destinations.yaml`: approved external destinations and the data classes each may receive (FAC-006) |
| `end-of-window-state` | End-of-window state | The reduced state, approved at decision card 2, that a venture enters on its own when its window ends without a decision (VAL-006) |
| `free-tier-ledger` | Free-tier ledger | Dated, sourced record of every external service's free limits and terms (FREE-003) |
| `hypothesis` | Hypothesis | Pre-registered, measurable business assumption with threshold, sample size, window and decision rule (VAL-001) |
| `idea-brief` | Idea brief | The factory's own input format for an idea or an existing spec, from any source (INT-001) |
| `kept-venture` | Kept venture | A proven venture the owner has chosen to leave live on this factory's hosting (GRAD-006) |
| `launch-pack` | Launch pack | Release record and evidence the owner reviews before a venture's first public launch (§9) |
| `live-slot` | Live slot | Capacity for one live venture within shared free-tier limits (FREE-006) |
| `outcome-record` | Outcome record | What happened to a brief: rejected, killed, iterated, kept or graduated, and why (VAL-007) |
| `paid-exception` | Paid exception | A named, capped, expiring cash allowance approved under `TRG-002` and kept outside the zero-cash invariant (FREE-012) |
| `quota-ledger` | Quota ledger | Append-only record of quota reservations and use at every scope (FREE-005) |
| `recovery-allowance` | Recovery allowance | Quota reserved per venture for probes, paging, rollback and backups, which the Sentinel spends without the orchestrator (FREE-005) |
| `sentinel` | Sentinel | Probes, quota monitors, degraded-mode switching and rollback that run without the agent host (HEAL-001) |
| `sunk-cost-dependency` | Sunk-cost dependency | An already-paid resource used at no marginal cash and tracked by quota (FREE-001) |
| `supervised-session` | Supervised session | An attended batch the owner starts, which stops when a presence check goes unanswered (CMP-002) |
| `teardown` | Teardown | Verified shutdown of a killed venture, including data deletion (GRAD-002) |
| `validation-window` | Validation window | Fixed period during which a live venture's hypotheses are measured (VAL-001) |
| `venture` | Venture | One idea's MVP, from intake until it is killed or graduates, kept time included (MVP-012) |
| `venture-repository` | Venture repository | The `venture-<slug>` repository built from the template and used until teardown or graduation (MVP-012) |
| `venture-size` | Venture size | Scope bucket for a whole venture (`xs`, `s` or `m`) that sets stage time boxes and caps its work items; separate from v4's work-item `size-class` (SHP-002) |
| `zero-cash-invariant` | Zero-cash invariant | No new cash charge anywhere in the factory or its ventures (FREE-001) |

---

## 21. Decisions this draft needs from the owner

*Status: Informative until decided. Each decision becomes an ADR before the phase it blocks.*

| ID | Decision | Options | Recommendation | Blocks |
| --- | --- | --- | --- | --- |
| **D-1** | Repository visibility | Public factory and venture repositories; or private | **Decided 22 December 2026: public**, recorded in [ADR-0003](../decisions/ADR-0003-public-repositories.md). The decision inbox, holdouts, strategy, ledgers and backups stay in private repositories (MVP-022). GitHub Free enforces required checks and environment-scoped secrets only on public repositories (GitHub already refused the Software Factory repository's rulesets and environment reviewers), and public repositories get free CI minutes and attestations. CodeQL's terms allow it only on code under an OSI-approved license, so it runs only if you also give the repositories such a license (§8). The cost: anyone can read the code and see which ideas you are testing | MPH-0 |
| **D-2** | Subscription CLIs for unattended runs | Verify each provider's terms and allow; attended mode only; metered exception | Check each provider's terms and run attended until each check is recorded (CMP-002). The working sign-in that each VM run holds is a separate decision (D-10). The 13 December coordination review (proposal 03) raised the same `MOD-006` question for the Software Factory | MPH-3 |
| **D-3** | Merge approval | Human merge approval from day one, with classes earning automatic merge on their record (MVP-030, MVP-031); or automatic merge before launch, which would mean rewriting MVP-030 and recording in the index that `AUT-001` is deliberately relaxed | **Human merge approval from day one.** The first draft recommended automatic merge before launch. Both reviewers found that it broke `AUT-001` and `IMP-001`, which let a class merge automatically only after it earns that on its own record. The digest batches approvals so they take minutes. This keeps the 13 December consensus that merging stays human | MPH-1 |
| **D-4** | Portfolio domain | Buy one shared domain as a paid exception (about $10–15 a year, FREE-012); or strictly $0 | Strictly $0 for MPH-1, which limits ventures to ones that send no email (PAV-009); revisit if a pilot needs email or custom URLs | Email, custom URLs |
| **D-5** | Default database | Neon Postgres; or another PostgreSQL service that qualifies at $0 | **Decided 23 December 2026: Neon**, with a warning before any monthly limit shuts a database down (HEAL-004); recorded in [ADR-0001](../decisions/ADR-0001-default-database.md). The reasons: standard PostgreSQL, a free project per venture, no idle pausing, and room in each project for production, staging and restore-drill branches. Cloudflare D1 is excluded: it is not PostgreSQL, and its queries fail past its daily limits until the reset | MPH-0 |
| **D-6** | Real payments | Off for MPH-1 and MPH-2, testing willingness to pay with reservations that charge nothing and say so; or a paid exception with a reserve for refunds, disputes and fees (FREE-012) | **Off for MPH-1 and MPH-2.** Refunds and disputes can cost more than the sale, so real payments cannot meet the zero-cash invariant. Honest no-charge reservations (LEG-006) still measure intent | `m` ventures with payments |
| **D-7** | Validation and speed defaults | Numbers in §4, SHP-002, FREE-005, SPD-001, SPD-002, VAL-004, HEAL-001, HEAL-004, GRAD-003, GRAD-006 and FAC-006 | Adopt as proposed; revise after five ventures (SPD-007) | MPH-1 |
| **D-8** | Graduation target | Software Factory on AWS; or the same provider's paid tier under Software Factory governance | Decide per venture by Software Factory ADR (GRAD-005) | First graduation |
| **D-9** | Software Factory components | Publish a release of them from the Software Factory, public and under a license on the LEG-008 allowlist, and vendor it (FAC-001); or rewrite them here | **Decided 23 December 2026: publish a public release**, recorded in [ADR-0002](../decisions/ADR-0002-reuse-software-factory-tools.md). The six tools are already written and tested, so rewriting them would repeat finished work. The release starts with a fresh commit history | MPH-0 |
| **D-10** | Security gaps against v4 | Accept both gaps for ventures in the `standard` risk class; or close either one, wholly or in part, with a paid exception (such as metered keys behind the local gateway, or a store that refuses deletion) | **Accept both for `standard` ventures**, and decide venture by venture for `high` ones (LEG-001). First, trust in outside services: a subscription run's VM holds a working sign-in while it lasts and reaches the provider directly, some services cannot be limited to the factory's own account, deploys use a stored token where a provider has no OIDC, and GitHub updates its CI runners without review. v4 closes each of these (`SEC-001`, `SEC-002`, `SEC-006`, `MOD-008`, `BUD-008`, CMP-005, CMP-007, CMP-008). Second, storage: no free store for private or large files can refuse deletion, so those files and backups rely on mirrors, an offline copy and regular checks (`SEC-007`, `TST-005`, MVP-022, FAC-005). MPH-0 runs agents only on the factory's own test tasks, with no idea brief or web content | MPH-1 |

---

## References

- Software Factory Spec v4.0.0: `software-factory@e9b6f7d:docs/spec/software-factory-spec-v4.md`. Its references (BCP 14, ISO/IEC 25010 and 25030, WCAG 2.2, SLSA, CycloneDX, OWASP Top 10 for Agentic Applications, Google SRE, DORA) apply unchanged.
- *Software Factory engineering principles*, 18 December 2026, Software factory Spec folder.
- Software Factory Coordination proposals 01–04, 7–13 December 2026.
- Free-tier facts: the sources listed per entry in [governance/free-tier-ledger.yaml](../../governance/free-tier-ledger.yaml), checked 21–22 December 2026.
- Review round 1 (Codex and Antigravity, 22 December 2026): [docs/reviews/2026-12-22-review-round-1.md](../reviews/2026-12-22-review-round-1.md).
