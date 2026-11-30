---
name: noodle
description: "Take a problem, question, plan, implementation, or creative brief apart before solving it: map its parts, viewpoints, criticisms, and open questions, cast a purpose-built expert persona for each crux, run the personas as parallel subagents under the most capable model available, reconcile their disagreements, then deliver what the user asked for. Use when the user says noodle or asks to noodle on something, wants a problem understood from every angle before it is solved, or asks for a panel of experts or personas on a task."
---

# Noodle

A single pass at a hard problem returns the answer one mind reaches first. Noodle replaces that pass with a **map** of the problem, a **cast** of specialists built from the map, and a **ledger** where their findings collide. The deliverable is then built by one author from the ledger.

The order carries the method. Questions come first and personas are derived from them, so every seat exists because a specific question needs that mind. Seats work blind to each other, so a disagreement between them is information about the problem.

## Vocabulary

| Word | Meaning |
|------|---------|
| **Host** | The session the user invoked. It dispatches seats and talks to the user |
| **Coordinator** | The most capable model the platform offers. It frames, maps, casts, rules on the ledger, and builds. The host is the coordinator when it runs on that model |
| **Packet** | `packet.md`: everything a seat needs to know about the task, written once and shared by every seat |
| **Map** | `map.md`: the problem taken apart into questions, lens by lens |
| **Crux** | A question on the map where two plausible answers would produce different deliverables |
| **Seat** | One subagent with a persona, a canon, and the cruxes it owns |
| **Brief** | `seats/<seat>.md`: the prompt for one seat |
| **Findings** | `findings/<seat>.md`: what a seat reports, every claim tagged with how it was established |
| **Ledger** | `ledger.md`: each crux, what each seat answered, and how it was resolved |

## Size the work

| The map shows | Do |
|---------------|----|
| Fewer than three cruxes | Answer from the map yourself and say that no cast was needed |
| Three to twelve cruxes | The full method, usually four to seven seats |
| More than twelve cruxes | The problem is several problems. Split it, show the user the split, and noodle the part they pick first |

The kind of ask sets the deliverable:

| Kind | The user gave | They get |
|------|---------------|----------|
| **Make** | A brief for something that does not exist (a script, a design, a plan, a feature) | The thing, built |
| **Understand** | A question, a system, a topic | An explanation organized by the map: the parts, what is settled, what is contested, what is unknown |
| **Assess** | An existing implementation, draft, or solution | A verdict, the problems ranked with a fix for each, and what to keep. The improved version when they asked for one |
| **Decide** | A choice between options | A recommendation, the reasons, and the conditions that would flip it |

## 1. Set up

1. Read [references/platforms.md](references/platforms.md). It tells you how to find the roster of agents and models on this platform, name the coordinator, and spawn, continue, and collect seats.
2. When you are the host on a weaker model, spawn the coordinator and hand it steps 2–4, 6, and 7 through the record directory; you keep steps 5, 8, and 9.
3. Create the record directory `.noodle/<slug>/` at the workspace root (the scratch directory when there is no workspace), the slug a short kebab-case name for the problem, and add `.noodle/` to `.git/info/exclude` in a git repo. Every path written into a brief is absolute, since a seat may start in another directory.

## 2. Frame

Gather before framing: read every file, link, and attachment the user pointed at, and enough of the surrounding project to know where the deliverable will live.

Write `packet.md`:

- **Ask**: the user's words, verbatim.
- **Kind**: make, understand, assess, or decide.
- **Goal**: the result the user wants in the world, in one sentence. When the problem underneath differs from the problem as stated, write both.
- **Deliverable**: what gets handed over, its form, and where it goes: the place the user named, else where such things live in the workspace, else the reply.
- **Audience**: who receives it and decides whether it is good, and what they care about.
- **Givens**: constraints, decisions already made, and anything the user said must stay.
- **Material**: paths and links to everything relevant, with a line on what each is.
- **Done**: what a finished, excellent result looks like, concretely enough to check.
- **Settled**: facts established and assumptions made after framing, each marked `fact` with its source or `assumed`. Empty at first; step 3 fills it.

Done when a capable stranger handed only the packet could start work without asking a question.

Then write `first-take.md`: a five-line sketch of the answer you would give with no further work (for a script, its concept and shape; for a decision, the pick and the reason). Seats never see it. Step 9 measures the noodle against it.

## 3. Map

Read [references/mapping.md](references/mapping.md) and run every lens over the problem, writing the questions each one raises into `map.md`. Mark the cruxes and type each one:

- **Fact**: answerable by looking, reading, running, or measuring.
- **Judgment**: answerable only by expertise.
- **Preference**: answerable only by the user.

Answer any fact you can settle in a few minutes now and record it under the packet's Settled. Ask the user the preference cruxes that would change the cast, in one message, each with what its answer changes; record every other preference under Settled as `assumed` and keep going. A preference crux belongs to the user and takes no seat.

Done when every lens has produced questions or a one-line reason it has none, and every crux names what it decides and the kind of mind or evidence that answers it.

## 4. Cast

Read [references/casting.md](references/casting.md). Group the cruxes by the mind that answers them, add the two standing seats (the **skeptic** and the **audience**), and check the available skills and agent types for any that covers a part of the problem: a skill that fits a part becomes a seat, run by an agent told to invoke it. A skill that covers the deliverable's whole form waits for Build.

Write one brief per seat. A seat with nothing but a job title returns the same answer the coordinator would have given; the brief's canon, method, and evidence rule are what make the seat better than you at its part.

Write `cast.md`, in under 20 lines:

- **Plan**: one sentence saying how this noodle will get from the ask to the deliverable.
- **Agents**: the coordinator, then one line per seat, each with its agent (the agent type or Orca agent that runs it), its model, its kind, and the cruxes it owns.
- **Cruxes**: the numbered list.

Done when every fact and judgment crux is owned by exactly one seat, every seat owns at least one, and each brief passes the tests in casting.md.

Show the user the plan sentence and the agents list, ask for the go-ahead, and end your turn. Start no seat until the user gives it. When they change the plan, a seat, or a model, update `cast.md` and the briefs it touches, then show the list again.

## 5. Run

With the user's go-ahead, start every seat in one turn so they run in parallel. Each seat receives its brief, which points it to the packet and to [references/seat-rules.md](references/seat-rules.md), writes its findings file, and replies with a three-line headline. Seats see neither each other's briefs nor each other's findings.

A seat that fails or returns findings without evidence tags is run once more with the gap named.

## 6. Collide

Read every findings file in full; the headlines are for tracking only. Build `ledger.md` with one row per crux: each seat's answer and confidence, then a status.

- **Settled**: the seats that answered agree, and their agreement rests on evidence or on reasoning from different starting points. Seats that agree because they read the same packet line are one data point; treat that crux as open.
- **Contested**: seats disagree. Resolve in this order and stop at the first that works: get the evidence (look it up, run it, measure it); cross-examine, sending each seat the other's claim and evidence and asking what would change its answer; rule yourself and write the reason; carry it to the user when it is a matter of taste or values.
- **Open**: nobody answered it, or a finding raised a crux the map missed. Add it to the map, then research it yourself or cast a new seat.

Read each seat's "for other seats" and "traps" sections for things no crux asked about; these are where a cast most often beats a single pass.

Two rounds of cross-examination and new seats at most. Done when every crux is settled, ruled with a written reason, or carried as a named assumption with the cheapest test that would settle it.

## 7. Build

The coordinator alone builds the deliverable, so it has one hand. Build from the ledger, in the form the packet names. When an available skill covers that form, build through the skill with the ledger as its input.

Add a "landed" column to the ledger as you go: where in the deliverable each crux's resolution shows up. A resolved crux with nowhere to land means the deliverable is ignoring something the cast learned.

## 8. Proof

Send the deliverable back to the skeptic, the audience, and any seat that owned a contested crux, continuing each with its context intact. Each answers two questions: where the deliverable departs from its findings, and the one change most worth making. Take the changes that are right, and say why for any you decline. Run or render anything that can be run or rendered. One pass.

## 9. Report

Put the deliverable in place, then tell the user:

- What changed between `first-take.md` and the deliverable, one line per change with the seat that drove it. When little changed, say so.
- Each assumption still carried, riskiest first, with its cheapest test.
- Any contested crux that is the user's call, with both positions.
- Where the record lives, and that you will delete it unless they want it kept.
