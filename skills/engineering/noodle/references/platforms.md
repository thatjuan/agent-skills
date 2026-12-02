# Platforms

Noodle needs three things from the platform it runs on: a **roster** of the agents and models it can start, a way to **spawn** several at once with a prompt each, and a way to **continue** one with its context intact. Find out what this session has before framing.

## Reading the roster

Take the roster from what the platform says about itself, in this session:

- The system prompt: the model you are running on, and any list of current models, which usually states their ranking.
- The spawning tool's own schema: its agent types and the values its model option accepts.
- The CLI help of any orchestrator present.
- The user's instructions (`CLAUDE.md`, `AGENTS.md`): model routing rules there win over the defaults here.

The **coordinator** is the most capable model on the roster, ranked by its provider's own tiering; between providers, take the newest top tier, and prefer the host's own model on a tie, since a host that coordinates loses nothing in handoffs.

Also list the installed skills and custom agent types. Any that covers a dimension of the problem is a candidate seat.

## The coordinator is another agent

When the host is on a weaker model than the coordinator, spawn the coordinator with this skill's path, the user's ask, and the record directory. It writes the packet, the first take, the scratchpad, and the briefs to that directory and reports back. The host shows the user the plan sentence and the seat table from the scratchpad and, on their go-ahead, starts the seats, since an agent spawned by the host usually cannot spawn agents of its own. After the seats report, continue the same coordinator for Collide and Build; the findings files carry everything across.

## Claude Code

- **Spawn**: the Agent tool, one call per seat, all in one message so they run in parallel. Use a general-purpose agent type unless a custom type fits the seat. Set the model per seat with the tool's model option.
- **Prompt**: the brief's full text. A seat starts with no knowledge of this conversation.
- **Collect**: seats run in the background and each completion arrives as a notification. Wait for all of them, then read the findings files.
- **Continue**: SendMessage to the seat's agent id, for cross-examination and Proof.
- **Skill seats**: name the skill in the brief and tell the seat to invoke it. Give the path to its `SKILL.md` as a fallback for a seat whose agent type cannot invoke skills.

## Orca

Orca is present when the session has `ORCA_TERMINAL_HANDLE` or `ORCA_CLI_COMMAND` set, or the user mentions it. Its roster adds every agent Orca can start, which often spans providers; the `--agent` list in `ORCA orchestration worker-start --help` shows them.

- Invoke the `orchestration` skill and load its version-matched guide. It is the source of truth for the executable, command syntax, waking, `send`, and release.
- Seats on the host's own provider run as in-session subagents, as above. Seats on another provider's model run as Orca workers: `worker-start --worktree current --agent <agent> --model <id> --spec-file .noodle/<slug>/seats/<seat>.md`. Workers finish with `worker_done`, its summary holding the headline and findings path.
- Continue a worker with `send`. Release every worker at the end, as the guide describes.
- A cross-provider roster is the best case for the skeptic seat: put it on a different provider from the coordinator.

## Other harnesses

Use whatever the harness offers for starting a subagent with a prompt. Where it has none, run the seats yourself in sequence: take one brief, write its findings file in full, and only then open the next brief, without rereading earlier findings until Collide. Tell the user the seats shared one mind, since their agreement then counts for less.
