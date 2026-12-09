# Image models — per-model parameters (in `generate_image` tool terms)

Only models **enabled in the BRAXIL backend** are listed, and each table uses the **actual MCP tool parameters the agent can set** — NOT raw fal fields. If a param isn't a tool parameter, the agent can't set it, so it's not in the table (see "Not settable via the tool" per model).

`generate_image` parameters: `model` **(required),** `prompt`**,** `referenceImages`**,** `aspectRatio`**,** `resolution`**,** `width`**,** `height`**,** `quality`**,** `outputFormat`**,** `cameraAngles`**,** `n`**,** `seed` (+ `saveTo`, `summary`, `metadata`). `seed` is honoured only by models whose card lists it; the rest accept and ignore it. `width`+`height` (both together) request an **exact pixel canvas** instead of the semantic `resolution` label — honoured ONLY by models that accept explicit dimensions (the **Seedream family** and **Qwen-Image-Edit**); every other model ignores them and falls back to `aspectRatio`/`resolution`. Mind each model's **area cap** (a per-model total-pixel ceiling — e.g. Seedream v5 Pro/Lite edit top out at 2048×2048 ≈ 4.2 MP, so an exact canvas must stay within it; true 4K is not reachable on those edit endpoints). There is NO `maskImage`, `safetyTolerance`, `loras` on this tool.

Background-removal, outpaint and upscale are **separate tools**; you still pass their `model` (see the last section).

---

## Models you pick with the `model` param of `generate_image`

### GPT Image 2 — `openai/gpt-image-2`  *(text-to-image)*

- create from a prompt · no references.


| `generate_image` param | Req?     | Accepted values (this model)                                  | Notes                                                                             |
| ---------------------- | -------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| prompt                 | required | 2–32000 chars                                                 | English.                                                                          |
| aspectRatio            | optional | any `W:H` (converted to pixels)                               | edges multiple of 16, max edge 3840, ratio ≤3:1. Omit → `auto`.                   |
| resolution             | optional | `low·medium·high·ultra` → long edge 1280 / 1920 / 2560 / 3840 | default high. `ultra` = 4K long edge (3840); `high` = QHD (2560).                  |
| quality                | optional | `low·medium·high·auto`                                        | sampling effort (auto→high; `xhigh`/`max` also fold to high here). Read only by the GPT Image 2 / 2.5 families. |
| outputFormat           | optional | `png·jpeg·webp`                                               | default png.                                                                      |
| n                      | optional | 1–4                                                           | default 1.                                                                        |


- **Rejects**: referenceImages, cameraAngles.

### GPT Image 2.5 Flare: `openai/gpt-image-2.5/flare/text-to-image`  *(text-to-image)*

- GPT Image 2.5, OpenAI's everyday variant: fast, natural lighting, rich textures, complex layouts, transparent backgrounds · no references.

| `generate_image` param | Req?     | Accepted values (this model)                                  | Notes |
| ---------------------- | -------- | ------------------------------------------------------------- | ----- |
| prompt                 | required | 1–32000 chars                                                 | English. |
| aspectRatio            | optional | any `W:H` (converted to pixels)                               | edges multiple of 16, max edge 3840, ratio ≤3:1, total pixels 655,360–8,294,400. Omit → `auto`. |
| resolution             | optional | `low·medium·high·ultra` → long edge 1280 / 1920 / 2560 / 3840 | default high. Only applied together with `aspectRatio`. |
| quality                | optional | `low·medium·high·xhigh·max·auto`                              | sampling effort, NOT pixels. Omit → derived from `resolution` (ultra→high). `xhigh`/`max` add fine detail at much higher latency and token cost: use them only when the user wants top fidelity. |
| outputFormat           | optional | `png·jpeg·webp`                                               | default png. |
| n                      | optional | 1–10                                                          | default 1. |

- **Extra params** (via `extra_params`): `background` (`auto`·`transparent`·`opaque`, default `auto`; for a transparent cut-out use `png` or `webp`, JPEG has no alpha), `output_compression` (integer 0–100, only with `jpeg`/`webp`).
- **Limits (fal schema):** `prompt` **1–32000 chars**; `n` 1–10; pixel canvas as in the aspectRatio row.
- **Rejects**: referenceImages, cameraAngles. `seed` accepted but IGNORED (not in the schema).

### GPT Image 2.5 Sunburst: `openai/gpt-image-2.5/sunburst/text-to-image`  *(text-to-image)*

- GPT Image 2.5, precision variant: extra fidelity on intricate detail, in exchange for longer generation times · no references.

| `generate_image` param | Req?     | Accepted values (this model)                                  | Notes |
| ---------------------- | -------- | ------------------------------------------------------------- | ----- |
| prompt                 | required | 1–32000 chars                                                 | English. |
| aspectRatio            | optional | any `W:H` (converted to pixels)                               | edges multiple of 16, max edge 3840, ratio ≤3:1, total pixels 655,360–8,294,400. Omit → `auto`. |
| resolution             | optional | `low·medium·high·ultra` → long edge 1280 / 1920 / 2560 / 3840 | default high. Only applied together with `aspectRatio`. |
| quality                | optional | `low·medium·high·xhigh·max·auto`                              | sampling effort, NOT pixels. Omit → derived from `resolution` (ultra→high). `xhigh`/`max` add fine detail at much higher latency and token cost: use them only when the user wants top fidelity. |
| outputFormat           | optional | `png·jpeg·webp`                                               | default png. |
| n                      | optional | 1–10                                                          | default 1. |

- **Extra params** (via `extra_params`): `background` (`auto`·`transparent`·`opaque`, default `auto`; for a transparent cut-out use `png` or `webp`, JPEG has no alpha), `output_compression` (integer 0–100, only with `jpeg`/`webp`).
- **Limits (fal schema):** `prompt` **1–32000 chars**; `n` 1–10; pixel canvas as in the aspectRatio row.
- **Rejects**: referenceImages, cameraAngles. `seed` accepted but IGNORED (not in the schema).

### GPT Image 2.6 Flare: `openai/gpt-image-2.6/flare/text-to-image`  *(text-to-image)*

- GPT Image 2.6, OpenAI's everyday variant: fast, natural lighting, rich textures, complex layouts, transparent backgrounds · no references.

| `generate_image` param | Req?     | Accepted values (this model)                                  | Notes |
| ---------------------- | -------- | ------------------------------------------------------------- | ----- |
| prompt                 | required | 1–32000 chars                                                 | English. |
| aspectRatio            | optional | any `W:H` (converted to pixels)                               | edges multiple of 16, max edge 3840, ratio ≤3:1, total pixels 655,360–8,294,400. Omit → `auto`. |
| resolution             | optional | `low·medium·high·ultra` → long edge 1280 / 1920 / 2560 / 3840 | default high. Only applied together with `aspectRatio`. |
| quality                | optional | `low·medium·high·xhigh·max·auto`                              | sampling effort, NOT pixels. Omit → derived from `resolution` (ultra→high). `xhigh`/`max` add fine detail at much higher latency and token cost: use them only when the user wants top fidelity. |
| outputFormat           | optional | `png·jpeg·webp`                                               | default png. |
| n                      | optional | 1–10                                                          | default 1. |

- **Extra params** (via `extra_params`): `reasoning_effort` (`low`·`medium`·`high`, default `high`; how much the model plans before rendering, independent of `quality`: helps dense text and complex layouts, adds latency), `background` (`auto`·`transparent`·`opaque`, default `auto`; for a transparent cut-out use `png` or `webp`, JPEG has no alpha), `output_compression` (integer 0–100, only with `jpeg`/`webp`), `output_format: "gif"` for an animation (+ `frame_count` 2–16, default 9, and `frame_duration_ms` 20–2000, default 200; all frames share the pixel budget, so lower the size or frame count if it fails), `output_format: "svg"` for a vector (+ `svg_model`, `n` must be 1).
- **Limits (fal schema):** `prompt` **1–32000 chars**; `n` 1–10; pixel canvas as in the aspectRatio row.
- **Rejects**: referenceImages, cameraAngles. `seed` accepted but IGNORED (not in the schema).

### GPT Image 2.6 Sunburst: `openai/gpt-image-2.6/sunburst/text-to-image`  *(text-to-image)*

- GPT Image 2.6, precision variant: extra fidelity on intricate detail, in exchange for longer generation times · no references.

| `generate_image` param | Req?     | Accepted values (this model)                                  | Notes |
| ---------------------- | -------- | ------------------------------------------------------------- | ----- |
| prompt                 | required | 1–32000 chars                                                 | English. |
| aspectRatio            | optional | any `W:H` (converted to pixels)                               | edges multiple of 16, max edge 3840, ratio ≤3:1, total pixels 655,360–8,294,400. Omit → `auto`. |
| resolution             | optional | `low·medium·high·ultra` → long edge 1280 / 1920 / 2560 / 3840 | default high. Only applied together with `aspectRatio`. |
| quality                | optional | `low·medium·high·xhigh·max·auto`                              | sampling effort, NOT pixels. Omit → derived from `resolution` (ultra→high). `xhigh`/`max` add fine detail at much higher latency and token cost: use them only when the user wants top fidelity. |
| outputFormat           | optional | `png·jpeg·webp`                                               | default png. |
| n                      | optional | 1–10                                                          | default 1. |

- **Extra params** (via `extra_params`): `reasoning_effort` (`low`·`medium`·`high`, default `high`; how much the model plans before rendering, independent of `quality`: helps dense text and complex layouts, adds latency), `background` (`auto`·`transparent`·`opaque`, default `auto`; for a transparent cut-out use `png` or `webp`, JPEG has no alpha), `output_compression` (integer 0–100, only with `jpeg`/`webp`), `output_format: "gif"` for an animation (+ `frame_count` 2–16, default 9, and `frame_duration_ms` 20–2000, default 200; all frames share the pixel budget, so lower the size or frame count if it fails), `output_format: "svg"` for a vector (+ `svg_model`, `n` must be 1).
- **Limits (fal schema):** `prompt` **1–32000 chars**; `n` 1–10; pixel canvas as in the aspectRatio row.
- **Rejects**: referenceImages, cameraAngles. `seed` accepted but IGNORED (not in the schema).

### Nano Banana 2 — `fal-ai/nano-banana-2`  *(text-to-image)*

- Google Nano-Banana 2 · no references.


| `generate_image` param | Req?     | Accepted values                                                   | Notes                                   |
| ---------------------- | -------- | ----------------------------------------------------------------- | --------------------------------------- |
| prompt                 | required | string                                                            | English.                                |
| aspectRatio            | optional | `auto·21:9·16:9·3:2·4:3·5:4·1:1·4:5·3:4·2:3·9:16·4:1·1:4·8:1·1:8` | clamped to closest.                     |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K                          | default 1K. Set `high`/`ultra` for ≥2K. |
| outputFormat           | optional | `png·jpeg·webp`                                                   | default png.                            |
| n                      | optional | 1–4                                                               |                                         |


- **Limits (fal schema):** `prompt` **3–50000 chars**; `n` 1–4.
- **Rejects**: referenceImages, cameraAngles, quality. `safetyTolerance` is not a tool param. `**seed` — honoured** (reproducibility: same seed + prompt ⇒ same image).

### Nano Banana Pro — `fal-ai/nano-banana-pro`  *(text-to-image)*

- higher-fidelity Nano-Banana · no references.


| `generate_image` param | Req?     | Accepted values                                   | Notes                                             |
| ---------------------- | -------- | ------------------------------------------------- | ------------------------------------------------- |
| prompt                 | required | string                                            | English.                                          |
| aspectRatio            | optional | `auto·21:9·16:9·3:2·4:3·5:4·1:1·4:5·3:4·2:3·9:16` | narrower than nano-banana-2 (no 4:1/1:4/8:1/1:8). |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K          | default 1K.                                       |
| outputFormat           | optional | `png·jpeg·webp`                                   | default png.                                      |
| n                      | optional | 1–4                                               |                                                   |


- **Limits (fal schema):** `prompt` **3–50000 chars**; `n` 1–4.
- **Rejects**: referenceImages, cameraAngles, quality. `**seed` — honoured** (reproducibility).

### Nano Banana 3: `google/nano-banana-3`  *(text-to-image; NEWEST Nano Banana)*

- Google Nano Banana 3 · text-to-image, reasons before drawing (sent at its highest thinking level) · no references. Up to **8K** (by pixel area: 8K at 16:9 = 10880×6120). Billed by tokens: the resolution drives the cost. QUALITY RANKING: text-to-image below GPT Image 2.6 Sunburst; the pick when the user asks for Nano Banana or needs 8K.

| `generate_image` param | Req?     | Accepted values                                                   | Notes |
| ---------------------- | -------- | ----------------------------------------------------------------- | ----- |
| prompt                 | required | string                                                            | English. |
| aspectRatio            | optional | `auto·21:9·16:9·3:2·4:3·5:4·1:1·4:5·3:4·2:3·9:16·4:1·1:4·8:1·1:8` | `auto` lets the model decide from the prompt. |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K · `8k`→8K                | default 1K. An 8K png is ~100 MB: use `jpeg` at 8K unless lossless is needed. |
| outputFormat           | optional | `png·jpeg·webp`                                                   | default png. |
| n                      | optional | 1–4                                                               | |
| seed                   | optional | integer                                                           | honoured. |

- **Extra params** (via `extra_params`): `background` (`auto`·`transparent`·`opaque`; `transparent` needs `png` and gives a true RGBA cut-out), `enable_web_search` / `enable_image_search` (bool, grounding on current info or real images), `system_prompt` (string).
- **Rejects**: referenceImages (use the Edit endpoint), cameraAngles, quality, width+height.

### Seedream 5 Lite — `fal-ai/bytedance/seedream/v5/lite/text-to-image`  *(text-to-image)*

- cheap/fast Seedream 5 Lite · no references.


| `generate_image` param | Req?     | Accepted values                                                      | Notes         |
| ---------------------- | -------- | -------------------------------------------------------------------- | ------------- |
| prompt                 | required | string                                                               | English.      |
| aspectRatio            | optional | any `W:H` (→ pixel size)                                             | default 1:1.  |
| resolution             | optional | `low`→768 · `medium`→1024 · `high`→1536 · `ultra`→2048 (max side px) | default high. |
| n                      | optional | 1–6                                                                  | up to 6.      |


- **Rejects**: referenceImages, cameraAngles, quality, outputFormat (provider returns PNG). `seed` accepted but IGNORED by this model.

### Seedream 5 Pro — `bytedance/seedream/v5/pro/text-to-image`  *(text-to-image)*

- higher-fidelity Seedream 5 Pro · no references (slug has NO `fal-ai/` prefix).


| `generate_image` param | Req?     | Accepted values                                                      | Notes            |
| ---------------------- | -------- | -------------------------------------------------------------------- | ---------------- |
| prompt                 | required | string                                                               | English.         |
| aspectRatio            | optional | any `W:H` (→ pixel size, per-side ≤14142)                           | omit → model ~2K. |
| resolution             | optional | `low`→768 · `medium`→1024 · `high`→1536 · `ultra`→2048 (max side px) | default high.    |
| n                      | optional | 1–6                                                                  | up to 6.         |


- **Rejects**: referenceImages, cameraAngles, quality, outputFormat (forced png). `seed` is NOT a field on this model.

### Krea 2 Turbo — `fal-ai/krea-2/turbo`  *(text-to-image)*

- Krea 2 Turbo · no references.


| `generate_image` param | Req?     | Accepted values                                                      | Notes                                                                                      |
| ---------------------- | -------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| prompt                 | required | 1–5000 chars                                                         | English.                                                                                   |
| aspectRatio            | optional | any `W:H` (→ pixel size)                                             | default 1:1.                                                                               |
| resolution             | optional | `low`→768 · `medium`→1024 · `high`→1536 · `ultra`→2048 (max side px) | default high, ≤2048/side.                                                                  |
| outputFormat           | optional | `png·jpeg` (no webp; webp→png)                                       | default png.                                                                               |
| n                      | optional | 1–4                                                                  |                                                                                            |
| seed                   | optional | integer                                                              | reproducibility — same seed + prompt ⇒ same image (honoured, like the Nano-Banana models). |


- **Rejects**: referenceImages, cameraAngles, quality.

### MAI Image 2.5 Pro — `microsoft/mai-image-2.5-pro`  *(text-to-image)*

- Microsoft MAI · create from a prompt · no references.


| `generate_image` param | Req?     | Accepted values                              | Notes                                              |
| ---------------------- | -------- | -------------------------------------------- | -------------------------------------------------- |
| prompt                 | required | string                                       | English.                                           |
| aspectRatio            | optional | `auto·1:1·4:3·3:4·16:9·9:16·3:2·2:3`         | fixed enum, clamped to closest. Omit → `auto` (the model decides from the prompt). |
| outputFormat           | optional | `jpeg·png·webp`                              | default png.                                       |
| n                      | optional | default 1                                    | the schema publishes no max.                       |


- **Limits (fal schema):** `prompt` **3–5000 chars**; `n` 1–4.
- **Rejects / ignored**: referenceImages (use the /edit slug), `seed` (accepted, ignored — no reproducibility), `resolution` / `width`+`height` / `quality` (NO size knobs at all: the model sizes output from the aspect ratio alone — for an exact pixel size follow the "Exact pixel size requested" rule with aspectRatio only, then downscale locally), cameraAngles.

### GPT Image 2 — Edit — `openai/gpt-image-2/edit`  *(image-to-image)*

- edit reference images · **needs** `referenceImages`.


| `generate_image` param | Req?     | Accepted values                                         | Notes                          |
| ---------------------- | -------- | ------------------------------------------------------- | ------------------------------ |
| prompt                 | required | 2–32000 chars                                           | edit instructions.             |
| referenceImages        | required | 1–16 images (each ≤25 MB)                               |                                |
| aspectRatio            | optional | any `W:H` (→ pixels); omit → inferred from ref[0]       | same pixel limits as generate. |
| resolution             | optional | `low/medium/high/ultra` → 1280/1920/2560/3840 long edge |                                |
| quality                | optional | `low·medium·high·auto`                                  | GPT Image 2 / 2.5 only; `xhigh`/`max` fold to high here. |
| outputFormat           | optional | `png·jpeg·webp`                                         |                                |
| n                      | optional | 1–4                                                     |                                |


- *Not settable via the tool:* `maskImage` (masked inpaint is NOT exposed by `generate_image`). `seed` accepted but IGNORED.

### GPT Image 2.5 Flare Edit: `openai/gpt-image-2.5/flare/edit`  *(image-to-image)*

- GPT Image 2.5 edit, everyday variant: changes only what's asked (subject, composition and background kept); reference subjects stay recognizable across styles and successive edits · **needs** `referenceImages`.

| `generate_image` param | Req?     | Accepted values                                         | Notes |
| ---------------------- | -------- | ------------------------------------------------------- | ----- |
| prompt                 | required | 1–32000 chars                                           | edit instructions. |
| referenceImages        | required | 1–16 images (each ≤25 MB)                               | |
| aspectRatio            | optional | any `W:H` (→ pixels); omit → inferred from the input images | same pixel limits as the text-to-image slug. |
| resolution             | optional | `low/medium/high/ultra` → 1280/1920/2560/3840 long edge | only applied together with `aspectRatio`; set both when the reference is small. |
| quality                | optional | `low·medium·high·xhigh·max·auto`                        | sampling effort, NOT pixels. `xhigh`/`max` = more detail, much slower and costlier. |
| outputFormat           | optional | `png·jpeg·webp`                                         | default png. |
| n                      | optional | 1–10                                                    | default 1. |

- **Extra params** (via `extra_params`): `background` (`auto`·`transparent`·`opaque`), `output_compression` (integer 0–100, only with `jpeg`/`webp`).
- **Limits (fal schema):** `prompt` **1–32000 chars**; `referenceImages` **≤16**; `n` 1–10.
- *Not settable via the tool:* `maskImage` (masked inpaint is NOT exposed by `generate_image`). `seed` accepted but IGNORED.

### GPT Image 2.5 Sunburst Edit: `openai/gpt-image-2.5/sunburst/edit`  *(image-to-image)*

- GPT Image 2.5 edit, precision variant: tightest control, edits scoped exactly to the instruction, subject and composition preserved across many revision rounds · **needs** `referenceImages`.

| `generate_image` param | Req?     | Accepted values                                         | Notes |
| ---------------------- | -------- | ------------------------------------------------------- | ----- |
| prompt                 | required | 1–32000 chars                                           | edit instructions. |
| referenceImages        | required | 1–16 images (each ≤25 MB)                               | |
| aspectRatio            | optional | any `W:H` (→ pixels); omit → inferred from the input images | same pixel limits as the text-to-image slug. |
| resolution             | optional | `low/medium/high/ultra` → 1280/1920/2560/3840 long edge | only applied together with `aspectRatio`; set both when the reference is small. |
| quality                | optional | `low·medium·high·xhigh·max·auto`                        | sampling effort, NOT pixels. `xhigh`/`max` = more detail, much slower and costlier. |
| outputFormat           | optional | `png·jpeg·webp`                                         | default png. |
| n                      | optional | 1–10                                                    | default 1. |

- **Extra params** (via `extra_params`): `background` (`auto`·`transparent`·`opaque`), `output_compression` (integer 0–100, only with `jpeg`/`webp`).
- **Limits (fal schema):** `prompt` **1–32000 chars**; `referenceImages` **≤16**; `n` 1–10.
- *Not settable via the tool:* `maskImage` (masked inpaint is NOT exposed by `generate_image`). `seed` accepted but IGNORED.

### GPT Image 2.6 Flare Edit: `openai/gpt-image-2.6/flare/edit`  *(image-to-image)*

- GPT Image 2.6 edit, everyday variant: changes only what's asked (subject, composition and background kept); reference subjects stay recognizable across styles and successive edits · **needs** `referenceImages`.

| `generate_image` param | Req?     | Accepted values                                         | Notes |
| ---------------------- | -------- | ------------------------------------------------------- | ----- |
| prompt                 | required | 1–32000 chars                                           | edit instructions. |
| referenceImages        | required | 1–16 images (each ≤25 MB)                               | |
| aspectRatio            | optional | any `W:H` (→ pixels); omit → inferred from the input images | same pixel limits as the text-to-image slug. |
| resolution             | optional | `low/medium/high/ultra` → 1280/1920/2560/3840 long edge | only applied together with `aspectRatio`; set both when the reference is small. |
| quality                | optional | `low·medium·high·xhigh·max·auto`                        | sampling effort, NOT pixels. `xhigh`/`max` = more detail, much slower and costlier. |
| outputFormat           | optional | `png·jpeg·webp`                                         | default png. |
| n                      | optional | 1–10                                                    | default 1. |

- **Extra params** (via `extra_params`): `reasoning_effort` (`low`·`medium`·`high`, default `high`), `background` (`auto`·`transparent`·`opaque`), `output_compression` (integer 0–100, only with `jpeg`/`webp`), `output_format: "gif"` for an animation (+ `frame_count` 2–16, `frame_duration_ms` 20–2000), `markup_image_url` (URL of a transparent PNG with only annotations, circles/arrows/notes, guiding the edit of the FIRST reference; same dimensions as that image).
- **Limits (fal schema):** `prompt` **1–32000 chars**; `referenceImages` **≤16**; `n` 1–10.
- *Not settable via the tool:* `maskImage` (masked inpaint is NOT exposed by `generate_image`). `seed` accepted but IGNORED.

### GPT Image 2.6 Sunburst Edit: `openai/gpt-image-2.6/sunburst/edit`  *(image-to-image)*

- GPT Image 2.6 edit, precision variant: tightest control, edits scoped exactly to the instruction, subject and composition preserved across many revision rounds · **needs** `referenceImages`.

| `generate_image` param | Req?     | Accepted values                                         | Notes |
| ---------------------- | -------- | ------------------------------------------------------- | ----- |
| prompt                 | required | 1–32000 chars                                           | edit instructions. |
| referenceImages        | required | 1–16 images (each ≤25 MB)                               | |
| aspectRatio            | optional | any `W:H` (→ pixels); omit → inferred from the input images | same pixel limits as the text-to-image slug. |
| resolution             | optional | `low/medium/high/ultra` → 1280/1920/2560/3840 long edge | only applied together with `aspectRatio`; set both when the reference is small. |
| quality                | optional | `low·medium·high·xhigh·max·auto`                        | sampling effort, NOT pixels. `xhigh`/`max` = more detail, much slower and costlier. |
| outputFormat           | optional | `png·jpeg·webp`                                         | default png. |
| n                      | optional | 1–10                                                    | default 1. |

- **Extra params** (via `extra_params`): `reasoning_effort` (`low`·`medium`·`high`, default `high`), `background` (`auto`·`transparent`·`opaque`), `output_compression` (integer 0–100, only with `jpeg`/`webp`), `output_format: "gif"` for an animation (+ `frame_count` 2–16, `frame_duration_ms` 20–2000), `markup_image_url` (URL of a transparent PNG with only annotations, circles/arrows/notes, guiding the edit of the FIRST reference; same dimensions as that image).
- **Limits (fal schema):** `prompt` **1–32000 chars**; `referenceImages` **≤16**; `n` 1–10.
- *Not settable via the tool:* `maskImage` (masked inpaint is NOT exposed by `generate_image`). `seed` accepted but IGNORED.

### ~~Nano Banana 2 — Edit~~ — `fal-ai/nano-banana-2/edit`  *(image-to-image; OLDER version: use Nano Banana 3 Edit unless the user names this one)*

- edit · **needs** `referenceImages`.


| `generate_image` param | Req?     | Accepted values                                                   | Notes              |
| ---------------------- | -------- | ----------------------------------------------------------------- | ------------------ |
| prompt                 | required | string                                                            | edit instructions. |
| referenceImages        | required | 1–14 images                                                       |                    |
| aspectRatio            | optional | `auto·21:9·16:9·3:2·4:3·5:4·1:1·4:5·3:4·2:3·9:16·4:1·1:4·8:1·1:8` |                    |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K                          |                    |
| outputFormat           | optional | `png·jpeg·webp`                                                   |                    |
| n                      | optional | 1–4                                                               |                    |


- **Limits (fal schema):** `prompt` **3–50000 chars**; `n` 1–4.
- **Rejects**: cameraAngles, quality. `safetyTolerance` is not a tool param. `**seed` — honoured** (reproducibility).

### Nano Banana 3 Edit: `google/nano-banana-3/edit`  *(image-to-image; QUALITY RANKING: edit #1, THE DEFAULT EDIT MODEL)*

- Google Nano Banana 3 · edit and multi-reference composition, reasons before drawing (sent at its highest thinking level) · **needs** `referenceImages`. Up to **8K**. Billed by tokens: the resolution drives the cost.

| `generate_image` param | Req?     | Accepted values                                                   | Notes |
| ---------------------- | -------- | ----------------------------------------------------------------- | ----- |
| prompt                 | required | string                                                            | the edit instruction, English. Refer to the references by alias / order. |
| referenceImages        | required | 1–14 images                                                       | the FIRST one is the base image. |
| aspectRatio            | optional | `auto·21:9·16:9·3:2·4:3·5:4·1:1·4:5·3:4·2:3·9:16·4:1·1:4·8:1·1:8` | default `auto` = match the input. Another value reframes. |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K · `8k`→8K                | edits keep the master's size by themselves (see the SKILL's edit mode); set it only to change the resolution. |
| outputFormat           | optional | `png·jpeg·webp`                                                   | default png. |
| n                      | optional | 1–4                                                               | |
| seed                   | optional | integer                                                           | honoured. |

- **Extra params** (via `extra_params`): `background` (`auto`·`transparent`·`opaque`; `transparent` needs `png`), `enable_web_search` / `enable_image_search` (bool), `system_prompt` (string), `pdf_url` (a PDF as extra context, http(s) URL, max 15 MB).
- **Masked edit:** the endpoint takes a binary mask (white = editable, black = kept) but `maskImage` is not a `generate_image` param.
- **Rejects**: cameraAngles, quality, width+height.

### ~~Nano Banana 2.1 Edit~~: `google/nano-banana-2.1/edit`  *(image-to-image; OLDER version: use Nano Banana 3 Edit unless the user names this one)*

- Google Nano Banana 2.1 · edit and multi-reference composition, the model reasons before drawing (sent at its highest thinking level) · **needs** `referenceImages`. Up to 4K. Billed by tokens: the resolution drives the cost.


| `generate_image` param | Req?     | Accepted values                                                   | Notes |
| ---------------------- | -------- | ----------------------------------------------------------------- | ----- |
| prompt                 | required | string                                                            | the edit instruction, English. |
| referenceImages        | required | 1–14 images                                                       | |
| aspectRatio            | optional | `auto·21:9·16:9·3:2·4:3·5:4·1:1·4:5·3:4·2:3·9:16·4:1·1:4·8:1·1:8` | default `auto` = match the input; supports extreme ratios (4:1, 8:1…). |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K                          | |
| outputFormat           | optional | `png·jpeg·webp`                                                   | default png. |
| n                      | optional | 1–4                                                               | |
| seed                   | optional | integer                                                           | honoured (reproducibility). |


- **Rejects**: cameraAngles, quality, width+height, maskImage. Web search, a system prompt and video / PDF context exist on fal but are not tool params.

### Nano Banana Pro — Edit — `fal-ai/nano-banana-pro/edit`  *(image-to-image; NOT for upscaling: see the SKILL's "More pixels / 4K" rule)*

- edit · **needs** `referenceImages`.


| `generate_image` param | Req?     | Accepted values                                   | Notes              |
| ---------------------- | -------- | ------------------------------------------------- | ------------------ |
| prompt                 | required | string                                            | edit instructions. |
| referenceImages        | required | 1–14 images                                       |                    |
| aspectRatio            | optional | `auto·21:9·16:9·3:2·4:3·5:4·1:1·4:5·3:4·2:3·9:16` |                    |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K          |                    |
| outputFormat           | optional | `png·jpeg·webp`                                   |                    |
| n                      | optional | 1–4                                               |                    |


- **Limits (fal schema):** `prompt` **3–50000 chars**; `referenceImages` 1–14; `n` 1–4.
- **Rejects**: cameraAngles, quality. `**seed` — honoured** (reproducibility).

### Seedream 5 Lite — Edit — `fal-ai/bytedance/seedream/v5/lite/edit`  *(image-to-image)*

- edit · **needs** `referenceImages`.


| `generate_image` param | Req?     | Accepted values                                        | Notes              |
| ---------------------- | -------- | ------------------------------------------------------ | ------------------ |
| prompt                 | required | string                                                 | edit instructions. |
| referenceImages        | required | 1–10 images                                            |                    |
| aspectRatio            | optional | any `W:H` (→ pixel size)                               |                    |
| resolution             | optional | `low`→768 · `medium`→1024 · `high`→1536 · `ultra`→2048 |                    |
| n                      | optional | 1–6                                                    |                    |


- **Rejects**: cameraAngles, quality, outputFormat. `seed` accepted but IGNORED by this model.

### Seedream 5 Pro — Edit — `bytedance/seedream/v5/pro/edit`  *(image-to-image)*

- edit · **needs** `referenceImages`. The higher-fidelity Pro sibling of the Lite edit above (slug has NO `fal-ai/` prefix).


| `generate_image` param | Req?     | Accepted values                                        | Notes              |
| ---------------------- | -------- | ------------------------------------------------------ | ------------------ |
| prompt                 | required | string                                                 | edit instructions. |
| referenceImages        | required | 1–10 images (if >10, only the LAST 10 are used)        |                    |
| aspectRatio            | optional | any `W:H` (→ pixel size, per-side ≤14142)             | omit → model keeps ~2K. |
| resolution             | optional | `low`→768 · `medium`→1024 · `high`→1536 · `ultra`→2048 |                    |
| width + height         | optional | exact px canvas; cap is **total AREA ≤ 4.2 MP** (= 2048²), aspect 1:16–16:1 | both together. The limit is area, NOT per-side: one side MAY exceed 2048 if the other shrinks (`4096×1024` ✓, `2896×1448` ✓, even `8192×512` ✓). **True 4K does NOT fit** (`3840×2160`≈8.3 MP doubles the cap) — for 4K, edit here then upscale, or use a 4K text-to-image model. min area 1024². |
| n                      | optional | 1–6                                                    |                    |


- **Rejects**: cameraAngles, quality, outputFormat (forced png). `seed` is NOT a field on this model.

### MAI Image 2.5 Pro — Edit — `microsoft/mai-image-2.5-pro/edit`  *(image-to-image)*

- Microsoft MAI · instruction edit of ONE image · **needs** `referenceImages` **(exactly 1)**.


| `generate_image` param | Req?     | Accepted values                              | Notes                                              |
| ---------------------- | -------- | -------------------------------------------- | -------------------------------------------------- |
| prompt                 | required | string                                       | the edit instruction, English.                     |
| referenceImages        | required | exactly 1 image                              | SINGLE-reference model — it cannot compose from several refs (logo+mug etc. → use a multi-ref editor like Seedream/Nano-Banana edit). |
| aspectRatio            | optional | `auto·1:1·4:3·3:4·16:9·9:16·3:2·2:3`         | default `auto` = match the input. Setting another value REFRAMES the output. |
| outputFormat           | optional | `jpeg·png·webp`                              | default png.                                       |
| n                      | optional | default 1                                    | the schema publishes no max.                       |


- **Limits (fal schema):** `prompt` **3–5000 chars**; `referenceImages` exactly 1; `n` 1–4.
- **Rejects / ignored**: `seed` (no reproducibility), `resolution` / `width`+`height` / `quality` (no size knobs — output size follows the input/aspect), cameraAngles, maskImage.

### FLUX 3 Edit — `blackforestlabs/flux-3/edit-image`  *(image-to-image; QUALITY RANKING: edit #3, below Nano Banana 3 Edit and GPT Image 2.6 Sunburst Edit)*

- Black Forest Labs FLUX 3 · precise local edits that leave the rest of the image alone, and composition of up to **10 references** into one image · **needs** `referenceImages` (1–10). Native 2K and 4K. $0.048 per 1 MP image (1K); price grows with the resolution.


| `generate_image` param | Req?     | Accepted values                                                        | Notes |
| ---------------------- | -------- | ---------------------------------------------------------------------- | ----- |
| prompt                 | required | string                                                                 | the edit instruction, English. Refer to the references as "image 1" … "image 10", in `referenceImages` order. |
| referenceImages        | required | 1–10 images, each ≥ 256 px per side                                    | larger ones are downscaled by fal to ≤ 4 MP. The FIRST one sets the aspect ratio when `aspectRatio` is omitted. |
| aspectRatio            | optional | `auto·21:9·2:1·16:9·3:2·7:5·4:3·5:4·1:1·4:5·3:4·5:7·2:3·9:16·1:2`      | default `auto` = the first reference. Another value REFRAMES the output. |
| resolution             | optional | `low`/`medium`→1K · `high`→2K · `ultra`→4K                              | 4K can take several minutes. |
| outputFormat           | optional | `png·jpeg`                                                             | default png (lossless). |


- **Rejects / ignored**: `seed`, `n` (one image per call: use `batch` for several), `width`+`height`, `quality`, `maskImage`, `cameraAngles`.

### Qwen Image Edit 2511 — Multiple Angles — `fal-ai/qwen-image-edit-2511-multiple-angles`  *(camera re-angle)*

- re-render a subject from a new camera angle · **needs** `referenceImages` **(exactly 1) +** `cameraAngles`.


| `generate_image` param | Req?     | Accepted values                                              | Notes                                                                                                                        |
| ---------------------- | -------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| prompt                 | required | string                                                       | **contextual only** — the sliders drive it, not the prose.                                                                   |
| referenceImages        | required | exactly 1 image                                              |                                                                                                                              |
| cameraAngles           | required | `{ horizontal 0–360, vertical −30–90, zoom 0–10 }` (≥1 axis) | 0=front/90=right/180=back/270=left; −30=low-angle/90=bird's-eye; 0=wide/10=close-up. **Only this model reads cameraAngles.** |
| n                      | optional | 1–4                                                          |                                                                                                                              |


- **Rejects / forced**: aspectRatio, resolution, outputFormat (hardcoded png), quality. Throws if no camera axis is set.

### Ideogram Object Removal — `fal-ai/ideogram/object-removal`  *(masked object removal)*

- erase an object from a photo and re-synthesise the hole from context · **needs** `referenceImages` **(exactly 2: [source, mask])**.


| `generate_image` param | Req?     | Accepted values                        | Notes                                                                                                                                     |
| ---------------------- | -------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| referenceImages        | required | exactly 2: `[source, mask]`            | **refs[0] = the photo** (≤10 MB). **refs[1] = a black-and-white MASK at the SAME dimensions: WHITE = remove, BLACK = keep.** Use aliases (`source`, `mask`). |


- **Rejects / ignored**: prompt (the model takes none — removal is mask-driven), aspectRatio, resolution, n (always 1 output), seed, outputFormat, width/height, quality.
- **Where does the mask come from?** The agent BUILDS it with any edit model first — e.g. GPT Image 2 Edit with the source as reference and a prompt like *"Output a black-and-white mask of this image at the exact same dimensions: the `<object>` as a solid WHITE silhouette, everything else solid BLACK. No gray, no anti-aliasing halo, no other content."* — then passes `[source, that mask]` here. Make the white region slightly GENEROUS (cover shadows/reflections of the object) for clean removal.
- Prefer this over a prompted edit ("remove the X") when the edit model keeps regenerating the whole image or drifting the scene: this endpoint touches ONLY the white region and leaves every other pixel byte-identical.

### Nano Banana 3 SVG Layering: `google/nano-banana-3/svg-layering`  *(text-to-SVG: editable vector graphic)*

- Generates a **self-contained, editable, layered SVG** (logos, icons, flat illustrations, infographic pieces, UI graphics) plus a flattened PNG preview. Use it when the user wants a VECTOR / SVG / an editable logo or graphic; not for photos. `images[]` comes back as `[the .svg, the .png preview]`: deliver the `.svg`.

| `generate_image` param | Req?     | Accepted values                                                   | Notes |
| ---------------------- | -------- | ----------------------------------------------------------------- | ----- |
| prompt                 | required | string                                                            | the graphic to draw, English (literal text on it in quotes, verbatim). |
| referenceImages        | optional | 0–14 images                                                       | style / content guides (e.g. a sketch of the logo). |
| aspectRatio            | optional | `auto·21:9·16:9·3:2·4:3·5:4·1:1·4:5·3:4·2:3·9:16·4:1·1:4·8:1·1:8` | |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K · `8k`→8K                | size of the PNG preview only (the SVG is resolution-free). |
| seed                   | optional | integer                                                           | honoured. |

- **Extra params**: `system_prompt` (string).
- **Rejects**: n (one SVG per call), outputFormat, cameraAngles, quality, width+height.

### Nano Banana 3 Video to Image: `google/nano-banana-3/video-to-image`  *(image from a VIDEO as context)*

- Makes an image using a **video** as multimodal context: a still that summarises the clip, a poster or thumbnail of it, a clean frame of a moment that is blurry in the footage, a character / object / place pulled from the video into a new picture. Not a frame grab (for an exact frame use `extract_frame`).

| `generate_image` param | Req?     | Accepted values                                                   | Notes |
| ---------------------- | -------- | ----------------------------------------------------------------- | ----- |
| prompt                 | required | string                                                            | what image to make from the video, English. |
| extra_params.video_url | required | local video path, http(s) URL or YouTube URL                      | **max 15 MB** (a local file over it is refused: trim / re-encode first). A local path is sent inline by the tool. |
| referenceImages        | optional | 0–14 images                                                       | combined with the video context. |
| aspectRatio            | optional | `auto·21:9·16:9·3:2·4:3·5:4·1:1·4:5·3:4·2:3·9:16·4:1·1:4·8:1·1:8` | |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K · `8k`→8K                | default 1K. |
| outputFormat           | optional | `png·jpeg·webp`                                                   | |
| n                      | optional | 1–4                                                               | |
| seed                   | optional | integer                                                           | honoured. |

- **Extra params**: `video_url` (required, above), `enable_web_search` (bool), `system_prompt` (string).
- **Rejects**: cameraAngles, quality, width+height.

### Nano Banana 3 Dense Perception: `google/nano-banana-3/dense-perception`  *(analysis map: depth / normals / instance masks)*

- Turns a photo into a **lossless PNG perception map aligned 1:1 with it**: `metric_depth` (rainbow gradient, near → far in metres), `surface_normals` (camera-space RGB normal map) or `instance_segmentation` (each instance a flat colour). For 3D, relighting, compositing guides and masks; it does not make a picture to show.

| `generate_image` param | Req?     | Accepted values                                                   | Notes |
| ---------------------- | -------- | ----------------------------------------------------------------- | ----- |
| referenceImages        | required | exactly 1 image                                                   | the photo to analyse. |
| extra_params.task      | required | `instance_segmentation·metric_depth·surface_normals`              | the map to make. |
| extra_params.target    | optional | string                                                            | object category for `instance_segmentation` (`car`, `person`…). |
| prompt                 | optional | string                                                            | steering for ambiguous geometry ("treat the glass as opaque", "ignore the paper creases"). |
| aspectRatio            | optional | as Nano Banana 3                                                  | default `auto` (keep it: the map must align with the photo). |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K · `8k`→8K                | default 2K. |
| seed                   | optional | integer                                                           | |

- **Rejects**: n, outputFormat (always lossless PNG), cameraAngles, quality.

### Nano Banana 3 Layer Decomposition: `google/nano-banana-3/layer-decomposition`  *(split an image into layers)*

- Splits a picture into **3–6 full-canvas, registered PNG layers**: layer 0 = the clean background (what was behind the elements, inpainted), layers 1..N = each foreground element on transparency. For animating parts of a still (parallax, a character over a background), moving or swapping an element, or handing layers to a designer. Raster layers, not vectors (for vectors: SVG Layering). `images[]` comes back in z-order, background first: look at them before compositing (the inpainted background can contain invented content).

| `generate_image` param | Req?     | Accepted values                                                   | Notes |
| ---------------------- | -------- | ----------------------------------------------------------------- | ----- |
| referenceImages        | required | exactly 1 image                                                   | |
| n                      | optional | 3–6                                                               | number of layers (default 4) when `extra_params.layers` is not given. |
| extra_params.layers    | optional | 3–6 strings, in order                                             | what each layer holds: `["background without the people", "the woman", "the dog"]`. First = background. Overrides `n`. |
| prompt                 | optional | string                                                            | extra instructions ("keep the text out of the foreground layers"). |
| aspectRatio            | optional | as Nano Banana 3                                                  | default `auto`; keep the source's ratio or the layers drift. |
| resolution             | optional | `low/medium`→1K · `high`→2K · `ultra`→4K · `8k`→8K                | default 2K. |
| seed                   | optional | integer                                                           | |

- **Rejects**: outputFormat (always PNG), cameraAngles, quality.

---

## Image operations handled by DEDICATED tools (pass `model` anyway)

These do NOT go through `generate_image`, but ALWAYS pass `model` (the top of the SKILL's QUALITY RANKING) so the chat banner shows it.

- **Remove background** → `background_removal({ image, model: "fal-ai/bria/background/remove" })`. Returns a transparent PNG. No other params.
- **Outpaint / extend the canvas** → `outpaint_image({ image, model: "fal-ai/flux-2-pro/outpaint", padTop?, padBottom?, padLeft?, padRight?, prompt? })`. `prompt` describes only the NEW margins; per-side pad in pixels, **each side 0–2048** (fal schema max).
- **Upscale** → `upscale_image({ image, model: "fal-ai/topaz/upscale/image", upscaleFactor 1–4 (default 2), prompt?, creativity 0–1?, faceEnhancement?, outputFormat png/webp/jpeg })`. `prompt`/`creativity` only affect generative upscalers.
- **Upscale with Nano Banana 3 Upsample** → `upscale_image({ image, model: "google/nano-banana-3/upsample", upscaleFactor?, outputFormat? })`. Keeps the composition and the aspect ratio, outputs a 2K / 4K / 8K tier picked from source size × `upscaleFactor` (8K only from a source of ≥ ~2K). No prompt, no creativity, no face enhancement. Rank 2 after Topaz; the pick when the target is **8K**.

---

## Notes

- `quality` is consumed ONLY by the GPT Image 2, 2.5 and 2.6 families (base + edit); every other model ignores it. `xhigh`/`max` exist ONLY on GPT Image 2.5 / 2.6 (GPT Image 2 folds them to `high`).
- `cameraAngles` is consumed ONLY by Qwen Multiple-Angles.
- `seed` **IS a parameter of** `generate_image`, honoured by **Krea 2 Turbo and the Nano-Banana 2 / 2.1 / 3 / Pro models (base + edit)**; **GPT Image 2 / 2.5 / 2.6, Seedream 5 Lite and the MAI Image 2.5 Pro family** accept and ignore it. `maskImage`**,** `safetyTolerance`**,** `loras` **are NOT parameters** — the agent cannot set them here.
- `width` + `height` (an exact px canvas, both together) are consumed ONLY by the **Seedream family** and **Qwen-Image-Edit**; every other model ignores them and uses `aspectRatio`/`resolution`. Always stay under the model's area cap (Seedream edit = 2048² ≈ 4.2 MP).
- **Resolution matters**: Nano-Banana caps low unless you send `high`/`ultra`. Only the Nano Banana 3 family reaches `8k`.
- **Respect each model's HARD limits** (in its card, from the fal schema): the `prompt` char cap (GPT Image 32000, Nano-Banana 50000, Krea/MAI 5000, …), max `referenceImages`, and `n`. Exceeding a limit — most often a prompt over the model's max — **fails the call**; compress the prompt, don't truncate blindly.

