# Mapping

The map is three sections of the scratchpad, built in order: the **dimensions** a complete answer depends on, the **canon** for each, and the **cruxes** each raises. Each section is written from the one before it.

## Dimensions

A dimension is a body of knowledge or a vantage point with its own practitioners, its own sources, and its own idea of what good looks like. Work through the four kinds and write down every one this packet touches:

| Kind | Ask | Examples |
|------|-----|----------|
| **Subject matter** | Which fields of knowledge does the problem sit in? | OAuth session handling, pre-roll advertising, Postgres query planning, tenancy law |
| **Craft** | Which disciplines make the deliverable? | Direct-response copywriting, schema design, technical writing, film editing |
| **Quality** | Which properties must the result have, and which field owns each? | Accessible (WCAG practice), fast (performance engineering), memorable (brand strategy) |
| **Point of view** | Whose view of the result differs from the maker's? | The buyer, the on-call engineer, the regulator, the competitor |

Name each dimension at the level a practitioner would call their field. "Marketing" is a department; "subscription pricing" is a field with books, experts, and data. "The retry constant in `queue.ts`" is a question, and belongs under a dimension such as "distributed job queues".

The test for a dimension: you could name a book, a standard, or a known practitioner for it. One that fails is too vague (narrow it) or too small (fold it into its parent).

For each dimension write what it **decides**: the part of the deliverable that would come out differently if this field were ignored. A dimension that decides nothing is dropped, with a line saying why.

## The lens check

The first list holds the dimensions you already knew to think of. Run each lens below over the packet and ask which dimension on the list would answer the questions it raises. A lens with no home adds a dimension, or gets one line saying why it needs none.

**Goal.** What is this for, and whose problem is it? Ask why five times, as Toyota's engineers do, until the answer stops changing. Is the stated problem the real one, or a symptom of it? Richard Rumelt's test from *Good Strategy Bad Strategy*: can you state the diagnosis in a sentence before proposing anything?

**Parts.** What are the components, stages, or sections? Keep dividing until each part could be handed to one specialist, and check the split the way Barbara Minto's pyramid asks: the parts do not overlap, and together they cover the whole. Then look at the joins: which part hands what to which, and whose field is the handoff?

**People.** Who makes this, uses it, pays for it, approves it, maintains it, competes with it, or is harmed by it? For each: what do they want, what do they fear, and what job are they hiring this for (Clayton Christensen's question)? Which of them judges the result?

**Time.** What happens before, during, and after? The first ten seconds, the first week, the first year. What must happen in order? Which steps are hard to undo?

**Failure.** Run Gary Klein's premortem: it is six months later and this failed badly. Write the three most likely stories of how. Which field would have seen each one coming? How could it be misused or attacked?

**Unknowns.** Which facts are missing that would change the answer? Which statements in the packet are assumptions treated as facts? Where a fact can only be estimated, take Daniel Kahneman's outside view: what happened to other efforts of this kind, and who keeps that record?

**Tensions.** Which two good things pull against each other here (reach and specificity, speed and safety, novelty and clarity)? Each side of a tension usually has its own field.

**Prior art.** George Pólya's question from *How to Solve It*: do you know a related problem? Who has solved this before, in this field and in a field far from it? A distant field that solved the same shape of problem is a dimension.

**Alternatives.** The null option: what happens if nothing is done? The opposite approach. The version that costs a tenth as much. The version an expert from an adjacent field would build.

**Standard.** What does excellent look like for this kind of thing? How would the best practitioner alive judge the result, and what would they notice in the first minute?

**Constraints.** Budget, deadline, skills, platform, law, brand, taste. Which are real, and which carries a field of its own (compliance, platform policy)?

**Consequences.** What does this make easier or harder afterward? Who reacts to it, and how?

Check the finished list. A list drawn from one kind has skipped the others; a list of nothing but crafts, for example, has no one speaking for the people who receive the work. Mark the two or three dimensions whose absence would damage the result most; they get the strongest models at casting.

## Canon

A seat told it is an expert answers from the average of what it has read. A seat handed the field's best sources answers from those. For each dimension, find the sources its best practitioners would name first if asked where to learn to do this properly. Fill three roles:

- **The standard**: the reference the field measures against. A specification, a textbook, a body of law, a published guideline.
- **The practitioner**: the person or team whose work defines current practice, cited by a specific work: a book, a paper, a talk, a codebase, an essay.
- **The state of the art**: the best current exemplar or the most recent authoritative finding, so the seat is not working from a consensus ten years old.

Three entries is the floor and five the ceiling. Past three, add a source only when leaving it out would embarrass you in front of a practitioner.

Rules for an entry:

- Search for it and open it this run. An entry is a specific thing with a title, an author or publisher, a year, and a link or locator (chapter, section, timestamp) that points at the part that bears on this problem.
- Write a **take-line**: what this source says that should shape the deliverable, or what the seat should use it for (a checklist, a benchmark, a model to imitate).
- Mark it `fetch` when the seat can open and read it this run, or `known` when it is a book or paywalled work the seat applies from what it knows, tagging those claims as recalled.
- Prefer the primary source to commentary on it: the RFC over the blog post explaining it, the study over the article citing it.
- Where the field has rival schools, take one source from each and say so in the take-lines. The seat reports where they disagree.
- For a point-of-view dimension, the canon is the best evidence of what those people say and do: research on them, the places they talk to each other, their own published words.

With no search tool, write the canon from memory, mark every entry `recalled`, and make verifying it the seat's first task.

A dimension with no findable canon is either not a field (fold it into another) or a new one: say so in the scratchpad, and make finding its canon the seat's first task.

## Cruxes

For each dimension, with its canon open, write the questions that field's practitioners would ask about this packet. The canon tells you what they check first, and the lens check has already raised others.

Write questions a person could answer. "What about performance?" is a topic; "Does the list still scroll at 60 fps with 10,000 rows on a mid-range phone?" is a question.

Most questions are worth knowing and change nothing. A **crux** passes this test: name two plausible answers, and the deliverable built on one differs from the deliverable built on the other. List each crux once, with:

- **Dimension**: the one it belongs to.
- **Decides**: the part of the deliverable its answer shapes.
- **Type**: fact, judgment, or preference.

When competing explanations are in play (why did the launch underperform, why is the build slow), write the crux as Richards Heuer's analysis of competing hypotheses does: list the hypotheses and ask which evidence would be surprising under each. Evidence every hypothesis predicts settles nothing.

Check the set before casting. A set with no crux anyone could get wrong has been written too safely; find the question you would least like to be asked about this problem and add it. Two to four cruxes per dimension is typical; a dimension with seven is two dimensions.

## Form of the map

```markdown
## Dimensions
| # | Dimension | Kind | Decides | Seat |
|---|-----------|------|---------|------|
| D1 | Skippable pre-roll advertising | subject matter | What the first five seconds must show | (filled at casting) |

Dropped: <dimension>: <why>
Lens check: Goal → D1 · Failure → D3 · Time → none, a single 30-second viewing

## Canon
### D1 Skippable pre-roll advertising
- <title>, <author or publisher>, <year> · <link or locator> · fetch · standard · take: …
- … · known · practitioner · take: …
- … · fetch · state of the art · take: …

## Cruxes
1. <question> · dimension: D1 · decides: the offer in the first 3 seconds · type: judgment · owner: (the seat, or the user for a preference; filled at casting)
```
