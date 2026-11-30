# viral-video-script

> Writes short-form video scripts built to stop the scroll, hold to the last second, and get sent to a friend, by putting the subject inside a format viewers already love and breaking its pattern.

## What it does

`viral-video-script` treats a feed video as five **gates** a viewer passes in order: **Stop** (the first half-second), **Stay** (the first 2 seconds), **Feel** (the middle), **Finish** (the end), and **Send** (after). A viewer lost at one gate never reaches the next, so the skill checks them in that order before delivery.

The workflow climbs a ladder from the product to what it means in the viewer's life and writes the **message** a viewer should be able to say afterward. It steals a proven format and finds the break only this subject can supply, writes a five-line story about one person and the retell sentence before the script, drafts ten hooks and keeps three, then writes the body beat by beat: every beat new information said in words, every join a *but* or a *therefore* with its cause named, every setup paid off, every name and term placed before it is relied on.

Before delivery it runs a **cold read**. A fresh subagent gets only what the viewer gets (picture, spoken lines, on-screen text), retells the video, and quotes the line that told it what each thing is. The script passes when that retelling matches the retell sentence and carries the message. The script ships with its hook alternates, the cold-read result, and a test plan.

The five gates are Tuan Le's, from "A Masterclass on the Psychology Behind Addictive Storytelling." Each rests on research the skill carries with it: Zajonc's mere exposure effect, predictive processing, Loewenstein's information gap, Green and Brock's narrative transportation, Hasson's neural coupling, means-end chain theory, Chekhov's gun, Parker and Stone's "but / therefore", the six emotional arcs, and Berger and Milkman on what gets shared. The story inside each video uses the five-line spine from [`video-script`](../video-script/). The cold read answers the curse of knowledge (Heath and Heath, *Made to Stick*): a writer who knows the brief cannot see what the script leaves out.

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
- **Ladder:** an invoicing app → emails late-paying clients until they pay → "I don't have to beg for money I already earned."
- **Format:** the day-counter diary. **Break:** the count starts at 412, before the video does.
- **Retell:** "A freelancer who couldn't bring herself to chase a client 412 days late let an app do the asking, and he paid in a week."

> **Beat 3** — `00:10–00:16` — therefore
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
| `SKILL.md` | The five gates, the vocabulary, the eight-step workflow, the cold read and gate check, and the output skeleton |
| `references/gates.md` | The mechanism, craft, and test for each gate, plus a table for diagnosing a posted video from its retention curve |
| `references/formats.md` | A library of sixteen formats with where the break and the subject live in each, how to steal one, and how to choose |
| `references/hooks.md` | The hook triad, the three triggers, what to withhold and what to say at once, orientation and the credential, nine scoring tests, and how hooks fail |
| `references/script-format.md` | The beat schema, pacing and the read budget, the cold-read prompt, and a complete 31-second worked example |

## Tips

- **Say who can be on camera.** The format depends on it more than on anything else in the brief.
- **Give it a browser.** With one, the skill studies what is pulling views in your niche now; without one, it picks from its library and says so.
- **Bring reference videos.** Links to videos you wish were yours get taken apart beat by beat with [`video-transcript`](../../integrations/video-transcript/) and [`video-analysis`](../../integrations/video-analysis/).
- **Say who the viewer is and what they already know.** The script uses their words and explains everything else.
- **Argue with the retell sentence first.** If that one sentence doesn't make you want to watch, no script will fix it.
- **Run it where subagents are available.** The cold read needs a fresh reader; without one the script is marked "cold read not run".
- **Post the alternates.** The two spare hooks fit the same body, so testing them costs 2 seconds of footage.
- **Bring retention data for a diagnosis.** The curve says which gate failed.
- **Shoot real answers.** In interview and reaction formats the written lines are the floor; real people usually beat them.

## Related skills

- [`video-script`](../video-script/) — crew-ready scripts for ads, brand films, and long-form.
- [`video-production`](../video-production/) — produce a script with generative models.
- [`video-transcript`](../../integrations/video-transcript/) and [`video-analysis`](../../integrations/video-analysis/) — take a reference video apart.
- [`big-idea`](../big-idea/) — the campaign idea a series of videos hangs from.
