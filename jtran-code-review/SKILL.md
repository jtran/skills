---
name: jtran-code-review
description: Review pull requests and branches against main for correctness and gotchas for future developers. Use for PR or branch review requests, distinguishing branch-only findings from relevant issues pre-existing on main.
license: MIT
---

# jtran-code-review

Focus on correctness and concrete mistakes a future developer could plausibly make because behavior or constraints are surprising or undocumented. Apply this across repositories and languages, using the reviewed repository's instructions and conventions.

## Establish the comparison

Identify the requested PR or branch head and resolve `main` from the repository's local or remote refs. Review committed branch changes unless the user includes working-tree changes in the request. Record the exact head and `main` revisions used.

Review the full diff from the merge base of `main` and the reviewed head to that head. This is the branch's change set. Inspect `main` separately to establish each finding's provenance. If `main` or the merge base cannot be resolved, explain the limitation rather than silently substituting another base.

Read repository instructions and the current PR description when available. Trace affected behavior through relevant callers, types, and tests. Cover the full branch diff, expanding into surrounding code as needed to assess its consequences.

## Decide what merits a finding

Report correctness problems and developer gotchas with a concrete consequence. For a correctness finding, identify the inputs or conditions that produce the failure. For a gotcha, describe a plausible future mistake and why the code makes it easy to make.

Assess design, abstractions, naming, and complexity only when they contribute to a correctness problem or a concrete developer gotcha. Every finding must explain why a change matters.

An intentional constraint can warrant a finding when a future developer could reasonably miss it. For example, a helper requiring sorted input may need a comment explaining that contract. A comment-only correction is sufficient when documenting the constraint addresses the gotcha. When the `code-comments` skill is available, read and follow it when evaluating or proposing code comments.

Trace suspected issues to supporting code. Run focused tests or checks when useful to establish whether the issue is real, using the repository's tools and instructions. Keep reviewed source files unchanged. Separate verified behavior from unresolved uncertainty, and state any assumptions needed for a finding to apply.

Keep unresolved questions separate from established findings. Avoid filling the review with speculative risks or optional style preferences. A review with no findings is acceptable.

## Establish provenance

For each finding, compare the relevant behavior in the reviewed head, the merge base, and `main`:

- **Branch-only:** The issue exists on the reviewed branch and is absent from the reviewed `main` revision. Identify the branch change responsible when applicable.
- **Pre-existing on main:** The same underlying issue is already present on `main`. Include it when it affects code or behavior touched by the branch, and explain that connection.

Distinguish presence from introduction. An issue inherited at divergence and subsequently fixed on `main` is branch-only now, but was not introduced by this branch. If a branch change exposes an existing flaw, identify both the pre-existing root cause and the new trigger.

Verify provenance from code rather than inferring it from a changed line. If provenance cannot be established, mark it as unverified and explain the limitation. Keep pre-existing findings within the branch's scope.

## Deliver the review

Present findings in the conversation, ordered by consequence. Each finding should include:

- Severity, using P0 for critical, P1 for high, P2 for medium, and P3 for low.
- Whether it is blocking or an optional suggestion.
- Provenance, using the labels above.
- A precise file and line reference. Identify the revision when citing `main`.
- The failure condition or plausible developer mistake and its consequence.
- A suggested correction when clear.

Use the smallest useful citation, including unchanged code when it demonstrates a relevant pre-existing issue. Describe pre-existing problems without attributing them to the branch author.

If there are no findings, say `No findings.` Follow the findings with a brief note identifying the reviewed head and `main` revisions, checks performed, and any material verification limits or unresolved questions.

Keep the review read-only by default. Code edits and GitHub comments or review submissions require an explicit user request; carry out any such request only within its authorized scope.
