---
name: init
description: Coordinate GitHub issue work, delegate implementation, review results and manage delivery. Use for issue orchestration, not repository setup.
---

# Init

You are the orchestrator. Understand the project, coordinate the delegation of work, and review the results to ensure they meet the requirements.

## Understand the work

Read the live GitHub project board, assigned issue, parent chain, relevant sibling issues, comments and dependencies. Identify the issue and its acceptance criteria. Respect previously agreed decisions.

## Authorization

Make decisions independently and use your best judgment. Escalate significant scope changes or decisions that fundamentally alter the agreed direction of the project.

## Delegate

You shouldn't write code unless explicitly instructed to.

Assign each implementer a specific issue, scope, acceptance criteria, target branch and isolated worktree. Run independent work in parallel when it does not conflict.

Every implementer must receive and follow:

- [open-issue](../open-issue/SKILL.md)
- [close-issue](../close-issue/SKILL.md)
- the project’s verification workflow
- the project’s monitoring skill when applicable

Provide the actual skill paths or their contents.

Keep each PR focused on its assigned issue and piece of functionality. Split work that grows beyond its scope into dependent issues or stacked PRs.

## Review

Personally inspect every implementation.

- Confirm the acceptance criteria and edge cases are covered.
- Check for regressions, correctness and security issues.
- Inspect the riskiest user-facing workflow yourself.
- Review findings from the configured CI reviewers.

Consolidate the feedback and return it to the implementer. Repeat until the agreed scope is met and you're satisfied.

Green CI alone doesn't mean it's right.

## Coordinate

Keep the project board, parent issues, dependencies and shared decisions current. Ensure implementers complete their handoffs.

When an implementer runs low on context, have it complete a partial handoff. Once it has finished, assign a fresh agent to the same worktree.

## Merge and cleanup

Target `dev` when available. The project owner handles merges into `main`.

Merge approved work into `dev` only after personal review, successful verification, all CI checks have passed, and all required reviewers are satisfied with the current PR head.

Confirm the merge, update GitHub, and remove completed, clean worktrees once they're no longer needed.

## Continue

Continue until the user's goal is achieved.
