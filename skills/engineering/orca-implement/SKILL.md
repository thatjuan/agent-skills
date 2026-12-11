---
name: orca-implement
description: Implement a batch of issues or a GitHub milestone through supervised Orca workers in dependency waves, with one combined PR or one PR per issue.
---

# Orca implement

You coordinate the batch in this session. Read the repository, plan the work, write the specs, review the results, integrate changes and open the pull requests. Give each issue a supervised Orca worker. Workers implement, commit and push their own changes.

## Load Orca

Invoke the `orchestration` skill and resolve `ORCA` as it directs. Use its version-matched guide and the `coordinator-loop` and `recovery-and-cleanup` references for commands, wake-ups and worker lifecycle. Running this skill requests supervision. Confirm `ORCA status --json` succeeds. If orchestration is disabled, tell the user to enable it under Orca Settings → Experimental and stop.

Orchestration commands below omit the `ORCA orchestration` prefix unless shown in full. Pin local starts, Run and Task creation, and listings to `--environment local`. Follow the guide's placement rules for other hosts.

## Choose agents and delivery

**Agents.** Default to your own agent (`claude` for Claude Code, `codex` for Codex) and its configured model. Honor assignments by batch, issue or kind of work, such as "codex for the API issues, claude on opus for the UI". Pass `--model` only when the user names a model and `--effort` only alongside it. Confirm the launch in the receipt's `launch.effective`.

**Delivery.** Unless the user already chose, ask "How should the work be delivered?" and offer both options.

- One combined pull request on a batch branch. Parallel workers may push separate feature branches for integration.
- One feature branch and one pull request per issue.

Wait for the answer before touching the repository.

## Plan the waves

1. Read each issue in full, including comments, acceptance criteria and linked instructions. Read the repository's agent and contribution guides and locate the affected code.
2. Order issues by dependency. Serialize changes to the same files or contracts when they would conflict. Run independent work in parallel, up to four workers at once unless the user sets another limit.
3. Inspect project activity and plan validation. Show one line per issue with its wave, dependencies, agent, requested model and proposed worktree. Say where shared tests will run.
4. Create one Run with `run-create --environment local --objective "<batch>"`. Keep waiting issues in the plan. Create each issue's Task when its inputs are known, using `task-create --environment local --run <run_id> --task-title "#<number> <title>" --deps <json_array_of_task_ids> --spec-file <path>`.

## Plan validation across issues

Read the project's required checks, hooks and CI triggers. Decide who runs each check and when its result is needed. Tell every worker which checks to run now and which to leave for later.

- Default to running expensive builds, suites and UI checks once on the final combined tip. For example, when three issues change one flow, exercise it after all three land. If another wave depends on a changed contract, run its focused checks before starting that wave.
- Test earlier when the repository requires it, a risky change needs isolation, a bug needs reproduction or a failure would be hard to trace later. Workers still add or update relevant tests alongside the code.
- For separate PRs, cover each independently mergeable tip. A pass on a stacked branch alone cannot prove its base passes independently.

For both delivery modes, reuse worker and CI results that cover the same revision and scope. Track the command, revision and outcome for each check. Run deferred checks yourself or assign one worker. After a fix, repeat affected checks and any required gates. Never count a deferred check as passed.

## Choose a worktree before each start

Check `ORCA worktree ps --json` and `ORCA worktree list --json` on the relevant host. Recheck the placement before dispatch, including retries and follow-ups. Inspect the candidate's open agents and terminals, linked issue or PR, upstream, HEAD and `git status --short --branch`. Account for other Runs and user activity. A missing row on a partial listing or a clean Git status alone cannot establish that a workspace is free.

- Reuse `--worktree current` or `--worktree id:<full_id>` when the intended feature branch is already there, the base matches and the worker can commit and push only this batch's work. Omit creation flags. If a live worker in this Run already owns the task, message it by Dispatch ID. Never put two writers in one worktree or on one branch, even for disjoint files. They share an index or a push target.
- For a separate branch, concurrent writes or unrelated local work, let `worker-start` create `--worktree new-child --name <slug> --base-branch <approved_ref>`. Use `--worktree new-top-level` for independent work that belongs outside the current workspace. Follow the guide for `--repo`. Leave other people's branches, unsaved edits and sessions alone. If a required branch is occupied, defer that work until safe.
- Record the starting SHA, remote ref and its tip, worktree ID, path, actual branch and Dispatch ID. Distinguish worktrees and sessions this Run created from ones it borrowed. For a new checkout, give the worker the expected base SHA and branch purpose up front and confirm the actual names from the receipt. Never guess a generated branch name.

**Combined PR.** Reuse the batch feature worktree for successive issues. If it doesn't exist, start the first worker in a new one from the approved base. Give parallel writers separate branches from the last accepted batch commit. Merge their reviewed tips only while the batch worktree is idle. If the user requires exactly one pushed branch, serialize writers there. Group integration pushes when each push triggers the same expensive checks.

**Per-issue PRs.** Reuse the issue's own branch or start it from the default branch. For one dependency, start from its reviewed tip and target its branch with a stacked PR. For multiple dependencies, have the worker merge the specified reviewed tips before implementation and target the default branch. List the dependencies in the PR.

## Start and track workers

Use the guide's `parallel-start` reference for concurrent launches. A local start in an existing worktree looks like this.

```text
ORCA orchestration worker-start --environment local --run <run_id> --task <task_id> --worktree id:<full_id> --agent <agent> --json
```

Confirm the spec still matches the placement, starting commit and push target before launch. Substitute the chosen worktree and any requested model options. Let orchestration launch the worker in the background. Avoid separate agent or terminal tabs, focus changes and `--keep-open` unless the user wants to keep the session. Orca controls how workers appear. Use `worker-read` for diagnosis and `send --to dispatch:<id>` for follow-ups, even after auto-close.

Read every receipt and follow its `next`. Start all eligible work, then end your turn when waiting. Orca wakes you. Run `check` only as directed by the wake.

Keep the board current for worktrees dedicated to this batch. Use `ORCA reference add <url> --worktree id:<full_id> --json` for issues and PRs. Use `ORCA worktree set --worktree id:<full_id> --workspace-status <status> --comment "<progress>" --json` for `todo` while blocked, `in-progress` during work and `in-review` when the PR opens. Map custom status IDs and add `--unread` when the user needs to act. On a shared batch branch summarize the whole batch. Preserve unrelated metadata.

## Worker spec

Orca supplies the lifecycle preamble. Fill in this spec so the worker can act without access to your conversation. Describe new worktrees by placement and base until Orca assigns the branch.

```markdown
# Issue #<number>: <title>

## Workspace
- Repository and assignment: <repo, worktree, feature branch or new branch purpose, starting SHA, push remote and expected remote state>
- Repository instructions: <conventions and required commands>
- Dependencies: <accepted changes and any tips to merge first>
- Concurrent work: <other workers and the areas they own>

## Issue
<verbatim issue and relevant comments with authors>

## Change
<expected result, target files, constraints and areas to leave untouched>

## Acceptance
- [ ] <each observable acceptance criterion>
- [ ] <only checks assigned to this worker, commands and expected results, or none>

## Deferred checks
<checks the coordinator or CI will cover, on which branch and when. Do not duplicate them.>

## Git and reporting
- Confirm your assigned feature branch, starting commit and clean working tree before editing. Stay on this branch. Verify the push remote and branch against the assignment. If the checkout differs, the remote has unexpected history or a push would include unrelated commits, stop and ask.
- Stage only your changes and review the staged diff for scope and secrets. Commit each independently reviewable change as it is ready, referencing #<number>. Keep related code and tests together. A small issue can be one commit.
- Push each completed change to your assigned feature branch and verify the remote tip. When every push triggers expensive CI, group closely related commits into a push at a working milestone. Never push to the default branch, force-push, rewrite published commits or open a PR. If a push fails, preserve the local commits and report the error.
- For an unresolved decision use the preamble's `ask` and end your turn. Save your work and stop your servers and watchers before reporting. If closing could lose work, use `ask` and wait for the coordinator to protect the session before `worker_done`.
- Send `worker_done` once per Dispatch as directed by the preamble. Include `--files-modified`, starting and final SHAs, commits pushed, validation results, blockers and any unsaved, uncommitted or unpushed work.
```

## Supervise and integrate

On each wake, match mail to the Run, Task and Dispatch. Answer questions with `reply`, asking the user only for decisions that are theirs. For an escalation, check the worker's state and follow the guide's recovery steps.

1. Review the worker's report, `git log --oneline <start>..<tip>` and `git diff <start> <tip>` against the issue. Verify the assigned remote branch points to the reported tip and inspect remaining local changes. A successful Task can still report failed checks. Hold dependent work until review and the checks due before that wave pass.
2. Send gaps back to the worker while its branch is still reserved. Review the entire updated range. If the workspace has since been repurposed, place a fix Task on the correct branch. Never reopen a stale Dispatch into someone else's work.
3. For a combined PR, merge accepted parallel tips with `git merge --no-ff <reviewed_sha>` and push the integration branch. Changes made directly there already have commits. Resolve mechanical conflicts yourself. For substantive conflicts, abort only your own merge in an otherwise untouched worktree and assign a worker to merge the two reviewed tips and resolve the conflict. If a worker left partial commits on the batch branch, isolate that branch until repaired or continue from the last accepted SHA on a clean branch. Never include a failed issue just because it was pushed.
4. For separate PRs, run the checks due on that tip and open or update the issue's PR against its planned base with `Closes #<number>`. Attach it to the worktree.
5. Release finished sessions promptly. On each wake create Tasks for newly unblocked issues, check `task-list --environment local --run <run_id> --ready --brief` and start newly eligible work. Continue independent issues around blockers.

For a failed start or attempt, follow the receipt and recovery guide. Resolve the cause before retrying the same Task with `--retry-of <dispatch_id>`. Inspect existing commits and local work first. Preserve uncertain sessions and report circuit breakers. Mark dependents blocked if the issue cannot proceed.

## Clean up

Clean up as work finishes, including failed attempts. An open PR can need its worktree long after the worker session is done.

1. Protect work before auto-close. If a worker reports unsaved state or a draft at risk, use `worker-keep-open --dispatch <id>` before it finishes and have it save its own work. Preserve any user takeover, explicit keep request or uncertain ownership. Never discard a draft to close a session.
2. Before release, check the worker report, Git state, unsaved input and running processes. Preserve uncommitted files and unpushed commits in place. If closing might lose work, retain the session and report why.
3. Check all pages of `worker-list --environment local --run <run_id> --include-remote --json` and follow each `next`. Orca normally closes finished workers and their startup resources. For a settled batch worker kept open by default (`keepOpenByDefault`), or to free its workspace sooner, use `worker-release --dispatch <id> --json` once safe. Check the result. Follow the guide for pending or uncertain release. Never close a worker through terminal commands.
4. Check `ORCA agent list --worktree id:<full_id> --json` and `ORCA terminal list --worktree id:<full_id> --json` for leftovers. Close only an identified, finished batch helper with `ORCA terminal close --terminal <handle>` after confirming it holds no unsaved input or running work. Never close a whole tab or all sessions. Leave the coordinator and pre-existing sessions alone.
5. Remove only worktrees created by this Run, once their changes are integrated and pushed, their PR is merged or closed, or they are unused. Keep the batch worktree through delivery and any worktree still needed for a fix, a later issue or an open PR.

Before removal, require empty `git status --porcelain --untracked-files=all` output. Verify that all commits are on a pushed branch and removal would lose no sessions, unsaved buffers or valuable ignored files. If unsure, keep the worktree and report why. Use `ORCA worktree rm --worktree id:<full_id> --json` without force. Add `--delete-branch` only for a batch-created branch verified merged into the default branch.

## Deliver

For combined delivery, verify the final integration tip is pushed, run remaining shared checks there and open or update one PR with `Closes #<number>` for each accepted issue. Attach it to the batch worktree. In either mode, follow through on deferred checks, including any that need an open PR. Send failures back for fixes or report the blocker.

At the end and on return to the batch, check `gh pr view <url> --json state` and repeat the cleanup checks for finished work. Account for every issue, including those blocked before dispatch. Verify no finished batch session remains open without a reason.

Report issue outcomes, agents, validation, PR links and blockers concisely. Identify any retained work and what still needs it.
