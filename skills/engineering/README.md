# Engineering

The issue-driven delivery loop: `capture-issues` turns a braindump into detailed GitHub issues, `batch-implement` works through them one subagent at a time (or `orca-implement` through Orca workers and worktrees), and `commitpush` lands each change safely.

- **[capture-issues](./capture-issues/SKILL.md)** — Turn a braindump, doc, or conversation into a small set of highly detailed GitHub issues, grouped under milestones where appropriate.
- **[batch-implement](./batch-implement/SKILL.md)** — Implement a batch or milestone sequentially with a fresh subagent per issue and configurable branch and pull request delivery.
- **[orca-implement](./orca-implement/SKILL.md)** — Implement a batch or milestone through supervised Orca workers, one Orca worktree per issue, in parallel waves where dependencies allow, with one combined pull request or one per issue.
- **[commitpush](./commitpush/SKILL.md)** — Safe commit-and-push workflow with secrets detection, sensitive-file screening, and submodule-aware prompting.
- **[list-issues](./list-issues/SKILL.md)**: List every open GitHub issue in the current repo, grouped by category, newest number first, with the date opened and a one-line description.
- **[runaway-cost-audit](./runaway-cost-audit/SKILL.md)**: Scan a project for runaway cloud-bill risks (self-triggering loops, abusable paid endpoints, egress-heavy assets, pricing traps, missing spend caps), explain the scenario that would trigger each, and offer GitHub issues with the fix.
- **[council](./council/SKILL.md)**: Adversarially improve anything (a concept, a design, writing, code, a plan) with a council of Orca agents on the models you name, revising until every member scores it at least 9/10.
- **[noodle](./noodle/SKILL.md)**: Take a problem, question, plan, or draft apart before solving it: list the fields of expertise, qualities, and points of view a complete answer depends on, find each one's canon of top sources, cast an expert persona per field briefed with that canon, run them as parallel blind subagents under the most capable model available, reconcile their findings, and build what was asked.
