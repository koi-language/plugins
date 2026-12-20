# Audio models — per-model parameters (in `generate_audio` / `create_voice` tool terms)

Only models **enabled in the BRAXIL backend** are listed, and each table uses the **actual MCP tool parameters the agent can set** — NOT raw fal fields.

`generate_audio` parameters: **`mode`, `model`, `text`, `prompt`, `voice`, `durationSeconds`, `outputFormat`, `speed`, `emotion`, `pitch`, `volume`, `language`, `videoFile`, `audioFile`, `seed`, `loop`, `promptInfluence`** (+ `saveTo`). Voice cloning is a separate tool `create_voice`.

> Each model's **categories** and **labels** are NOT repeated here — they are backend-managed and shown per model in the live **Catalog table** in the tool's own description. This file is the parameter contract only.

---

## Speech — pick `model` with `mode: 'speech'`

### MiniMax Speech 2.8 HD — `fal-ai/minimax/speech-2.8-hd`
- text → speech.

| `generate_audio` param | Req? | Accepted values (this model) | Notes |
|---|---|---|---|
| text | required | 1–10000 chars | kept in the user's language (reproduced verbatim). |
| voice | optional | MiniMax preset `voice_id` (`Wise_Woman`, `Deep_Voice_Man`, `Calm_Woman`, `Casual_Guy`, `Lively_Girl`, `Patient_Man`, …) or a cloned voice id | |
| speed | optional | 0.5 – 2.0 | |
| pitch | optional | integer −12 – 12 | |
| volume | optional | 0.01 – 10 | |
| emotion | optional | `happy·sad·angry·fearful·disgusted·surprised·neutral` | only these 7. |
| outputFormat | optional | `mp3·pcm·flac` | others (wav/aac/opus) clamp to mp3. |
| language | optional | human NAME (`English`, `Spanish`, `French`, …, `auto`) — ISO codes are mapped for you | improves pronunciation. |

- **Ignored here**: `durationSeconds` (length follows the text), `seed`, `promptInfluence`, `loop`.

### ElevenLabs Eleven v4 — `elevenlabs/tts/eleven-v4`
- **The newest ElevenLabs TTS (rank 1 for speech).** text → speech, expressive like v3: inline **audio tags** in the text (`[whispering]`, `[laughs]`, `[excited]`) and IPA pronunciation between slashes (`/ˈtoʊmeɪtoʊ/`). The audio-tag guidance in `references/usage/elevenlabs-v3.md` applies here too. Note the slug has **no `fal-ai/` prefix**.

| `generate_audio` param | Req? | Accepted values (this model) | Notes |
|---|---|---|---|
| text | required | 1–5000 chars | kept in the user's language (reproduced verbatim). |
| voice | optional | preset NAME (`Aria`, `Roger`, `Sarah`, `Laura`, `Charlie`, `George`, `Callum`, `River`, `Liam`, `Charlotte`, `Alice`, `Matilda`, `Will`, `Jessica`, `Eric`, `Chris`, `Brian`, `Daniel`, `Lily`, `Rachel`, `Bill`, `Adam`) or a cloned voice | other names are rejected. |
| language | optional | ISO-639-1 code (`en`, `es`, …) | omit → auto-detect. |
| outputFormat | optional | `mp3` (→ mp3_44100_128) · `pcm` (→ pcm_44100) · `opus` (→ opus_48000_128) | other values → mp3. |

- **Ignored here**: `speed`, `emotion`, `pitch`, `volume`, `durationSeconds`, `loop`, `promptInfluence`.
- **Extra params** (via `extra_params`, EXACT fal names): `stability` (0–1, default 0.5), `similarity_boost` (0–1, default 0.75), `seed` (integer), `timestamps` (bool), `apply_text_normalization` (`auto`·`on`·`off`), `output_format` (any `codec_samplerate_bitrate` preset).

### ~~ElevenLabs Eleven v3~~ — `fal-ai/elevenlabs/tts/eleven-v3`
- **Older version: use Eleven v4 above.** Pick it only when the user names v3.
- text → speech. ElevenLabs' most **expressive** TTS: drive emotion with inline **audio tags** written into the text, e.g. `[laughs]`, `[whispers]`, `[sighs]`, `[sarcastic]`, `[excited]`.
- 📖 **Usage guide → `references/usage/elevenlabs-v3.md`** — READ before composing the prompt (full audio-tag list, how tags depend on the voice, and how `stability` trades expressiveness for consistency).

| `generate_audio` param | Req? | Accepted values (this model) | Notes |
|---|---|---|---|
| text | required | 1–5000 chars | kept in the user's language (reproduced verbatim). Embed audio tags like `[laughs]` / `[whispers]` for expressiveness. |
| voice | optional | ElevenLabs voice **NAME** (`Rachel`, `Aria`, `Roger`, `Sarah`, `Laura`, `Charlie`, `George`, …) | a NAME, not an id. Omit → `Rachel`. |
| language | optional | ISO-639-1 code (`en`, `es`, `fr`, …) | enforces the language; omit → auto-detect. |

- **Ignored here**: `speed`, `emotion`, `pitch`, `volume`, `outputFormat` (this endpoint has none — expressiveness comes from the audio tags + `stability`), plus `durationSeconds`, `seed`, `loop`, `promptInfluence`.
- **Extra params** (via `extra_params`, EXACT fal field names): `stability` (0–1, default 0.5 — lower = more expressive/variable, higher = more consistent), `timestamps` (bool — per-word timings), `apply_text_normalization` (`auto`·`on`·`off`).

---

## Sound effects — pick `model` with `mode: 'sfx'`

### ElevenLabs Sound Effects V3 — `elevenlabs/sound-effects/v3`
- **The newest ElevenLabs SFX (rank 1 for sound effects).** prompt → sound effect (text-only). Same fields as V2, longer clips. Note the slug has **no `fal-ai/` prefix**.

| `generate_audio` param | Req? | Accepted values | Notes |
|---|---|---|---|
| prompt | required | text ≤450 chars | English. |
| durationSeconds | optional | 0.5 – 30 s | omit → auto. |
| promptInfluence | optional | 0 – 1 | default 0.3. |
| loop | optional | true/false | seamless ambient bed. |
| outputFormat | optional | `mp3_44100_128` (default) or another `codec_samplerate_bitrate` preset; bare `mp3`/`pcm`/`opus` also accepted | anything else → default. |

- **Ignored here**: `seed`, `videoFile`.

### ~~ElevenLabs Sound Effects V2~~ — `fal-ai/elevenlabs/sound-effects/v2`
- **Older version: use V3 above.** Pick it only when the user names v2.
- prompt → sound effect (text-only).

| `generate_audio` param | Req? | Accepted values | Notes |
|---|---|---|---|
| prompt | required | text ≤450 chars | English. |
| durationSeconds | optional | 0.5 – 22 s | omit → auto. |
| promptInfluence | optional | 0 – 1 | default 0.3. |
| loop | optional | true/false | seamless ambient bed. |
| outputFormat | optional | `mp3_44100_128` (default) and the codec_samplerate_bitrate combos: `mp3_22050_32`, `mp3_44100_32/64/96/192`, `pcm_8000…48000`, `ulaw_8000`, `alaw_8000`, `opus_48000_32/64/96/128/192`; bare `mp3`/`pcm`/`opus` also accepted | anything else → default. |

- **Ignored here**: `seed` (dropped). *Not settable via the tool:* `videoFile` — no video-conditioned SFX model is enabled, so it has no effect.

---

## Music — pick `model` with `mode: 'music'`

### ElevenLabs Music v2.5 — `elevenlabs/music/v2.5` (DEFAULT, rank 1)
- prompt → music track (text-only), or a sectioned song from a composition plan. Billed $0.6 per output minute, rounded UP (a 30 s track costs a full minute).

| `generate_audio` param | Req? | Accepted values | Notes |
|---|---|---|---|
| prompt | required | text ≤4100 chars | English; genre, mood, instrumentation, tempo, structure; lyrics or vocal style if wanted. |
| durationSeconds | optional | 3 – 600 s | omitted: the model picks a length from the prompt. |
| extra_params.force_instrumental | optional | boolean | `true` guarantees no vocals (prompt mode only; `generate_audio` has no first-class `instrumental`). |
| outputFormat | optional | `mp3_*`, `pcm_*`, `ulaw_8000`, `alaw_8000`, `opus_48000_*`; bare `mp3`/`pcm`/`opus` too | default `mp3_48000_192`. |
| extra_params.composition_plan | optional | fal `MusicV2CompositionPlan` (chunk-based sections) | replaces prompt / length / instrumental: the plan sets the structure and length. |
| seed | optional | integer | honoured ONLY with a composition plan. |

### ~~ElevenLabs Music v2 — `elevenlabs/music/v2`~~ (older: only if the user names it)
- Same parameters as v2.5 (table above).

### ~~ElevenLabs Music v1 — `fal-ai/elevenlabs/music`~~ (older: only if the user names it)
- prompt → music track (text-only).

| `generate_audio` param | Req? | Accepted values | Notes |
|---|---|---|---|
| prompt | required | text ≤4100 chars | English; describe mood/instrumentation/tempo. |
| durationSeconds | optional | 3 – 600 s | a <3s request is raised to 3s. |
| outputFormat | optional | same combos as SFX V2 (`mp3_*`, `pcm_*`, `ulaw_8000`, `alaw_8000`, `opus_48000_*`); bare `mp3`/`pcm`/`opus` too | default `mp3_44100_128`. |

- **Ignored / not settable via the tool**: `seed` (ignored), and "instrumental / no-vocals" (the model supports it, but `generate_audio` has no `instrumental` param) — steer vocals via the prompt instead.

---

## Transcribe — `mode: 'transcribe'` (no `model` pick)

### Wizper (Whisper large-v3) — `fal-ai/wizper`
- audio file → text.

| `generate_audio` param | Req? | Accepted values | Notes |
|---|---|---|---|
| mode | required | `'transcribe'` | routes here automatically. |
| audioFile | required | path to the audio (mp3/mp4/m4a/wav/webm) | |
| language | optional | ISO-639-1 hint | omit → auto-detect. |

- *Not settable via the tool:* translate-to-English (`task`), word-level timestamps (`chunkLevel`) — no tool params for them.

---

## Voice cloning — dedicated tool `create_voice` (no `model` pick)

### MiniMax Voice Clone — `fal-ai/minimax/voice-clone`
Clone a voice, then use its name as `voice` in later `mode: 'speech'` calls.

| `create_voice` param | Req? | Accepted values | Notes |
|---|---|---|---|
| audioFile | required | path to a 10–60 s clean voice sample | the user can **record it live with BRAXIL's mic (~60 s of natural speech)** or supply an existing file — offer both. |
| name | required | unique display name | used later as `voice`. |
| description | optional | accent/age/timbre hint | |
| language | optional | ISO-639-1 code | |

- *Not settable via the tool:* noise reduction, volume normalization, accuracy, preview text, model variant (the adapter supports them, but `create_voice` exposes only the four params above).

**Using a cloned voice in `mode: 'speech'` (applies to ANY clone model, not just MiniMax):**
- Pass the **name you gave `create_voice`** as `voice` (its returned local id or the provider voice id also resolve — but the name is the simplest).
- For `model`, keep picking the provider's normal **TTS (`audio_tts`) speech model** — e.g. the MiniMax clone is spoken with `fal-ai/minimax/speech-2.8-hd`. The runtime substitutes the provider's real voice id under the hood; you don't handle it.
- **Never pass the `…/voice-clone` slug as `model` for speech** — a clone model is not a TTS model and the call will be rejected. The clone slug is only for `create_voice`.
- A cloned voice can only be spoken by a TTS model from the **same provider** that minted it (a MiniMax clone needs a MiniMax TTS model). If you ever have TTS models from several providers, match the provider.

---

## Voice change — pick `model` with `mode: 'voice-change'`

### ElevenLabs Voice Changer — `fal-ai/elevenlabs/voice-changer`
- recording → the same performance (timing, intonation, emotion) re-spoken by another voice. Rank: the only voice-change model.

| `generate_audio` param | Req? | Accepted values (this model) | Notes |
|---|---|---|---|
| audioFile | required | path to the source recording | uploaded to fal storage automatically. |
| voice | required | ElevenLabs preset NAME (`Aria`, `Roger`, `Sarah`, `Laura`, `Charlie`, `George`, `Callum`, `River`, `Liam`, `Charlotte`, `Alice`, `Matilda`, `Will`, `Jessica`, `Eric`, `Chris`, `Brian`, `Daniel`, `Lily`, `Rachel`, `Bill`, `Adam`) or an ElevenLabs cloned voice | other names are rejected. |
| seed | optional | integer | reproducibility. |

- **Ignored here**: `text`, `prompt`, `speed`, `emotion`, `pitch`, `volume`, `language`, `durationSeconds`, `loop`, `promptInfluence`.
- **Extra params** (via `extra_params`, EXACT fal field names): `model_id` (**`eleven_voice_changer_v2`: the newest, always pass it by default**, speech and singing · ~~`eleven_multilingual_sts_v2`~~ older, 29 languages, fal's own default when omitted · ~~`eleven_english_sts_v2`~~ older, English only), `voice_changer_mode` (`speech`·`singing`, only with `eleven_voice_changer_v2`; singing keeps the original key), `stability` (0–1, lower = more emotional range), `similarity_boost` (0–1, how close to the target voice), `style` (0–1, exaggeration, adds latency), `use_speaker_boost` (bool), `remove_background_noise` (bool, default false), `output_format` (default `mp3_44100_128`). Omitted voice settings use the voice's stored ones.

---

### ElevenLabs Audio Isolation — `fal-ai/elevenlabs/audio-isolation`
- recording → the same recording with the **voice alone**: background noise, music and room sound removed. Mode `isolate`, category `audio_isolation`. Billed per minute of audio.

| `generate_audio` param | Req? | Accepted values | Notes |
|---|---|---|---|
| audioFile | required | path to an audio (or video) file | the length and timing are kept. |

- No other parameter: everything else is ignored.

## Notes
- **Speech `text` stays in the user's language**; **SFX/music `prompt` must be English**.
- **Format support is per-model**: MiniMax speech = `mp3/pcm/flac`; ElevenLabs = the codec_samplerate_bitrate combos. Unsupported values clamp/drop to the default.
- **`seed` is honoured by no enabled audio model** — don't promise reproducibility.
- **All enabled audio is text-only** — nothing syncs to a video (`videoFile` has no effect).
