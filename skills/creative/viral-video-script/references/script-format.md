# Script Format

The beat schema, pacing, and a complete worked example. The document skeleton is in `SKILL.md` under **Output**.

## Contents

- [Beat schema](#beat-schema)
- [Field conventions](#field-conventions)
- [Pacing](#pacing)
- [Worked example](#worked-example)

---

## Beat schema

Each beat is an H3 with its number, timecode, and its join to the beat before it:

```markdown
### Beat [N] — `MM:SS–MM:SS` — [hook | but | therefore]
**Shot:** [What the camera sees: place, person, action, framing. One or two sentences.]
**Says:** *[Speaker]* "[Line]" *(delivery)*
**Text:** [On-screen text, exactly as it appears, with position when it matters]
**New:** [The one thing the viewer learns in this beat]
**Setup / Payoff:** [What this beat plants, or which earlier beat it pays off]
```

A field that doesn't apply gets `—`.

---

## Field conventions

- **Join:** Beat 1 is `hook`. Every later beat is `but` (a complication) or `therefore` (a consequence) relative to the beat before. A beat that can only be labeled *and then* is rewritten or cut.
- **Shot:** phone-native by default: handheld, eye level, one take per beat. Write what is in frame and what moves. Name the cut only when it isn't a hard cut.
- **Says:** verbatim, in the speaker's own register. For unscripted formats, write the line you hope for and mark it *(stand-in)*; the real answer replaces it in the edit.
- **Text:** quoted exactly. Captions of speech are assumed throughout and aren't written here; this field is for text that adds information.
- **New:** one clause. This field is the dead-beat detector: when it repeats an earlier beat's `New:`, one of the two goes.
- **Setup / Payoff:** `Sets up: …` or `Pays off: beat N`. Every entry also appears in the ledger at the end of the script.

---

## Pacing

| Runtime | Beats | Spoken words | Use |
|---------|-------|--------------|-----|
| 7–15s | 3–5 | Up to 35 | One gap, one break, one payoff. POV, reaction, a single joke |
| 20–40s | 6–10 | 50–110 | The default. Room for a full five-line story |
| 45–90s | 10–20 | 120–250 | Storytime, test, transformation. Open a second, smaller gap near the midpoint |

Speech to camera runs about 3 words per second, with pauses counted. A beat lasts 2–5 seconds; a longer one needs something changing inside it (a cut, a move, a new object in frame). Keep on-screen text inside the central 80% of the frame, clear of the platform's caption and button rails, and short enough to read twice in the time it is up.

---

## Worked example

Brief: Pennant, an invoicing app for freelancers that follows up on late invoices automatically. Goal: reach among freelancers. No actors; the team can shoot in a co-working space with real customers.

```markdown
# "Still Counting" | Pennant | 35s | 9:16 | TikTok, Reels, Shorts

## Retell
"Someone asked freelancers how long their worst client took to pay, and one of them is on day 412."

## Share
A freelancer sends it to another freelancer. Sending it says "this is us, and I can laugh about it." Dominant emotion: humor, sitting on top of anger.

## Ladder
- **What it is:** An invoicing app.
- **What it does:** Sends invoices and follows up on late ones automatically.
- **What it means:** "I don't have to beg for money I already earned."

## Format
- **Steal:** Stranger question, the street-interview shape of "How much do you pay for rent?"
- **Familiar:** A mic, one question, quick answers from several people.
- **Break:** The first person's answer is still in progress, and she needs the whole video to count it.
- **Subject:** On a phone screen in beat 7, as the reason one answer is different from the rest.
- **Checked:** Not checked against the current feed.

## Story
- **Gap:** How long has Dana's client taken? → 412 days and still unpaid, in beat 8.
- **Situation:** A weekday in a co-working space, where every freelancer in the room is owed money.
- **Desire:** They want to be paid for finished work without asking twice.
- **Conflict:** Clients pay late, and chasing them feels like asking for a favor, so the reminder never gets sent.
- **Change:** One of them stopped chasing; her invoices follow up on their own.
- **Result:** She is paid in nine days. Dana, who is not, wants the name of the app.
- **Arc:** Fall, rise, fall. The answers get worse through beat 5, "nine days" lifts in beat 6, and 412 drops in beat 8 for the laugh.

## Hook
- **A, chosen (disbelief):** *Frame:* a foam-capped mic already pushed toward Dana, who is turning from her laptop at a window bench. *Text:* "Asking freelancers: how long did your worst client take to pay?" *Says:* Dana: "Took? He's still taking."
- **B (that's me):** *Frame:* tight on a laptop, a cursor deleting the words "Just circling back!" *Text:* "Every freelancer has deleted this email." *Says:* Interviewer, off-screen: "How long did your worst client take to pay?" Then into beat 1 without its text card.
- **C (curiosity):** *Frame:* four freelancers lined up against a brick wall, mic entering frame. *Text:* "4 freelancers. One gets paid in 9 days. Guess which." *Says:* Interviewer: "Longest a client's taken to pay you?" Then into beat 1.

## Script

### Beat 1 — `00:00–00:02` — hook
**Shot:** Handheld. A foam-capped mic is already in frame, pushed toward Dana, mid-30s, headphones around her neck, turning from a laptop at a co-working window bench.
**Says:** *Dana* "Took? He's still taking." *(flat, not looking for a laugh)*
**Text:** Top: "Asking freelancers: how long did your worst client take to pay?" Lower third: "Dana · illustrator, freelance 9 years"
**New:** The question, the place, who she is, and an answer with no number in it.
**Setup / Payoff:** Sets up: Dana's number.

### Beat 2 — `00:02–00:05` — therefore
**Shot:** Dana drags the laptop back, opens a calendar, and starts scrolling up through months.
**Says:** *Interviewer* "How long?" *Dana* "Hang on. I need a calendar."
**Text:** —
**New:** The number is big enough that she has to count it.
**Setup / Payoff:** Sets up: the calendar.

### Beat 3 — `00:05–00:09` — therefore
**Shot:** While she counts, the mic finds Marcus at a standing desk, an editing timeline on the monitor behind him.
**Says:** *Marcus* "Sixty days. Net thirty is more of a mood." *(stand-in)*
**Text:** Lower third: "Marcus · video editor"
**New:** A normal bad answer: two months.
**Setup / Payoff:** —

### Beat 4 — `00:09–00:14` — but
**Shot:** The kitchen. Priya leans on the counter with a mug.
**Says:** *Priya* "Five months. He paid me the week he posted his new boat." *(stand-in)*
**Text:** Lower third: "Priya · copywriter"
**New:** It gets worse, and the client had the money.
**Setup / Payoff:** —

### Beat 5 — `00:14–00:21` — therefore
**Shot:** Same frame, closer. Priya looks into the mug.
**Says:** *Interviewer* "Did you chase him?" *Priya* "I wrote 'just circling back' four times. Deleted it four times. It felt like asking for a favor."
**Text:** —
**New:** Why nobody chases: asking for your own money feels like begging.
**Setup / Payoff:** Sets up: "just circling back."

### Beat 6 — `00:21–00:24` — but
**Shot:** A sofa. Jo is typing and doesn't look up. Marcus and Priya are visible behind her.
**Says:** *Jo* "Nine days." *Interviewer* "Nine months?" *Jo* "Days."
**Text:** Lower third: "Jo · developer"
**New:** One freelancer gets paid in nine days. Behind her, Marcus and Priya turn their heads.
**Setup / Payoff:** Sets up: how?

### Beat 7 — `00:24–00:30` — therefore
**Shot:** Jo holds her phone up to the lens without stopping typing with the other hand. An invoice screen: "Reminder 3 sent automatically" and, under it, "Paid."
**Says:** *Interviewer* "How?" *Jo* "I don't chase anybody. It does."
**Text:** —
**New:** Her invoices follow up for her. The app's name is readable on the screen.
**Setup / Payoff:** Pays off: beat 5 ("just circling back") and beat 6 (how?).

### Beat 8 — `00:30–00:35` — but
**Shot:** Back at the window bench. Dana looks up from the calendar, then leans out of frame toward the sofa.
**Says:** *Dana* "Four hundred and twelve days." *(a beat)* "What's it called?"
**Text:** "Day 412"
**New:** The number. And the one person who needed the answer just heard it.
**Setup / Payoff:** Pays off: beat 1 (Dana's number) and beat 2 (the calendar). Cut on her question.

## Setups and payoffs
| Setup | Beat | Payoff | Beat |
|-------|------|--------|------|
| Dana's answer has no number | 1 | "Four hundred and twelve days" | 8 |
| The calendar | 2 | She looks up from it | 8 |
| "Just circling back," written and deleted | 5 | "I don't chase anybody. It does." | 7 |
| "Nine days," and how | 6 | The phone screen | 7 |

## Post
- **Caption:** "Send this to the freelancer who's still circling back."
- **Cover text:** "How long did your worst client take to pay?"

## Shooting notes
- Shoot it for real. Ask the question to real freelancers, customers where possible, and keep the best answers; the stand-in lines are the floor. Only Dana's and Jo's beats need arranging in advance, and both should be true of the people saying them.
- One location, one phone, one handheld mic. The mic stays in frame: it is what names the format.
- Burn in captions. 75 spoken words across 35 seconds leaves room for the pauses in beats 6 and 8.
- No logo, end card, or sign-off. The app's name appears once, on Jo's phone.

## Test
Post hook A. Watch the share of viewers still there at second 3. If it trails the account's usual, re-cut the opening as hook C, which trades the deadpan line for a stated gap, and post again.

## Assumptions
- The app really does send automatic reminders and shows a "Paid" state.
- A customer with a nine-day average and a freelancer with a long-overdue invoice can both be found; the numbers on screen will be theirs.
```

How the example passes the gates:

| Gate | Evidence |
|------|----------|
| **Stop** | A mic and a text-card question are a street interview from frame one; a co-working space is the freelancer's own world; nothing in the frame gives away an answer that is still in progress |
| **Stay** | "He's still taking" opens the gap by second 2. Place, person, credential, and what to watch for are all on screen. No product |
| **Feel** | The story is about begging for your own money. Boat, mug, calendar, and a deleted email are all picturable. The app arrives in beat 7, after beat 5 makes the Conflict felt |
| **Finish** | Eight beats, eight new facts, every join a *but* or *therefore*, four setups paid, and the cut lands on the payoff |
| **Send** | One retell sentence; a freelancer sends it to a freelancer; humor over anger |
