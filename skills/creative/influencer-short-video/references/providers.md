# Providers

Model lookups, voice, and review commands. Model ids, endpoints, and defaults change monthly: look each one up at run time and read its schema before building a request.

## Contents

- [What each route needs](#what-each-route-needs)
- [fal](#fal)
- [Runway](#runway)
- [ElevenLabs](#elevenlabs)
- [Review commands](#review-commands)

---

## What each route needs

| Route | Model must have | Prefer |
|-------|-----------------|--------|
| One-pass | Image- or reference-to-video with native speech from the prompt; 9:16; a duration that covers the script | Reference-image identity mode, seed control, a switch for prompt rewriting |
| Voice-first, avatar | Photo + audio in, lip-synced talking video out; audio sets the length | 1080p or better, a motion prompt, an expressiveness control |
| Voice-first, reference audio | Video model that takes reference audio and lip-syncs to it; reference images | Same model family as the one-pass choice, so a persona looks alike on both routes |
| Anchor and first frame | Image edit with a person reference, 9:16 output | Identity-preserving reference flags |
| Voice | TTS with audio tags or style control; designed or cloned voices | Timestamps output |
| Transcription | Speech-to-text with word timestamps | — |

Families that have generated speech natively include Wan, Veo, Seedance, Kling, and Sora; dedicated talking-avatar families include HeyGen Avatar, OmniHuman, and Kling Avatar. Treat these as search terms, not choices: check what is current and active.

**Prompt rewriting.** Some models rewrite the prompt before generating (fal's `enable_prompt_expansion`, for example). A rewrite can paraphrase the script. Leave it on for the first take when the schema says it improves quality, and turn it off when a take fails the verbatim check.

## fal

With the `fal-ai` MCP server:

- `search` with a phrase ("talking avatar lip sync", "reference to video audio") and `status: "active"`; `models` with `category` (`image-to-video`, `video-to-video`, `image-to-image`) lists a category. Prefer the newest family version; check `updated_at`.
- `find` with `expand: ["openapi-3.0"]` returns the input schema. Read durations, `aspect_ratio`, reference image and audio limits, the audio switch, and prompt-rewriting flags.
- `pricing` or `estimate_cost` for the estimate, `upload` to turn a local anchor or audio file into a URL, `generate` to run, `result` to fetch.

Without it, REST with `Authorization: Key $FAL_KEY`:

```bash
curl -s "https://fal.ai/api/openapi/queue/openapi.json?endpoint_id=<id>"          # schema
curl -s -X POST "https://queue.fal.run/<id>" -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" -d @requests/t1.json                         # returns request_id, status_url, response_url
curl -s "<status_url>" -H "Authorization: Key $FAL_KEY"                              # poll until COMPLETED
curl -s "<response_url>" -H "Authorization: Key $FAL_KEY"                            # output URLs; download at once
```

## Runway

Base URL `https://api.dev.runwayml.com`, `Authorization: Bearer $RUNWAYML_API_SECRET`, and the `X-Runway-Version` header the docs require. Start from `https://docs.dev.runwayml.com/llms.txt`; the model catalog is `guides/models.md`, prices are only in `guides/pricing.md`, and per-model schemas are sections of `api.md` (grep for the model rather than reading all of it).

Endpoints that matter here: `/v1/image_to_video` (native speech or audio references on some models), `/v1/avatar_videos` (talking avatars), `/v1/character_performance` (drive the anchor with a recorded performance video), `/v1/text_to_image` (anchor and first frame), and `/v1/uploads`.

If the `rw-generate-video` skill or `video-production`'s `scripts/runway.py` is installed, use it for submit, wait, and download.

## ElevenLabs

Base URL `https://api.elevenlabs.io`, header `xi-api-key: $ELEVENLABS_API_KEY`. List live models with `GET /v1/models`; endpoint docs are linked from `https://elevenlabs.io/docs/llms.txt`, each page available as `.md`. Pass `model_id` on every call: endpoint defaults lag behind the newest models.

**Voice.** For a new persona, design a voice from a description (age, accent, pitch, texture, energy) with the voice-design endpoints, audition two candidates on the script, and save the chosen voice. Or pick from the voice library. Store the `voice_id` and `model_id` in `persona.json`.

**The line.** Generate with timestamps so captions come free:

```bash
curl -sS --fail-with-body -X POST \
  "https://api.elevenlabs.io/v1/text-to-speech/$VOICE_ID/with-timestamps?output_format=mp3_44100_192" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" -H "Content-Type: application/json" \
  -d '{"model_id":"<current flagship>","text":"[casual, amused] So I finally tried it…"}' > audio/line.json
python3 -c "import json,base64,sys; d=json.load(open('audio/line.json')); open('audio/line.mp3','wb').write(base64.b64decode(d['audio_base64']))"
ffprobe -v error -show_entries format=duration -of csv=p=0 audio/line.mp3
```

Direct delivery with audio tags that describe the voice (`[casual]`, `[laughing]`, `[whispering]`, `[beat]`), at the start of the line or before the phrase they govern. Keep tags out of the spec's script quote; they belong only in the TTS text.

**Revoice.** Extract the take's audio (`ffmpeg -i takes/t1.mp4 -vn audio/t1.wav`), send it to `POST /v1/speech-to-speech/{voice_id}` (multipart `audio`, plus `model_id`), and mux the result back over the picture (`ffmpeg -i takes/t1.mp4 -i audio/t1-revoiced.mp3 -map 0:v -map 1:a -c:v copy -shortest`).

**Transcription.** `POST /v1/speech-to-text` (multipart `file`, `model_id`) returns words with start and end times.

## Review commands

```bash
T=takes/t1.mp4
ffmpeg -y -i $T -vf "fps=1,scale=270:-1,tile=5x3" -frames:v 1 review/t1-sheet.jpg     # one tile a second
ffmpeg -y -ss 0 -i $T -frames:v 1 review/t1-first.jpg
ffmpeg -y -sseof -0.1 -i $T -frames:v 1 review/t1-last.jpg
ffmpeg -y -ss <word start> -i $T -frames:v 1 -vf "crop=iw/2:ih/4:iw/4:ih/5" review/t1-lips-<word>.jpg
ffmpeg -y -i $T -vn -ac 1 -ar 16000 review/t1.wav                                      # for transcription
ffmpeg -i $T -af silencedetect=n=-35dB:d=0.3 -f null - 2>&1 | grep silence_            # lead and tail silence
```

Adjust the lips crop to where the face sits in the frame; check one grab before cutting the rest.

Verbatim diff, after saving the transcript's text to `review/t1.txt`:

```bash
python3 - script.txt review/t1.txt <<'PY'
import difflib, re, sys
words = lambda p: re.sub(r"[^\w' ]+", " ", open(p).read().lower()).split()
a, b = words(sys.argv[1]), words(sys.argv[2])
for op, i1, i2, j1, j2 in difflib.SequenceMatcher(None, a, b).get_opcodes():
    if op != "equal": print(op, " ".join(a[i1:i2]), "->", " ".join(b[j1:j2]))
PY
```

Empty output means verbatim. Spelled-out numbers in the script and digits in the transcript show as differences; judge those by ear, not by the diff.

Finish:

```bash
ffmpeg -y -ss <lead trim> -to <tail> -i takes/t1.mp4 \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" \
  -af "loudnorm=I=-14:TP=-1:LRA=11" -c:v libx264 -crf 18 -preset slow -c:a aac -b:a 192k \
  -movflags +faststart out/<slug>.mp4
```
