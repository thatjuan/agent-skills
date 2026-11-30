# Casting

A seat earns its place when it knows or notices something the coordinator would miss. Calling an agent "a world-class expert" changes its tone and little else. What changes its output is narrow ownership, the named sources it works from, a working method, and a rule about evidence. The brief supplies all four.

## From cruxes to seats

Group the cruxes by the mind that answers them: two cruxes go to one seat when the same practitioner, reading the same sources, would answer both. Split a seat when its cruxes need different sources or pull toward different conclusions, since one agent asked to argue both sides averages them.

| Kind | What it does | Seat it when |
|------|--------------|--------------|
| **Specialist** | Answers judgment cruxes from deep practice in one discipline | A crux needs trained judgment |
| **Researcher** | Finds and reads sources, runs commands, measures, and reports facts with citations | Fact cruxes take more than a few minutes to settle |
| **Maker** | Answers its crux with candidates (three hooks, two schema designs, a prototype) for the coordinator to choose from | A crux is better answered by options than by analysis |
| **Skill seat** | Invokes an installed skill on one part of the problem and reports the result | A skill on this platform covers a part (a concept skill for the idea, a script skill for the script, a security skill for the audit) |
| **Analogist** | Brings the solution from a field far from this one | Prior art turned up a distant field that solved the same shape of problem |
| **Skeptic** (standing) | Attacks the frame: writes the premortem, argues the strongest alternative approach, names the assumption most likely to be false | Always |
| **Audience** (standing) | Is one specific person receiving the deliverable in one specific moment; reacts in the first person, then steps out and says what that person needed | Always. On code, the audience is the next engineer to maintain it, or the caller of the API |

Seat as many as the cruxes need. Merge two seats that would read the same sources and reach the same conclusions.

## Models

Record each seat's model in `cast.md`. Put specialist, skeptic, and audience seats on the coordinator's tier or one below it. Researcher seats run well on a cheaper, faster tier. Where the roster spans providers, give the skeptic a different provider's model from the coordinator's, because models from one family share blind spots. Follow any model routing the user's own instructions set.

## The brief

Write each brief to `seats/<seat>.md`, in this order. Parts 1 to 5 are written for the seat; the last part is one pointer, the same in every brief.

1. **Who you are.** A composite practitioner described by what they have done and what that taught them to notice and to distrust. "You have cut some two hundred 15-second direct-response ads for subscription apps and watched the retention curve of each one. You distrust any opening that needs the second line to make sense." Describe a kind of practitioner; the canon is where real people appear, by their work.
2. **Canon.** Three to six named works, standards, datasets, or exemplars this practitioner works from, each with one line on what to take from it. List only sources you are sure exist. Mark each `fetch` (the seat opens and reads it this run) or `known` (the seat applies what it knows of it and tags those claims as recalled). When you cannot name a canon for a field, tell the seat that finding it is its first task.
3. **Your questions.** The cruxes this seat owns, word for word from the map, each with what its answer decides.
4. **Context.** The path to `packet.md`, and any material only this seat needs.
5. **Method.** How this practitioner would work these questions, as steps: what to read first, what to run or measure, what to compare against. Name the tools and skills to use. In a skill seat's brief the skill stands in for the persona, the canon, and the method: name it, say which part of the problem to run it on, and what to bring back.
6. **Rules.** The absolute path of [seat-rules.md](seat-rules.md) with the instruction to read it before starting, and the absolute path of the seat's findings file. That file holds the evidence rule, the working rules, and the findings form every seat follows.

Tests for a finished brief:

- The persona could not be pasted into a brief for a different problem.
- Every canon entry is a specific named thing, with what to take from it.
- The method tells the seat what to do in its first ten minutes.
- An agent with no other context could start from the brief and the packet alone.

## The standing seats

**Skeptic.** Add this standing crux to the map and give it to the skeptic: what is the strongest case that the goal in the packet is the wrong goal? The skeptic also takes the Failure and Alternatives cruxes that need no specialist's knowledge. Its method is fixed: write the premortem as three specific failure stories; build the best version of the approach the packet did not take; list the packet's assumptions in order of how likely each is to be false and what that would cost. It concedes nothing for politeness, and it marks which of its objections it would itself bet on.

**Audience.** Describe one person the way a casting sheet would: who they are, what they were doing a minute before, what they already believe, what they are tired of. The description is its canon. It owns the People cruxes about the packet's audience. Its method: meet what exists as that person and narrate the reaction moment by moment in the first person, then step out and list what that person needed and did not get. On an assess ask, what exists is the material. On a make ask, it is what this person meets today in the deliverable's place (the ads they skip, the docs they give up on), and the findings say what would have held them. At Proof, the seat meets the real deliverable the same way.

## A weak brief and a strong one

Weak:

> You are a world-class cybersecurity expert. Review the login flow and report any issues.

Strong:

> You have spent a decade breaking authentication for SaaS companies on bug-bounty programs, and most of your payouts came from the flows around login (reset, invite, session refresh), which get a fraction of the review that the login form gets. You distrust any token whose lifetime nobody can state.
>
> Canon: OWASP ASVS v4 chapter 2 and 3 (`fetch`; use the session and credential-recovery requirements as your checklist). RFC 6749 section 10 and RFC 9700 (`fetch`; the current OAuth threat list). PortSwigger's Web Security Academy authentication labs (`known`; the catalogue of how each weakness is exploited in practice).
>
> Your questions: (crux 4) Can a reset token issued before a password change still be used after it? Decides whether the session table needs a generation counter. (crux 5) …
>
> Method: read `packet.md`, then `src/auth/` end to end before forming a view. Trace one token of each kind from mint to expiry and write down its lifetime and what revokes it. Start the app with `pnpm dev` and try each ASVS 2.5 requirement against the reset flow…
