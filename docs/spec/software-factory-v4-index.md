# Software Factory v4 index for the MVP Factory

**22 December 2026, revision 3 (after review round 1 and its follow-up check) · Owner: @michaelklics · Status: Draft, normative once the spec is adopted (MVP-002)**

This index covers every normative rule in Software Factory Spec v4.0.0, pinned at `software-factory@e9b6f7d:docs/spec/software-factory-spec-v4.md`. For each rule it says how the rule binds the MVP factory and its ventures, and which MVP rule carries it. It summarizes the rules; it does not restate them. The pinned v4 text is authoritative: a `keep` rule binds in full, including any detail its summary leaves out. This repository does not copy v4, because this repository is public (D-1) and the Software Factory repository is private. A changed row is checked against the pinned v4 text by someone other than its author (MVP-002), because an ID check cannot see a summary that drops a condition.

| Disposition | Meaning | Rules |
| --- | --- | --- |
| `keep` | Binding as written, read with the term substitutions in MVP-006 | 105 |
| `adapt` | Same target, met by the cited MVP rule with a $0 mechanism. A note that starts with **Gap** marks a security or evidence risk that v4 would close, and the owner decides whether to accept it (D-10); any other difference is stated in the note | 32 |
| `replace` | The v4 machinery does not exist here; the cited MVP rule covers the same risk | 4 |
| `conditional` | Binding only when its stated condition arises | 2 |
| **Total** | Every v4 rule ID appears exactly once below; none is dropped | **143** |

Factory CI (MVP-002) fails if a v4 rule is missing here, appears twice, or cites an MVP rule the spec does not define. A dash in the MVP column means the rule binds as written and needs no MVP-specific rule.

---

## 1. Rule-by-rule disposition

### v4 §1 · Scope and conventions (`GEN`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| GEN-001 | Requirement keywords, negatives included, are read under BCP 14; numbered rules and their tables bind, while examples and cost forecasts only inform | keep | MVP-001 | MVP-001 also reads a numbered rule without a keyword as MUST |
| GEN-002 | Every rule has a named actor and a permanent ID, and records cite rule ID and spec version; a retired ID is never reused, and an old record keeps the meaning it had under the version that approved it | adapt | MVP-001, MVP-003 | New families never reuse a v4 prefix; until a spec lint gets every rule its own actor, one that names none binds its family's default actor |
| GEN-003 | Glossary, records and schemas are versioned together; CI rejects unknown versions and dangling IDs | keep | MVP-001 | MVP glossary extends v4 §17 and redefines nothing |
| GEN-004 | Data-dependent rules state a day-one fallback and the evidence that switches them; missing safety, budget or approval inputs hold | keep | FREE-004, SPD-007 | |
| GEN-005 | Use established tools for commodity functions, chosen by weighing cost, licensing, data handling, upkeep and how to leave; keep custom code to the review contract, delegation rules, ledger and role briefs | adapt | FAC-001, FAC-002 | The orchestrator is more custom code than v4 allows, so the owner must approve an ADR that weighs it against established engines (FAC-002). Every other component in §17.1 gets an ADR too, and v4 components are reused from a public release or rewritten here (D-9) |
| GEN-006 | Version numeric thresholds in the runbook or review policies; illustrative numbers need adoption | keep | — | Default profile numbers await adoption (D-7) |
| GEN-007 | Infrastructure, deployment, configuration and policy are reviewed declarative code that names secrets only by their store entry; a console-only setting gets an owner, a desired state and an automated drift check; any break-glass edit records who made it, how far it reaches and when it ends, then goes back into Git | keep | PAV-002 | |
| GEN-008 | Spec upgrades validate versions together; work in flight finishes on its old contract, or pauses, keeps what it has spent and done, moves its references over and reruns the gates that apply; streaks and approvals never widen authority under the new policy without owner sign-off | keep | MVP-002, GRAD-005 | |

### v4 §2 · Development stages (`STG`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| STG-001 | Return a defect to the earliest stage that owns it; tell product failures from environment failures | keep | MVP-011 | Validation evidence routes to Shape |
| STG-002 | Edits to approved requirements or criteria go back through Specify, and a person approves any that narrow scope, relax a target or change a user promise; no agent may get through a gate by weakening what judges it | keep | VAL-002 | Pre-registered thresholds are covered too |
| STG-003 | Triage classifies failures from evidence, not self-report, and routes by failure class | keep | HEAL-003 | Adds a `quota` class |
| STG-004 | Changed bound inputs invalidate downstream decisions and evidence, found through typed dependency links, before dependents advance; when the impact is unclear, everything it might affect holds until an architect or the owner bounds it, and unrelated work continues | keep | — | |

### v4 §3 · Specification model (`SPEC`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| SPEC-001 | Permanent IDs for every product and delivery record; CI validates link and endpoint types | keep | SHP-001 | |
| SPEC-002 | Every criterion has an observable outcome, scope and verification method; behavior is written as EARS or Given/When/Then, numbers state workload, unit, threshold and window, and judgments state a rubric, an evaluator and a due gate | keep | VAL-001 | Hypotheses use the `measurement` method |
| SPEC-003 | Approved vision changes are traced to affected work before it resumes | keep | — | |
| SPEC-004 | Architect runs split approved scope into bounded work items; new capabilities go back to Specify | keep | SHP-003, SPD-006 | |
| SPEC-005 | Size each work item for one reviewable pull request | keep | — | |
| SPEC-006 | CI always rejects dependency cycles and broken links; at Specify every in-scope requirement needs a criterion and method, at Architect every in-scope criterion needs a work item and an evidence owner, and at its due gate its evidence must pass | keep | FAC-001 | The Software Factory's traceability lint, reused or rewritten (D-9) |
| SPEC-007 | Bind each work packet to exact spec, commit, contract, policy and schema revisions | keep | — | |

### v4 §4 · Architecture model (`ARC`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| ARC-001 | Record material decisions as ADRs before dependent work; implementers halt on unrecorded ones | keep | — | |
| ARC-002 | The Architect gate checks trust boundaries, journeys, data ownership, failure semantics, cost, paths and methods | keep | PAV-004 | Operating cost is read as the quota forecast |
| ARC-003 | Independent items may run in parallel when the contracts they rely on are approved and their scopes either don't overlap or stay backward-compatible | keep | SPD-005 | |
| ARC-004 | Ambiguous or contradictory requirements return `spec_conflict` to Specify | keep | — | |
| ARC-005 | The gate may advance reversible internal ADRs; triggers hold for the Approver | keep | — | |
| ARC-006 | Keep cheap exits: standard handlers, PostgreSQL, S3 APIs, OpenTelemetry, isolated provider code | adapt | PAV-003 | Web-standard handlers on Workers; provider bindings behind adapters |
| ARC-007 | New products start from the qualified template (before Phase 3, a recorded pilot setup will do) with no runtime or credential dependency on the factory; sharing resources, or departing from the template, first needs an owner-approved ADR on its blast radius and cost | adapt | PAV-001, PAV-008, MVP-012 | `templates/mvp/` from the first venture on; one sharing ADR covers the portfolio's accounts |
| ARC-008 | Qualify a scale-to-zero database (pause, cold start, limits) before relying on it | adapt | PAV-004 | Widened to every free-tier service |
| ARC-009 | The adapter can start, look up, check, cancel and fetch the result of an operation by its key; intent and reservation are saved before any outside change, and after a lost reply it looks up what happened before retrying | keep | FAC-002 | |
| ARC-010 | Keep Temporal workflows deterministic and replay histories before upgrades | replace | FAC-002 | No Temporal; a crash-safe reconciliation loop |
| ARC-011 | Before unattended operation: daily encrypted off-host backups and versioned evidence, with recovery targets; a restore proven on a clean environment and reconciled with later activity, budget staying held where unsure; and rollback rehearsed with the factory stopped. Financial or regulated products add a continuous archive or an append-only journal kept off the host | adapt | HEAL-005, HEAL-002, FAC-003, FAC-005 | Required before launch; restores go into a fresh database and re-apply deletions; the factory itself is drilled too, and ventures that handle money or regulated data keep an action journal |

### v4 §5 · Quality attributes (`QA`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| QA-001 | Set a quality-attribute applicability profile per product or capability | keep | SHP-004 | MVP default profile in spec §4 |
| QA-002 | Gates check the product attributes plus approved domain extensions | keep | — | Adds validation readiness |
| QA-003 | Set numeric thresholds for the product's own context before gates rely on them | keep | SHP-004 | Portfolio defaults (D-7), confirmed or revised for each venture at Shape |
| QA-004 | Version a check catalog mapping attributes to checks, owners and due stages | keep | — | Spec §4 and §8 seed it |
| QA-010 | Before dispatch, fix whether an item counts toward autonomy measures, and never reclassify it later; report total items, the eligible share, unassisted completions, failed, abandoned and open items, and active human minutes | keep | FREE-011 | |
| QA-011 | Judge autonomy together with acceptance, escapes, lead time, human minutes and the cash each accepted item took, using criteria set before the results are seen | keep | FREE-011 | Cash per accepted item is $0 outside paid exceptions, so quota per accepted item is reported too |

### v4 §6 · Roles, review contract and delegated authority (`REV`, `AUT`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| REV-001 | Record item, stage, actor, time and bound revisions at every gate | keep | FAC-004 | |
| REV-002 | The Verifier records criterion, outcome, evidence URI, digest, issuer and bound subjects | keep | FAC-005 | |
| REV-003 | Every gate emits exactly one outcome: advance, hold or return | keep | — | |
| REV-004 | Hold on pending evidence or human decisions; return defective output to its author stage; evidence can wait only with an approved method, owner and due gate, and release prerequisites never past deployment | keep | — | Launch-pack items are release prerequisites (spec §9) |
| REV-005 | Changed inputs invalidate the decisions they affect and stop dependent work; the Verifier may re-attest something unchanged only after a machine check proves the diff doesn't touch it, and any human decision it does touch is asked for again | keep | — | |
| REV-006 | Checks settle measurable criteria, fresh reviewers judge, the Approver decides triggers | keep | — | |
| REV-007 | Held items release their slots while independent work keeps flowing | keep | FAC-007 | |
| REV-010 | The decision inbox authenticates the Approver and shows the held action with its exact diff or artifact, the requirements it affects, the options with a recommendation and their consequences, the evidence, and when it expires | adapt | FAC-004 | Issues in the private inbox as decision cards, answered by decision ID and digest |
| REV-011 | Remind at 24 hours, escalate at 72, never auto-approve on timeout | keep | FAC-004, SPD-003 | |
| REV-012 | Reject stale, replayed or out-of-scope approvals when bound revisions move | keep | FAC-004, SHP-006 | |
| AUT-001 | Advance without a person only if reversible, inside scope and authorized for the class | keep | MVP-030, MVP-031 | Every class starts at the owner's merge approval (D-3) |
| AUT-002 | External actions, such as first sending code or prompts to a new vendor, need a person's authorization beforehand, not at merge review | keep | CMP-001, FAC-006 | Approvals are recorded in the destination register |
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
| WI-004 | Show each run its remaining model allowance and time; at expiry, halt new actions but allow a very short checkpoint for handoff notes | adapt | CMP-006 | Turns and minutes are always shown, and provider allowance where the provider exposes it; a CLI that cannot be paused is stopped from outside, and the orchestrator writes the notes |
| WI-005 | Generate versioned role briefs from the rule-to-role map with a deterministic script that CI verifies; changing a role's authority is a trigger, while clearer wording takes the operational path (`IMP-020`) | adapt | FAC-001 | Built from this spec, this index and the factory's own role map; adds shaper, analyst and legal-checker briefs |
| WI-006 | Cap attempts and total time per item, and pass earlier failure signatures and review findings to the next run as untrusted context; two identical failures in a row escalate | keep | FREE-005 | Caps per size class in FREE-005's table |
| WI-007 | At exhaustion, hold the item with spend, evidence and options | keep | FAC-004 | Spend is reported as quota |
| WI-008 | Several items failing on one requirement flag it for Specify | keep | — | |
| WI-009 | Repository integration and the Verifier each check the full diff, and allow only paths that the role's permissions, the packet and the base branch's protected manifest all permit | keep | FAC-001 | The Software Factory's confinement checker, reused or rewritten (D-9) |
| WI-010 | A protected `AGENTS.md` and one deterministic setup-and-test command | keep | PAV-001 | |

### v4 §8 · Verification and merge (`TST`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| TST-001 | Every in-scope criterion links to its verification method; before the tests are locked and an implementer starts, a test of new behavior must compile and fail on the base commit for the expected reason, and a regression guard must catch a seeded fault | keep | — | Checked by the Verifier (spec §8) |
| TST-002 | Implementers get acceptance tests read-only, and CI checks the whole diff against the paths the packet allows and those the base branch protects: tests, fixtures, runner and build configuration, workflows, agent instructions and unapproved lockfiles; test authors add new tests as separate patches, and editing an existing test is a trigger | keep | — | |
| TST-003 | Measurement, drill and review criteria state procedure, threshold, environment, owner and due gate; missing due evidence holds | keep | VAL-001 | |
| TST-004 | The Verifier rebuilds from pinned inputs in a clean environment, under an identity separate from the one that merges, and only that identity's checks count; risk-tagged items should also face holdouts kept out of sandbox checkouts and logs | keep | MVP-020 | Read-only candidate jobs and a separate scoring job; holdouts run on the agent host out of the candidate's reach (spec §8) |
| TST-005 | The Verifier records SHA, digests, environment, outcome, identity and an immutable evidence URI; jobs running untrusted tests get read-only access | adapt | FAC-005, MVP-022 | **Gap** (D-10): private evidence and release files can be deleted, so they rely on mirrors and regular checks. Committed public records sit on a protected `evidence` branch with attestations, and each URI names an exact commit or release file |
| TST-006 | A fresh reviewer inspects the exact diff without the author's context | keep | — | |
| TST-007 | Fresh review by an approved, funded model from another provider, or by an independent person, for factory, trigger and risk-tagged items, holding when neither is available; routine low-risk items may start with a fresh session of the same model until evals justify widening the rule | keep | CMP-004 | Stricter here: every item, and always a model from another vendor |
| TST-008 | Branch rules demand a linear history and checks run on an up-to-date branch; merges are serialized in each repository, moving to a native or third-party merge queue whose merge groups are checked on public or Enterprise repositories, or once rebases start to collide; candidate, base and landed SHAs are recorded, and a landed SHA that differs from the verified one is rebuilt and re-verified before it deploys | adapt | MVP-020 | One merge at a time meets the same target without a queue: GitHub's needs an organization-owned repository and a third-party one needs write access, so a queue waits for an ADR (spec §8) |
| TST-009 | Flaky checks get an owner, a deadline and a repair; quarantining a required check is a trigger, and its criterion blocks advance as unverified until equal, independent evidence passes or Specify changes it | keep | — | |

### v4 §9 · Release and operation (`REL`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| REL-001 | Before each deploy, validate a complete release record against the review policy and confirm any reserved approvals; destructive data changes need `AUT-010` approval first | keep | — | The launch pack is a venture's first release record, and later deploys pass the same check (spec §9) |
| REL-002 | Each deploy verifies the trusted builder, landed SHA, passed gates and digest, then promotes those exact bytes; low-risk products should attach provenance and an SBOM, while financial, regulated and autonomously released ones must verify authenticated SLSA v1.2 provenance and a CycloneDX SBOM at deploy, and hold on a mismatch | keep | — | Every venture verifies digest, SBOM and attestation at deploy and holds on a mismatch (spec §8); GitHub Free includes attestations for public repositories |
| REL-003 | Pause rollout when a required health signal tied to the new revision is missing, late, short of its minimum sample or inconclusive | keep | — | |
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
| BUD-001 | Reserve worst-case cash, priced from a dated rate card at the least favorable rates, before any discretionary billable action; actions without a bound stay off in unattended runs, and emergency rollback keeps preauthorized funds of its own | adapt | FREE-005 | Worst-case quota in each provider's own units, reserved in one transaction |
| BUD-002 | At every scope, money spent, money on hold and the new request must fit the approved allocation together, counted once per level; model, VM and CI amounts stay apart, so model calls cannot spend what verification and cleanup need | adapt | FREE-005 | |
| BUD-003 | A PostgreSQL ledger with fixed-precision decimals and row-locking transactions | replace | FAC-003 | Single-writer, append-only SQLite ledger |
| BUD-004 | The gateway authenticates each run's key, claims each model call's worst-case cost from that run's remaining model budget in one atomic step, and only then forwards the call | conditional | FREE-012 | Only for metered calls under a paid exception, through a local gateway |
| BUD-005 | Before paid dispatch, the Approver authorizes period budgets for shared infrastructure, delivery in each repository, non-delivery work, product runtime and a margin for variance | adapt | FREE-001, FREE-012 | The approved period budget is $0; each paid exception gets its own capped budget |
| BUD-006 | Work-item budgets start from size-class defaults and may be topped up automatically once, by a small preauthorized amount inside the parent's cap; more is a trigger; after 20 accepted items in a class, p80 proposals report failed and abandoned spend and their uncertainty for the Approver to adopt | adapt | FREE-005 | Quota defaults per size class (FREE-005's table, D-7) |
| BUD-007 | At the warning threshold only release-critical work dispatches; exhaustion stops discretionary runs | adapt | FREE-005 | |
| BUD-008 | Everything done for an item, from test authoring to cleanup, is charged to it; on timeout, cancellation or a lost reply, the run's keys are revoked, its VM is confirmed gone, and exposure nobody can confirm stays reserved, or is booked at its maximum, until the provider's bill settles it | adapt | FREE-005, FREE-012, CMP-007 | **Gap** (D-10): a stopped run's copy of a subscription sign-in is destroyed with its VM, not revoked. Gateway keys are revoked |
| BUD-009 | Record provider request IDs, CI run and job IDs and resource tags at dispatch, reconcile usage daily and invoices monthly, and freeze discretionary dispatch when overage is unexplained | adapt | FREE-008 | Zero-invoice audit. Where a provider exposes no usage data, its CLI's own figures are the only usage record; the monthly check confirms that nothing was charged, not how much was used |
| BUD-010 | Isolate non-delivery budgets from delivery | adapt | FREE-009 | |
| BUD-011 | Configure and test provider billing caps and alerts | adapt | FREE-002 | Card-less accounts fail closed |
| BUD-020 | From Phase 0, report acceptance, delivery cash and total factory cash per accepted item with failed and abandoned attempts counted, human minutes and approval-to-release time, split by cohort, risk and size | adapt | FREE-011, SPD-007 | Subscription fees are sunk cost (FREE-001), so cash is $0 outside paid exceptions, whose spend counts in both figures and is also shown apart; quota per accepted item is reported as well |
| BUD-021 | Compare the pilot's cash and active human hours with the manual or subscription baseline on matched tasks before Phase 3 | keep | — | An entry condition for MPH-3, against the MPH-001 baseline (spec §18) |

### v4 §11 · Model selection and scheduling (`MOD`, `SCH`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| MOD-001 | Select and promote models empirically on the eval suite | keep | CMP-003 | |
| MOD-002 | Start routine roles on one strong baseline model; try cheaper or open-weight ones in unpublished shadow runs, on permitted classes and non-delivery budgets, and promote one once its offline evals and supervised pass rate hold up | adapt | CMP-003, FREE-009 | |
| MOD-003 | Resolve role aliases at admission, and never switch models mid-run where that would break prompt caching; a fallback is a new, separately authorized attempt | adapt | CMP-003, CMP-009 | Stricter here: a run never switches models |
| MOD-004 | Commercial routers and managed coding clouds may be compared with fixed role aliases on the `EVAL-001` suite, and adopted only if, at equal quality, an accepted item takes less cash and less human time in total | keep | — | Any paid option is a paid exception (FREE-012) |
| MOD-005 | Record requested and returned model IDs, snapshot IDs where offered, harness and tool digests and reasoning settings; canary-check aliases that can change, and hold work that needs a fixed version when one degrades | keep | CMP-008 | |
| MOD-006 | Unattended runs use metered API credentials; flat-rate subscriptions serve only prototyping with a human at the keyboard, inside the provider's terms | replace | CMP-002 | No use at all until a ledger check of the terms; supervised sessions only, until the owner records that the terms allow unattended use (D-2) |
| MOD-007 | Include an open-weight contender in evals; model names live in config | keep | CMP-003 | |
| MOD-008 | Upstream keys stay in the secret manager behind LiteLLM, which hands each run a virtual key that expires; OpenRouter is optional, with its exact fees in the rate card and each destination approved | adapt | CMP-007, FREE-012 | **Gap** (D-10): a run on a subscription CLI holds a copy of the sign-in in its VM. Metered keys stay behind the local gateway, as v4 requires |
| SCH-001 | Event-driven scheduling backed by a periodic reconciliation poll | adapt | FAC-002 | Polling only; no webhook receiver by default |
| SCH-002 | Rank candidates whose dependencies and gates are met before reserving capacity; mark one ready together with a dispatch lease whose generation number only goes up; a failed handoff settles its external effects before it frees capacity or budget | keep | FAC-002, FREE-005 | |
| SCH-003 | Temporal task-queue priority and fairness | replace | FAC-007 | |
| SCH-004 | Global and per-repository sandbox limits are claimed atomically at admission; human waits free slots at once; a superseded worker can no longer publish | keep | FAC-007, FREE-005 | |
| SCH-005 | Every external action gets a deterministic key built from repository, item, attempt, action and revision; a used key with different inputs is rejected, and an uncertain outcome is looked up before any retry (`ARC-009`) | keep | FAC-002 | |

### v4 §12 · Security and evidence handling (`SEC`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| SEC-001 | Disposable VMs pinned to a commit, with hard resource caps and no public address or direct route out, behind an egress proxy that allows only the model gateway, approved package mirrors and narrow evidence storage, and blocks metadata, control-plane and other tenants' endpoints; CI blocks NAT gateways that no approved ADR covers | adapt | CMP-005 | **Gap** (D-10): a subscription run also reaches its provider directly, and some services cannot be limited to the factory's own account. Every run gets a disposable local VM, the host enforces the egress and DNS proxy outside the guest, and with no cloud network there is no NAT gateway to block |
| SEC-002 | Separate short-lived identities; deploys bound by OIDC to a trusted repository, workflow and environment; sandboxes can never merge, bypass rules or hold production secrets | adapt | CMP-007 | **Gap** (D-10): a run on a subscription CLI holds a copy of a sign-in that stays valid after the run, and deploys use a stored, narrow token where a provider has no OIDC |
| SEC-003 | Enforce policy outside the model; treat all external text as untrusted | keep | INT-002 | |
| SEC-004 | Deny unknown adapter actions; validate scope before the pull request and before merge | keep | — | |
| SEC-005 | Approved registries, SHA-pinned actions, lockfile hashes, vulnerability scans, a new-dependency gate | keep | — | Spec §8 supply-chain job |
| SEC-006 | Pin and review upgrades to factory infrastructure, CI runners included | adapt | CMP-008 | **Gap** (D-10): GitHub updates its hosted runners without review, so CI jobs run in container images pinned by digest and record the runner version. Agent CLIs, VM images, the proxy, local models and `wrangler` take the place of LiteLLM and Temporal |
| SEC-007 | Keep a register of approved destinations; scrub secrets and personal data before logs, traces or evidence are kept; keep raw prompts and secrets out of workflow state; version verification evidence and deny its deletion, adding write-once retention for regulated products | adapt | FAC-005, FAC-006, MVP-022 | **Gap** (D-10): no free private store can refuse deletion, so private evidence relies on mirrors, an offline copy and daily checks. Public evidence sits on a protected branch, and ventures that need delete-proof retention hold |
| SEC-008 | Verify webhook signatures and deduplicate deliveries | conditional | FAC-002 | Only if a webhook receiver is added |
| SEC-009 | Vulnerability intake, response targets, dependency lookup, revocation drills | keep | HEAL-006 | |

### v4 §13 · Observability, evaluation and improvement (`OBS`, `EVAL`, `IMP`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| OBS-001 | Alerts with named responders in five categories, delivered from outside the factory host | keep | FREE-008, HEAL-007 | |
| OBS-002 | Alert on missed heartbeats, hard timeouts and queue age; once a size class has 20–30 completions, add p95 alerts on stage duration and keep the hard timeouts | adapt | HEAL-007 | Heartbeat evaluated and paged by Grafana Cloud, with a scheduled GitHub workflow as backup |
| OBS-003 | Track queue wait, runtime, human wait and active human minutes separately | keep | FREE-011 | |
| OBS-004 | SLIs, windows, minimum samples and error-budget actions for critical journeys set in the runbook before Phase 3, with sparse-traffic checks that still let idle databases sleep | keep | HEAL-001 | In every launch pack (spec §9); an entry condition for MPH-3 (spec §18) |
| OBS-005 | Low-cardinality metrics; identifiers stay in traces and logs | keep | — | Critical under free-tier series caps (spec §16) |
| OBS-006 | Redacted, debuggable traces in approved stores; metadata only elsewhere | keep | FAC-006 | |
| OBS-007 | Report DORA's five metrics plus approval-to-release time, cash per item and autonomy share | keep | FREE-011 | |
| EVAL-001 | 20–50 stratified benchmark items, split into open ones for tuning and access-restricted holdouts for scoring, with the hidden checks and scorer where the candidate can neither read nor write | keep | MVP-022 | Holdouts live in a private repository and run in a separate VM on the agent host (spec §8) |
| EVAL-002 | Seed from pilot tasks and curated open-source ones, fold in real regressions with identifying details removed, rotate holdouts that have been exposed, and version each snapshot of the suite | keep | — | |
| EVAL-003 | Compare any change to a model, harness, role brief, reviewer policy or enforcement with the incumbent on the trusted pre-change suite and scorer from `main`, paid from non-delivery budgets, with margins for acceptance, cash (failed attempts included), human minutes and safety set beforehand; an invariant breach blocks it and an inconclusive result changes nothing | keep | CMP-003, PAV-007 | |
| EVAL-004 | Seed contradictory requirements and defective tests | keep | — | MPH-1 trials (spec §18) |
| IMP-001 | Start at human merge approval; reversible classes graduate, those that risk least first, after 20 consecutive clean items on matured releases, once the owner has approved the class's limits, watch period and rollback owner in the review policy; an escape, a breached invariant or lost monitoring demotes it and every class sharing the failed control; triggers and kernel paths always wait for a person | adapt | MVP-030, MVP-031 | Merge approval from day one for every class (D-3); streaks per venture, pooled across ventures only for template-only classes |
| IMP-010 | Budgeted discovery runs once Phase 3 controls pass | keep | — | From portfolio mode (MPH-3) |
| IMP-011 | Discovery stops when evidence is found or leads dry up | keep | — | |
| IMP-012 | Discovery deduplicates and proposes reproducible work items through standard gates | keep | — | |
| IMP-013 | Discovery is capped and pauses when review burden is high or yield is low | keep | FREE-009 | |
| IMP-020 | Two zones: a protected kernel and graduatable operational code | keep | — | Keep the kernel small (spec §16) |
| IMP-021 | Scheduled discovery, paid from non-delivery budgets, looks for token waste, repeated test defects, slow stages and noisy alerts, and proposes evidence-backed fixes; kernel edits are drafted without credentials and wait for the Approver, and an evaluator change merges first, as a baseline a human approves on its own, before it grades anything else | keep | SPD-002, FREE-009 | |

### v4 §15 · Build sequence (`PH`)

| v4 rule | What v4 requires | Disposition | MVP rule | Note |
| --- | --- | --- | --- | --- |
| PH-001 | Record the pilot product, baseline, cash ceiling, weekly hour cap and quality bar before any paid benchmark or unattended run | adapt | MPH-001 | The cash ceiling is $0; the baseline is measured on matched tasks |
| PH-002 | Record phase observations, configuration, cash spent and sign-offs; early phases run on one bounded grant at a time, issued by a person, without unattended parallel retries or automatic top-ups | keep | MPH-002 | Grants are quota grants |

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
| 2 | End-to-end traceability | SPEC-001, SPEC-006 | kept | The Software Factory's traceability lint (FAC-001, D-9); each venture traces back to its opportunity handoff (INT-001) |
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
| 13 | Buy commodity, build core, keep exits cheap | GEN-005, ARC-006 | adapted | Free established services; v4 components reused from a public release or rewritten here (FAC-001, D-9); a thin reconciler instead of a workflow engine (FAC-002); adapters isolate providers (PAV-003) |
| 14 | Earn autonomy with evidence | IMP-001 | adapted | Merge approval from day one (MVP-030, decision D-3); a class earns automatic merge on 20 clean items of its own, pooled across ventures only for template-only changes (MVP-031) |
