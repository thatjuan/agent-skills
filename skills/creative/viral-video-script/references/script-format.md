# Script Format

The beat schema, the read budget, the cold-read prompt, and a complete worked example. The document skeleton is in `SKILL.md` under **Output**.

## Contents

- [Beat schema](#beat-schema)
- [Field conventions](#field-conventions)
- [Pacing and the read budget](#pacing-and-the-read-budget)
- [Cold read](#cold-read)
- [Worked example](#worked-example)

---

## Beat schema

Each beat is an H3 with its number, timecode, and its join to the beat before it:

```markdown
### Beat [N] — `MM:SS–MM:SS` — [hook | but | therefore]
**Shot:** [What the camera sees: place, person, action, framing. One or two sentences.]
**Says:** *[Speaker]* "[Line]" *(delivery)*
**Text:** [On-screen text, exactly as it appears, with a timecode when it stays up past this beat]
**Because:** [What in the beat before caused this one]
**New:** [The one new thing the viewer now has] ← "[the words in Says or Text that carry it]"
```

A field that doesn't apply gets `—`. `Shot`, `Says`, and `Text` are the **track**: everything the viewer receives. `Because` and `New` are the writer's checks and never reach the screen.

---

## Field conventions

- **Join:** Beat 1 is `hook`. Every later beat is `but` (a complication) or `therefore` (a consequence), and the word has to agree with `Because:`. A beat that can only be labeled *and then* is rewritten or cut.
- **Shot:** phone-native by default: handheld, eye level, one take per beat. Write what is in frame and what moves, and leave out what it means. Name the cut only when it isn't a hard cut. Words on a phone, laptop, or package inside the shot are set dressing: the viewer will not read them, so anything they need from those words also goes in `Says` or `Text`.
- **Says:** verbatim, in the speaker's own register, in words the viewer uses. For unscripted formats, write the line you hope for and mark it *(stand-in)*; the real answer replaces it in the edit. Every spoken word is burned in as a caption.
- **Text:** quoted exactly. A label of eight words or fewer that names what the picture shows: a name with its category, a number with its yardstick, a day counter, a credential. It adds to the spoken line and never repeats it or makes a second claim beside it.
- **Because:** one clause naming the event, line, or decision in the previous beat that made this beat happen: why this person does or says this, now. A contrast ("X, but Y is true") is a fact beside a fact, with no cause in it, and so is "the next person answers" or "meanwhile". A person who enters needs a reason to be there that the viewer has already seen or heard. Beat 1 gets `—`.
- **New:** one thing, then the quoted words that deliver it. When two things need an "and", the beat is two beats; the hook may carry two. When nothing in `Says` or `Text` can be quoted, add the words or drop the claim.

---

## Pacing and the read budget

| Runtime | Beats | Spoken words | Use |
|---------|-------|--------------|-----|
| 7–15s | Up to 5 | Up to 30 | One gap, one break, one payoff. POV, reaction, a single joke |
| 20–40s | Up to 10 | 50–90 | The default. Room for a full five-line story |
| 45–90s | Up to 20 | 120–220 | Storytime, test, transformation. Open a second, smaller gap near the midpoint |

Speech to camera runs about 3 words per second, with pauses counted. A beat lasts 2–5 seconds; a longer one needs something changing inside it (a cut, a move, a new object in frame).

**The read budget.** Most feed viewers start with the sound off, so every spoken word is read as a caption, along with every word of `Text`. In each beat, spoken words plus `Text` words total at most 3 per second of the beat. A `Text` that stays up across beats counts against each beat it spans. A question too long for the budget gets shorter; moving it from the voice to the text saves nothing.

Keep on-screen text inside the central 80% of the frame, clear of the platform's caption and button rails. A viewer can hold about three numbers across a video; give each one its yardstick in the same beat ("day 412", "three times the safe level") and convert units they don't use.

---

## Cold read

The prompt for step 8. Give a fresh subagent this and the track, and nothing else: no title, no brief, no planning sections.

```text
You are [the viewer from the brief, in one line: who they are, and that they have never heard of this subject or this brand].
Below is everything a short video put in front of you: what was on screen, what was said (you read it as captions), and the on-screen text, with times. You know only this and your own everyday life. Answer from it alone, and guess nothing.

1. In one or two sentences: what would you tell a friend happened in it, and what was it telling you?
2. What is the thing this video is about? What is it called, and what does it do? Quote the line that told you each, or write "not said".
3. What caused the ending? Quote the line, or name what you saw on screen, that told you.
4. List every word, name, number, person, or object you had to guess at. For each, quote the line that says what it is, or write "not said".
5. Which moment made you want to see the next one? If none did, say so.
6. When it ended, what did you still want to know? Write it as the comment you would post, or write "nothing".

[the track]
```

Score the answers against the retell sentence and the message as step 8 describes. A reader who gets the point right and quotes no line for it was rescued by what it already knew; treat that as a miss.

---

## Worked example

Brief: Pennant, an invoicing app for freelancers that follows up on late invoices automatically. Goal: reach among freelancers. No actors; a real customer can be filmed in a co-working space.

The example shows the schema and the checks at work. Its format, its character, its props, and its lines came out of this brief's story. A different brief has a different person, a different "but", and almost always a different format.

```markdown
# "Day 419" | Pennant | 31s | 9:16 | TikTok, Reels, Shorts

## Retell
"A freelancer who couldn't bring herself to chase a client 412 days late let an app do the asking, and he paid in a week."

## Share
A freelancer sends it to another freelancer who is owed money. Sending it says "this is us, and I found the fix." Dominant emotion: surprise, the delight of being proved wrong.

## Ladder
- **What it is:** An invoicing app.
- **What it does:** Emails late-paying clients until they pay.
- **What it means:** "I don't have to beg for money I already earned."
- **Message:** "Pennant is an invoicing app that sends the reminders to late-paying clients for you, so you get paid without having to ask."

## Format
- **Steal:** N days of X, the day-counter diary.
- **Familiar:** A day number on screen and a person reporting to camera.
- **Break:** The count starts at 412, before the video does, and what she finally tries is the one thing she has avoided for a year.
- **Subject:** In Dana's hands in beat 3, named out loud, as the thing that does the asking for her.
- **Checked:** Not checked against the current feed.

## Story
- **Gap:** Will a client who has ignored her for a year pay because an app asked? → Yes, on day 419, in beat 5; beat 6 says why.
- **Situation:** Dana, a freelance illustrator, is owed $2,400 by one client, and it is day 412.
- **Desire:** She wants the money she earned.
- **Conflict:** Asking feels like begging, so four reminders sit unsent in her drafts and the money stays out.
- **Change:** She hands the invoice to Pennant, which emails him for her.
- **Result:** He pays on day 419, and she never asked.
- **Arc:** Fall, then rise. It falls through beat 4 ("He'll ignore an app") and turns in beat 5, where the break lands.

## Hook
- **A, chosen (disbelief):** *Frame:* Dana turning her laptop to the lens, an invoice on it stamped OVERDUE in red. *Text:* "Day 412" and "Dana · freelance illustrator". *Says:* "This client owes me twenty-four hundred dollars. It's day 412."
- **B (that's me):** *Frame:* tight on a laptop, a cursor deleting the words "Just circling back!" *Text:* "Every freelancer has deleted this email". *Says:* Dana: "Fourth time I've written it. He's 412 days late." Then into beat 2.
- **C (curiosity):** *Frame:* a phone face down on a co-working bench, Dana's hand flat on top of it. *Text:* "Day 412. Will he ever pay?" *Says:* Dana: "He's ignored me for a year. Let's see." Then into beat 2.

## Script

### Beat 1 — `00:00–00:05` — hook
**Shot:** Handheld. Dana, mid-30s, at a co-working window bench, already turning her laptop to the lens: an invoice, OVERDUE stamped across it in red.
**Says:** *Dana* "This client owes me twenty-four hundred dollars. It's day 412." *(flat, past being angry)*
**Text:** Top: "Day 412" Lower third: "Dana · freelance illustrator"
**Because:** —
**New:** A client has owed her $2,400 for over a year ← "This client owes me twenty-four hundred dollars. It's day 412."

### Beat 2 — `00:05–00:10` — but
**Shot:** Her laptop fills the frame: an email drafts folder, four drafts, every one titled "Just circling back!" She opens the newest and holds the delete key.
**Says:** *Dana* "I've written four reminders. Sent none. It feels like begging for my own money."
**Text:** —
**Because:** He hasn't paid (beat 1), so she has to ask, and she can't make herself.
**New:** Why the money is still out ← "Sent none. It feels like begging for my own money."

### Beat 3 — `00:10–00:16` — therefore
**Shot:** Same screen. She drags the invoice file into an app window and lets go.
**Says:** *Dana* "So I gave the invoice to Pennant. It emails him until he pays."
**Text:** "Pennant: invoicing app"
**Because:** She can't send the reminder herself (beat 2), so she hands the asking to something that will.
**New:** An invoicing app called Pennant will do the reminding ← "It emails him until he pays." and the label.

### Beat 4 — `00:16–00:21` — but
**Shot:** Dana to camera, laptop half shut, one eyebrow up.
**Says:** *Dana* "He's ignored me for a year. He'll ignore an app."
**Text:** "Day 413 · reminder 1 sent"
**Because:** The first reminder has gone out (beat 3), and a year of silence says it changes nothing.
**New:** She expects it to fail ← "He'll ignore an app."

### Beat 5 — `00:21–00:26` — but
**Shot:** The same bench, a different sweater. Her phone lights up and buzzes beside the laptop. She reads it, then looks up at the lens.
**Says:** *Dana* "Day 419. He paid. All of it."
**Text:** "Day 419 · reminder 3 · paid"
**Because:** She expected silence (beat 4), and the reminders kept going without her.
**New:** He paid within a week ← "Day 419. He paid. All of it."

### Beat 6 — `00:26–00:31` — therefore
**Shot:** The drafts folder again. She selects all four "Just circling back!" drafts and deletes them. The folder is empty.
**Says:** *Dana* "Pennant asked him three times. I never had to."
**Text:** —
**Because:** He paid (beat 5) with none of her drafts sent, so she has no use for them.
**New:** The app did the asking for her ← "Pennant asked him three times. I never had to."

## Setups and payoffs
| Setup | Beat | Payoff | Beat |
|-------|------|--------|------|
| The invoice stamped OVERDUE, day 412 | 1 | "Day 419. He paid." | 5 |
| Four unsent drafts | 2 | She deletes all four | 6 |
| "He'll ignore an app" | 4 | He pays | 5 |

## Cold read
- **Reader:** a freelance designer who had never heard of Pennant, given the track only.
- **Retold:** "She couldn't bring herself to send a reminder, so she handed the invoice to an app called Pennant, and a week later the client paid. The app chases your unpaid invoices so you don't have to feel like you're begging."
- **Traced to:** "Pennant: invoicing app" (what it is), "It emails him until he pays" (what it does), "Pennant asked him three times. I never had to." (what caused the ending).
- **Not said:** an app line she tapped in beat 3, and where reminders two and three were ("I only saw 'reminder 1 sent'").
- **Changed:** cut the tap from beat 3; beat 5's text now reads "Day 419 · reminder 3 · paid".
- **Pulled forward by:** "He'll ignore an app."

## Post
- **Caption:** "Send this to the freelancer who's still circling back."
- **Cover text:** "Day 412 of an unpaid invoice"

## Shooting notes
- Dana is a real Pennant customer with a real long-overdue invoice. Shoot beats 1–4 on the day she hands it over and beats 5–6 on the day it is paid.
- One location, one phone. She speaks to the lens throughout.
- Burn in captions for every spoken line. 63 spoken words across 31 seconds.
- No logo or end card. The name is spoken twice and labeled once.

## Test
Post hook A. Watch the share of viewers still there at second 3. If it trails the account's usual, re-cut the opening as hook B and post again.

## Assumptions
- A customer with a case like this exists and agrees to be filmed. The day counts, the amount, and the number of reminders on screen will be hers.
- Pennant sends reminders on a schedule and shows when one has gone out.
```

How the example passes the checks:

| Check | Evidence |
|-------|----------|
| **Stop** | A day counter and a person reporting to camera are a day-count diary from frame one; an overdue invoice is the freelancer's own world; nothing in the frame says what she will do about it |
| **Stay** | "This client owes me" and "Day 412" open the gap by second 2: the viewer knows what this is about and waits to see whether she gets the money. Place, person, and credential are on screen. No product |
| **Feel** | The story is about begging for your own money, and it follows one person. An overdue stamp, four drafts, and a buzzing phone are all picturable. Pennant enters in beat 3, after beat 2 makes the Conflict felt, in her hands, with its name spoken and what it is on screen |
| **Finish** | Six beats, six new facts, every join a *but* or *therefore* with its cause named; no two can trade places; three setups paid; beat 6 ("I never had to") answers the Conflict ("it feels like begging") |
| **Read budget** | The heaviest beats are 1 and 4: 15 words of speech and text in 5 seconds |
| **Send** | The cold reader's retelling matches the retell sentence and carries the message; a freelancer sends it to a freelancer; surprise |
| **True** | The final line claims what beats 3 and 5 showed: the app sent the reminders and the client paid |
