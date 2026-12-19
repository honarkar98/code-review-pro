# Code Review Pro

An Agent Skill combining Addy Osmani's complete five-axis engineering code review with Matt Pocock's independent Spec Reviewer.

## Install

```bash
npx skills add honarkar98/code-review-pro --skill code-review-pro
```

Invoke it in your agent with `$code-review-pro` or request a review of a PR, branch, commit, or working-tree diff. Supply a ticket or specification when available.

The engineering review covers correctness, readability, architecture, security, performance, tests, and evidence. The separate specification pass checks missing requirements, scope creep, and incorrect implementations against the originating issue. It uses an independent subagent where supported.

## Upstream sources

- [Addy Osmani — code-review-and-quality](https://github.com/addyosmani/agent-skills/tree/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/code-review-and-quality), including the full review body and related reference guidance.
- [Matt Pocock — code-review](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/code-review), the Spec Reviewer approach adapted for the combined workflow.

Both upstream projects are MIT licensed. See [LICENSE](LICENSE). This project is an independent adaptation.
