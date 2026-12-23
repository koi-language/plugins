---
name: characters
description: >
  🔴 MANDATORY before creating or editing a reusable CHARACTER. Triggers (any language): "create/new character", "crear/nuevo personaje", "define a character", "define un personaje", "ficha de personaje", "save_character", "generate_character_sheet", "turnaround", or linking a character to a storyboard's cast. If you are about to create/modify a character and this skill is not active, ACTIVATE IT FIRST.
  MANDATORY before creating or editing a reusable CHARACTER (a cast member — person, mascot, spokesperson) via `save_character` / `generate_character_sheet`. It is the contract for the character JSON (every field + its meaning), the the turnaround-sheet model (GPT Image 2.6 Sunburst, passed explicitly), and the voice-assignment flow (list_voices → ElevenLabs, match the voice's gender to the character's sex). If you are about to create/modify a character and this skill is not active, ACTIVATE IT FIRST. Triggers (any language): "create/new character", "crear/nuevo personaje", "define a character", "define un personaje", "character card/ficha de personaje", "cast member", "generate the character turnaround/sheet", "genera la hoja/turnaround del personaje", "assign a voice to the character", "asigna una voz al personaje", or any mention of save_character / generate_character_sheet.
---

# Characters

A **character** is a persisted, reusable cast member stored as ONE JSON file at
`<project>/characters/<id>.json`, indexed as a first-class creation. Author and edit
it ONLY through the `save_character` tool (never hand-write the JSON). Give it a
turnaround with `generate_character_sheet`, and a voice with `list_voices` +
`save_character`.

## The character JSON — every field

`save_character` takes `{ character: { … } }`. Fields:

| field | type | meaning |
|---|---|---|
| `id` | kebab-case string | filename id. OPTIONAL on create (derived from name). To UPDATE, pass the SAME id. |
| `name` | string (required) | display name. |
| `handle` | string | BARE @mention (no leading `@`), e.g. `"jason"` → resolves as `@jason` in prompts. |
| `description` | string | physical traits / wardrobe / age / attitude — what defines them VISUALLY. Write it in the user's language. |
| `backstory` | string | background, motivations, relationships. |
| `sex` | canonical string | `female` \| `male` \| `nonbinary` \| `other`. Drives voice gender filtering. |
| `age` | number | years. |
| `height` | number | centimetres. |
| `weight` | number | kilograms. |
| `build` | canonical string | complexion: `slim` \| `average` \| `athletic` \| `muscular` \| `curvy` \| `heavy`. |
| `photos` | string[] | ABSOLUTE paths to reference photos. `photos[0]` is the hero. POINTERS only (bytes never copied). |
| `sheet` | string | path to the generated turnaround sheet (set by `generate_character_sheet`). |
| `sheetCells` | array | detected crop geometry of `sheet` (set by `generate_character_sheet`). Don't author by hand. |
| `voiceId` | string | the voice this character speaks with: a preset voice name (e.g. `"Rachel"`) or a cloned-voice id/name. |
| `ttsModel` | string | the TTS model slug that speaks the voice (provider-scoped). |
| `look` | object | how the character is built as a TOY FIGURE in the 3D previz (every scene takes it from the card): `build` (`man` \| `woman` \| `boy` \| `girl` \| `baby`), `skin` (hex), `hair` `{ style, color }`, `facialHair`, `headwear` `{ kind, color }`, `top` `{ kind, color, inner?, open?, sleeves? }`, `bottom` `{ kind, color }`, `shoes` `{ kind, color }`, `accessories` `[{ kind, color }]`. Every kind list is in the `scene-3d` skill / scene3d contract. A save without `look` keeps the current one. |

`createdAt` / `updatedAt` are managed by the tool — but on an UPDATE, read the
existing doc and pass its fields back (including `id`) so you update in place.

## Creation flow (do all three)

1. **Create** the character: `save_character` with `name` + a strong visual
   `description`, and **FILL EVERY structured attribute you can infer** —
   `sex`, `age`, `height`, `weight`, `build` — plus `backstory` and any
   reference `photos`. 🔴 **Do NOT leave attributes at their defaults when the
   description or story tells you the value.** "Older man, around 60, heavy
   build" → `sex: "male"`, `age: 60`, `build: "heavy"` (estimate `height`/
   `weight` from the build when not stated); a woman in her 20s →
   `sex: "female"`, `age: ~25`. The description text is NOT a substitute for the
   structured fields: the GUI, voice-gender filtering and downstream tools read
   the STRUCTURED attributes, so an empty `sex`/`age` with a full description is
   a bug. Only leave an attribute unset when it is genuinely unknowable.
2. **Turnaround**: `generate_character_sheet` (see below) — it builds the sheet
   and auto-attaches `sheet` + `sheetCells` to the character (pass `characterId`).
3. **Voice**: assign one (see below) and `save_character` with `voiceId` + `ttsModel`.
   A character with no voice cannot speak in a video.
4. **Look**: write the character's toy-figure `look` from what it really looks
   like (its description, sex, age and the clothes and hair on its sheet) and
   save it on the card. Every 3D previz scene builds the character from it, so
   it must read as THAT person at a glance (the policeman's cap and uniform,
   the builder's hard hat and vest, her hair and her dress). Its clothes are
   never one flat colour: give the top its `trim` (the colour of its lapels,
   collar or neckband on the sheet), `inner` (the shirt under a jacket),
   `pattern` when the cloth has one: `{ kind: "pinstripe" | "stripes" |
   "checks" | "plaid" | "dots", color, color2? }` as seen on the sheet (a
   pinstripe suit: the same pattern on `top` and `bottom`). All of it is
   printed on the figure, never modelled. When the description or the sheet
   changes, update the look in the same save.

## Turnaround sheet — GPT Image 2.6 Sunburst

`generate_character_sheet({ description?, photos?, characterId?, detail?, model?, aspectRatio? })`
renders ONE 16:9 sheet in 4 equal columns with thick pure-black gutter bars, detects its 7 cells and attaches them to
the character (Antonio, 16/11/2026):

```
┌──────────┬───────────┬───────────┬───────────┐
│          │ face      │ face 3/4  │ face      │
│ FULL     │ front     │ SMILING,  │ profile   │
│ BODY     │ neutral   │ teeth     │           │
│ FRONT    ├───────────┼───────────┼───────────┤
│ (whole   │ body      │ body      │ wardrobe  │
│ height)  │ one side  │ back      │ DETAIL    │
└──────────┴───────────┴───────────┴───────────┘
```

- **The full body from the front takes the whole height**, so the wardrobe, the accessories and the footwear read in
  detail. There is ONE side view of the body, never two (left and right are a mirror and waste a cell).
- **The wardrobe detail**: a close-up of what must not change from shot to shot (an insignia, an emblem, a buckle, a
  print, a piece of jewellery). YOU name it in `detail` whenever the character has one that matters ("the red collar
  insignia with the crown, and the cuff buttons"); omitted, the model picks the most distinctive one.
- The neutral front face is the character's face everywhere in the app (avatars, the cast of a story).
- **A character's sheet is made ONLY by `generate_character_sheet`**: never save as a sheet a whole image made with
  `generate_image`. `save_character({ character: { id, sheet } })` ACCEPTS: one of the character's own sheets (the
  current one, or an earlier one listed in its `sheetHistory`) and a `composite_partial_edit` made on top of any of
  them. So to GO BACK to a sheet the user approved (a newer one lost the face), or to keep an edit made on it, that
  one call is enough; the cells come with it.
- 🔴 **Never offer to get past a refusal** by writing the character file yourself, and never ask the user to choose
  that. If `save_character` refuses, read its error and do what it says.
- **A CHANGE to an existing sheet is an EDIT, never a regeneration** (Antonio, 16/11/2026): every pass of an image
  model over the whole sheet loses detail, and passes chained on each other's output ended in faces and cloth that
  looked drawn. So for a collar, a badge, a colour, a strap, the face: `generate_character_sheet({ characterId,
  change: "<exactly what changes>", photos?: [reference for the change, e.g. the other character's sheet],
  regions?: [{x,y,w,h} around it] })`. The model edits the current sheet and ONLY the areas it changed are pasted
  onto it; every other pixel stays. LOOK at the returned `checkImage` (the repainted area in magenta): only the asked
  change may be tinted. Several changes asked together go in ONE `change`.
  🔴 The user's IMAGE EDIT MODE decides (Antonio, 19/11/2026): master (default) keeps only the change, normal keeps
  the model's whole edit; the tool follows it by itself, never work round it. A SMALL change (an iris colour, a
  badge, a button, a scar) is SURGICAL: `regions` = one TIGHT box round exactly that thing in EVERY panel that
  shows it (each eye in each face view). Small boxes are aligned onto the sheet and pasted whole with a feather in
  proportion to the box. READ every returned `regionZooms[].zoom` (sheet + box | edit + box | result): a box on
  the eyelid instead of the iris pastes nothing useful, so move it and edit again.
- **A WHOLE regeneration is a generation from scratch with ALL the character's material, never an iteration**
  (Antonio, 16/11/2026): a new face, the old 8-cell layout, a sheet that went wrong. With `characterId`, the tool
  ALWAYS puts in every photo the character was made from (its `photos`, the References tab) and its saved
  description; what you pass is ADDED to them (another character's sheet as the wardrobe reference, a sentence on
  what this sheet must also show), it never replaces them. NEVER feed a sheet of its own (the tool refuses its
  current one): a sheet made from a sheet loses detail every pass. So anything the face or the body must come from
  belongs in the character's `photos` BEFORE regenerating, never only in one call.
- **Model — YOU pass it: GPT Image 2.6 Sunburst, ALWAYS** (user choice: the best
  image model; always the NEWEST version of the family; another model only if the user asks):
  - **WITH reference photos** (a real person) → `model: "openai/gpt-image-2.6/sunburst/edit"`.
  - **NO reference photos** (an invented character) → `model: "openai/gpt-image-2.6/sunburst/text-to-image"`.
  - Quality first: `flare` only if the user asks for speed.
- **Every sheet goes to the video model AS-IS**: never regenerate a character's
  turnaround through another model to feed a video model.
- **Resolution: 4K, ALWAYS, never less** (`generate_character_sheet` requests `resolution: '4k'` = 4096). Never ask
  for a lower one to save time or money, and never upscale a 2K sheet to pass it off as 4K: regenerate it.
- **One face shows the teeth, ALWAYS**: the three-quarter portrait (top row, middle) is a broad open smile with
  the upper and lower teeth clearly visible. Without it every video model invents the teeth again in each shot where
  the character speaks or smiles. A sheet whose smile hides the teeth is regenerated.
- Pass `characterId` so the sheet lands on the character automatically.

## Voice — list_voices + ElevenLabs, match the sex

- Call **`list_voices`** (default provider **ElevenLabs**) to get the provider's
  built-in preset voices (`presets: [{ id, label, gender }]`) plus the user's
  clones for that provider.
- Pick a preset whose **`gender` matches the character's `sex`** (male → a male
  voice, female → a female voice). Set `character.voiceId` to that preset name
  and `character.ttsModel` to the TTS model slug.
- To PREVIEW a voice, call `generate_audio` (speech mode) with that `voice` +
  `model`; there is no stored sample for a preset.

## Gotchas

- **Fill the structured attributes, always** — `sex`, `age`, `height`, `weight`,
  `build` must reflect what the description/story says; leaving them at defaults
  while the description reads "a robust man of 60" is a reported bug.
- **NEVER hand-write the JSON** — always `save_character`.
- **Update in place**: to edit a character, read it, mutate, and `save_character`
  with the SAME `id` (and its `createdAt`) so you don't create a duplicate.
- **`sheet` / `sheetCells`** come from `generate_character_sheet`, not by hand.
- Reference `photos` are the raw inputs the character was built FROM; the
  `sheet` is the generated, Seedance-ready representation.
