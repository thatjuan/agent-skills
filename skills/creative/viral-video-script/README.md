# viral-video-script

> Writes short-form video scripts built to stop the scroll, hold to the last second, and get sent to a friend, by putting the subject inside a format viewers already love and breaking its pattern.

## What it does

`viral-video-script` treats a feed video as five **gates** a viewer passes in order: **Stop** (the first half-second), **Stay** (the first 2 seconds), **Feel** (the middle), **Finish** (the end), and **Send** (after). A viewer lost at one gate never reaches the next, so the skill works them in that order and checks them in that order before delivery.

The workflow climbs a ladder from the product to what it means in the viewer's life, steals a proven format and finds the break only this subject can supply, writes the retell sentence before the script, drafts ten hooks and keeps three, then writes the body beat by beat: every beat new information, every join a *but* or a *therefore*, every setup paid off. The script ships with its hook alternates and a test plan.

The five gates are Tuan Le's, from "A Masterclass on the Psychology Behind Addictive Storytelling." Each rests on research the skill carries with it: Zajonc's mere exposure effect, predictive processing, Loewenstein's information gap, Green and Brock's narrative transportation, Hasson's neural coupling, means-end chain theory, Chekhov's gun, Parker and Stone's "but / therefore", the six emotional arcs, and Berger and Milkman on what gets shared. The story inside each video uses the five-line spine from [`video-script`](../video-script/).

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

- **Ladder:** an invoicing app → follows up on late invoices → "I don't have to beg for money I already earned."
- **Format:** the street-interview stranger question. **Break:** the first person's answer is still in progress, and she needs the whole video to count it.
- **Retell:** "Someone asked freelancers how long their worst client took to pay, and one of them is on day 412."

> **Beat 1** — `00:00–00:02` — hook
> **Shot:** Handheld. A foam-capped mic is already in frame, pushed toward Dana, mid-30s, turning from a laptop at a co-working window bench.
> **Says:** *Dana* "Took? He's still taking."
> **Text:** "Asking freelancers: how long did your worst client take to pay?" · "Dana · illustrator, freelance 9 years"
> **New:** The question, the place, who she is, and an answer with no number in it.

The app first appears 24 seconds in, on a phone, as the reason one freelancer gets paid in nine days. The full script is in [`references/script-format.md`](references/script-format.md).

## Installation

```bash
npx skills add thatjuan/agent-skills --skill viral-video-script
```

## Bundled resources

| File | Purpose |
|------|---------|
| `SKILL.md` | The five gates, the vocabulary, the eight-step workflow, the gate check, and the output skeleton |
| `references/gates.md` | The mechanism, craft, and test for each gate, plus a table for diagnosing a posted video from its retention curve |
| `references/formats.md` | A library of sixteen formats with where the break and the subject live in each, how to steal one, and how to choose |
| `references/hooks.md` | The hook triad, the three triggers, gap calibration, orientation and the credential, nine scoring tests, and how hooks fail |
| `references/script-format.md` | The beat schema, pacing by runtime, and a complete 35-second worked example |

## Tips

- **Say who can be on camera.** The format depends on it more than on anything else in the brief.
- **Give it a browser.** With one, the skill studies what is pulling views in your niche now; without one, it picks from its library and says so.
- **Bring reference videos.** Links to videos you wish were yours get taken apart beat by beat with [`video-transcript`](../../integrations/video-transcript/) and [`video-analysis`](../../integrations/video-analysis/).
- **Argue with the retell sentence first.** If that one sentence doesn't make you want to watch, no script will fix it.
- **Post the alternates.** The two spare hooks fit the same body, so testing them costs 2 seconds of footage.
- **Bring retention data for a diagnosis.** The curve says which gate failed.
- **Shoot real answers.** In interview and reaction formats the written lines are the floor; real people usually beat them.

## Related skills

- [`video-script`](../video-script/) — crew-ready scripts for ads, brand films, and long-form.
- [`video-production`](../video-production/) — produce a script with generative models.
- [`video-transcript`](../../integrations/video-transcript/) and [`video-analysis`](../../integrations/video-analysis/) — take a reference video apart.
- [`big-idea`](../big-idea/) — the campaign idea a series of videos hangs from.
