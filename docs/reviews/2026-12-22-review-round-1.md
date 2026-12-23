# Review round 1: Codex and Antigravity

**22 December 2026 · Subject: [PR #1](https://github.com/michaelklics/mvp-factory/pull/1) at commit `895eda4` (the first draft) · Outcome: revisions 2 and 3 of the spec, index, ledger and README, with AGENTS.md changed in revision 2, all in the same pull request**

Two AI reviewers from outside the authoring model's vendor reviewed the first draft adversarially. This record is a summary in the author's words, not a transcript. It lists what each reviewer found, what changed, what was not adopted and why, what a [follow-up check](#follow-up-check-of-revision-2) of revision 2 and a [final check](#final-check-of-revision-3) of revision 3 found, and what is still open.

## How the review ran

| | Codex | Antigravity |
| --- | --- | --- |
| Model | OpenAI `gpt-6.2-astra`, high reasoning effort (Codex CLI 0.177.4) | Google `gemini-4-neon-xhigh` (Antigravity CLI 1.6.2) |
| Sandbox | Read-only | CLI sandbox on a throwaway copy |
| Inputs | The pull request's files at `895eda4` and the pinned v4 spec, read locally, plus provider documentation it cited | The same |
| Verdict | Request changes | Request changes |
| Findings | 38: 8 blockers and 30 majors | 27: 7 blockers, 15 majors and 5 minors |

The provider facts the spec relies on were checked again on 22 December, separately from the reviewers. Neither reviewer saw `opportunity-engine`, `studio-hq`, the engineering-principles report or the coordination proposals, so nothing here checks alignment with those. No provider account was opened, and no code exists to test.

## What changed, by theme

F-numbers are the reviewers' finding numbers. Rule IDs are this spec's (`MVP v1.0.0`) unless they start with a v4 family.

| Theme | Codex | Antigravity | What changed |
| --- | --- | --- | --- |
| Merging before autonomy is earned | F1 | F4 | Every class starts at the owner's merge approval (MVP-030), and D-3 now recommends that. MVP-031 restores v4's graduation conditions, and streaks count per venture except for template-only changes |
| Bills and payment liability | F2, F8 | F13 | Strict zero rejects purchases, credit reloads and API keys at admission (FREE-001). Money moves only as a paid exception with its own capped budget and reserve (FREE-012). Real payments stay off outside a paid exception, and D-6 recommends none for MPH-1 and MPH-2 |
| Pre-launch exposure and environments | F3, F13 | F9 | Four environments with separate bindings. Pull requests test against CI-local PostgreSQL, everything before launch sits behind an access gate, and version and preview URLs are off (PAV-006) |
| Agent isolation and credentials | F4 | F2, F19 | Every run in a disposable VM behind a host-enforced proxy (CMP-005). Sign-ins copied per run and scanned for in outputs (CMP-007). Admission rejects any other sandbox (§7) |
| Verification boundaries and holdouts | F13 | F16, F17 | Read-only candidate jobs and a separate scoring job. Holdouts scored in a separate VM on the agent host. SBOM and attestation verified at deploy (§8) |
| Evidence that survives | F5 | F3 | Evidence committed to a protected branch, mirrored, and re-checked monthly (FAC-005). Private stores mirrored with an offline copy and checked daily; ventures needing delete-proof retention hold (MVP-022) |
| Private-repository enforcement | F6 | F3, F16 | Only repositories where GitHub enforces the controls may merge or deploy (MVP-020) |
| Public exposure of private material | F17 | F6 | A publication filter on every public output, threat models and open vulnerabilities kept private, issues off on public repositories, and an allowlist of actors (MVP-021). Decision cards and incidents move to a private inbox (FAC-004, HEAL-003) |
| Reusing Software Factory code | F17 | F5 | Vendored only from a public release under an allowlisted license (FAC-001), as new decision D-9 |
| Decision binding | F9 | F18 | Answers name a decision ID and digest, are used once, and are rejected when stale, edited or expired (FAC-004). The first production deploy also needs the owner's review in GitHub (§9) |
| Quota admission and recovery | F7, F10, F20 | F10, F11 | Worst-case use reserved in one transaction with a generation-numbered lease (FREE-005). A recovery allowance the Sentinel spends without the Mac. A degraded-mode switch that works without the agent host (HEAL-004) |
| Launch, rollback and restore | F11, F12 | F3, F10 | A full launch pack validated at deploy, with a containment state for first launches (§9), a defined confirmed breach (HEAL-002), recovery objectives, fresh-database restores that re-apply deletions, and a factory recovery drill (HEAL-005) |
| Monitoring that can be trusted | F19, F21 | F1, F10, F12 | Probes and heartbeat alerts run from Grafana Cloud, outside the hosting account, with a GitHub check as backup (HEAL-001, HEAL-007). Telemetry fits a budget (FREE-006), and records are exported before retention ends (§16) |
| Free-tier facts | F22, F23, F24, F25, F26, F33 | F7 | Ledger entries with open questions are `partial`, never `verified`. Corrected Neon, Workers, Grafana and GitHub limits; D1 and R2 excluded; CodeQL limited to OSI-licensed code; the Gemini CLI route removed; a deadline for live ventures when terms change (HEAL-008) |
| Destinations and data use | F16 | F26 | A separate destination register with tenant, region, purpose and data classes (FAC-006). Free model APIs only for public inputs (CMP-001) |
| Shared accounts | F18 | F16 | One owner-approved sharing decision record, cited by every venture (PAV-008) |
| Attended runs and terms | F27 | F19, F21 | Attended mode is a supervised session with presence checks, and each provider's terms check names the exact use (CMP-002). Two vendors qualified per role before MPH-1 (CMP-003). CLI hooks or a status file show the remaining turns and time (CMP-006) |
| Owner time | F28 | F14, F23 | Every owner minute counts, triggers and setup included (SPD-002). Setup tasks are listed on decision card 1 (SHP-006). One time-box table whose clocks pause for owner and outside reviews (SPD-001) |
| Identity, messaging and law | F29, F30, F31 | F8, F20 | Each venture names a working $0 sign-in and messaging path, or goes without (PAV-009). Lawful basis, transfers, rights requests and breach steps (LEG-004). A market checklist with imprint and consumer rights (LEG-013). Tax and seller evidence before payments (LEG-010). Cookieless visit counts (VAL-003), reference pages captured once at intake (INT-002), and trademark searches the owner runs where a register blocks automation (LEG-003) |
| Quality thresholds | F32 | F12 | Portfolio defaults are confirmed or revised for each venture (SHP-004). Database resume measured on staging, and a screen-reader walkthrough (§4) |
| Validation integrity | F34, F35, F36 | F12, F26 | Hypotheses versioned with their events and queries (VAL-001). Data already seen is never re-scored (VAL-002). Readouts name their revision and data digest (VAL-004). The first matching decision row wins (VAL-005). An approved end-of-window state (VAL-006). The baseline comparison and SLOs gate the start of MPH-3 (§18) |
| Intake | F37 | — | Owner ideas have their own authenticated provenance and typed unknowns (INT-001, INT-006) |
| Scheduling and orchestrator | F15 | F16, F27 | Parallel work needs satisfied contracts (SPD-005). Intended effects are recorded before acting, and reused keys with changed inputs are rejected (FAC-002) |
| Index accuracy | F14, F38 | F12, F16, F27 | Rows that dropped conditions were corrected (TST-001, TST-009, REV-004, MOD-004 and others). MVP-002 now requires someone other than the author to check each changed row against v4 |
| Normative clarity | — | F15, F22, F24, F25 | FAC rules are normative (§17). A rule without a keyword reads as MUST and has a default actor (MVP-001). Decisions gate only the phases they block (§18, §21). `discovery` is a routed role (CMP-003) |

## Not adopted, and why

- **Rewriting 66 rules to add keywords** (Antigravity F22). MVP-001 sets a convention and a default actor per rule family, and a spec lint from MPH-0 will find rules to tighten.
- **A host-side proxy that injects subscription credentials into runs** (Antigravity F2). It could break provider terms. Instead sign-ins are copied per run and outputs are scanned for them. That leaves a gap against v4, which goes to the owner as D-10.
- **Workers' OpenTelemetry export being a paid-only feature** (Antigravity F1). Three Cloudflare export pages name no plan requirement, so the ledger lists it as unverified, and the design works without it. Tail Workers and Logpush are confirmed as paid features.
- **Template-sent telemetry being bound to exceed the CPU limit** (Antigravity F1). Waiting on network calls does not count toward the 10 ms limit, but building each export does. This is measured rather than argued: an MPH-1 trial checks CPU time with telemetry on, and the quota monitors read Cloudflare's own count of runs killed at a limit (HEAL-004).
- **Google sign-in being impossible on `workers.dev`** (Antigravity F8). Unverified. PAV-009 makes each venture qualify its sign-in path before relying on it.
- **Claims not confirmed:** Grafana's cap of 500 alert rules and its SMS country list, GitHub offering no data processing agreement on Free, Paddle review times, per-Worker token limits, and Lemon Squeezy's reported wind-down. The Grafana pages that loaded state neither limit, so both are open ledger fields, and paging goes through Grafana's phone app instead of SMS (HEAL-007). GitHub's agreement covers services provided under a signed customer agreement, and nothing checked says that includes a free personal account, so backups holding personal data stay off GitHub until that is settled (HEAL-005). The others are not needed. GitHub's billing page now lists $12 of included private compute, not the 2,000 minutes Antigravity F17 cites.

## Follow-up check of revision 2

The same evening Antigravity checked revision 2 (commit `b043a55`) against the pinned v4 text. It looked at every index row changed since the first draft, at whether round 1's blockers were resolved, and at contradictions between the files. Codex had reached its usage limit and took no part.

| Checked | Result |
| --- | --- |
| 41 changed index rows | 21 passed; 20 dropped or blurred something v4 requires |
| 15 blockers from round 1 | 3 resolved, 12 partly resolved |
| Contradictions between the files | 14: 3 blockers and 11 majors |

While it ran, the author compared all 143 rows with v4 and rewrote 48 summaries that had dropped a condition. Revision 3 brings both sets of fixes together.

| Contradiction | What changed in revision 3 |
| --- | --- |
| C1 (blocker): static files bypassed the pre-launch access gate | Until launch, and always on staging, the platform runs the Worker before it serves anything, so the gate covers static files and fails closed (PAV-006). Cloudflare documents the setting this needs |
| C2 (blocker): the owner-approval rule would have blocked earned automatic merge | GitHub always requires the owner's review on kernel paths. On other paths a merge-authority check takes over once a class has earned automatic merge (MVP-031, §18) |
| C3 (blocker): admission rejected even approved paid exceptions | A packet may spend cash only if it names an active exception, within its cap and expiry, using a key issued for that run (§7, FREE-012) |
| C4: public CI could expose unfixed vulnerabilities | Public output shows only pass or fail, and the full report is encrypted for the agent host (§8) |
| C5: two different times for recording the first ADRs | They are recorded before MPH-0 opens (MVP-020, §18, §21) |
| C6: D-3 still offered automatic merge before launch | The decision is the owner's, so the option stays, but D-3 now says what choosing it would undo |
| C7: this record misstated two open facts | Corrected in the section above |
| C8: the layout put data inventories in a public folder | They live in the private store (MVP-022, §19) |
| C9: ledger entries contradicted the spec | GitHub's documentation confirms attestations for public repositories on Free. Self-hosted runners are now `partial`, and Cloudflare Zero Trust is excluded because its setup asks for payment details |
| C10: two rules disagreed about missing usage data | Where a provider exposes none, what its CLI reports counts; if that is not current either, the action holds (FREE-005) |
| C11: default actors that could not do the job | The rules name an actor where the default was wrong (HEAL-005, CMP-008, FREE-010, LEG-002, LEG-008, LEG-009), and MVP-001 says what a default actor answers for |
| C12: quota defaults that did not exist | Proposed numbers for venture sizes and work-item size classes (SHP-002, FREE-005, D-7) |
| C13: "same rigor bar" overstated two protections | The index marks both as gaps, and the owner decides whether to accept them (D-10) |
| C14: role briefs had no map to be built from | A role map from MPH-0 (FAC-001), and `WI-005` moves from `keep` to `adapt` |

One suggestion was not adopted: putting pre-launch pages behind Cloudflare Zero Trust, because its setup asks for payment details (FREE-002).

## Final check of revision 3

Before revision 3 was committed, Codex, whose usage limit had reset, and Antigravity each checked it on a copy of their own. They compared the 67 index rows that then differed from the first draft with the pinned v4 text, judged whether the 14 contradictions above were resolved, and looked for new ones.

| Checked | Codex | Antigravity |
| --- | --- | --- |
| 67 changed index rows | 16 passed | 57 passed; the 10 it flagged were all among Codex's 51 |
| The 14 contradictions | 12 resolved; C4 and C9 partly | 11 resolved; C2, C9 and C11 partly |
| New contradictions | 6 majors | 6 majors |

The author checked each finding against v4 before acting on it. Most flagged rows left out a condition of the v4 rule, and all of them were rewritten or had their note corrected. In more than 20 cases the MVP rule had missed the condition too, and it was fixed with the row. The index now also says that a `keep` rule binds in full, including anything its summary leaves out.

| Finding | What changed |
| --- | --- |
| Codex N1: a rewrite chosen under D-9 could not pass MPH-0 | §8 and MPH-0 accept vendored components, or rewrites that pass the originals' tests |
| Codex N2: an approved paid exception would trip the zero-invoice audit | FREE-008 matches each charge and payment method to the baseline or an active exception, and freezes only on what has no match |
| Codex N3 and C9, Antigravity C9: ledger entries missed required fields or carried the wrong status | Every entry now states each FREE-003 field or lists it as unverified. The Gemini API and CodeQL entries are `partial` |
| Codex N4: runs on metered keys still got a sign-in copy | Only a run that uses a subscription's CLI gets one (CMP-007) |
| Codex N5: a release that cannot be rolled back had no rollback | It ships only after its containment action is rehearsed with the agent host off (§9, HEAL-002) |
| Codex N6: this record treated D-6 as decided | Corrected here and in the ledger |
| Codex C4: the encrypted scan report broke MVP-021 | MVP-021 allows it, as an artifact that expires within seven days |
| Antigravity N1 and Codex on `SEC-007`: private evidence could hold personal data on GitHub | Evidence is scrubbed even in the private store, and records that must hold personal data stay in the venture's own database (FAC-005, FAC-006) |
| Antigravity N2: backups holding personal data had nowhere to run | Until a data processing agreement covers GitHub, the agent host makes them and runs their restore drills, a stated exception to host independence (HEAL-005) |
| Antigravity N3: the static-page trial needed a fact that only the trial could verify | It moves to MPH-0, on a throwaway Worker, before any venture shares the account's daily limit (FREE-010) |
| Antigravity N4: agents could use subscriptions before their terms were checked | No agent run uses one until its ledger entry covers supervised use (CMP-002) |
| Antigravity N5: CI rejected services that a paid exception allows | FREE-003 admits a service excluded only for its cost, once its other fields are verified |
| Antigravity N6: accepting the security gaps covered only `standard` ventures | A `high` venture's `TRG-007` approval settles each gap for that venture (LEG-001, D-10) |
| Antigravity C2: the merge-authority check ignored delegation triggers and venture kernels | It fails when any trigger fires, and the owner's review stays required on each venture's kernel paths (MVP-031) |
| Antigravity C11: rules whose default actor could not do the job | MVP-021, PAV-007, HEAL-006, HEAL-008 and CMP-007 name their actors, and `GEN-002` moves to `adapt` |
| Antigravity on `TST-005` and `BUD-008`: gaps not marked | Both notes start with **Gap** and belong to the two gaps in D-10 |
| Codex on `TST-008`: v4 moves public repositories to a merge queue | GitHub offers one only to repositories an organization owns, so `TST-008` moves to `adapt` and merging stays one at a time until an ADR changes that (§8) |

### The rows fixed after it

MVP-002 wants every changed index row checked by someone other than its author, so Codex then checked the 49 rows edited since the check above, with the spec lines edited alongside them. 30 rows passed. The other 19 were fixed and checked again, and 13 of those passed. The last 6 were then fixed along the lines Codex suggested, and those fixes were checked only by the author.

The two passes also found eight contradictions, all fixed:

| Contradiction | What changed |
| --- | --- |
| Blocker: a template version had to pass the MPH-0 drills before any venture could use it, but the drills need a venture | The drills run on a throwaway test venture, the one thing that may use a version before it qualifies (PAV-007) |
| The required check did not cover the holdout scorer's result | For an item that needs holdouts, the scoring job's check passes only once it has confirmed that result (§8) |
| A public release that holds evidence can be deleted | The committed record names the mirrored copy too, a missing file is restored from it, and D-10 covers it (FAC-005) |
| A venture that needs delete-proof retention could have the gap waived | It holds instead; the owner cannot accept that gap for it (LEG-001) |
| The event filter dropped dependency-update pull requests | The configured updater counts as a trusted source (MVP-021) |
| Two rules sent backups holding personal data to different places | They stay encrypted on the agent host, with an offline copy, until a data processing agreement covers GitHub (HEAL-005, MVP-022) |
| The sandbox rule blocked the local models and the metered gateway | The proxy forwards approved model calls to them (CMP-005) |
| The Sentinel had no permission to switch on degraded mode | It has that one permission as well, tested with the agent host off (§14.1, §18) |

## Still open

- Ledger fields marked unverified, mainly commercial use on free plans, data regions and data processing agreements. A venture cannot launch on an unverified launch-critical field (FREE-003).
- The subscription terms checks. No agent run uses a subscription until its ledger entry covers supervised use, and unattended runs also wait for D-2 (CMP-002).
- The owner decisions in spec §21. D-1 is decided (public), D-5 and D-9 block MPH-0, and D-10 asks the owner to accept or close two security gaps before MPH-1.
- Someone other than the author still has to check the six index rows fixed last: SPEC-006, TST-008, BUD-009, BUD-020, SEC-001 and SEC-006 (MVP-002).

One change in this revision came from the author, not the reviewers: `opportunity-engine` renamed four handoff fields after the commit the first draft pinned, so the pin moved to `3d9bcc3` and the field names were updated.
