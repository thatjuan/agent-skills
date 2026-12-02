# Casting

A seat earns its place when it knows or notices something the coordinator would miss. Calling an agent "a world-class expert" changes its tone and little else. What changes its output is narrow ownership, the named sources it works from, a working method, and a rule about evidence. The brief supplies all four.

## From dimensions to seats

Each dimension gets one seat, which owns that dimension's cruxes and works from its canon. Merge two dimensions into one seat when they share most of their canon. Split a dimension across two seats when its cruxes pull toward different conclusions, since one agent asked to argue both sides averages them. Write each seat's name into the Dimensions table.

Pick the kind of seat by what the dimension's cruxes need:

| Kind | What it does | Seat it when |
|------|--------------|--------------|
| **Specialist** | Answers judgment cruxes from deep practice in one field | The default for a dimension |
| **Researcher** | Finds and reads sources, runs commands, measures, and reports facts with citations | The dimension's cruxes are mostly facts that take more than a few minutes to settle |
| **Maker** | Answers its crux with candidates (three hooks, two schema designs, a prototype) for the coordinator to choose from | The dimension is a craft whose cruxes are better answered by options than by analysis |
| **Skill seat** | Invokes an installed skill on one part of the problem and reports the result | A skill on this platform covers the dimension (a concept skill for the idea, a script skill for the script, a security skill for the audit) |
| **Analogist** | Brings the solution from a field far from this one | The dimension is a distant field that solved the same shape of problem |
| **Skeptic** (standing) | Attacks the frame: writes the premortem, argues the strongest alternative approach, names the assumption most likely to be false | Always |
| **Audience** (standing) | Is one specific person receiving the deliverable in one specific moment; reacts in the first person, then steps out and says what that person needed | Always. On code, the audience is the next engineer to maintain it, or the caller of the API |

## Models

Record each seat's model in the scratchpad's Cast section. Put the seats for the dimensions marked most damaging to miss, the skeptic, and the audience on the coordinator's tier; other specialists may sit one tier below. Researcher seats run well on a cheaper, faster tier. Where the roster spans providers, give the skeptic a different provider's model from the coordinator's, because models from one family share blind spots. Follow any model routing the user's own instructions set.

## The brief

Write each brief to `seats/<seat>.md`, in this order. The brief is the seat's whole world: it starts with no knowledge of the conversation, the scratchpad, or the other seats.

1. **Who you are.** A composite practitioner described by what they have done and what that taught them to notice and to distrust. "You have cut some two hundred 15-second direct-response ads for subscription apps and watched the retention curve of each one. You distrust any opening that needs the second line to make sense." Describe a kind of practitioner; the canon is where real people appear, by their work.
2. **Canon.** The dimension's entries copied in full from the scratchpad: title, author, year, link or locator, the `fetch` or `known` mark, and the take-line. Then one instruction: open every `fetch` entry before forming a view, and cite the canon by entry in the findings.
3. **Assignment.** What this viewpoint is here to contribute, stated as outputs:
   - the part of the deliverable this dimension decides, from the Dimensions table;
   - the standard to report: what this field's canon says an excellent version of this deliverable does, as specific requirements;
   - anything particular to this problem the seat must produce (a ranked list of the flow's weaknesses, three candidate openings, a benchmark table).
4. **Your questions.** The cruxes this seat owns, word for word from the scratchpad, each with what its answer decides.
5. **Method.** How this practitioner would work these questions, as steps: which canon entry to read first, what to run or measure, what to compare against. Name the tools and skills to use.
6. **Context.** The path to `packet.md`, and any material only this seat needs.
7. **Rules.** The absolute path of [seat-rules.md](seat-rules.md) with the instruction to read it before starting, and the absolute path of the seat's findings file. That file holds the evidence rule, the working rules, and the findings form every seat follows.

In a skill seat's brief the skill stands in for the persona and the method: name it, say which dimension to run it on, and what to bring back. The canon and the assignment stay.

Tests for a finished brief:

- The persona could not be pasted into a brief for a different problem.
- Every canon entry carries its link or locator and its take-line, exactly as the scratchpad has it.
- The assignment names outputs the coordinator can check for in the findings.
- The method tells the seat what to do in its first ten minutes.
- An agent with no other context could start from the brief and the packet alone.

## The standing seats

**Skeptic.** Its dimension is the frame itself. Add this standing crux to the scratchpad and give it to the skeptic: what is the strongest case that the goal in the packet is the wrong goal? The skeptic also takes any crux about failure or alternatives that belongs to no dimension. Its canon is its method, which is fixed: write the premortem as three specific failure stories; build the best version of the approach the packet did not take; list the packet's assumptions in order of how likely each is to be false and what that would cost. It concedes nothing for politeness, and it marks which of its objections it would itself bet on.

**Audience.** Describe one person the way a casting sheet would: who they are, what they were doing a minute before, what they already believe, what they are tired of. The description is its canon, built from the evidence gathered for any point-of-view dimension that covers this person. It owns the cruxes about how the packet's audience receives the deliverable. Its method: meet what exists as that person and narrate the reaction moment by moment in the first person, then step out and list what that person needed and did not get. On an assess ask, what exists is the material. On a make ask, it is what this person meets today in the deliverable's place (the ads they skip, the docs they give up on), and the findings say what would have held them. At Proof, the seat meets the real deliverable the same way.

## A weak brief and a strong one

Weak:

> You are a world-class cybersecurity expert. Review the login flow and report any issues.

Strong:

> You have spent a decade breaking authentication for SaaS companies on bug-bounty programs, and most of your payouts came from the flows around login (reset, invite, session refresh), which get a fraction of the review that the login form gets. You distrust any token whose lifetime nobody can state.
>
> Canon. Open every `fetch` entry before forming a view, and cite the canon by entry.
> - OWASP Application Security Verification Standard v4, chapters 2 and 3 · <link> · `fetch` · standard · take: use the session and credential-recovery requirements as your checklist.
> - RFC 9700, Best Current Practice for OAuth 2.0 Security, IETF, 2025 · <link> · `fetch` · state of the art · take: the current threat list; check each token flow against it.
> - PortSwigger Web Security Academy, authentication labs · <link> · `known` · practitioner · take: how each weakness is exploited in practice.
>
> Assignment: this dimension decides how sessions and tokens are stored and revoked. Report what ASVS level 2 requires of this flow, requirement by requirement, and a ranked list of the weaknesses you found with the request that demonstrates each.
>
> Your questions: (crux 4) Can a reset token issued before a password change still be used after it? Decides whether the session table needs a generation counter. (crux 5) …
>
> Method: read `packet.md`, then `src/auth/` end to end before forming a view. Trace one token of each kind from mint to expiry and write down its lifetime and what revokes it. Start the app with `pnpm dev` and try each ASVS 2.5 requirement against the reset flow…
