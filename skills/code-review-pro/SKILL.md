---
name: code-review-pro
description: Use when reviewing a pull request, branch, commit, working-tree diff, bug fix, or AI-generated code for correctness, maintainability, architecture, security, performance, test quality, and compliance with its original issue, ticket, acceptance criteria, or specification.
license: MIT
---

# Code Review Pro

Review the same change on two complementary tracks: a comprehensive engineering review and an independent specification review.

## 1. Establish review scope

Identify the exact change the user requested. For a PR, use its base and head; for a user-supplied commit, branch, or tag, resolve it and use the merge base; for working-tree review, include staged, unstaged, and relevant untracked files. For an inline diff, use the supplied patch and explicitly distinguish evidence that is unavailable. Check that the chosen scope resolves and contains changes.

Record the reviewed reference or diff snapshot and commit range. Both reviewers must use the same snapshot, including relevant untracked files. Do not assume the current checkout equals a remote PR head.

Read the applicable project instructions and coding standards.

## 2. Find the originating specification

Inspect these sources in order of specificity:

1. Requirements supplied by the user, including an explicit issue URL, spec file, acceptance criteria, or task description.
2. Issue references in commit messages, branch names, or PR descriptions; retrieve them from the configured issue tracker (GitHub, GitLab, Jira, or another available tracker).
3. Matching specification files under project documentation, including `docs/`, `specs/`, and `.scratch/`.

Keep the source identifier and exact requirement text available. Resolve conflicting sources using explicit user direction or documented precedence. When the spec is absent or inaccessible, ask for it if it is necessary to the request. Otherwise continue with the engineering track and report the coverage gap. Do not infer that undocumented requirements exist.

## 3. Perform the two reviews

Start the Spec Reviewer in a fresh-context subagent while the engineering review proceeds, when subagents are available and authorized. Give the subagent the exact scope, snapshot, commit list, available spec sources, and the task in [spec-review.md](references/spec-review.md). The subagent is read-only. If independent delegation is unavailable, perform the same protocol as a distinct pass and disclose that limitation.

For the engineering review, read the entire [Code Review and Quality](references/code-review-and-quality.md) reference and apply all of its five-axis checks, process, evidence, classification, and verification guidance. It is the original Addy Osmani review body, preserved in full.

Resolve the upstream references relative to this skill directory. The bundled detailed guides are available under [references/](references/):

- [Security and hardening](references/security-and-hardening.md) and its [checklist](references/shared/security-checklist.md).
- [Performance optimization](references/performance-optimization.md) and its [checklist](references/shared/performance-checklist.md).
- [Constraint-driven development](references/constraint-driven-development.md) for mutation and other testing metrics.
- [Agent-first CLIs](references/shared/agent-first-clis.md) for suitable static-analysis commands.

Read additional guides only when the findings warrant them. Use the project's existing tooling. For temporary experimental mutations, use an isolated disposable checkout or copy of the exact reviewed snapshot, including working-tree changes when applicable. Never overwrite the user's edits. If safe execution is unavailable, document the verification gap.

The upstream engineering reference describes gates for merging and fixing issues. A review request authorizes analysis and safe verification. Make implementation changes or publish review comments only when the user also requests those actions.

## 4. Report

Present two sections:

- **Engineering findings** — use the engineering severity rubric. Cite file and line, explain the concrete impact, and give an actionable correction. Verify callers, guards and tests before asserting findings.
- **Specification findings** — classify each as missing/partial requirement, scope creep, or incorrect implementation. Cite the actual requirement and file/line where applicable. Distinguish an unavailable spec from a verified spec with no findings.

Cross-reference any duplicate findings so the author can see both the technical defect and the requirement impact. Include tests or other verification actually performed and their results. Conclude with finding counts for each track and an overall merge recommendation based on substantiated blockers and material requirements, explicitly noting any unverified coverage.

If both tracks have no supported findings, state that directly.
