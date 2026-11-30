# Mapping

The map turns one problem into the questions it is made of. Run each lens below over the packet and write down every question it raises, in `map.md`, under the lens's name. A lens that raises nothing gets one line saying why.

Write questions a person could answer. "What about performance?" is a topic; "Does the list still scroll at 60 fps with 10,000 rows on a mid-range phone?" is a question.

## The lenses

**Goal.** What is this for, and whose problem is it? Ask why five times, as Toyota's engineers do, until the answer stops changing. What would the user see in the world if this worked? Is the stated problem the real one, or a symptom of it? Richard Rumelt's test from *Good Strategy Bad Strategy*: can you state the diagnosis in a sentence before proposing anything?

**Parts.** What are the components, stages, or sections? Keep dividing until each part could be handed to one specialist, and check the split the way Barbara Minto's pyramid asks: the parts do not overlap, and together they cover the whole. Then look at the joins. Which part hands what to which, and where does a failure in one part surface in another?

**People.** Who makes this, uses it, pays for it, approves it, maintains it, competes with it, or is harmed by it? For each: what do they want, what do they fear, and what job are they hiring this for (Clayton Christensen's question)? Which of them judges the result?

**Time.** What happens before, during, and after? The first ten seconds, the first week, the first year. What must happen in order? Which steps are hard to undo?

**Failure.** Run Gary Klein's premortem: it is six months later and this failed badly. Write the three most likely stories of how. Then invert, as Charlie Munger does: what would guarantee a bad result, and is any of it already in the plan? How could it be misused or attacked?

**Unknowns.** Which facts are missing that would change the answer? Which statements in the packet are assumptions treated as facts? For each unknown: can it be looked up, measured, or only estimated? Where it can only be estimated, take Daniel Kahneman's outside view first: what happened to other efforts of this kind?

**Tensions.** Which two good things pull against each other here (reach and specificity, speed and safety, novelty and clarity)? Where is the user choosing without having said so?

**Prior art.** George Pólya's question from *How to Solve It*: do you know a related problem? Who has solved this before, in this field and in a field far from it? What is the standard move, and what is the mistake that field already learned to avoid? What are the canonical sources a practitioner would reach for?

**Alternatives.** The null option: what happens if nothing is done? The opposite approach. The version that costs a tenth as much. The version an expert from an adjacent field would build. Before removing anything that exists, G. K. Chesterton's fence: why was it put there?

**Standard.** What does excellent look like for this kind of thing? Name two or three exemplars. How would the best practitioner alive judge the result, and what would they notice in the first minute?

**Constraints.** Budget, deadline, skills, platform, law, brand, taste. Which are real, and which has everyone assumed without checking?

**Consequences.** What does this make easier or harder afterward? Who reacts to it, and how? What does the second version need that the first should leave room for?

## Finding the cruxes

Most questions on the map are worth knowing and change nothing. A **crux** passes this test: name two plausible answers, and the deliverable built on one differs from the deliverable built on the other. List each crux once, at the end of the map, with:

- **Decides**: the part of the deliverable its answer shapes.
- **Type**: fact, judgment, or preference.
- **Answered by**: the kind of mind or evidence it needs (a retention analyst, the Postgres query plan, three reference ads watched with a stopwatch).

When competing explanations are in play (why did the launch underperform, why is the build slow), write the crux as Richards Heuer's analysis of competing hypotheses does: list the hypotheses and ask which evidence would be surprising under each. Evidence every hypothesis predicts settles nothing.

Check the set before casting. A map whose cruxes all sit under one or two lenses has usually skipped Failure, People, or Alternatives. A map with no crux anyone could get wrong has been written too safely; find the question you would least like to be asked about this problem and add it.

## Form of map.md

```markdown
# Map: <slug>

## Goal
- Q: …
- Q: … → crux 1

## Parts
…

## Cruxes
1. <question> · decides: the offer in the first 3 seconds · type: judgment · answered by: direct-response editor · owner: (the seat, or the user for a preference; filled in at casting)
```
