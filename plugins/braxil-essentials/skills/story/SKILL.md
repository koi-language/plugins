---
name: story
description: >
  🔴 ACTIVATE for ANY work on a STORY (the app shows it as "Story" / "Historia"; its file, tools and ids keep the legacy name `storyboard`) — AUTHORING one *and* READING, REVIEWING, CRITIQUING or FIXING an existing one. ANY review or open-ended change ALSO activates BOTH craft skills: `screenwriting` (story, sequence, arc, pacing) AND `cinematic-video-prompt-engineer` (scenes, planos, cuts, timings). Triggers (any language): "story", "historia" (the in-app artefact), "storyboard", "guion/guión gráfico", "escaleta", "desglose de planos", "shot list", "animatic", AND review phrasings — "revisa la historia", "mira si está bien", "corrige los planos/los tiempos", "mejóralo", "dale notas", "review/critique/improve this".
  Author and edit the storyboard: the native in-app artefact saved as JSON (<project>/storyboards/<id>.json) that the GUI visor renders as editable shot cards, each one its animated 3D previz (Blender). This is the DEFAULT meaning of "a storyboard": the editable SOURCE artefact for video pre-production. SCOPE: this skill (and being the first step of a video) applies ONLY to a video that has MULTIPLE shots / an actual story or script. Do NOT author a storyboard for animating a single image, or for a single short one-shot clip, those skip the storyboard entirely and go straight to video generation (image-to-video / `generate_video`). If it is unclear whether the user wants a multi-shot story/video or just a single short shot / to animate one image, ASK before authoring, do not assume the storyboard pipeline. Covers the file convention, the v7 schema, character-continuity mechanics, and the creation + modification flows; every card's 3D previz is built with the `scene-3d` skill. It does NOT write the story or the scenes: the HIGH-LEVEL story — premise, structure, sequences, the scene map and the characters — is delegated to `screenwriting`; each SCENE is then written ENTIRELY by `cinematic-video-prompt-engineer` (the physical action, the naturalistic dialogue, the planos of framing / camera / composition / light, and where cuts fall). This skill only EXPRESSES their decisions as JSON, never invents them. ALWAYS author it through this skill, NEVER substitute a markdown table, a text shot list, or a hand-written JSON; a table is NOT a storyboard. The bare word "storyboard" (in ANY language) defaults to THIS skill, and so do "interactive storyboard" / "storyboard interactivo" if the user happens to say them. Trigger on any of these (and their synonyms / translations): "storyboard", "storyboard interactivo", "hazme/créame un storyboard", "guion gráfico" / "guión gráfico", "escaleta", "desglose de planos", "storyboard editable", "shot list", "scene plan", "animatic", "beat sheet", "video pre-production / pre-producción". 🔴 READING or REVIEWING an existing storyboard counts too — "revisa la historia", "revisa/mira el storyboard", "¿qué te parece?", "mejóralo", "dale notas", "review this", "critique it", "improve it": a review IS storyboard work (you must read the v7 schema to judge it, and any note you act on becomes an edit through these tools), so ACTIVATE THIS SKILL to review, not just to author. Reviewing the STORY/dramatic craft also activates `screenwriting`, and reviewing the SCENES/planos also activates `cinematic-video-prompt-engineer`, as long as the user does NOT explicitly ask for a rendered IMAGE or sheet. A bare "guión" / "script" with no clear multi-shot-video intent is AMBIGUOUS (it may mean a plain text screenplay, a podcast script, etc.): ASK rather than assume this skill. Do NOT use this skill to GENERATE images or video: once the JSON exists and its 3D previz is built (`scene-3d`), `previz-to-video` turns the previz into the real video (there is NO keyframe/panel-sheet step).
---

## The artefact

The user calls it a **story** ("Historia" in the app); in the files, the tools (`save_storyboard`, `update_storyboard`, `storyboardId`) and this skill's text it is still the `storyboard`. Same thing. Speak to the user of "the story" (in their language), never "storyboard".

App-owned JSON the GUI visor watches. Its views: **Guión** (the script), **Personajes**, **Decorados** and **Timeline** — every scene as a live 3D set (free camera, the shot cameras in place) beside the picture, over the story's montage (one 3D shot per storyboard shot, in script order; trims / reorders there are written back to this JSON). **Each shot IS its 3D previz** (Blender, free): pencil-sketch panels, the card reel and the continuity-matrix table are retired: do NOT write per-shot `continuity`; only the story-wide `continuity` LOCK stays. A storyboard is NOT finished until its previz is in sync — follow the `previz3d` block that `save_storyboard` / `update_storyboard` return (activate `scene-3d`).

- **Path (MANDATORY):** `<project>/storyboards/<id>.json`. `<id>` = stable kebab slug (`sb-<unix-ms>` or human like `mafiosos-restaurante`); the `id` INSIDE the JSON == filename. NEVER write anywhere else (cwd/Desktop/project = invisible; visor only watches that folder).
- Three ways to write it, pick by the SHAPE of the edit — a storyboard is a JSON FILE and may be edited as text like any other:
  - **`update_storyboard`** — the default for routine edits: content fields AND shot add/remove/reorder, addressed by id, with renumbering handled for you; only the affected panels re-render.
  - **`edit_file` / `write_file`** — legitimate, and the BEST tool when the change is textual and spread out: renaming a character across every shot, a find-and-replace of a recurring phrase, or any surgical change easier to express as text than as a field patch. A post-write guard re-parses and re-validates the document and RESTORES the previous bytes if the edit broke it, so a bad edit can never leave the visor with an unrenderable file. Read the file first, as with any edit.
  - **`save_storyboard`** — creating a storyboard, and scene-level restructuring (adding/removing/reordering whole scenes) (derives `version`/`createdAt`/`updatedAt`/path, validates, escapes JSON).

## Sequences → scenes

A story is divided into **sequences**, and each sequence into **scenes**. Nothing deeper is shown to the user. A sequence is a run of consecutive scenes with one common purpose (a "mini-movie" in screenwriting terms: the setup, the chase, the aftermath). A scene is one place and one continuous stretch of time, with its shots.

The whole story lives in ONE storyboard file:
- `scenes[]` holds every scene of the story, in story order.
- `sequences[]` groups them: `[{ "id": "seq1", "title": "El billete", "sceneIds": ["sc1", "sc2"] }, ...]`. Each sequence lists its scenes in order. Every scene belongs to exactly one sequence, and the order of `scenes[]` follows the order of the sequences.

**A sequence is an independent timeline.** Each one has its own montage timeline and its OWN cast, sets and objects:
- `sequences[i].characters`, `sequences[i].locations`, `sequences[i].objects`: same shapes as the story rosters below. The story's top-level `characters` / `locations` / `objects` are the UNION of every sequence's (keep both in step).
- A first sequence with no rosters of its own uses the story's (a story from before sequences had them).
- The user works on one sequence at a time (the one selected in the Explorer; the working area tells you which). Anything they ask to build or change goes INTO THAT SEQUENCE unless they name another: its scenes, its actors, its sets. Never bring another sequence's actors or sets into it unless the user says so.

The app's Explorer shows the sequences. There the user adds, renames, removes and reorders them; clicking one shows its timeline, its actors and its sets.

What this means for you:
- When you author a story, always write `sequences`. The grouping comes from `screenwriting`'s structure.
  - 🔴 A sequence is defined by its PURPOSE, never by a number or a length. It is a run of consecutive scenes that together pursue ONE general dramatic purpose: the run opens its own question and closes it (a police chase through several streets and scenes; the wedding; the heist; the night everything goes wrong). This is how a film story is built: the story is made of sequences, each sequence of scenes. A new sequence begins ONLY when that general purpose changes. So a piece whose whole run serves a single purpose (an ad, a spot, a short gag) is ONE sequence, however many beats, gags or scenes it has: those are scenes inside it, never sequences of their own. Never split into sequences to mark beats, and never aim for a number of sequences.
  - Never one sequence per scene, unless each scene really carries its own purpose.
- When you add, remove or move scenes with `save_storyboard`, send `sequences` updated too. If you leave it out, the sequences on disk are kept, and scenes that no longer exist drop out of them.
- To rename or regroup sequences without touching the scenes, use `update_storyboard` with `set: { sequences: [...] }`, always sending the full array.

## Schema (v7) skeleton

Full semantics/examples/gotchas: [references/authoring-guide.md](references/authoring-guide.md): load before authoring or editing content.

```jsonc
{
  "id": "sb-… | kebab-slug",        // == filename
  "name": "Human-readable title",
  // ⛔ NO "aspect" / format field. Aspect ratio is NOT a storyboard property —
  // it belongs to the VIDEO, and ONE storyboard can be turned into videos in
  // MANY formats (16:9, 9:16, 1:1…). Never author it here, never ask the user
  // about format at storyboard time. The panels render on a neutral reading
  // surface; the final video format/resolution is chosen ONLY when the video
  // is generated (see previz-to-video / video-generator).
  "seed": 7382913,                  // int, pick ONCE: same seed = consistent look
  "characters": [                   // recurring-cast roster: ARRAY of { name, description?, sex?, age?, characterId? }
    { "name": "HERO_A", "description": "tall slim woman, long dark coat", "sex": "female", "age": 30 },
    { "name": "SIDEKICK", "description": "short stocky man, red cap", "sex": "male", "age": 45, "characterId": "sidekick-bob" } // characterId links a saved <project>/characters/<id>.json card
  ], // name = SHORT_UPPERCASE label reused verbatim in action/dialogue; sex = female|male|nonbinary|other, age = number — FILL both when the story tells you (they seed a character card made from this member); visor renders each as a clickable row. (Legacy free-text string still accepted, but EMIT THE ARRAY.)
  "locations": [                    // reusable-SET roster: ARRAY of { name, description?, locationId? }
    { "name": "COMEDOR", "description": "old family dining room, warm amber", "locationId": "comedor-nochevieja" } // locationId links a saved <project>/locations/<id>.json card (with an establishing plate)
  ], // a scene = its characters + its ONE location; scene.locationIds is an array holding exactly ONE id — rule 13
  "objects": [                      // recurring-OBJECT roster: ARRAY of { name, description?, image?, objectId? }
    { "name": "RED_CAR", "description": "bright red F1 car, white accent stripe", "objectId": "red-f1-car" } // objectId links a saved <project>/objects/<id>.json card (with its object sheet: three-quarter, front elevation and side profile); the card's image is then the roster image. A bare `image` (absolute path) is legacy, for an object without a card. List an object here only when its look must stay consistent across shots (rule 14)
  ],
  "lighting": "Luz dura de mediodía, sombras profundas.",  // ONE design for whole piece
  "stylePrompt": "",                // EMPTY unless user literally asked for a style
  "synopsis": "Premise + physical logic the renders must respect.",
  "continuity": [ "The button stays high, out of reach until he climbs." ], // LOCK: story-wide invariants+negatives, injected verbatim into every shot prompt
  "references": ["@hero", "/abs/path/img.png"],   // IMAGES/@handles only, never video
  "sequences": [                    // the story's sequences, in order: groups of consecutive scenes with one common purpose
    { "id": "seq1", "title": "…", "sceneIds": ["sc1", "sc2"] }   // every scene in exactly one sequence; scenes[] follows this order
  ],
  "scenes": [{
    "id": "sc1", "title": "…", "location": "", "locationIds": ["comedor-nochevieja"],  // location = free-text place; locationIds = ARRAY with the ONE location-card id of its place (a change of place is a NEW scene, rule 13)
    "notes": "",
    "synopsis": "",                 // optional per-scene premise
    "references": [],               // scene-scope anchors (omit if empty)
    "shots": [{
      "id": "sh1",
      "number": 1,                  // 1-based, sequential across ALL scenes
      "noCutBefore": false,         // true = continuation of previous shot (one take)
      "duration": 3.0,              // seconds, number > 0
      "shot": "Close-up, low angle",// framing: shot-size + angle. FREE TEXT (no preset)
      "camera": "Dolly in, 50mm, slow push", // camera work: movement + lens/focal + speed + focus (was "movement")
      "composition": "…",           // OPTIONAL: in-frame layout — lead room, thirds, depth, screen position, screen-direction / 180 / eyeline
      "lighting": "…",              // OPTIONAL: light for THIS shot (refines the storyboard-level "lighting")
      "script": "…",                // the SCREENPLAY the user reads and edits (Script view). See "Two layers" below
      "action": "…",                // TECHNICAL layer, hidden from the user: user's language, ZERO ambiguity (see below)
      "dialogue": "HERO_A: \"…\"",
      "sfx": "…", "music": "…",     // audio metadata (not in image prompt)
      "references": []              // shot-scope anchors (omit if empty)
    }]
  }]
}
```

## Hard rules (each = a reported bug)

1. **Invoke the two craft skills FIRST — story ARCHITECTURE, then SCENE realization.** A storyboard IS the film pre-visualised, so BEFORE authoring content:
   - **🔴 ACTIVATE THEM, do not just cite them.** `activate_skill` `screenwriting`, `cinematic-video-prompt-engineer` AND `physics-of-motion` NOW, before writing a single field. Naming a skill in your reasoning is not using it: the craft lives in its body, and an unactivated skill contributes nothing. **Do NOT wait to see them in the skills catalog** — once ANY skill is active the catalog collapses to NAMES ONLY, so their descriptions (and their MANDATORY wording) are no longer in your context. Activate from THIS line. The ONLY case where cinematic and `physics-of-motion` need not be active here is when you delegate every scene to the isolated `scene-writer` agent, which carries both in its own frontmatter.
   - **(a) `screenwriting` — the HIGH-LEVEL story** (Skill tool `braxil-essentials:screenwriting`): the premise/theme, the STRUCTURE (whatever dramatic shape ITS craft judges right for the material — this skill never prescribes a shape or a template), the SEQUENCES and the SCENE MAP (which scenes exist, their order, each scene's dramatic FUNCTION / goal / turning point, its location and which characters are in it), the CHARACTERS (bible, arcs, voice) and the story-wide continuity LOCK. It does NOT write the shot-level content.
   - **(b) `cinematic-video-prompt-engineer` — get its NATIVE scene output, THEN transliterate it. TWO steps, never merged:**
     - **(i) DELEGATE the scene to the isolated `scene-writer` agent — ACTUALLY CALL THE TOOL.** 🔴 You MUST really INVOKE the Agent/Task tool with `subagent_type: "braxil-essentials:scene-writer"`. Do NOT describe delegating in prose, do NOT paraphrase a hand-off, do NOT write the scene yourself and claim the agent did it — that is a bug. If you did not emit a real Agent/Task tool call, the scene was NOT written by the isolated agent. The agent runs the `cinematic-video-prompt-engineer` skill in a CLEAN, isolated context and returns the scene's FULL native output (its `镜头` shot-breakdown: framing, camera, composition, light, performance, dialogue, sound, timing). **🔴 HOW you pass the scene: as a NATURAL, user-style prompt — exactly as a user would type it to the cinematic engine, NOT a pre-chewed brief.** Cinematic's input is a plot / scene idea (see its skill: "plot summary, novel excerpt, or scene idea"). So write it in PROSE: which sequence the scene belongs to and that sequence's purpose / dramatic question (and whether this scene opens it, carries it or closes it), what happens in this scene, who is in it and who they are (from the sequence's roster), where it takes place, the emotional turn, and any continuity from the prior scene / the story premise + invariants to respect. **Do NOT hand it a shot list, framing, camera moves, a duration, a structure or a rigid field-brief** — those are cinematic's to decide; pre-digesting them is a bug. It decides EVERYTHING by its own skill — duration, shot count, structure, cutting, dialogue. Then take its answer **VERBATIM**, as if we had asked the agent directly as a user. **Fallback (only if the Agent/Task tool genuinely does not exist in this backend):** invoke `cinematic-video-prompt-engineer` INLINE the SAME way — a natural prose scene prompt, its answer used as-is; never re-decide the scene yourself.
     - **(i-bis) 🔴 SCENES ARE WRITTEN IN ORDER, IN ONE CONTINUED CONVERSATION — NEVER IN PARALLEL.** Scene-to-scene continuity lives in the WRITTEN scene (the actual dialogue lines, the staging the writer chose, the physical/emotional state it ends on) — none of which exists yet while the previous scene is still being written, so fanning scenes out to parallel scene-writer agents LOSES the continuity between scenes (reported bug). Choreography, exactly like a user driving the cinematic skill by hand:
       - **Scene 1:** spawn ONE `scene-writer` agent with scene 1's natural prose prompt.
       - **Scene N≥2:** CONTINUE THE SAME agent (SendMessage to the agent id/name the Agent tool returned) with a natural continuation turn — "continúa: la siguiente escena — …" plus that scene's prose (what happens, who, where, the turn). The agent has its own previous scenes in context; its skill's Continuation Workflow chooses the bridge and keeps state, emotion and voice progressing. Do NOT re-send the story premise or re-describe unchanged characters/sets each turn — it already has them.
       - **Fallback — fresh agent with the prior scene verbatim:** only when continuing is impossible (no SendMessage in this backend, the agent is gone, or the user asked to REDO a scene from scratch): spawn a fresh `scene-writer` whose prompt INCLUDES the previous scene's output VERBATIM ("la escena anterior quedó así: «…»") followed by the new scene's prose phrased as a continuation. Never hand scene N≥2 to any writer without the prior WRITTEN scene in its prompt.
       - Transliterating scene N (step ii) may overlap with the writing of scene N+1, but two scenes must NEVER be being written at the same time.
     - **(ii) SHOW the user what the agent returned, THEN transliterate.** First **`print` the scene the agent wrote** — its shot breakdown (per shot: framing, action, and the dialogue lines) — so the user sees the actual cinematic output, NOT a one-line summary like "the agent returned the scene". Then **TRANSLITERATE that output into the JSON**: each `镜头`/shot cinematic wrote → one storyboard shot; map its parts to the fields: shot-size+angle → `shot`, camera-move+lens/speed/focus → `camera`, composition → `composition`, light → `lighting`, performance/action → `action` (in full detail) AND a plain screenplay retelling of it → `script` (no numbers, see "Two layers"), the spoken line → `dialogue`, sound → `sfx`/`music`, timing → `duration`, continuous-take → `noCutBefore`. **🔴 `composition` and `lighting` must NOT end up empty when the scene states them — EXTRACT, don't just match labels.** Cinematic often carries the composition INSIDE the prose (the staging lock, screen-LEFT/RIGHT positions, foreground/out-of-focus elements, depth, eyeline) and states the light ONCE at scene level: pull each shot's in-frame layout out of its prose into `composition`, and write into each shot's `lighting` how the scene's light design reads in that shot (direction/quality/effect — a compact line; identical wording across shots is fine when the light doesn't change). This is a FAITHFUL transliteration: do NOT re-decide, drop, add, reorder, merge, pad or "improve" anything — you EXPRESS cinematic's scene verbatim in intent, in the user's language.

   So: **screenwriting decides WHAT story and WHICH scenes; cinematic writes HOW each scene plays.** Apply both, then express the result in JSON; this skill invents neither. ONLY exception: purely mechanical edits, zero story/scene content (`references` paths, renaming, fixing a rejected field, re-numbering).
2. **`action` = zero ambiguity.** Models render literally and invent whatever is open. Every object/count/target/position → exactly ONE thing: exact count ("una única moneda"), specific target ("el botón de abajo, de una fila de 6"), concrete identifiers ("la maleta ROJA a su izquierda", never "su maleta"), the HOW (grip/finger/posture), ONE physical action per shot. No exempt shots (product/logo/establishing need the same precision).
3. **Carry-forward state (#1 continuity rule).** Once a shot establishes a NON-default state (standing on stacked cans, holding something, machine open, prop moved/broken), EVERY later shot where it still holds must restate it in `action`; the renderer silently resets otherwise. Splitting into micro-cuts is FREE; resetting state across a cut is broken. Back with the storyboard-level `continuity` LOCK (invariants + negatives). Who is where and in frame comes from the 3D (`inFrame`), never written by hand per shot.
4. **`stylePrompt` = `""`** unless the user's literal words request a style ("en estilo anime", "make it Pixar", "como Sin City", a ref image + "make it look like this"). Topic NEVER implies style (ninjas/mafiosos/dragones stay pencil sketch). Don't announce a style choice for plain requests.
5. **Carry the user's reference photos into `references`, MANDATORY.** Any character/subject/product photo the user gave (path in `## ATTACHED MEDIA` / `**Attached files:**`, image in `# WORKING AREA`, a named `@handle`) goes into `references` NOW (recurring/global look → storyboard level; some-shots-only → those shots' level); describing it in `characters` is NOT enough. IMAGES/`@handles` only. When a photo DEFINES/RECTIFIES a character, `read_file` it and describe what you SEE. Full detail (3-level cascade, video-crashes-render, describe-what-you-see, photo-overrides-sketch): see authoring-guide.md.
6. **User's language everywhere.** All editorial fields (`action`, `dialogue`, `characters`, `lighting`, names, notes...) in the conversing language; never translate. English happens at the compositor at render time, never in the JSON.
6b. 🔴 **GOLDEN RULE: measure the speaking time. A line takes the time a person really needs to say it.** Count every line's words and give it at least a natural conversational pace: about 2.5 words per second (Spanish and English alike; a slow, emotional or menacing delivery is slower, about 2), plus about 0.3 s for each pause the line has (a comma that breathes, an ellipsis, a hesitation) and about 0.5 s between two speakers (the other one hears, then answers). A reaction or a look that the line needs comes on top. Example: "Me gusta. Empezad a construirlo." = 5 words → 2 s + one pause 0.3 s ≈ 2.3 s at least. If the lines do not fit the time there is, NEVER make them say it faster: cut words (or a line), or give the shot / the scene more time. A fixed runtime (an ad of 60 s) is met by writing fewer words, never by rushing them. When you transliterate a scene, CHECK every shot with dialogue against this; a shot too short for its lines goes back to the scene writer (a "continúa" turn: those lines do not fit, cut words or give the shot time), never into the JSON as it is.
7. **Duration: the storyboard is the single timing authority (mechanic only).** Summed `duration`s ARE the runtime: re-read and re-sum before reporting/rendering; never silently retime to re-hit an old target. Only an explicit current hard-target ("que dure exactamente 30s") authorises retiming, and say what you retimed. This skill sets NO durations, shot counts or per-shot pacing itself — shot count, per-shot durations and where cuts fall are part of SCENE realization (`cinematic-video-prompt-engineer` writes them with each scene); the overall runtime target / how many scenes is `screenwriting`'s high-level call. Never decide either here.
8. **Character labels.** Define each recurring character ONCE in roster as `SHORT_UPPERCASE_A` (`HERO_A`, `DOG_A`) with silhouette-based desc, then reuse the label EXACTLY in every `action`/`dialogue`; never drift to "the hero"/"she". Compositor inflates labels at render time.
9. **`noCutBefore` glues panels into ONE take/clip** (`true` on every panel after the first; NEVER on a scene's first shot — scene boundary = cut). That is the field mechanic; WHEN to break a camera move into beat-by-beat panels is cinematography — `cinematic-video-prompt-engineer` decides it (see authoring-guide.md for the `noCutBefore` field semantics).
10. **The storyboard is the single source; the video is generated DIRECTLY from it — there is NO keyframe/panel-sheet step.** Edits to the JSON reach the video through its 3D previz: once the previz is back in sync, the next `previz-to-video` pass renders from it. If a rendered video already exists and the user changed the story, say which clips are now out of date and offer to re-render; never leave a stale render presented as current.
11. **No images for cards.** Cards are the 3D previz (scene-3d): NEVER call `generate_image` for storyboard shots. After saving, build/update the previz the `previz3d` result asks for — in parallel per storyboard scene.
12. **Every roster character MUST be associated with a character card — MANDATORY.** Each `characters` entry needs a `characterId` linking a saved `<project>/characters/<id>.json` card (with a generated turnaround), because the card + its sheet are what lock that character's identity in the video (a text description does not carry a face). When you author or finish a storyboard whose roster has UNLINKED members (no `characterId`), you MUST resolve it — ASK the user via `prompt_user`/`prompt_form` (NEVER a `print`): *"do you want to ASSOCIATE existing character(s), or shall I INVENT and create new ones?"*
   - **Associate** → let the user pick the existing card(s); write each returned id into that roster entry's `characterId`.
   - **Invent** → for EACH unlinked member, via the `characters` skill: (1) `save_character` with the roster entry's `name` + `description` + `sex` + `age` (fill every attribute); (2) `generate_character_sheet` to build and attach its TURNAROUND IMAGE (pass `characterId`); (3) write the returned `characterId` back into the roster entry. Do all three — a character invented but with no card or no sheet is incomplete.
   Never silently skip the association; a storyboard headed for video with unlinked characters is a reported bug.
13. **Every scene MUST be associated with a location card — MANDATORY (a scene = its characters + its location).** 🔴 **ONE SCENE = ONE PLACE, ONE CONTINUOUS TIME (the screenwriting definition; user rule, 22/12/2026).** A scene is what happens in one place without a jump in time (one slugline: INT./EXT. PLACE – DAY/NIGHT); a SEQUENCE is a set of scenes. A cut to another place, or a jump in time in the same place ("later", "that night"), is a NEW scene, even a one-shot flash, an insert or a cutaway while the talk goes on elsewhere (the kitchen, then a flash of the dock, then back to the kitchen = THREE scenes). Each scene's `scene.locationIds` array holds exactly ONE saved `<project>/locations/<id>.json` card (with generated establishing plates); never a "Kitchen / dock" scene. A video take never spans two scenes, so this is also where takes end. The card + its plate are what lock each SET's look/palette/lighting across every clip of that scene (a text `location` string does not). Also build the storyboard `locations` roster (`[{ name, description?, locationId? }]`). When you author or finish a storyboard whose scenes have NO linked location, you MUST resolve it — ASK the user via `prompt_user`/`prompt_form` (NEVER a `print`): *"do you want to ASSOCIATE existing location(s), or shall I INVENT and create new ones?"*
   - **Associate** → let the user pick the existing card(s); write each returned id into that scene's `locationIds` (and the roster).
   - **Invent** → for EACH distinct location, via the `locations` skill: (1) `save_location` with a `name` + `description` (+ `locationType`/`timeOfDay`/`palette`/`lighting` when known); (2) `generate_location_plate` to build its views (pass `locationId`): a WIDE, elevated master that shows the whole place, then one view per part of the place the scenes shoot that the master does not cover (the `locations` skill's "Coverage"; a place with lots of landscape needs several, a small room one); (3) add the returned id to `locationIds` of every scene set there + the roster. Do all three — a location invented with no card or no plate is incomplete.
   Never silently skip it; a storyboard headed for video with unlinked locations is a reported bug (the set drifts clip to clip without a plate anchor).
14. **Every object whose look must stay consistent MUST be in the `objects` roster, associated with an object card: MANDATORY.** Any object that recurs across shots or matters to the story: the car a driver drives, a computer, a weapon, a suitcase, a train. Decide this from the story, one entry per distinct object (two drivers' cars = two entries), each `{ name (SHORT_UPPERCASE), description (precise look: shape, colour, materials, markings), objectId }`. Objects get a saved card exactly like locations (rule 13): a `<project>/objects/<id>.json` card with its sheet is what locks the object's look across every clip (a text description does not). **An object card = its sheet + its story-critical DETAILS** (`generate_object_detail`, per the `objects` skill): close-ups of every part a shot frames in insert, the plot or dialogue points at, or whose state must stay consistent (a number, a logo, a crack, a gauge, damage, cargo), and, when any shot happens INSIDE the object or looks into it, its INTERIOR: one `framing: "interior"` view per distinct viewpoint the story shoots from, labelled `Interior: ...`. A story headed for video with an object whose critical details (or interior views) are missing is incomplete. When the roster has members with NO `objectId`, you MUST resolve it: ASK the user via `prompt_user`/`prompt_form` (NEVER a `print`): *"do you want to ASSOCIATE existing object(s), or shall I INVENT and create new ones?"*
   - **Associate** → let the user pick the existing card(s); write each returned id into that roster entry's `objectId`.
   - **Invent** → for EACH unlinked object, via the `objects` skill: (1) `save_object` with the entry's `name` + a strong visual `description` (+ `category` and every attribute you can infer); (2) ONE `generate_object_sheet` (pass `objectId`): one image with the three-quarter hero view on the left half and the front elevation + side profile on the right quarters, cropped into the card's views; READ the sheet and check the three panels; (3) its story-critical details and interior views, one `generate_object_detail` each, READ each against the sheet; (4) write the returned id into the entry's `objectId` with `update_storyboard`. Do all four: an object invented with no card, no sheet or without the details the story relies on is incomplete. For an ASSOCIATED card, check its `details` against the story too and generate the missing ones.
   Respect an `objectId` or `image` already there: the user may have assigned it. Never add passing background props; a story with no such object has an empty roster.
   **Objects go through the SAME step as characters (rule 12) and locations (rule 13), never after them or instead of them.** Vehicles and machines the story is about (a train, a motorbike, a car chase) are the most important objects of all: they fill the frame. When you ask the user to associate or invent the cards, list the objects in the same question (an existing object card they want to use, or one you invent), and build their cards and sheets in the same pass as the turnarounds and plates. Finishing with characters and locations done and the objects missing is a reported bug ("only the set and the actors, not the train and the motorbike").

## The SCENE CONTENT — action, dialogue, planos → written by `cinematic-video-prompt-engineer`, not here

This skill does not write the scene: not the `action`, not the `dialogue`, not the shots. Cinematic realises each scene from screenwriting's brief and hands back every per-shot field — `action` (physical beats), `dialogue` (naturalistic lines + delivery), and the cinematography, all FREE TEXT (no preset menus): `shot` (framing = shot-size + angle), `camera` (movement + lens/focal + speed + focus), `composition` (in-frame layout + screen-direction / 180 / eyeline), `lighting` (per-shot light), plus `noCutBefore` (where cuts fall), `sfx`/`music` and durations. This skill only WRITES cinematic's decisions into those fields; it invents none of them.

- `references/authoring-guide.md` — field semantics + contracts (the `action` zero-ambiguity bar, the `continuity` LOCK): how the fields must be filled ONCE cinematic has authored them. (Not a source for WHAT to write.)

## Reference files (load on demand)

This skill's guides:

| File | When |
|---|---|
| [references/authoring-guide.md](references/authoring-guide.md) | Writing/editing ANY content: full field semantics, `action` precision bar + examples, the `continuity` LOCK, `noCutBefore`, references cascade, stylePrompt anti-examples, duration detail, language rules, legacy schemas. |
| [references/from-video.md](references/from-video.md) | Storyboarding an EXISTING video (1:1 transcription). |

**The SCENE CONTENT — action, dialogue, planos — is `cinematic-video-prompt-engineer`'s, NOT the files below.** The `screenwriting` library is the HIGH-LEVEL story ARCHITECTURE only (premise, structure, sequences, the scene map, characters), read through a storyboard lens:

| File | Load while storyboarding when |
|---|---|
| `.../story-structure.md` | Inventing/restructuring: screenwriting's structural craft (want+obstacle, turning points, climax) applied at whatever shape IT judges right. The scene progression IS the structure; check vs its checklist. |
| `.../scene-craft.md` | Defining each scene's FUNCTION at the map level: does it change something (else cut it), where its turning point sits. (Writing the scene's actual beats/dialogue is cinematic's, not here.) |
| `.../character-dialogue-subtext.md` | The CHARACTER bible: who each character is, their arc, their distinct voice/register. (Writing the actual `dialogue` lines is cinematic's, not here.) |
| `.../production-craft.md` | Producibility of the STORY: one page = one minute, what survives the edit. |
| `.../structure-worked-examples.md` | Calibrating a longer/trickier piece vs real act maps (Raiders, Hamlet, The Godfather...) or a user talking Save the Cat / Field / Vogler. |
| `.../tv-and-series-structure.md` | Episodic (series of spots, webserie, chaptered): story engines, serial midpoints, cliffhanger placement across episodes. |

(paths above = `../screenwriting/references/`)

## Build order: places first, then scenes (STRICT)

When a story's 3D is built (a new story, or new places), the steps run in this order, each one finished before the next starts:

1. **The places' cards**: `save_location` for every place the scenes use (rule 13).
2. **Their images**: `generate_location_plate` for each one (the master view, then the coverage views). **Playing areas:** read the scenes set in each place and decide WHERE in the place each one plays. A big place (a street, a square, a city block, a station) gets one more view of each playing area the master does not show up close (the plate as reference, a label naming the area), so every area the cameras will see has a real picture.
3. **Their 3D sets**: one `model-builder` per place, all in parallel, with ALL the place's views / photos as references, its `locationId` and its playing areas (which scene plays where, and the view of each): the set is faithful to the pictures above all there. WAIT for every one of them to finish.
4. **The cast's looks**: every character card has its toy-figure `look` (how it is built in 3D: build, hair, clothes, headwear, accessories, from its description and sheet; `characters` skill). Write the missing ones with `save_character` before any scene is blocked.
5. **Only then the scenes**: ONE `previz-creator` per SEQUENCE (sequences in parallel) builds that sequence's single 3D world with every one of its places, and blocks its scenes in order, each in its playing area: the action plays there, in the part of the set modelled from a picture. 🔴 **ONE 3D file per SEQUENCE, ALWAYS (user rule, 21/12/2026).** A sequence's scenes all live in ONE scene3d: one world, one clock, all their cameras. The world is endless, so EVERY place of the sequence stands in it at once, each well apart from the others (tens of metres, so no camera of one place sees another): the first place is the set (`set.model`, its card's 3D set) and every other place is a prop with the card's set as `model` and `locationId: <its card id>` (it then follows the card's rebuilds by itself). Characters walk or are carried between places only on a cut. Going from one scene to the next only changes the camera, so the cut is instant and the look (light, set) is the same. Link it with `storyboard: { id, sequenceId, sceneIds: [every scene of the sequence, in order] }`. Never one scene3d per scene, never the same place built twice in two files. A new scene of the sequence is ADDED to that file (`update_scene3d addShots` + `addActions`, its place added as a prop if it is new), never a new file. The action clock runs through the whole sequence: each scene's action starts after the previous scene's ends.

Never block a scene in a place that has no 3D set yet (it gets a generic room, and the user sees a broken partial result). The `previz3d` block lists the places that still need views or a set: do those first. The app shows the whole story as "building" until all of this is done, so do not stop halfway: finish the whole chain in one go.

## Create vs MODIFY: decide FIRST, every time

**DEFAULT = MODIFY the storyboard you're already working on. Create NEW only when the user EXPLICITLY asks for a new/separate/another storyboard.** (Wrong = duplicate tab + lost work, reported bug.)

The working storyboard is set by the CONVERSATION, not by focused tab: whichever you most recently created/saved/`read_file`'d in THIS conversation; track its `id`. Every follow-up ("rectifica", "añade un plano", a new reference photo, "itera") targets THAT storyboard even if the user focused another doc. Fallback ONLY when no storyboard is established in the conversation: the active document in `# WORKING AREA`. When in doubt and a storyboard is open → MODIFY. Never default to create.

## Flow: creating a NEW storyboard

1. **Invoke `screenwriting` first for the HIGH-LEVEL story** (rule 1a): develop the premise, the dramatic STRUCTURE and the SCENE MAP (the ordered list of scenes with each one's function/goal/location/characters) and the characters. The SHAPE of the structure is entirely screenwriting's call, per its own craft ("structure is a diagnostic, not a paint-by-numbers kit") — this flow never prescribes a shape, a template or an act count; a gag, a loop, a montage or a mood/product piece may carry no dramatic arc at all. **Then DELEGATE the scenes to the isolated `scene-writer` agent, IN ORDER through ONE continued conversation — scene 1 spawns the agent, every next scene is a "continúa" turn to that SAME agent (rule 1b(i-bis); NEVER parallel agents — that loses scene-to-scene continuity):** it writes each scene natively (`action`, naturalistic `dialogue`, the planos, `noCutBefore`, `sfx`/`music`, durations) with its own previous scenes in context; you TRANSLITERATE each output into the shots as it arrives (fallbacks per rule 1b(i)/(i-bis): fresh agent with the prior scene verbatim, or cinematic inline).
2. **Pick a UNIQUE id** (descriptive kebab; suffix `-v2`/date if collision-prone). Reusing an id = "new storyboard shows old shots" bug; on collision `save_storyboard` auto-renames and returns the new id, use it after.
3. **Build as a STRUCTURED OBJECT** (a tool argument, never hand-serialized JSON): id, name (NO aspect/format — it is NOT a storyboard property; see the schema note), `synopsis` (almost always), `continuity` LOCK (any story with physical logic), characters roster, lighting, stylePrompt `""`, scenes/shots with all editorial fields in user's language, durations. Carry reference photos into `references` (rule 5). Do NOT set `version`/`createdAt`/`updatedAt` or compute path.
4. **`save_storyboard`** with the object. On `success: false`, read `error`, fix that field, retry.
5. **Verify**: success true, AND if a reference photo was given, at least one `references` entry carries it; if missing, add and save again BEFORE moving on.
6. **`show_result`** with `resourceType: 'file'`, the returned absolute path, and the name (opens the visor tab). Tell the user it's ready (name + shot count) and ask for tweaks.

**From an EXISTING video** (not creative: 1:1 transcription): `read_file` the video FIRST (watch natively; never ffprobe/extract_frame/transcribe_audio), one shot per cut with real timecodes, verbatim dialogue; verify durations sum EXACTLY to `durationSec` and shot count == cut count before saving. Full flow: [references/from-video.md](references/from-video.md).

## Flow: modifying an EXISTING storyboard

🔴 **Rewrite or refine.** A radical change to a part of the script: rewrite that
part from zero, removing its shots and clips and creating the ones the new
version needs, with as much time as it takes. Refining a clip or a group of
clips: small changes inside them only. Clips the user locked stay untouched.

🔴 **Timing belongs to the MONTAGE.** Once a story has its 3D montage, each
shot's `duration` in the script is copied from the montage automatically (a
continuous take keeps one duration per shot, never the whole take on its
first shot). To change how long something lasts, change the 3D shot
(`update_scene3d` `durationMs`) or trim it on the montage; never edit the
script's `duration` to do it, and never ask the user about a script-vs-montage
time mismatch: the montage wins, always.

🔴 **The content sets the length, never the other way round.** "The montage
wins" says WHERE the duration lives, not that it is frozen. When a shot's
script changes (the user rewrites a clip, adds beats, a pause, a look), time
every beat of the new version at its real speed (lines by rule 6b, a look or a
silence as long as it really lasts) and give the shot that sum: lengthen it
and move everything after it later, so the video gets longer. Only when the
user set a fixed total runtime (an ad of exactly 30 s) is the time taken from
other shots instead (say which ones and by how much). NEVER keep the old
length and squeeze the new beats into it; "it still lasts 2.6 s" after adding
beats is the mistake. Report each changed shot's old and new length.

🔴 **Two layers per shot: `script` (seen) and the technical layer (hidden).**
The Script view shows ONLY each shot's `script`, plus `dialogue`. It is a real
screenplay paragraph: what happens, in present tense, with the beat and the
emotion, characters in CAPS. It carries NO measurements, speeds, distances,
seconds, slow-motion factors, lenses, camera talk, screen positions or physics
numbers. Everything precise lives in the hidden technical layer: `action`
(zero ambiguity, physics, positions, timings), `shot`, `camera`,
`composition`, `lighting`, `sfx`, `duration`, and the 3D. ALWAYS write both
when you author or change a shot; they must tell the same moment. Example: the
`script` says "THE_RUNNER sprints for the edge and throws himself into the
void. He crashes onto a boxcar roof and tumbles, the train dragging him
along"; the `action` keeps the 5 m/s, the take-off second, the slow-motion
factor, the landing point and the four turns.
When the user rewrites a `script` in the Script view, `get_storyboard` flags
the shot `scriptStale: true`: their text is the truth. Re-derive that shot's
technical layer from it (cinematic skill, `physics-of-motion`), adjust the
neighbouring shots it affects, update the 3D, and never reword their
`script`. A shot flagged `scriptMissing: true` (older stories) gets a `script`
written from its technical layer, touching nothing else.

🔴 **The user's change is the truth.** A change the user asks for (a pose, a
speed, a camera, a duration, an action) is carried into EVERY place that
describes that moment: the 3D scene AND the story script (`update_storyboard`:
`script`, `action`, `shot`, `camera`, `composition`, `duration`). The new
wording is never improvised: it is written with the
`cinematic-video-prompt-engineer` skill (poses, faces, acting, movement,
camera, lenses, staging), exactly like the rest of the story, and the 3D and
the take prompts follow that wording. The old script wording is what is out of
date: never warn that "the script says otherwise", never revert the change to
match it. Ask only when two of the user's own requests contradict each other.

0. **🔴 `activate_skill` the craft skills BEFORE touching anything** (rule 1) — `screenwriting`, `cinematic-video-prompt-engineer` AND `physics-of-motion`. ACTIVATE them; citing a skill in your reasoning is not using it.
   - **Both is the DEFAULT, not a judgement call.** The old wording split them by edit type (`screenwriting` only for "high-level story" edits) and it failed in practice: a review like *"revisa la historia, mira si la SECUENCIA es correcta, los planos y los tiempos"* is BOTH — whether the sequence works is story architecture (`screenwriting`), whether the planos and timings read well is scene craft (`cinematic`). Asked to judge or fix a storyboard, you cannot know which of the two you need until you have already looked with both.
   - **Any open-ended request activates both**: "revísalo", "mira si está bien", "mejóralo", "que quede fluido/cinematográfico", "corrige lo que consideres". So does any change to scene ORDER, scene COUNT, pacing across scenes, or the arc.
   - Skip a craft skill ONLY for a narrow, explicitly-scoped mechanical edit ("cambia esta palabra del diálogo del plano 4", renaming, fixing a path). When in doubt, activate both — the cost is one call, the cost of not doing it is a review done without the craft.
1. **`read_file` the working storyboard first** (conversation-established; active tab only as fallback). It may have been edited inline in the visor, always re-read. Parse it; **keep its `id` EXACTLY** (same id = in-place, new id = duplicate).
2. **CONTENT edits (changing field values) → `update_storyboard`, ALWAYS.** Send ONLY the deltas, addressed by scene/shot id: `{ id, set?: {…root…}, scenes?: [{id, set}], shots?: [{id, set}] }`. Never re-send unchanged fields "for safety" — every field that differs from disk counts as an edit and puts that shot's 3D previz out of date. The result's `previz3d.stale` lists exactly which 3D shots to re-block.
3. **SHOT-level STRUCTURE (add / remove / reorder shots) → ALSO `update_storyboard`.** It now carries `addShots: [{ shot: {…}, afterShotId? | sceneId?, index? }]`, `removeShots: ["sh4"]` and `moveShots: [{ id, afterShotId? | sceneId?, index? }]`, and it **renumbers the whole document for you** (including the `noCutBefore` shared-number rule). Never re-send the document to insert or delete a shot. `save_storyboard` is now only for: CREATING a storyboard, SCENE-level restructuring (adding/removing/reordering whole scenes), and id changes.
   - 🔴 **Why this matters, in real numbers:** a full document is 26k–37k characters the model must WRITE OUT token by token; the equivalent patch is 0.2k–4k. That difference IS the "editing a script takes forever" the user feels. A content-only full save is now REJECTED by the tool with the list of fields that actually changed — build the patch from that list.
4. `number` must stay sequential across ALL scenes (the shared number for `noCutBefore` continuations). `update_storyboard`'s structural ops do this automatically; only a `save_storyboard` full write makes it your job.
5. Verify `success: true`; on false, fix and retry. Don't tell the user it's done until it is. Visor picks up disk changes; no `show_result` for updates.
6. **Propagate to visual sheets (rule 10):** if rendered sheets exist, update affected cuadros (or re-render affected sheets) this same turn; never leave the panel grafico contradicting the saved storyboard.

## Self-check before EVERY save (hard gate)

Read your payload back; if any check fails, fix BEFORE saving:

1. `synopsis` filled (except a bare unconnected shot list).
2. `continuity` LOCK filled for any story with physical/spatial logic (invariants that, if broken, ruin the story).
3. Every physical action follows the `physics-of-motion` skill: its numbers, its full arc, and a shot long enough for them (activate it to review or edit such a shot). The script reads clean top-to-bottom: consecutive shots' `action` physically consistent (nothing broken in one shot yet whole in the next; nobody on the floor then on the object without a climbing shot; no shot in a place the script never moved to). Contradiction = the script is wrong: fix `action`, don't ship.
4. EVERY `action` passes the zero-ambiguity bar: could a stranger stage this exactly ONE way? Vague/atmospheric lines ("plano del producto", "el chico reacciona", "X girando sobre fondo negro") FAIL, rewrite. No exempt shots.
5. Carry-forward state restated in every shot where a non-default state still holds (rule 3).
6. `stylePrompt` is `""` unless the user's message literally requested a style (rule 4).

## Don't

- Call `generate_image` for shots (rule 11).
- Write storyboard JSONs outside `<project>/storyboards/` (the visor only watches that folder). Inside it, any of the three write paths above is fine.
- Fabricate fields not in the schema (`mediaRef`, `cacheKey`...).
- Write English into editorial fields; translate the user's text.
- Put `@handles` in `action`/`characters` text unless the user confirmed they exist in the gallery (visor strips them at compose time).
- Invent a `stylePrompt`; empty string is the default.
- Substitute a markdown table, text shot list, or hand-written JSON for the artefact: a table is NOT a storyboard.
