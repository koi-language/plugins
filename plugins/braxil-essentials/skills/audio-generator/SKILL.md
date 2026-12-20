---
name: audio-generator
description: MANDATORY before ANY audio generation — activate this skill the moment a request involves speech/TTS, transcription, sound effects / Foley, music, or voice cloning, i.e. before EVERY `generate_audio` (or `create_voice`) call. It is the required model+parameter contract: `model` is a mandatory parameter (there is NO auto-router) and this skill tells you which model to pick by category (matching the mode) and exactly which parameters each supported model accepts or rejects. If you are about to generate audio and this skill is not active, ACTIVATE IT FIRST. Triggers (any language): "text to speech/TTS", "narración/voz en off", "read this aloud", "lee esto en voz alta", "transcribe this audio", "transcribe/subtítulos", "sound effect/Foley", "efecto de sonido", "generate music/score", "genera música/banda sonora", "clone a voice", "clona una voz", or any mention of an audio model (MiniMax, Wizper/Whisper, ElevenLabs).
---

# Audio models

Runbook for producing audio through BRAXIL's `generate_audio` tool (+ `create_voice` for cloning). **Do not reimplement audio API code.** **You choose the model** (the `model` param is required — there is no auto-router): pick the mode → pick a slug from the matching category → send only what that model accepts.

**Where to find what — it's already in your context, don't go searching:**
- **Categories & Labels of every model → the `generate_audio` tool's OWN description (the "Catalog" table).** Already in your context — read it RIGHT THERE to pick a model. **Never grep files, `references/`, or the backend for models / categories / labels.**
- **Per-model PARAMETERS → `references/models.md`** (what each model accepts). Read a model's card before setting a non-obvious field. A card also links its **USAGE guide** (`references/usage/<model>.md`) when one exists — READ it before composing the prompt (e.g. ElevenLabs v3/v4's audio tags).

## Categories — match your mode, ALWAYS

Every audio model carries a Koi category (in the tool's Catalog table). Pick a slug **whose category matches your mode, and NEVER one that lacks it.**

| Category | Mode | Use it for |
|---|---|---|
| `audio_tts` | `speech` | text → spoken audio |
| `audio_sfx` | `sfx` | sound effects / ambient beds (text-only; no video-conditioned model is currently enabled) |
| `audio_music` | `music` | music tracks / scores |
| `audio_transcribe` | `transcribe` | audio → text |
| `audio_voice_clone` | (via `create_voice`) | cloning a voice from a sample |
| `audio_voice_change` | `voice-change` | an existing recording re-spoken by another voice (same timing and acting) |
| `audio_isolation` | `isolate` | an existing recording with the voice kept and background noise / music removed |

## The tool: `generate_audio`

One tool, six **modes**. YOU pick the model each time — pass `model` (required) with a slug from the mode's category.

**The exact accepted values for every parameter DEPEND ON THE MODEL you pick** — read your chosen model's table in `references/models.md` (its output formats, duration range, voice ids, and which knobs it honours) and pass ONLY what it lists. The bullets below only say what each param MEANS:

- `mode` — `speech` (alias `tts`, default) · `transcribe` · `sfx` · `music` · `voice-change`.
- `model` — **REQUIRED for speech / sfx / music / voice-change** — YOU pick the slug whose category matches the mode. **Transcribe needs no model.** Omitting it for a generation mode errors out.
- `saveTo` — optional COPY path. Original always in `<project>/audio/` (returned `savedTo`); copy is `exportedTo`.

**Speech mode** (text → audio) — enabled model: `fal-ai/minimax/speech-2.8-hd`:
- `text` (required) — the actual words to speak. **Keep in the user's language** — the voice reproduces it verbatim; do NOT translate to English.
- `voice` — a MiniMax preset `voice_id` (e.g. `Wise_Woman`, `Deep_Voice_Man`, `Calm_Woman`, `Casual_Guy`, …) OR a cloned-voice id from `create_voice`.
- `outputFormat` / `speed` / `emotion` / `pitch` / `volume` / `language` — **values are per the model's table** (MiniMax: speed 0.5–2.0, pitch −12..12, emotion 7-value enum, format `mp3/pcm/flac`, `language` as a human name like "Spanish").

**Transcribe mode** (audio → text) — enabled model: `fal-ai/wizper`:
- `audioFile` (required, path). Optional `language` ISO hint (auto-detects when omitted) and `task` (`transcribe`/`translate`). No model pick needed. Returns `{ success, text }`.

**SFX mode** (prompt → sound effect) — default model: `elevenlabs/sound-effects/v3` (text-only; ~~v2~~ only if the user names it):
- `prompt` (required, **English**) — describe the sound. `durationSeconds` (0.5–30s on v3, 0.5–22s on v2) · `promptInfluence` (0..1) · `loop` · `outputFormat` — see the table.
- ⚠ No **video-conditioned** SFX/Foley model is currently enabled, so `videoFile` has no effect.

**Voice-change mode** (recording → same recording, another voice) — enabled model: `fal-ai/elevenlabs/voice-changer`:
- `audioFile` (required, path) and `voice` (required: an ElevenLabs preset NAME or a cloned voice). Keeps the source's timing, intonation and emotion, so the result fits the same place on a timeline. Its knobs (`model_id`, `stability`, `similarity_boost`, `style`, `use_speaker_boost`, `remove_background_noise`, `voice_changer_mode`) ride `extraParams`: see the table.

**Isolate mode** (recording → same recording, voice only) — enabled model: `fal-ai/elevenlabs/audio-isolation`:
- `audioFile` (required, path; a video works too). Nothing else. Removes background noise, music and room sound, keeps the voice and its timing, so the result fits the same place on a timeline.

**Music mode** (prompt → music track): default `elevenlabs/music/v2.5` (ElevenLabs Music v2.5; ~~`elevenlabs/music/v2`~~ and ~~`fal-ai/elevenlabs/music`~~ only if the user names them):
- `prompt` (required, **English** — mood/genre/instrumentation/structure). `durationSeconds` (3–600s) · `outputFormat` · no vocals: `extra_params.force_instrumental: true`. A song structure with sections goes in `extra_params.composition_plan` (then `seed` applies); see its card.

## `create_voice` (voice cloning)

Clone a voice from an audio sample (MiniMax Voice Clone), then use the returned voice name as `voice` in later speech calls. Knobs: `noiseReduction` (phone/handheld samples), `volumeNormalization`, `accuracy` 0..1, `previewText`, `modelVariant` (`speech-02-hd` default / `speech-02-turbo` / `speech-01-hd` / `speech-01-turbo`). `language` is NOT supported (dropped).

**Getting the sample — offer BOTH ways.** The `audioFile` a clone needs can come from either:
- **Recording live in BRAXIL** — tell the user they can record their own voice with BRAXIL's microphone; ask them to record **~60 seconds** of clean, natural speech (a normal talking pace, no background noise). The recording lands as an audio file you pass straight to `create_voice`.
- **An existing audio file** — the user supplies a clean voice sample (10–60 s) they already have.

When the user asks to clone a voice and hasn't provided a sample, don't just wait for a file: proactively offer the mic-recording route ("graba unos 60 segundos con el micro, o pásame un audio con la voz").

## Routing

> ⚠ **Don't synthesise audio you were already given.** If the user ATTACHED a spoken-audio file and wants it applied to something — a photo/person "speaking it" (talking-head avatar), or an existing clip re-voiced (lip-sync) — that attached file IS the audio: hand it straight to the `video_avatar` / `lipsync_video` path (see the **video-generator** skill). Do NOT run `generate_audio` (TTS) to re-create it. Speech mode is ONLY for turning **your TEXT into new spoken audio** (no audio in hand); `create_voice` is ONLY for reusing a voice on NEW words. Never invent a voice to replace audio the user handed you.

| I want… | Category → mode + fields |
|---|---|
| Spoken narration / dialogue | `audio_tts` → `speech`, `text` (+voice/emotion/speed) |
| A transcript / subtitles | `audio_transcribe` → `transcribe`, `audioFile` (`chunkLevel: word` for caption timing) |
| A sound effect / ambient bed | `audio_sfx` → `sfx`, `prompt` (+loop/duration) |
| A music track / score | `audio_music` → `music`, `prompt` (+duration/instrumental) |
| Clone a voice | `audio_voice_clone` → `create_voice`, sample |
| Re-voice a recording | `audio_voice_change` → `voice-change`, `audioFile` + `voice` |
| Clean a recording (voice only) | `audio_isolation` → `isolate`, `audioFile` |

## Choosing within a category

When a mode's category holds more than one model, decide by the QUALITY RANKING above, then the data:

**🔴 HIGHEST QUALITY WINS, across ALL models (user rule).** The DEFAULT for every operation is ALWAYS the highest-quality model that can do it, per the **QUALITY RANKING** below. Go down the ranking ONLY when: the higher model cannot do the operation / input shape (check its card), the user names another model, or the user explicitly asks for speed, low cost or a throwaway draft. When a model is added to the catalog, PLACE IT IN THE RANKING in the same change (and say its rank on its card in `references/models.md`).

**QUALITY RANKING (best first):**
- Speech: **1. ElevenLabs Eleven v4** (`elevenlabs/tts/eleven-v4`) · 2. MiniMax Speech 2.8 HD. (~~Eleven v3~~: older, only if the user names it.)
- SFX: **1. ElevenLabs Sound Effects v3** (`elevenlabs/sound-effects/v3`) · ~~v2~~ (older, only if the user names it).
- Music: **1. ElevenLabs Music v2.5** (`elevenlabs/music/v2.5`) · ~~v2 (`elevenlabs/music/v2`)~~ · ~~v1 (`fal-ai/elevenlabs/music`)~~ (older, only if the user names them).
- Transcription, voice cloning, voice change, audio isolation: one model each, no ranking.


- **🔴 NEWEST VERSION WINS (user rule).** When a model family has several versions in the catalog (e.g. ElevenLabs v2 / v3, MiniMax Speech 2.5 / 2.6), ALWAYS use the NEWEST version. An older version is only picked when the user names it explicitly, or when the operation is impossible on the newest one (check its card).
- **🔴 BEST QUALITY WINS within the same version (user rule).** When the newest version comes in several variants (quality vs speed / cost: Sunburst vs Flare, Pro vs Lite / Standard / Turbo / Fast / Mini, Max vs base…), the DEFAULT is ALWAYS the highest-quality variant. Pick a faster or cheaper variant ONLY when the user explicitly asks for speed or low cost, or for a throwaway draft.

- Compare the candidates' cards in `references/models.md` on the traits your task needs: output formats, duration range, and the knobs you rely on (`loop` for seamless beds, `instrumental` for no-vocals music, `videoFile` for synced Foley, `chunkLevel: word` for caption timing, `language` for pronunciation, `seed` where it's honoured).
- **What the labels mean — use them to pick the best-suited model.** A model's labels (the Catalog table's **Labels** column) mark the content or style that model is the BEST-SUITED for. If the user's request matches a label, **strongly prefer that model** over an unlabelled one in the same category — the label is telling you it is the best fit. Examples: `narration` → the best for a voice-over read; `cinematic` / `orchestral` → the best for that kind of score; `foley`, `ambient`, etc. → their named sound type. Read every candidate's labels against what the user asked for and route accordingly. When no label matches, ignore labels and choose on quality / price.
- Some knobs live on a single model (seamless `loop` on SFX, `instrumental` on music). Find that model by the field it supports in the table + `references/models.md`, not by memory.

## Gotchas

- **Speech `text` stays in the user's language; SFX/music `prompt` must be English.** They are different fields with different rules — don't translate spoken lines.
- **Format support is per-model** — some TTS models accept only mp3/pcm/flac; others use codec_samplerate_bitrate combos. Unsupported values clamp or drop to the provider default. Check the card.
- **Seed is unreliable in audio** — several models ignore it. Check the card before promising reproducibility.
- **All enabled audio models are text-only** — none conditions on a video, so audio can't be auto-synced to on-screen action right now (describe the sound in the prompt instead).
- **Duration is per-model** and each mode differs — speech has no duration knob (length follows the text). Read the card before promising a length.
