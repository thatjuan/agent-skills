# noodle

> Takes a problem apart before solving it: lists the fields of expertise, qualities, and points of view a complete answer depends on, finds each one's top sources, casts an expert persona per field briefed with those sources, runs them as parallel subagents, reconciles where they disagree, and builds what you asked for.

## What it does

`noodle` works on anything you hand it: a brief for something to make, a question, a draft, an implementation, a decision. The most capable model on the platform acts as coordinator and runs eleven steps, keeping a scratchpad that it fills section by section and rereads before each one.

1. **Set up.** It reads the platform's roster of agents, models, and installed skills (Claude Code subagents, Orca workers across providers, or whatever the harness offers) and names the coordinator.
2. **Frame.** It writes a packet any stranger could start from: your ask verbatim, the goal underneath it, the deliverable, its audience, the givens. It also records its own five-line first take and hides it from everyone else.
3. **Dimensions.** It lists every dimension a complete answer depends on: the subject matters the problem sits in, the crafts that make the deliverable, the qualities the result must have, and the points of view of the people it touches. Twelve lenses (goal, parts, people, time, failure, unknowns, tensions, prior art, alternatives, standard, constraints, consequences) then check the list for what it missed.
4. **Canon.** For each dimension it finds the sources the field's best practitioners would name first: the standard reference, the leading practitioner's work, and the state of the art. Each is searched for, opened, and recorded with a link and a line on what to take from it.
5. **Cruxes.** With the canon open, it writes the questions each field would ask. A question becomes a **crux** when two plausible answers would produce different deliverables.
6. **Cast.** Each dimension gets a seat, and each seat a brief: a practitioner described by experience, the dimension's canon in full, an assignment listing what that viewpoint owes back, the exact cruxes owned, and a working method. A skeptic and an audience member always sit. An installed skill that covers a dimension takes its seat. Before any seat starts, you see a one-sentence plan and a table of dimensions, their sources, and the agent and model for each, and nothing runs until you give the go-ahead.
7. **Run.** Every seat works in parallel and blind to the others, reads its canon, and writes findings with each claim tagged `read`, `ran`, `reasoned`, or `recalled`.
8. **Collide.** The coordinator builds a ledger of every crux. Disagreements are settled by evidence first, then cross-examination, then a written ruling, and go to you when they are a matter of taste.
9. **Build.** One author builds the deliverable from the ledger, and records where each resolved crux landed in it.
10. **Proof.** The skeptic, the audience, and any seat that owned a disputed crux check the result against their findings.
11. **Report.** You get the deliverable, what changed from the first take and which seat drove each change, the assumptions still carried with the cheapest test for each, and any call that is yours.

The method borrows from fields that have studied group judgment. Seats work independently before anyone compares notes, as in RAND's Delphi method, because the first opinion voiced in a room anchors the rest. The skeptic runs Gary Klein's premortem. Competing explanations are weighed the way Richards Heuer's *Psychology of Intelligence Analysis* teaches, by asking which evidence would be surprising under each. The lenses draw on Pólya's *How to Solve It*, Minto's pyramid, Rumelt's diagnosis, and Kahneman's outside view.

Three choices do most of the work:

- **Fields first, sources second, questions third.** A panel of "a marketer, an engineer, and a designer" returns three generic opinions. Here the fields are chosen for this problem, each seat is handed its field's best sources with links, and its questions are the ones those sources would raise.
- **Evidence tags.** A claim marked `recalled` is treated as a lead. Quotes and numbers are attributed only to sources opened during the run.
- **The first take.** The coordinator's unaided answer is kept and compared at the end, so the report can say what the cast changed, including when the answer is "not much."

## When to use it

- *"Noodle on this: a 30-second ad for our budgeting app, aimed at freelancers."*
- *"Noodle on why our trial-to-paid conversion dropped in March."*
- *"Noodle this migration plan before we commit to it."*
- *"I want this auth module understood from every angle. Noodle it."*
- *"Noodle on whether we should build our own job queue or adopt Temporal."*
- *"Get a panel of experts on this pricing page copy."*

A problem with one or two dimensions gets a direct answer from their canon and no cast. One with more than eight is split, and you pick the part to start on.

**Not the right skill if** you have a finished artifact and want it revised until critics score it a 9 (→ [`council`](../council/)), or the work is already specified and only needs doing (→ [`batch-implement`](../batch-implement/)).

## Example walkthrough

**Prompt**

> Noodle on this: a 30-second pre-roll ad script for a Mac app that lets coding agents test software inside virtual machines. Audience is developers who already use agents.

**What the skill does** (the findings below are invented for this illustration)

1. **Frames** the goal as "a developer who sees five seconds of this installs the app this week," and writes a first take: screen recording, a voiceover listing features, a logo.
2. **Lists four dimensions**: skippable pre-roll advertising, developer-tools positioning, the product's real capabilities, and hook writing. The lens check adds none.
3. **Finds the canon** for each. For pre-roll: the platform's own skippable-ad guidance as the standard, a direct-response editor's published teardown reel as the practitioner, and this year's best-performing developer-tool spots as the state of the art.
4. **Writes seven cruxes**, among them: what a developer must see before the skip button appears at five seconds; whether the pain is "my agent says it works and it doesn't" or "testing is slow"; whether a terminal on screen reads as credible or as noise at phone size.
5. **Casts** six seats: a direct-response video editor, a developer-tools positioning specialist, a researcher who pulls the product's real capabilities from its docs, the installed `viral-video-script` skill as a maker seat producing hooks, the skeptic, and the audience: a staff engineer between two agent runs, sound off.
6. **Collides** the findings. The editor and the audience disagree on whether to open on the product or on the failure; the researcher's fact that the agent's own screenshot of a broken build is available as footage settles it.
7. **Builds** the script through `video-script`, **proofs** it with the skeptic and audience, and reports.

A ledger row:

```markdown
| 3 | Open on product or on the failure? | editor: failure (high) · audience: "I skipped; I've seen this pain framed 50 times" | contested → settled by evidence: open on the agent's own screenshot of the broken build | Frame 1, 0:00–0:03 |
```

And from the report:

```markdown
Changed from the first take
- Opens on the agent's screenshot of a broken build, where the first take opened on a logo sting (audience, researcher).
- No voiceover for the first five seconds; pre-roll starts muted for most of this audience (editor, read from the platform's guidance).
- One capability shown end to end, where the first take listed four (skeptic's premortem: "nobody could say what it does").

Still assumed
- Developers trust a real terminal more than a motion-graphics rendering of one. Cheapest test: two cuts, 200 views each.
```

## Installation

```bash
npx skills add thatjuan/agent-skills --skill noodle
```

Runs on any harness that can start subagents. In Orca, seats can sit on other providers' models through the `orchestration` skill that ships with it.

## Bundled resources

| File | Purpose |
|------|---------|
| [`SKILL.md`](SKILL.md) | The vocabulary, sizing, the scratchpad form, and the eleven steps from set up to report |
| [`references/mapping.md`](references/mapping.md) | The four kinds of dimension, the twelve-lens check, the rules for choosing and recording canon, the crux test, and the form of the map |
| [`references/casting.md`](references/casting.md) | Seat kinds, model choice, the seven-part brief, the standing seats, and a weak brief beside a strong one |
| [`references/seat-rules.md`](references/seat-rules.md) | What every seat follows: the evidence tags, the canon rule, the working rules, and the findings form |
| [`references/platforms.md`](references/platforms.md) | Reading the roster and naming the coordinator; spawning, continuing, and collecting seats in Claude Code, Orca, and other harnesses |

## Tips

- Say who judges the result and where it will live. The audience seat and the standard the work is held to both come from that.
- Point it at the real material: the repo, the draft, the analytics export, the reference ads. Seats cite what they read, and a seat with nothing to read can only recall.
- State what is already decided. Givens stay out of the map, and the cast spends itself on what is open.
- Read the table at the go-ahead. Adding a field the list missed, or swapping in a source you trust more, is cheapest before any seat runs.
- Name models if you care which sit. A skeptic on a different provider from the coordinator catches more.
- Read the "still assumed" list before acting on the result. It is the honest edge of what the noodle established.
- Keep the record when the problem will come back. The scratchpad lets a later session resume without re-running the cast.

## Related skills

- [`council`](../council/): take the finished deliverable through a critique-and-revise loop until every critic scores it a 9.
- [`capture-issues`](../capture-issues/): turn a noodled plan into GitHub issues.
- [`big-idea`](https://github.com/thatjuan/video-prod/tree/main/.agents/skills/big-idea), [`video-script`](https://github.com/thatjuan/video-prod/tree/main/.agents/skills/video-script), [`creative-director`](https://github.com/thatjuan/video-prod/tree/main/.agents/skills/creative-director): skills a noodle will seat or build through when the problem is creative.
