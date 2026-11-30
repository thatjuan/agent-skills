# viral-video-script

> Writes short-form video scripts built to stop the scroll, hold to the last second, and get sent to a friend, by putting the subject inside a format viewers already love and breaking its pattern.

## What it does

`viral-video-script` treats a feed video as five **gates** a viewer passes in order: **Stop** (the first half-second), **Stay** (the first 3 seconds), **Feel** (the middle), **Finish** (the end), and **Send** (after). A viewer lost at one gate never reaches the next, so the skill checks them in that order before delivery.

The workflow starts from the **message**: the one sentence a viewer who has never heard of the subject should be able to say afterward. It then writes a six-line story spine about one person, chooses a proven format that carries that story, drafts ten hooks and keeps three, and writes the body beat by beat: every beat caused by the one before, one new thing per beat said in words, every name and term placed before it is relied on, and no more on screen than a sound-off viewer can read.

Before delivery it runs a **cold read**. A fresh subagent gets only what the viewer gets (picture, spoken lines, on-screen text), tells the video back, and quotes the line that told it what each thing is. The script passes when that account contains the message. The script ships with its hook alternates, the cold-read result, and a test plan.

The five gates are Tuan Le's, from "A Masterclass on the Psychology Behind Addictive Storytelling." Each rests on research the skill carries with it: Zajonc's mere exposure effect, predictive processing, Loewenstein's information gap, Green and Brock's narrative transportation, Hasson's neural coupling, means-end chain theory, Chekhov's gun, Parker and Stone's "but / therefore", the six emotional arcs, and Berger and Milkman on what gets shared. The cold read answers the curse of knowledge (Heath and Heath, *Made to Stick*): a writer who knows the brief cannot see what the script leaves out.

## When to use it

- *"Write a TikTok for our invoicing app. Nobody cares about invoicing."*
- *"Give me three Reels concepts for a dentist's office."*
- *"Ten hooks for a video about my sourdough class."*
- *"This got 300 views. What's wrong with it?"*
- *"Here's the script we shot last month. Punch it up."*

Not the right skill for a crew-shot commercial, brand film, or long-form YouTube video: use [`video-script`](../video-script/). For the campaign idea behind a whole series, start with [`big-idea`](../big-idea/).

## Example

**Prompt**

> A short for Pennant, an invoicing app for freelancers that chases late invoices automatically. We can film customers at a co-working space. No actors.

**What comes back, in part**

- **Message:** "Pennant is an invoicing app that sends the reminders to late-paying clients for you, so you get paid without having to ask."
- **Story:** Dana is owed $2,400 and it is day 412. *But* asking feels like begging for her own money, so the reminder never gets sent. *So* she hands the invoice to Pennant. *Which means* he pays on day 419, and she never asked.
- **Format:** the day-counter diary. **Break:** the count starts at 412, before the video does.

> **Beat 3** — `00:10–00:16` — so
> **Shot:** Same screen. She drags the invoice file into an app window and lets go.
> **Says:** *Dana* "So I gave the invoice to Pennant. It emails him until he pays."
> **Text:** "Pennant: invoicing app"
> **Because:** She can't send the reminder herself (beat 2), so she hands the asking to something that will.
> **New:** An invoicing app called Pennant will do the reminding ← "It emails him until he pays." and the label.

- **Cold read:** "She couldn't bring herself to send a reminder, so she handed the invoice to an app called Pennant, and a week later the client paid."

The full script is in [`references/script-format.md`](references/script-format.md).

## Installation

```bash
npx skills add thatjuan/agent-skills --skill viral-video-script
```

## Bundled resources

| File | Purpose |
|------|---------|
| `SKILL.md` | The five gates, the vocabulary, the eight-step workflow from message to cold read, the gate check, and the output skeleton |
| `references/gates.md` | The mechanism, craft, and test for each gate, plus a table for diagnosing a posted video from its retention curve |
| `references/formats.md` | A library of sixteen formats with where the break and the subject live in each, how to steal one, and how to tell a format that fits the story from one that bends it |
| `references/hooks.md` | The hook triad, the three triggers, what to withhold and what to say at once, orientation and the credential, nine scoring tests, and how hooks fail |
| `references/script-format.md` | The beat schema, pacing and the read budget, the cold-read prompt, and a complete 31-second worked example |

## Tips

- **Say who can be on camera.** The format depends on it more than on anything else in the brief.
- **Give it a browser.** With one, the skill studies what is pulling views in your niche now; without one, it picks from its library and says so.
- **Bring reference videos.** Links to videos you wish were yours get taken apart beat by beat with [`video-transcript`](../../integrations/video-transcript/) and [`video-analysis`](../../integrations/video-analysis/).
- **Say who the viewer is and what they already know.** The script uses their words and explains everything else.
- **Argue with the message first.** If that one sentence isn't what you want a stranger to walk away saying, no script will fix it.
- **Run it where subagents are available.** The cold read needs a fresh reader; without one the script is marked "cold read not run".
- **Post the alternates.** The two spare hooks fit the same body, so testing them costs 2 seconds of footage.
- **Bring retention data for a diagnosis.** The curve says which gate failed.
- **Shoot real answers.** In interview and reaction formats the written lines are the floor; real people usually beat them.

## Related skills

- [`video-script`](../video-script/) — crew-ready scripts for ads, brand films, and long-form.
- [`video-production`](../video-production/) — produce a script with generative models.
- [`video-transcript`](../../integrations/video-transcript/) and [`video-analysis`](../../integrations/video-analysis/) — take a reference video apart.
- [`big-idea`](../big-idea/) — the campaign idea a series of videos hangs from.
