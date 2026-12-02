---
name: influencer-short-video
description: "Make a realistic influencer-style vertical short of one person talking to a phone camera, speaking a script word for word, with fal, Runway, or ElevenLabs. Use for AI UGC ads, Reels, TikToks, and Shorts of a creator talking to camera, for animating a photo of a person into a talking clip, or for a recurring AI persona across a series of shorts."
---

# Influencer Short Video

Make one continuous, vertical, phone-camera clip of one person saying a script to the viewer as if to a friend. It should pass as a real creator's Reel: unpolished light, a lived-in room, a face that moves while it talks, and every word of the script in order.

Three things decide whether a clip passes, and the whole skill serves them:

- **Anchor.** One approved image of the person is the only source of their face, hair, skin, and build. Every generation is pinned to it, and the spec tells the model to preserve it. Text alone never describes the face.
- **Verbatim.** The person speaks the script exactly: no skipped, repeated, or invented words, lips in sync. You verify this by transcribing every take, never by assuming.
- **Imperfection.** Phone realism: front-camera framing, low-light noise, compression, pores, motion blur, glances away, small asymmetric gestures. Polish is what makes generated people read as fake.

Other leading words:

- **Spec**: the structured prompt, built from [Spec](references/spec.md). One section per concern, the script in quotes, the hard requirements last.
- **Take**: one generation. Every take is kept on disk and reviewed.
- **Persona**: a reusable anchor, voice, wardrobe, and setting, saved so a series of shorts shows the same person.

## Routes

Pick one route per clip, using the first row that fits:

| Situation | Route | How |
|-----------|-------|-----|
| A persona or brand voice must sound the same across clips, or the script must land exactly | **Voice-first** | Generate the line on ElevenLabs, then drive the video with it: a talking-avatar model (photo + audio), or a video model that accepts reference audio. The audio fixes words, voice, and length. |
| A single clip, any believable voice | **One-pass** | An image- or reference-to-video model that generates speech from the script in the prompt. Body, face, and voice come out of one generation, which gives the most natural performance. |
| A one-pass take with the right performance but the wrong voice | **Revoice** | Convert the take's audio to the persona's voice with ElevenLabs speech-to-speech. Timing and lip sync survive. |

Avatar models hold lip sync and identity best but move less; one-pass models move most naturally but drift on words. When one-pass fails the verbatim check twice, switch the clip to voice-first.

## Project folder

Work in `shorts/<slug>/` under the user's working directory, or where they say:

```
shorts/<slug>/
  run.json        # models, spec, seeds, task ids, files, costs, review notes
  anchor.png      # the approved identity image (or a link to personas/<name>/anchor.png)
  script.txt
  spec.md         # the prompt as sent
  audio/          # voice-first: the line, measured
  takes/          # t1.mp4, t2.mp4, … every take
  review/         # contact sheets, frame grabs, transcripts
  out/            # the delivered clip
```

A persona lives in `shorts/personas/<name>/`: `anchor.png`, `persona.json` (voice id and model, wardrobe, setting, spec sections that stay fixed), and any extra angles. Reuse it whole for every clip in a series.

Write every decision, prompt, task id, file, and cost to `run.json` as it happens, so a stopped run resumes from the file.

## Workflow

### 1. Brief

Settle, asking only for what the request leaves open:

- **Person**: the user's image, an existing persona, or a new persona to generate. Real people only with their consent; public figures and celebrities, never.
- **Script** or topic, and the platform's job for it (hook a scroll, review a product, tell a story). With only a topic, write the script with `viral-video-script` when it is installed, then fit it in step 4.
- **Setting, wardrobe, and mood.** Offer the presets in [Spec](references/spec.md) when the user has none.
- **Length** (default 15 s) and ratio (default 9:16).
- **Route**, from the table above.

Check without printing values: `FAL_KEY` or the `fal-ai` MCP server, `RUNWAYML_API_SECRET`, `ELEVENLABS_API_KEY`, `ffmpeg`/`ffprobe`.

Done when person, script source, setting, length, and route are recorded in `run.json`.

### 2. Choose models

Model catalogs change monthly, so look up the current ones every run; [Providers](references/providers.md) has the lookups and what each route needs. Read the winner's input schema: durations, 9:16 support, reference-image and reference-audio limits, whether native audio can be switched on, prompt length, and whether the provider rewrites prompts. Price the run: takes × seconds × rate, plus voice.

Done when `run.json → models` names each model id, the date checked, the constraints you read from its schema, and the estimate. Tell the user the estimate in one line before the first video generation.

### 3. Anchor

From the user's image, or generate one for a new persona. Read the image and check:

- one person, face unobstructed and sharp, eyes open, neutral-to-friendly expression;
- even, soft light on the face; no heavy filter, makeup look, or skin smoothing the clip shouldn't inherit;
- no text, watermark, logo, or second face anywhere in frame;
- hands, if visible, with five fingers each.

For models that use the image as the **first frame** (image-to-video, most avatar models), compose that frame first: edit the anchor into the setting at 9:16, in the framing the spec asks for, with an image-edit model that takes the anchor as reference. For **reference** models, the plain anchor is enough; the spec builds the room.

Done when the anchor (and first frame, if the model needs one) passes the checklist and is saved. For a new persona, the user has approved it.

### 4. Script

Speech runs about 2.5 words a second. Fit the script to `2.5 × seconds − 2` words (35 for 15 s); cut words before asking the voice to hurry. Write it to be said, not read:

- the hook in the first sentence, landing inside two seconds;
- contractions, short sentences, one idea, the way this person would say it to a friend;
- end on a complete line, never a trailing clause the clip might cut;
- numbers, brands, and acronyms spelled as spoken ("twenty bucks", "S P F fifty").

Done when the word count fits and the script reads aloud naturally at the target length.

### 5. Voice (voice-first and revoice only)

Pick or design the voice on ElevenLabs, generate the line with the delivery as audio tags, and measure it with `ffprobe`. See [Providers](references/providers.md). Save the voice id to the persona.

Done when the line plays the whole script, sounds conversational rather than announced, and runs at most the target length minus half a second. Regenerate or trim the script until it does.

### 6. Spec

Fill the template in [Spec](references/spec.md) for this route, model, and setting. Keep every section; compress wording, never sections, when the model's prompt limit is tight.

Done when `spec.md` is saved, its script quote matches `script.txt` character for character, and it fits the model's prompt limit.

### 7. Generate

Submit two takes in parallel by default (variance between takes is large), with different seeds. Download each output as it lands; provider URLs expire. Record each take in `run.json`.

### 8. Review every take

Pull a contact sheet and grabs, and transcribe the audio with word timestamps (commands in [Providers](references/providers.md)). A take passes only when all of these hold:

- **Verbatim**: the transcript matches the script word for word, normalized for case and punctuation. List every difference.
- **Sync**: on frames grabbed at words with m, b, or p, the lips are closed or closing; on open vowels, open.
- **Starts immediately**: first word within 0.5 s; no dead air at the end beyond 1 s.
- **Anchor holds**: the face on the last tiles is the anchor's face; hair, skin tone, and wardrobe unchanged.
- **Hands**: five fingers, no melting, held objects stay in hand.
- **Clean frame**: no captions, subtitles, logos, watermarks, cuts, or added music.
- **Imperfection**: reads as a phone clip; skin has texture; motion has small, varied gestures and natural blinks; no plastic smoothing, no overacting.
- **Length** within the model's duration, matching the target.

Done when one take passes, recorded as `selected` in `run.json`. If none passes, go to the retry ladder.

### 9. Retry ladder

Change one thing per retry and record it. Common failures and the first change to try:

| Failure | Change |
|---------|--------|
| Skipped, repeated, or invented words | Cut the script by a sentence; disable prompt rewriting if the provider does it; after two misses, switch to voice-first |
| Identity drift | First-frame mode instead of reference mode; tighter framing; a sharper anchor |
| Robotic, static, or looping gestures | Rewrite Performance with specific, varied actions tied to script beats |
| Overacting, mugging | Swap intensity words for "subtle", "small", "occasional" |
| Too polished, beauty-filtered | Strengthen Camera and Imperfection; ask for dim, uneven light |
| Distorted hands | One free hand, simpler gestures, the other hand holding a prop |
| Captions, music, or cuts appear | Move the strict requirements up, and restate them in the closing line |
| Wrong voice, right performance | Revoice route |

Three failed retries on one clip means the setup is wrong: change the route, model, or framing, and tell the user.

### 10. Finish and deliver

- Trim leading silence to under 0.3 s and the tail to under 0.5 s.
- Normalize loudness to −14 LUFS integrated, true peak −1 dBTP (`loudnorm`).
- Export 1080×1920 H.264 + AAC, `-movflags +faststart`.
- Captions, if asked: build an `.srt` from the word timestamps and burn or attach it here, in post. Models render text badly, which is why the spec forbids it.

Report the file path, length, spend from `run.json`, and the transcript diff of the delivered take (empty when verbatim).

## Rules

- **Consent and disclosure.** Generate a real person's likeness only with their consent. When the clip is posted, the platform's AI-generated-content label goes on. Write ad scripts as the persona's own take; a scripted persona presented as a real customer's testimonial is a deceptive ad.
- **Look and listen to everything.** Read every still, review every take through frames and a transcript. An unreviewed take is not done.
- **Batch.** Submit independent generations in one turn and keep narration short.

## References

| Reference | Read during |
|-----------|-------------|
| [Spec](references/spec.md) | Steps 1, 6, and 9: the prompt template, setting presets, route variants |
| [Providers](references/providers.md) | Steps 2, 5, 7, and 8: model lookups, ElevenLabs voice, transcription, review commands |
