---
name: video-generator
description: >
  🔴 MANDATORY before ANY video generation — activate the moment a request involves creating, generating, animating or editing a video, i.e. before EVERY `generate_video` call. ALSO activate `cinematic-video-prompt-engineer` at the same time: it authors every video prompt and `generate_video` REFUSES to run without it. Triggers (any language): "genera/crea/haz un vídeo", "generate a video", "anima esta imagen/foto", "animate this photo", "image to video", "talking head/avatar", "extend/alarga este clip", "restyle this video", or any video-model name (Veo, Kling, Seedance, WAN, Gemini Omni Flash, OmniHuman).
  MANDATORY before ANY video generation — activate this skill the moment a request involves creating, generating, animating, or editing a video, i.e. before EVERY `generate_video` call: text-to-video, image-to-video, reference-to-video, motion transfer, talking-head avatar, video-to-video edit, or extend. It is the required model+parameter contract: `model` is a mandatory parameter (there is NO auto-router) and this skill tells you which model to pick by category and matching input shape, and exactly which parameters each supported model accepts or rejects (and any per-model reference PREP, e.g. Seedance's face-filter workaround in `references/usage/seedance.md`). If you are about to generate/animate/edit a video and this skill is not active, ACTIVATE IT FIRST. Triggers (any language): "generate/create/make a video", "genera/crea/haz un vídeo", "animate this image/photo", "anima esta imagen/foto", "image to video", "talking head/avatar", "extend/make this clip longer", "restyle this video", "remove the background of this video", or any mention of a video model (Veo, Kling, Seedance, WAN, Gemini Omni Flash, OmniHuman).
---

# Video models

## 🔴 BEFORE ANYTHING — ask about the 3D previz (user rule, never skip)

A NEW video (text-to-video, a story, several shots, any length) is **never**
generated without first asking the user, in their language, whether they want
to **previsualize it in 3D first** — a storyboard with its shots and a live 3D
previz they can adjust (camera, blocking, timing) before the real video — or
generate it directly. Ask BEFORE reading model cards or writing the prompt.
- They choose 3D → activate `story` + `scene-3d` and build the storyboard
  (the real video comes later from `prepare_scene3d_video`).
- They say generate directly → go on; pass `previzDeclined: true` to the
  `video` tool.
The `video` tool refuses a new generation without that answer. Not asked for:
takes made from `prepare_scene3d_video` (they ARE the 3D previz), animating a
photo (`startFrame`), avatars, and edits / extends of an existing video.

## 🔴 ALWAYS ask the RESOLUTION (user rule, never skip)

Every video generation (new, edit, extend, a take from the 3D previz, a
storyboard clip, a re-roll) uses the resolution **the user chose**. If they
did not name it for this video, **ask them** (AskUserQuestion, in their
language) before generating, offering the values the chosen model accepts
(its card in `references/models.md`). If that model has no resolution knob,
say so in the question and let them choose between it (its fixed size) and a
model that offers the resolution they want. Never pick it yourself, never rely
on the model default. Several clips of one request: ask ONCE, use the answer
for all of them. The `video` tool refuses to run without `resolution`.

## 🔴 STEP ZERO — `activate_skill` `braxil-essentials:cinematic-video-prompt-engineer` RIGHT NOW

Before you read another line of this runbook, before you look at a model card,
before you choose a slug, and long before any `generate_video` call: **activate
`cinematic-video-prompt-engineer`.** It is MANDATORY for EVERY render — a
storyboard clip, a bare "animate this photo", a re-roll, all of them. It is the
author of the prompt; this skill only owns the model + parameter contract.

Do it from THIS line and do not wait to be reminded elsewhere: by the time you
are reading this, at least one skill is active, which means the skill CATALOG
has collapsed to NAMES ONLY — the cinematic skill's own description, and its
MANDATORY wording, are no longer in your context. Nothing else is going to tell
you.

`generate_video` ENFORCES this in code: called without that skill active it
returns an error and generates nothing. Activating it up front is not politeness,
it is the difference between rendering and not rendering.

---

Runbook for producing video through BRAXIL's `generate_video` tool. **Do not reimplement video API code.** **You choose the model** (the `model` param is required — there is no auto-router): identify the operation → pick a slug from the matching category whose input shape fits → send only what that model accepts.

**Where to find what — it's already in your context, don't go searching:**
- **Categories & Labels of every model → the `video` tool's OWN description (the "Catalog" table).** Already in your context — read it RIGHT THERE to pick a model. **Never grep files, `references/`, or the backend for models / categories / labels.**
- **Per-model PARAMETERS → `references/models.md`** (what each model accepts + input shape). Read a model's card before choosing a slug or setting a non-obvious field (startFrame vs referenceImages, duration enums, audio). A model's card also links its **USAGE guide** (`references/usage/<model>.md`) when one exists — READ it before composing the prompt.

Choosing a slug whose adapter rejects your request shape (e.g. an image-to-video slug for a text-only prompt) fails loudly.

## The tool: `generate_video`

**The exact accepted values for every parameter DEPEND ON THE MODEL you pick** — read your chosen model's table in `references/models.md` (its duration set, aspect ratios, resolution labels, which frames/refs it takes, audio behaviour) and pass ONLY what it lists. The bullets below only say what each param MEANS:

- `prompt` (required) — **always English** (models lose motion fidelity / scene coherence otherwise). The ONLY exception is dialogue, lyrics, voice-over, or on-screen text the model must reproduce verbatim: keep that in the user's language, quoted, inside the otherwise-English prompt.
- `duration` — seconds. **Per-model legal set** — some are fixed (Veo `4s/6s/8s`, extend `7s`), others reach 15s (Kling) or **30s (Seedance 2.6)**, avatars follow the audio. See the model's table.
- `aspectRatio` — **per-model** — some accept `auto/16:9/9:16/…`; frame-driven and avatar models inherit dims from the input image. See the table.
- `resolution` — **per-model** labels — only some reach 4k. ALWAYS the user's choice: ask it when they did not say it (see the rule above). See the table for the values and ceiling.
- `startFrame` — the **LITERAL first frame** — frame 0 of the output looks identical to this image. Use ONLY when the user wants the video to begin from this exact picture. **Never** pass a storyboard/sheet/mood-board/style ref here — those go in `referenceImages`. Accepts a path / `att-N` / `@mention`.
- `endFrame` — the LITERAL last frame. Pair with `startFrame` for "animate FROM image A TO image B" — the model interpolates. Don't collapse a FROM→TO request into a frameless prompt.
- `referenceImages` — visual REFERENCES (style sheets, storyboards, character designs, subject photos) guiding look/composition/identity, NOT the literal first frame. Only reference-to-video models accept them.
- `sourceVideo` — the existing clip, for `operation:"edit"`/`"extend"` (the ONLY reference for those — never re-attach the images the video was generated from).
- `referenceVideos` — (operation `"new"` only) video REFERENCES for CONTINUITY / style / motion carry-over, e.g. the immediately-preceding clip of a multi-shot film so this new clip continues from it. NOT a v2v edit of them (that is `operation:"edit"`): the model renders the NEW scene in `prompt` and treats the videos as continuity anchors. Only reference-to-video / continuation-aware models honour them (e.g. `bytedance/seedance-2.5/us/reference-to-video`); others ignore them. Combine freely with `referenceImages` (e.g. the character turnarounds + the previous clip). The tool auto-routes this as a continuation (keeps your pinned model, not a v2v editor).
- `withAudio` — generate an audio track (SFX/dialogue/VO/ambient). **Default true.** Set false only for a deliberately silent clip. Does NOT control music, so exclude it in the prompt. NO MUSIC IN THE CLIP, even in the background or from a source in the scene: no score, song, humming or instrument sound. A band, a radio or a TV shown in the scene makes NO sound of its own (a band plays silently, a TV is silent). Only sound effects, natural ambience and the characters' voices. Close every prompt saying so explicitly. Only if the user asks for music inside the clip may it have it..
- `cameraMovement` — optional motion hint (`static`, `pan_left`, `zoom_in`, `dolly_in`, `orbit_right`, …); some models honour it, others ignore it.
- `seed` — reproducibility seed (operation `"new"` only): same seed + prompt ⇒ the same clip **on models that honour it** (Seedance, Veo, WAN; Kling ignores it). Omit for a fresh result.

> The `video` tool has NO `characterOrientation`, `keepOriginalSound` or `audioUrl` — even where a model supports them, the agent can't set them here. (`referenceVideos` IS available on `operation:"new"` — see above.)
- `saveTo` — optional COPY (dir or `.mp4/.mov/.webm`). Original stays in `<project>/videos/` (returned `savedTo` — use THAT for the timeline/library); copy is `exportedTo`.
- `model` — **REQUIRED. YOU pick the exact slug.** No auto-router — omitting it (or `"auto"`) makes the tool error out. Read the tool's **Catalog table** (or `references/models.md`) and pick a slug whose **Categories** match your operation AND whose input shape matches your request. Don't invent a slug.

## Categories — match your operation, ALWAYS

Every model carries one or more Koi categories (in the tool's Catalog table). Pick a slug **whose category matches the operation, and NEVER one that lacks it.** Video adds a second constraint: **the input shape must match too** (a text-to-video slug can't take a `startFrame`; an image-to-video slug needs one).

| Category | Use it for | You are doing |
|---|---|---|
| `video_generation` | text/image/reference → video (create) | making a new clip from a prompt, a still, or reference images |
| `image_to_video` | animate a still | driving motion from one `startFrame` (often also tagged `video_generation`) |
| `video_editing` | v2v transform | restyling / repainting an existing clip (`referenceVideos` present) |
| `video_extend` | make longer | continuing an existing clip |
| `video_avatar` | talking head | lip-syncing a face image to an audio track (`imageUrl` + `audioUrl`) |
| `video_lipsync` | re-voice a clip | re-articulating the lips of an EXISTING video to a new audio track (`videoUrl` + `audioUrl`). Dedicated models (Sync lipsync-3, default) change only the mouth; Seedance 2.5/2.6 Reference, MiniMax H3 / H3 Max Reference and HappyWan Edit Video also do it by regenerating the take (all through `lipsync_video`) |

**Hard rule:** editing a clip ⇒ **`operation:"edit"` with `model` = `google/gemini-omni-flash/v1.2/edit`** (the default editor; always pass it, see "Editing an existing clip" for the alternatives); extending ⇒ **`operation:"extend"` with `model` = `google/gemini-omni-flash/v1.2/extend`** (default; `blackforestlabs/flux-3/extend-video` when the extension must be longer than 10 s); an avatar (face photo → talking video) ⇒ `video` `operation:"new"` with `startFrame` (the face photo) + `audioFile` (the driving audio) + a **REQUIRED** `model` from `video_avatar`; dubbing/re-voicing an existing clip (video → same clip, new lips) ⇒ `lipsync_video`; removing the background from an existing clip ⇒ `video` `operation:"bg-remove"` with `sourceVideo` + a `video_background_removal` model (see the Background removal card in `references/models.md`); raising an existing clip's resolution ⇒ `video` `operation:"upscale"` with `sourceVideo` + the target `resolution` + a `video_upscaling` model (see the Upscale card). And never pin an image-to-video slug for a text-only prompt (or a text-to-video slug when you pass a `startFrame`) — the shapes must line up. (No synced-Foley model is currently enabled.)

> ⚠ **"Edit / modify / change / add / remove X in THIS clip" is NEVER a generation model.** Do NOT reach for a `reference-to-video` or `image-to-video` slug (Seedance, Gemini Omni image-to-video, etc.) to change an existing video — that generates a NEW clip from a still/refs, it does not edit the source. Any request that starts from an existing clip and wants it modified in place is `operation:"edit"` with the default editor `google/gemini-omni-flash/v1.2/edit`. (`referenceVideos` on a Seedance `reference-to-video` generation is for *chaining a new shot* off a prior clip, not for editing that clip.)

**Avatar vs lip-sync — different shapes, don't confuse them:** you have a face PHOTO and want it to speak → the SAME `video` tool, `operation:"new"`, with `startFrame` = the photo, `audioFile` = the audio, and `model` = a `video_avatar` slug (REQUIRED, you pick it — cards in `references/models.md`). You already have a VIDEO and want its speech replaced/dubbed → `lipsync_video` (default model `fal-ai/sync-lipsync/v3`; ranking in `references/models.md`).

> ⚠ **If the user ATTACHED a spoken-audio file, THAT file is the `audioFile` — pass it straight in. Do NOT synthesise a new one.** The two shapes, by what else is attached:
> - **Attached AUDIO + PHOTO** → talking-head avatar **driven by the attached audio**: one `video` call, `operation:"new"`, `startFrame` = photo, `audioFile` = the attached clip, `model` from `video_avatar`.
> - **Attached AUDIO + VIDEO** ("haz que el personaje del vídeo hable este audio") → **lip-sync**: `lipsync_video` with `video` = the attached clip + `audioFile` = the attached audio (**that same audio and that same video** — no model, nothing regenerated).
>
> In BOTH cases the attached audio already IS the voice and the words: do NOT call `generate_audio` (TTS) to re-create it. TTS / `create_voice` only enter when there is **no audio and you have the TEXT** to speak (or you must reuse a cloned voice for NEW words). Never invent a voice for audio you were handed.

## Routing: pick the slug yourself

| I want to… | Tool / how | Send |
|---|---|---|
| Generate from text | `video` `operation:"new"`, `model` from `video_generation` | `prompt` (+aspectRatio/resolution/duration/withAudio) |
| Animate one photo | `video` `"new"`, `model` from `image_to_video` | `prompt` + `startFrame` |
| Frame A → frame B | `video` `"new"`, `model` that accepts a last frame | `prompt` + `startFrame` + `endFrame` |
| Compose from image refs | `video` `"new"`, `model` = `bytedance/seedance-2.6/reference-to-video` | `prompt` + `referenceImages` |
| Continue from the previous clip (multi-shot chaining) | `video` `"new"`, `model` = `bytedance/seedance-2.6/reference-to-video` | `prompt` + `referenceImages` (e.g. the character turnarounds) + `referenceVideos` (the previous clip) |
| Edit an existing clip | `video` `operation:"edit"`, `model` = `google/gemini-omni-flash/v1.2/edit` (default) | `sourceVideo` + `prompt` |
| Extend a clip | `video` `operation:"extend"`, `model` = `google/gemini-omni-flash/v1.2/extend` (default, 3–10 s); `blackforestlabs/flux-3/extend-video` for 10–20 s; `alibaba/happy-wan/prime/extend-video` for 20–45 s | `sourceVideo` + `prompt` (+`duration` = the NEW part) |
| Upscale a clip | `video` `operation:"upscale"`, `model` = `google/gemini-omni-flash/v1.2/upscale` | `sourceVideo` + `resolution` (target) |
| Talking-head avatar (face photo speaks) | `video` `"new"`, `model` from `video_avatar` | `startFrame` (face photo) + `audioFile` (**the ATTACHED audio if given — never re-synthesise it**; +`prompt` hint, optional) |
| Lip-sync / dub an existing clip | `lipsync_video` + `model` (default `fal-ai/sync-lipsync/v3`); read "How lip-sync works" in `references/models.md` first | `video` + `audioFile` |

⚠ **Motion transfer (Kling Motion-Control)** needs a reference motion video + `characterOrientation`, which the `video` tool doesn't expose — it isn't usable through the standard tool right now.

## Choosing within a category — pick on merit

**🔴 HIGHEST QUALITY WINS, across ALL models (user rule).** The DEFAULT for every operation is ALWAYS the highest-quality model that can do it, per the **QUALITY RANKING** below. Go down the ranking ONLY when: the higher model cannot do the operation / input shape (check its card), the user names another model, or the user explicitly asks for speed, low cost or a throwaway draft. When a model is added to the catalog, PLACE IT IN THE RANKING in the same change (and say its rank on its card in `references/models.md`).

**QUALITY RANKING (best first):**
- New clip (text / image / reference to video): **1. Seedance 2.6** (newest version; 🔴 THE DEFAULT SLUG for any new clip is **`bytedance/seedance-2.6/reference-to-video`**: it takes a bare prompt, reference images, videos and audio, and it is what the app preselects. Use `bytedance/seedance-2.6/image-to-video` only when the clip must START exactly on a given still, `bytedance/seedance-2.6/text-to-video` only when the user names it) · 2. Veo 3.1 (max photoreal; image-to-video only) · 3. Kling v3 Pro (image-to-video) · 4. Luma Ray v3.2 · 5. Gemini Omni Flash 1.2 (fast and cheap) · 6. Happy WAN Prime (clips up to 45 s) · 7. WAN 2.7 (last resort).
- Edit an existing clip: **1. Gemini Omni Flash 1.2 edit** · then Luma (only for a full restyle or a reframe, see "Editing an existing clip").
- Extend: **1. Gemini Omni Flash 1.2 extend** (3 to 10 s) · Flux 3 extend when the extension must be 10 to 20 s · Happy WAN Prime extend when it must be longer than 20 s (up to 45 s).
- Upscale: **1. Gemini Omni Flash 1.2 upscale**.

**🔴 NEWEST VERSION WINS (user rule).** When a model family has several versions in the catalog (Seedance 2.0 / 2.5 / 2.6, Gemini Omni Flash v1 / 1.1 / 1.2, Kling v3 / o3, …), ALWAYS use the NEWEST version. An older version is only picked when the user names it explicitly, or when the operation is impossible on the newest one (check its card).

**🔴 BEST QUALITY WINS within the same version (user rule).** When the newest version comes in several variants (quality vs speed / cost: Sunburst vs Flare, Pro vs Lite / Standard / Turbo / Fast / Mini, Max vs base…), the DEFAULT is ALWAYS the highest-quality variant. Pick a faster or cheaper variant ONLY when the user explicitly asks for speed or low cost, or for a throwaway draft.

Once the category and input shape are fixed, several models may qualify. **Choose deliberately from each model's strengths — do not just grab whatever's first, and do not fall back to WAN merely because a better model errored.** These are the generative (`operation:"new"`) models BRAXIL has enabled:

| Model | Best at | Watch out for |
|---|---|---|
| **Seedance 2.6** `bytedance/seedance-2.6/image-to-video` · `bytedance/seedance-2.6/reference-to-video` · `bytedance/seedance-2.6/text-to-video` | **THE Seedance to use (newest version) — default first choice.** Text-to-video, image-to-video and `reference-to-video` (compose from ≤30 image refs + ≤10 ref videos + reference audio; also `task` editing / extension). Native audio, **up to 30 s per clip**, **up to 4k**, native multi-shot, most aspect ratios. | **No 480p and no draft mode** (drafts: the 2.5 US slugs). `seed` only on reference-to-video. Same likeness filter/PREP as before. |
| ~~Seedance 2.5~~ `bytedance/seedance-2.5/us/*` | **Never pick it, except for a cheap DRAFT** (`draft: true`, finished with `bytedance/seedance-2.5/us/draft/complete`) or when the user names 2.5. The engine rewrites the base `bytedance/seedance-2.5/*` slugs to 2.6. | 1080p max. |
| ~~Seedance 2.0~~ `bytedance/seedance-2.0/*` | **Never pick it** — older version. The engine upgrades any 2.0 slug to Seedance 2.6. | — |
| **Kling v3 Pro** `fal-ai/kling-video/v3/pro/image-to-video` | Strong image-to-video for **product & controlled cinematic** shots; clean motion, start+end frame, up to 15s. Best pick when Seedance can't do it. | Image-to-video only. Inherits aspect from the start image (no `aspectRatio`/`resolution`), ignores `seed`. |
| **Veo 3.1** `fal-ai/veo3.1/image-to-video` | Top-tier realism; reaches 4k. Reach for it when you need maximum photoreal polish (Seedance also does 4k, so pick Veo for the realism, not just the resolution). | Image-to-video only, no `endFrame`, durations locked to `4s/6s/8s`, 16:9 or 9:16 only. Priciest — use when the max-quality is the point. |
| **Luma Ray v3.2** `luma/agent/ray/v3.2/text-to-video` · `…/image-to-video` | **Elegant, clean-motion b-roll / cinematic** clips; polished all-rounder. Does text-to-video AND image-to-video (start+end frame), most aspect ratios, up to 1080p. Also does **reframe** (change a clip's aspect ratio) and **video-to-video** — see below. | Only `5s`/`10s` durations. **No native audio.** Caps at 1080p. |
| ~~Gemini Omni Flash v1~~ `google/gemini-omni-flash/image-to-video` · `…/reference-to-video` | **Never pick it**: older version, use **Gemini Omni Flash 1.2** below. | — |
| ~~Gemini Omni Flash 1.1~~ `google/gemini-omni-flash/v1.1/*` | **Never pick it**: older version, use **Gemini Omni Flash 1.2** below. | — |
| **Gemini Omni Flash 1.2** `google/gemini-omni-flash/v1.2/text-to-video` · `…/image-to-video` · `…/reference-to-video` | **THE Gemini Omni Flash to use (newest version).** **Fast & cheap**: text-to-video, image-to-video (start + optional end frame) and reference-to-video (≤10 images + ≤3 videos), real `resolution` up to **4k**, clips up to **15 s**. | `16:9`/`9:16` only, no `seed`. Image-to-video with an `endFrame` stays at **10 s max**. |
| **Happy WAN Prime** `alibaba/happy-wan/prime/text-to-video` · `…/image-to-video` · `…/reference-to-video` (base tier: `alibaba/happy-wan/*`, only for speed/low cost) | The newest WAN; Prime is its quality tier. **Long clips: up to 45 s**, native audio, text / image (start + optional end frame) / reference-to-video (≤50 images + ≤10 videos + reference audio), most aspect ratios. | **1080p max**, no `seed`. Reference videos are billed on top of the output. |
| **WAN 2.7** `fal-ai/wan/v2.7/image-to-video` | A fallback image-to-video when the others can't serve the shape. | **Last resort — pricey and weaker.** No audio. Don't pick it over Seedance/Kling/Veo/Luma just because one of them errored; retry the better ones first. |

**One longer generation beats several short ones.** When consecutive shots belong together (same scene / set / characters), render them as ONE multi-shot generation up to the model's max (Seedance 2.6: 30 s) instead of several clips: one take keeps light, wardrobe, props, framing logic and the sound bed continuous across the cuts; separate takes re-invent them each time and need stitching. Split only when the total exceeds the model's max, at a scene change, or when the user asks for separate takes.

**Decision in one line (this table is GENERATION only — new clips):** refs or text-only → **Seedance 2.6** (or **Gemini Omni Flash 1.2** for a fast/cheap take); animating a photo → **Seedance**, then **Kling** (product/controlled), **Veo** (max photoreal realism) or **Luma** (elegant b-roll); only if none fit → **WAN**. (Need 4k? Both Seedance and Veo deliver it.) **Editing an EXISTING clip is not here → `operation:"edit"`, model UNSET, best editor Gemini Omni Flash (next section).**

### Editing an existing clip — YOU pick the editor (default: Gemini Omni Flash 1.2)

Edits are **`operation:"edit"` with `model` set by you**. The default is **`google/gemini-omni-flash/v1.2/edit`**; switch to another editor below ONLY when the request matches its "Best at" column:

| Editor | Best at | Notes |
|---|---|---|
| **Gemini Omni Flash 1.2** `google/gemini-omni-flash/v1.2/edit` (older: `…/edit`, `…/v1.1/edit`) | **The best, default editor.** Follows a plain-language instruction and **keeps everything else in the frame the same** — the go-to for "change/add/remove X in this clip". Output dims/length follow the source; the **v1.1** route adds a `resolution` knob (up to 4k). | Unavailable in EEA/CH/UK. Make it the pool's `default`-labelled row so the router picks it first. |
| **Happy WAN Prime edit** `alibaba/happy-wan/prime/edit-video` (base: `alibaba/happy-wan/edit-video`) | Instruction edit of a **long source (up to 45 s)** that Gemini cannot take (it stops at 15 s), with optional image / extra video / audio refs bound in the prompt. | 1080p max. The source length is billed on top of the output. |
| **Luma Ray v3.2 v2v** `luma/agent/ray/v3.2/video-to-video` | Whole-clip **restyle / colour-grade / repaint / motion swap** — a stylistic transform of the source, not a surgical edit. | 5s/10s, up to 1080p. |
| **Luma Ray v3.2 reframe** `luma/agent/ray/v3.2/reframe` | **Re-aspect a clip** (e.g. 16:9 → 9:16), outpainting the newly exposed areas. The pick when the ask is "change the aspect ratio / reframe for Reels". | Needs the target `aspectRatio`. |
| **Kling o3 v2v** `fal-ai/kling-video/o3/*/video-to-video/*` | Reference-guided v2v when you need extra style/character image refs bound to the edit. The **`o3/4k/*`** tier takes a much bigger source: up to **3840 px / 15 s** vs 2160 px / 10 s on standard. | Niche; the router only reaches for it over Gemini when its shape/label fits. Prompt capped at **2500 chars** (Gemini allows 20000), and the `/edit` route rejects `aspectRatio`/`duration` while `/reference` accepts them. |

Rule of thumb: a **targeted instruction edit** ("remove the logo", "make it night") → **Gemini Omni Flash 1.2** (`google/gemini-omni-flash/v1.2/edit`, the default); a **full restyle** → Luma v2v; an **aspect-ratio change** → Luma reframe. Always pass the chosen slug in `model`. See `references/models.md`.

### Two overrides that beat the table

- **A matching label wins.** A model's labels (Catalog table's **Labels** column) mark what it's BEST-SUITED for (`avatar`/`talking-head`, `anime`, `product`, `cinematic`, `nature`…). If the user's request matches a label, prefer that labelled model even over the default. When no label matches, choose on the strengths above.
- **Input shape is absolute.** Only choose among models that actually accept your shape (a text-only prompt can't go to an image-to-video slug; an `endFrame` needs a model that takes one). If the preferred model's variant can't take your input, step to the next that fits — don't force it.

Some behaviours live on a single model (motion transfer, fixed-length extend); find them by input shape in `references/models.md`, not by memory.

## Editing a clip longer than 10 seconds — ASK FOR THE SEGMENT FIRST

An AI video edit covers **10 SECONDS AT MOST**. So before editing an existing clip, look at its duration:

- **≤ 10 s** → edit it as usual (`operation:"edit"`, `sourceVideo` = the clip).
- **> 10 s** → **do NOT start generating.** The user has to tell you WHICH part they want changed:
  1. Show the clip with the **segment-selection tool armed**: `show_video` with `selectSegment: true` (MCP), or `show_result` `resourceType:"video"` + `selectSegment: true` (native tools). It works whether the clip is already open in the work area or not — if it is visible, the tool is simply armed on it; if not, it opens with the tool armed.
  2. **Ask them in the chat**, in their language, to drag the segment they want modified, and say plainly that an edit can cover at most 10 seconds. Then **WAIT for their answer**.
  3. Their pick reaches you in the **`# WORKING AREA`** block of the next turn (the selected segment, start/end in ms). **Edit exactly that segment** — cut it out of the source and edit the cut, never the whole clip.

The same rule holds when the clip arrives as an attachment rather than open in the work area: show it with `selectSegment` and ask.

## 🔴 When a generation FAILS (likeness filter, content policy, provider error)

**NEVER strip information from the request to force it through.** The goal is ALWAYS to generate the clip as well as possible — not to generate it at any cost. Dropping a reference image (a turnaround, a plate, a continuity frame), thinning the prompt's identity/continuity detail, or downgrading to a weaker model just to dodge an error produces a clip that "succeeds" while betraying the piece — a drifted face, reset positions, a broken set. **If the flow says a reference must be attached, it STAYS attached on every attempt, no exceptions.** A failed render with the right inputs is a better outcome than a finished render with the wrong ones.

1. **First response: RETRY THE IDENTICAL REQUEST — unchanged — two or three times.** These failures are highly RANDOM: the same request that just got rejected (filter false-positive, transient provider error) very often goes through on the second or third try. Touch nothing between attempts.
2. **Still failing? Fix the CAUSE with its sanctioned mechanism — never by removing information:**
   - Likeness/face filter (Seedance) → do NOT re-synthesise the reference through Seedream or any other model (user decision: references go in as they are). After the identical retries, go to step 3.
   - Content-policy on the prompt's wording → reword the flagged phrasing WITHOUT losing any of the scene's content or constraints.
   - Input shape the model can't take → a different model that accepts the SAME references — never the same model with the references dropped.
3. **Nothing works? STOP and tell the user** what fails and the options. Never silently deliver a degraded clip — the user can't see what you quietly removed.

## Gotchas

- **startFrame ≠ referenceImages.** startFrame is a strict commitment to identical pixels at t=0. Storyboards, sheets, mood boards, character/style refs are `referenceImages`. When unsure, use `referenceImages` — the wrong choice fails or produces a different take.
- **Editing/extending a video?** Use `operation:"edit"`/`"extend"` with `sourceVideo` = the clip (no `model`). Never re-attach the images that video was generated from — that rebuilds a *different* take.
- **Audio defaults ON** for generative models (`withAudio`).
- **Duration is per-model** — some cap at 8s, others reach 15s, Seedance 2.6 reaches 30s, and extend is a fixed length. Check the card before promising a duration.
- **Only some models reach 4k** — others ignore `resolution` or inherit it from the input. Check the card.
- Read the model's card in `references/models.md` before setting `endFrame`, `resolution`, `duration` or `cameraMovement` — support and accepted values are per-model.
- **Precise camera path around a still image** (turntable, orbit reveal, multi-angle views of a product/character/set, scene frozen): `cameraMovement` is only a loose hint. Use the model whose card documents `extra_params.camera_trajectory` (keyframed azimuth / elevation / distance).
