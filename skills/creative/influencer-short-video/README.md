# influencer-short-video

> Makes a realistic vertical clip of one person talking to a phone camera, the way a creator records a Reel or TikTok, speaking your script word for word. Works with whichever video, avatar, and voice models fal, Runway, and ElevenLabs offer today.

## What it does

The skill turns a photo of a person (or a persona it generates) and a short script into one continuous, phone-shot clip. It aims at the look of a real creator's video: dim, uneven room light, visible skin texture, small gestures, glances away from the lens, and lips in sync with every word.

Three ideas hold it together. The **anchor** is one approved image that is the only source of the person's face, so the person stays recognizable. **Verbatim** means the clip says the script exactly, which the skill proves by transcribing every take and diffing it against the script. **Imperfection** is the phone realism (noise, compression, motion blur, a slightly low camera) that keeps a generated person from looking generated.

The prompt is a structured **spec** with one section per concern: identity, scene, performance, camera and light, the quoted script, voice and delivery, hard requirements, and a closing line that restates the intent. It ships with six setting presets, from an armchair at night to a car selfie.

There are three routes. **One-pass** has a video model generate the voice and the performance together, the most natural result for a single clip. **Voice-first** records the line on ElevenLabs and drives a talking-avatar or reference-audio model with it, which fixes the words and keeps a persona's voice the same across a series. **Revoice** keeps a good one-pass take and swaps its voice with speech-to-speech.

## When to use it

- *"Make a 15-second UGC-style clip of this woman reviewing our sunscreen."*
- *"Animate this headshot into a TikTok where he explains the app in his own words."*
- *"Create an AI creator persona and make five shorts with her, same face and voice each time."*
- *"Here's the script. Make it look like someone filmed it in their car."*

For multi-shot films, ads with several scenes, or scored pieces, use [`video-production`](../video-production/). To write the script itself, use [`viral-video-script`](../viral-video-script/).

## Example walkthrough

**Prompt**

> Make a 15s Reel of the woman in `maya.jpg` saying: "Okay, I need to tell you about the thing that fixed my sleep. It's not a supplement. It's a forty-dollar sunrise alarm, and I'm genuinely mad nobody told me sooner."

**What happens**

1. **Brief.** One clip, any believable voice: one-pass route. Setting: the armchair-at-night preset.
2. **Models.** It searches fal and Runway for current image-to-video models with native speech and 9:16, reads the winner's schema (15 s allowed, reference images, prompt rewriting on by default), and estimates two takes at about $2.
3. **Anchor.** `maya.jpg` passes the checklist: one face, sharp, soft light, no text.
4. **Script.** 30 words, under the 35-word budget for 15 s.
5. **Spec.** The template, filled for the armchair preset, with the script quoted exactly.
6. **Takes.** Two in parallel. Take 1 says "a forty dollar alarm", dropping "sunrise"; take 2 is verbatim, starts at 0.2 s, and holds the face through the last frame.
7. **Deliver.** Take 2, trimmed, normalized to −14 LUFS, 1080×1920 at `shorts/sleep-alarm/out/sleep-alarm.mp4`, with an empty transcript diff.

## Installation

```bash
npx skills add thatjuan/agent-skills --skill influencer-short-video
```

Needs `FAL_KEY` or the `fal-ai` MCP server, and `RUNWAYML_API_SECRET` and `ELEVENLABS_API_KEY` for the routes that use them, plus `ffmpeg`/`ffprobe` and Python 3.

## Bundled resources

| File | Purpose |
|------|---------|
| `SKILL.md` | Routes, the ten-step workflow with completion criteria, the take checklist, and the retry ladder |
| `references/spec.md` | The prompt template, what each section does, setting presets, route variants, and how to compress for prompt limits |
| `references/providers.md` | Model lookups on fal, Runway, and ElevenLabs, voice and revoice calls, transcription, and review and finishing commands |

## Tips

- **The anchor decides the face.** A sharp, evenly lit, front-facing photo gives the model the most to hold on to.
- **Short scripts land.** Most failed takes are scripts that ask for too many words. Cut a sentence before retrying.
- **Series want voice-first.** One-pass voices change from clip to clip; a saved ElevenLabs voice does not.
- **Add captions in post.** The skill forbids on-screen text in the prompt and builds captions from the transcript timestamps if you ask.
- **Disclose.** Turn on the platform's AI-generated label when you post.

## Related skills

- [`video-production`](../video-production/): multi-shot films with a look bible, Runway shots, and a scored mix.
- [`viral-video-script`](../viral-video-script/): short-form scripts with hooks built to hold to the last second.
- [`video-analysis`](../../integrations/video-analysis/): deeper frame-level review of a take.
- [`fal-studio`](../fal-studio/): fal REST details and generated stills.
