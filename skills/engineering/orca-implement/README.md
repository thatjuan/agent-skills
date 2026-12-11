# orca-implement

`orca-implement` works through a batch of GitHub issues or a milestone with supervised [Orca](https://www.onorca.dev/docs) workers. The coordinator reads the issues and repository, plans dependency waves and starts up to four independent workers at once. You can set another limit or assign agents, models and reasoning effort by issue. Workers default to the coordinator's agent and its configured model.

Choose how to deliver the work.

- **One combined PR.** Successive workers can use the same batch branch. Parallel workers push separate branches and the coordinator merges reviewed commits into the batch branch. Ask for a single pushed branch to keep all writes sequential.
- **One PR per issue.** Each worker uses its issue's feature branch. An issue with a single dependency stacks its PR on that dependency's branch.

Before each start, the coordinator checks what else is happening in the project. It reuses an available worktree on the right branch and creates a new one when work needs isolation. Waiting issues stay in the plan. Two workers never commit in the same worktree or push to the same branch at once.

Workers run in the background through Orca orchestration. Each gets a self-contained spec, commits changes in reviewable pieces and pushes as work progresses. The coordinator reviews those commits, checks the remote tip and keeps the Orca board and PR links current.

The coordinator groups expensive tests on the integrated changes and reuses results from workers and CI. Workers run focused checks earlier when a dependency, risk or project rule warrants it. Each separate PR still needs checks that cover its own revision.

Finished worker sessions close even while a PR is open. The coordinator removes worktrees it created once they're no longer needed and safe to remove. It leaves borrowed worktrees and your sessions alone and reports anything it kept to protect unsaved, uncommitted or unpushed work. Ask it to clean up after PRs merge to sweep the remaining worktrees.

## Install

Use Orca with orchestration enabled and its bundled `orchestration` skill.

```bash
npx skills add thatjuan/agent-skills --skill orca-implement
```
