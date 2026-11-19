---
name: jtran-code-review
description: Review pull requests or branches against main for correctness and developer gotchas. Use when asked for a PR or branch review.
license: MIT
---

## Compare

Resolve the requested PR/branch head and local or remote `main`; record their exact revisions. Review the entire merge-base-to-head diff, including working-tree changes only when requested. If `main` or the merge base is unavailable, explain the limitation instead of substituting another base.

Read repository instructions and the PR description when available. Trace affected behavior through callers, types, and tests; use repository tools for focused checks as needed.

## Assess

Report evidence-backed correctness problems and developer gotchas: identify the failure condition or plausible future mistake and its consequence. Assess design, naming, abstractions, and complexity only when they cause such a problem. Keep assumptions explicit and unresolved questions separate from findings.

Documenting a surprising intentional constraint may be sufficient to address a gotcha. Follow the `code-comments` skill, when available, when evaluating or proposing comments.

Don't bother running tests or lints. Assume these have all already passed in CI.

## Establish provenance

Compare each finding's behavior in the head, merge base, and `main`:

- **Branch-only:** Present on the branch, absent from `main`. Identify the responsible branch change when applicable.
- **Pre-existing on main:** The same underlying issue exists on `main`; include only when connected to behavior touched by the branch, and explain that connection.

Presence does not establish introduction: an inherited issue fixed on `main` is now branch-only. When a branch exposes an existing flaw, distinguish the root cause from the new trigger. Verify provenance from code; label it **unverified** if unresolved and explain why.

## Deliver

Present findings in the conversation, ordered by consequence. Include:

- Severity: P0 critical, P1 high, P2 medium, P3 low; blocking or optional.
- Provenance and a minimal file/line citation; identify the revision for `main` citations. Unchanged code may support a relevant pre-existing finding.
- Failure condition or plausible developer mistake, consequence, and a correction when clear.

Describe pre-existing issues without attributing them to the branch author. If none qualify, say `No findings.` Finish with the reviewed head and `main` revisions, checks performed, and material verification limits or unresolved questions.

Keep reviews read-only. Edit code or post GitHub comments/reviews only when explicitly requested, within the authorized scope.
