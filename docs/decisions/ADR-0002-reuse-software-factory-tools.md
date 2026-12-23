# ADR-0002: Publish six Software Factory tools and reuse them

**Status:** Accepted by the owner on 23 December 2026 · **Decides:** D-9 ([spec §21](../spec/mvp-factory-spec-v1.md#21-decisions-this-draft-needs-from-the-owner)) · **Rules:** MVP v1.0.0 FAC-001, LEG-008, MVP-021

## Context

The Software Factory is not fully built: it cannot run agents or build products yet. Its private repository does already hold six tools the MVP Factory needs: path confinement, the traceability lint, schema validation, the review-gate engine, the eval harness and the triage classifier.

This repository is public, so copying the tools into it would publish them. The alternatives were to publish them on purpose or to rewrite them here.

On 23 December 2026 the 133 tests in the test files that cover these tools passed at `software-factory@e9b6f7d`. The code is under the MIT license.

## Decision

The six tools, the schemas they use and their tests are published as a public release under the MIT license. The MVP Factory vendors that release at a pinned commit, with a drift check (FAC-001).

## Conditions for the release

1. It starts with a fresh commit history. The private repository and its history stay private.
2. It holds only the six tools, the support code they import, their schemas and their tests. The Software Factory spec, its evaluation tasks, hidden checks and solutions stay private.
3. Personal details are removed, and example files copied from the private spec are replaced with new ones. Where the code itself repeats wording from that spec, such as field names and link types, the owner sees the list before release.
4. A secret scan and a search for personal details find nothing, and the tests pass on the exact files to be released.
5. The owner approves the final file list before anything becomes public.

## Consequences

- The finished tools and their tests are kept, but their commit history is not published.
- Anyone can read and use the published code, and publishing cannot be undone.
- The MVP Factory does not wait for the rest of the Software Factory. A venture that has to move does: it cannot graduate until the Software Factory can take it. Until then, a proven venture can stay live here (GRAD-006).
- If a tool cannot meet these conditions, it is rewritten here and passes the original's tests before use.
