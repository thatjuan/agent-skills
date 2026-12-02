# Spec

The spec is the prompt. It is long on purpose: a video model fills every gap with its defaults, and its defaults are studio-polished, music-backed, captioned, and overacted. Each section closes one gap.

## Contents

- [Template](#template)
- [What each section does](#what-each-section-does)
- [Setting presets](#setting-presets)
- [Route variants](#route-variants)
- [Compressing for prompt limits](#compressing-for-prompt-limits)

---

## Template

Slots are `{braces}`. Address references the way the model's schema does (`Image 1`, `@image1`, `<ref_1>`); the schema says which.

```text
Create a hyper-realistic {seconds}-second vertical {ratio} smartphone video of the {person noun} from {ref}.

IDENTITY:
Use {ref} as the exclusive identity reference. Preserve {pronoun} facial features, hairstyle, skin tone, and build exactly, for the entire video.

SCENE:
{Pose and seat: where they are and how they sit or stand, one specific posture detail.}
{Wardrobe: two or three garments, textures, fit.}
{Room: three concrete elements (surfaces, materials, a light source) and the time of day.}
{Atmosphere: two or three adjectives for the mood.}
{Prop, if any: what is in their hand and how it hangs or rests.}

PERFORMANCE:
{Pronoun} speaks naturally, as if telling a close friend something {interesting | funny | surprising}. {Personality: three adjectives.}
Frequent eyebrow movement, natural blinking, small eye widenings, spontaneous smiles, head tilts, small nods, and occasional glances away from the camera.
With {pronoun} free hand: {two or three gestures, such as small pinches, open palms, a light point}, timed to the words.
Head, shoulders, and upper body stay gently in motion. Varied gestures; no frozen posture, repeated loops, or robotic movement.

CAMERA AND LIGHT:
Handheld phone front camera, vertical {ratio}, {framing: medium close-up | medium-wide seated | waist-up walking}, showing {what is in frame}.
Camera {height relative to the eyes}, with {headroom}.
{Light: source, color, direction.} Realistic skin texture with visible pores, natural shadows, slight low-light noise, phone compression, and natural motion blur.

SCRIPT (spoken exactly):
"{script}"

VOICE AND DELIVERY:
{Generate a new, realistic {voice description} voice | Lip-sync to the provided audio.} Conversational pacing, varied intonation, small breaths, natural pitch movement.
{Pronoun} sounds like {pronoun} is casually talking to a friend, never reading a script or recording an ad.
Expressions, eyebrows, gestures, and intensity follow the meaning of each line.

REQUIREMENTS:
- Exactly {seconds} seconds.
- Speak only the script above, word for word, starting immediately.
- Accurate lip sync.
- One continuous shot: no cuts, transitions, graphics, or B-roll.
- No on-screen text, subtitles, or captions.
- No background music.
- No beauty filter or skin smoothing.
- Identity stays constant; hands keep normal anatomy.
- Natural, understated acting.

The result should feel like a real {platform} clip that a creator recorded {where and when}, talking to a friend. Favor natural expression, spontaneous gestures, and imperfect phone quality.
```

## What each section does

- **Opening line**: sets the medium (smartphone, vertical) and the length before anything else, so the model's framing and grain decisions start there.
- **Identity**: names the anchor and the word *exclusive*. Without it, models blend the reference with their idea of the scene's typical person.
- **Scene**: concrete nouns and materials, not vibes. "Textured beige armchair, dark wood paneling, amber LED strip" renders; "cozy room" renders a stock interior. One posture detail (a knee raised, legs crossed on the seat) breaks the default upright pose.
- **Performance**: the micro-expressions and gestures are the realism. Name them, because a model left alone either freezes the body or loops one gesture. Tie them to "the words" so they land on beats.
- **Camera and light**: front-camera framing and camera height produce the selfie geometry; noise, compression, pores, and motion blur are the **imperfection** that makes it read as a phone clip.
- **Script**: quoted, labeled as spoken exactly, and the only quoted speech in the spec.
- **Voice and delivery**: "talking to a friend, never reading a script" moves the read from announcer to conversation.
- **Requirements**: the model defaults to close, plus anatomy and identity guards. Write each as a short line.
- **Closing line**: restates the goal in one sentence. Models weight the end of a prompt; it pulls a drifting take back to the intent.

## Setting presets

Offer these when the user has no setting. Each gives the Scene and Camera slots; adjust wardrobe to the persona.

| Preset | Scene | Framing and light |
|--------|-------|-------------------|
| **Armchair at night** | Textured armchair, one knee raised, oversized knit sweater; floor-to-ceiling gray curtains, dark wood paneling; small wired earphone mic held near the mouth | Medium-wide seated, camera slightly below eye level, generous headroom; warm amber LED, dim, intimate |
| **Car selfie** | Driver's seat, parked, seatbelt on, hoodie or jacket; daylight through the windshield, headrest behind | Medium close-up at arm's length, camera slightly above eye level; soft side light from the window |
| **Kitchen morning** | Leaning on a counter, mug in hand, loose tee; tiled backsplash, plants, a kettle | Waist-up, camera at eye level propped on the counter; cool morning window light, slight overexposure |
| **Bathroom mirror routine** | Facing the camera at the sink, hair clipped up, robe or tank; products on the counter, mirror behind | Medium close-up, camera at eye level; bright, flat vanity light |
| **Walk and talk** | Walking a residential street or park path, jacket, earbuds; trees, parked cars, other people far off | Waist-up, arm's-length handheld with walking bob; overcast daylight |
| **Desk confessional** | Desk chair, headphones around the neck; monitor glow, shelf, a lamp | Medium close-up, camera at eye level on the monitor; mixed cool screen light and warm lamp |

## Route variants

- **One-pass**: the template as written, with "Generate a new, realistic … voice". For a persona whose voice already exists, describe it the same way every clip (age, pitch, accent, texture) and expect it to vary anyway; that is what the revoice route is for.
- **Voice-first, video model with reference audio**: keep every section; Voice becomes "Lip-sync to the provided audio (Audio 1)", and the script stays in the prompt so the model knows what the lips say. Set the duration to the audio length rounded up to an allowed value.
- **Voice-first, talking-avatar model**: these take a photo, an audio track, and a short motion prompt. The first frame carries Scene and Camera, so the motion prompt carries only Performance and the imperfection notes, in two or three sentences. Pick the calmer expressiveness setting when one exists; avatars overact more often than they freeze.
- **Revoice**: no new spec; reuse the selected one-pass take.

## Compressing for prompt limits

When the spec exceeds the model's limit, shorten in this order, keeping every section header:

1. Merge Atmosphere into the Room line.
2. Cut the Performance list to the five most visible items.
3. Collapse Requirements to one line each, comma-separated.
4. Shorten the closing line to one clause.

Never trim the script, the identity line, or the no-captions and no-music requirements.
