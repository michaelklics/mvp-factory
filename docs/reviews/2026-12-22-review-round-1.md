# Review round 1: Codex and Antigravity

**22 December 2026 · Subject: [PR #1](https://github.com/michaelklics/mvp-factory/pull/1) at commit `895eda4` (the first draft) · Outcome: revision 2 of the spec, index, ledger, README and AGENTS.md, in the same pull request**

Two AI reviewers from outside the authoring model's vendor reviewed the first draft adversarially. This record is a summary in the author's words, not a transcript. It lists what each reviewer found, what changed, what was not adopted and why, and what is still open.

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
| Merging before autonomy is earned | F1 | F4 | Every class starts at the owner's merge approval (MVP-030, D-3 reversed). MVP-031 restores v4's graduation conditions, and streaks count per venture except for template-only changes |
| Bills and payment liability | F2, F8 | F13 | Strict zero rejects purchases, credit reloads and API keys at admission (FREE-001). Money moves only as a paid exception with its own capped budget and reserve (FREE-012). Real payments are off for MPH-1 and MPH-2 (D-6) |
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
| Attended runs and terms | F27 | F19, F21 | Attended mode is a supervised session with presence checks, and each provider's terms check names the exact use (CMP-002). Two vendors qualified per role before MPH-1 (CMP-003). CLI hooks or a deadline file show remaining time (CMP-006) |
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
- **A host-side proxy that injects subscription credentials into runs** (Antigravity F2). It could break provider terms. Instead sign-ins are copied per run, outputs are scanned for them, and the remaining risk goes to the owner with D-2.
- **Workers' OpenTelemetry export being a paid-only feature** (Antigravity F1). Cloudflare's export pages name no plan requirement, so the ledger lists it as unverified, and the design works without it. Tail Workers and Logpush are confirmed as paid features.
- **Template-sent telemetry exceeding the CPU limit** (Antigravity F1). Waiting on network calls does not count toward the 10 ms limit. Exports are sampled and small, and outside probes cover failures a Worker cannot report.
- **Google sign-in being impossible on `workers.dev`** (Antigravity F8). Unverified. PAV-009 makes each venture qualify its sign-in path before relying on it.
- **Claims not confirmed:** Grafana's alert-rule cap and SMS country list, GitHub offering no data processing agreement on Free, Paddle review times, per-Worker token limits, and Lemon Squeezy's reported wind-down. The first two are open ledger fields where the design needs them; the others are not needed. GitHub's billing page now lists $12 of included private compute, not the 2,000 minutes Antigravity F17 cites.

## Still open

- Ledger fields marked unverified, mainly commercial use on free plans, data regions and data processing agreements. A venture cannot launch on an unverified launch-critical field (FREE-003).
- The subscription terms checks behind D-2. Until they are recorded, agents run only in supervised sessions.
- The owner decisions in spec §21. D-1 is decided (public); D-5 and D-9 block MPH-0.
- A check of the changed index rows against v4 by someone other than their author (MVP-002).

One change in this revision came from the author, not the reviewers: `opportunity-engine` renamed four handoff fields after the commit the first draft pinned, so the pin moved to `3d9bcc3` and the field names were updated.
