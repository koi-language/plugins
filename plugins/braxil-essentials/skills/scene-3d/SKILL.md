---
name: scene-3d
description: "MANDATORY before ANY 3D previz work — blocking a scene in 3D, building an animated storyboard / animatic from 3D, framing or re-framing a camera in a 3D scene, or preparing a 3D previz for real video (the generation itself is `previz-to-video`). It is the contract for the scene3d JSON (set, characters, blocking, shots) and the craft for turning storyboard shots into cameras. Activate together with `storyboard` when the previz comes from a storyboard. Triggers (any language): \"previz\", \"previsualización\", \"3D\", \"anima el storyboard\", \"animatic\", \"monta la escena en 3D\", \"bloquea la escena\", \"blocking\", \"cámara más baja/alta\", \"más cerrado/abierto\", \"plano 3D\", save_scene3d, update_scene3d, render_scene3d, add_scene3d_to_timeline, or a request arriving with a `[3D previz shot — …]` preamble from the timeline."
---

# 3D previz (scene3d)

Braxil blocks scenes in 3D and **Blender** renders them headless into animated
previews. The previews become:

- **the storyboard's Timeline view** — every storyboard scene as a live 3D
  set (free camera, every shot camera drawn in place) beside the picture, over
  the story's **montage**: one clip per 3D shot, in script order (see
  "Montage" below);
- **timeline clips** — `add_scene3d_to_timeline` lays shots down as ordinary
  video clips on any OTHER timeline (trim / slip / split / move work as on any
  clip; every re-render updates them automatically);
- **structure for real generation** — the shot's previz drives `generate_video`
  video-to-video so the real take keeps your camera and where each character
  stands, travels and faces. The figures have no limbs and their poses are
  abstract placeholders: the video model invents the real acting.

Never hand-write scene files: use `save_scene3d` (create / replace),
`update_scene3d` (patch), `get_scene3d` (read / list), `render_scene3d`
(styles + passes). The first render on a machine may download Blender
(~400 MB) — say so if it takes a while.

## 🔴 Craft skills for blocking and ANIMATING the scene (blender-skills)

Before blocking or animating a scene, activate with the Skill tool, next to
`physics-of-motion` (which stays THE authority on how things really move):

| Skill | For |
|---|---|
| `blender-skills:camera-cinematography` | Every scene: the shot cameras. Lens feel, composition (headroom, lead room, foreground / mid / background depth, no tangents at the frame edges), motivated moves and their speed, depth of field. Read its `references/` (lenses and composition, camera moves, DoF). |
| `blender-skills:animation` | Every scene with movement: TIMING and SPACING of each travel and action (anticipation before a start, ease in / out, arcs, overlap of a second body), and MECHANICAL animation of props (a door on its hinge, a lever, a wheel, a lid, a vehicle's parts). Its walk / run / combat cycles and rigs do NOT apply: the figures are position markers. |
| `blender-skills:lighting` | Choosing and tuning the scene's `lighting` (preset, direction, colour, intensity) to the story's mood and the place's photo. |

They speak of a "Blender MCP", keyframes, the Graph Editor and NLA strips:
here everything is the scene3d JSON through Braxil's tools
(`save_scene3d` / `update_scene3d`): a camera move = the shot's `camera`
(`move` + `speed` + `ease`, or `keyframes` for a move of its own, `lens`,
`dof` / `focus`); timing = the actions' times and speeds; a mechanical prop
motion = the prop's actions. Skip their export, NLA and render steps.
**The storyboard decides, they advise:** the lens, move and framing a shot
writes are applied EXACTLY (see "Camera: describe, don't compute"); their
craft fills in what the shot leaves open and makes it read well.

## The model: ONE set, ONE clock, N cameras

A **scene** = one place + its characters + their **blocking on a single
clock** (ms). A **shot** = one camera over a window `[startMs, startMs+durationMs]`
of that clock.

- 🔴 **Action and cameras are separate, and together they are the film.** `actions`
  is what happens and it runs on by itself. A shot is only a camera watching a stretch
  of it, and which stretch follows from story order and durations, one after the
  other: `startMs` is set for you. The film never goes back in time.
- So reordering, removing or resizing clips changes where we look from, never what
  happens. Never touch the action for one of these changes. Weigh what it does to
  the cameras around it and adapt them: `cameraCheck` lists the hand-keyed ones that
  now watch another moment, until you re-frame or confirm them.
- Change `actions` only when what happens must change. If it must really take longer,
  use `insertTime`; `timeMoved` gives how far each vehicle moved, so check anything
  that must meet it later, such as a landing on it. `camerasOutlastAction` warns when
  the last shots watch a world that has stopped: tell the user.
- A shot is played LIVE: Blender interprets its camera over the scene clock in
  the timeline (nothing is pre-rendered), so the window only decides where it
  cuts — trim / slip just move it. Outside its window the camera holds still.

## Coordinates

Metres. **x → right, y → into the set (towards the back wall), z → up**, floor
at z = 0, set centred on the origin. A room `size: [w, d, h]` spans
x ∈ [−w/2, w/2], y ∈ [−d/2, d/2]. "Front" of the set is −y (where a default
audience/camera sits), the back wall is +y.

Facing (`facing`, `turn` target) in degrees: **0 = looking towards +y (the back
wall), 90 = towards −x (left), 180 = towards −y (front), −90 / 270 = towards +x (right)**.
Prefer a TARGET over degrees: `facing: "luis"` (a character id), a prop id, or `[x, y]`.

## Scene shape

```yaml
scene:
  name: "Cocina — la discusión"
  aspect: "16:9"          # storyboard aspect
  style: clay             # clay (fast grey, default) | sketch (pencil lines, matches panels) | lit (EEVEE light)
  storyboard:             # link → animated cards
    id: <storyboardId>
    sceneId: <storyboard scene id>
  set:
    type: room            # room | exterior | empty
    size: [6, 5, 2.8]
    wallColor: "#c9c3b8"
    floorColor: "#7a7468"
    backdropImage: <abs path to the location plate>   # optional, shown on the back wall
    props:
      - id: table
        shape: table      # box cylinder sphere cone plane table chair sofa bed desk counter shelf cabinet door window lamp plant tree car building
        position: [0, 0.5]
        size: [1.6, 0.9, 0.75]
      - id: door
        shape: door
        position: [-2.95, 1.5]
        rotation: 90
  lighting: interior_warm # day overcast golden_hour sunset night interior_warm interior_cool rembrandt noir studio
  characters:
    - id: marta
      name: Marta
      characterId: <saved Braxil character id, if any>
      position: [-2.6, 1.5]
      facing: table
      color: "#c0694a"    # tints the figure (keeps the cast apart)
      height: 1.68
    - id: luis
      name: Luis
      position: [1, 0.6]
      facing: marta
      pose: sitting
  actions:
    - character: marta
      type: walk          # walk run turn look_at pose sit stand lie jump
      to: [-0.6, 0.9]
      startMs: 0
      endMs: 2400
      face: luis
    - character: luis
      type: stand
      startMs: 2600
      endMs: 3400
  shots:
    - id: sh1
      storyboardShotId: <storyboard shot id>
      startMs: 0
      durationMs: 3000
      camera:
        subject: [marta, luis]
        shotSize: wide
        lens: 24
        height: eye
      move: dolly_in
    - id: sh2
      storyboardShotId: <storyboard shot id>
      startMs: 2400
      durationMs: 2500
      camera:
        subject: luis
        shotSize: medium_close
        lens: 50
        ots: marta        # over Marta's shoulder
```

### Camera: describe, don't compute

Give **intent** and let the builder solve the position:

| field | values |
|---|---|
| `subject` | a character id, or a list for a two-shot |
| `shotSize` | `extreme_wide` `wide` `full` `medium_full` (american) `medium` `medium_close` `close_up` `extreme_close_up` |
| `angle` | degrees around the subject from ITS facing: 0 frontal, 30–45 three-quarter, 90 profile, 180 from behind |
| `height` | `eye` · `low` (contrapicado) · `high` (picado) · `overhead` (cenital) · `ground` · or metres |
| `ots` | character whose shoulder we shoot over (reverse shots) |
| `lens` | mm. 18–24 wide/space, 35 natural, 50 dialogue, 85–135 intimate/compressed |
| `dof` | true → shallow focus (the preview and the renders both blur by the real lens + `fstop`, default 2) |
| `focusOn` | what is sharp for the whole shot: a character id or a prop id |
| `focus` | a FOCUS CHANGE inside the shot (rack focus): `[{t, target}]`, `t` = ms from the shot start, `target` = character / prop id; the focus travels between the keys |

Only for a very specific composition give `position: [x, y, z]` + `target`
(a point or a character id). Camera moves: `move` = `static` `dolly_in`
`dolly_out` `truck_left/right` `pan_left/right` `tilt_up/down` `crane_up/down`
`orbit_left/right` `zoom_in/out` `follow` (re-frames on the subject every few
frames) `handheld`, always as `{ type, speed }`:

| `speed` | travel | turn (pan/tilt/orbit) |
|---|---|---|
| `very_slow` | 7 cm/s | 2.5°/s |
| `slow` (default) | 18 cm/s | 6°/s |
| `medium` | 40 cm/s | 14°/s |
| `fast` | 90 cm/s | 30°/s |

Moves run at CONSTANT speed (a dolly on rails); add `ease: true` only when the
shot asks for a soft start/stop. `amount` (metres / degrees / zoom factor)
overrides the speed when the shot gives an explicit distance.
`keyframes: [{ t, position, target, lens }]` (t = ms from the shot start) is the
fully explicit fallback.

**Cameras edited by hand on the stage are keyframes.** The user can drag a
camera, its aim and its path points on the timeline's 3D stage, change its
focal length and add cameras; Braxil saves that as the shot's `keyframes`
(and drops `move`). Those keyframes ARE the user's camera: keep them on any
other edit, and re-frame such a shot by editing its keyframes, never by
replacing them with a `move`. `camera.focusKeys` `[{t, d}]` (ms from the shot
start, metres) is focus pulled by hand — it replaces `focus` / `focusOn` for
that shot; keep it. Likewise `camera.lensKeys` `[{t, mm}]` is the zoom keyed
by hand (it overrides the `lens` of the keyframes). And `camera.lensKit` `{name, min, max}` is the lens on
the camera for the whole shot (a prime has min = max; zoom stays inside it).
A shot with `inMontage: false` was taken out of the story's montage by the
user: leave it out, do not put it back.

**Every object must read as what it is.** The video model recognises things
from the grey previz: a car built as a flat box comes back as anything. Use the
library shape (`car`, `racecar` for open-wheel / Formula 1, `van`, `truck`,
`bus`, `motorbike`, `bicycle`, furniture…) and, for what the library lacks, a
`group` whose parts give its telling silhouette (wings, wheels, cabin, mast…),
at real size. Never a bare `box` for an object with a shape of its own.

**Card models — the 3D of a place / object lives on its card.** A saved
location's `model` is THE 3D set of that place; a saved object card's `model`
is THE 3D model of that object. The scene tools put them on every scene by
themselves (`set.model` from the storyboard scene's location, `prop.model` for
each prop that is a roster object) and keep them in sync: rebuilding a model
(same id) or attaching another one to the card updates every scene that uses
it, its renders and its live stage. So: model a place / object ONCE, with
`build_model3d` + `locationId` / `objectId`, and never paste card model ids
into scenes. **A place with reference photos is modeled as the location's
set** (model-builder, the photos with their cameras as references): that is
how the set matches the photos; then `set.photoCams` checks it in the scene.

**Modeled assets (`model`).** When an object or a place must look like ITS
reference photos (the hero car, a specific street or circuit, a landmark),
it is modeled once with `build_model3d` (skill `3d-modeler`, agent
`model-builder`) and used by id. 🔴 Modeling ALWAYS activates the
`blender-skills` craft skills first (`blender-skills:blender-modeler` + the
discipline: `archviz` / `environment-artist` for a set (+ `prop-artist` for
its detailed furniture), `vehicle-artist` / `hard-surface` / `prop-artist`
for an object; `materials` + `lighting` at the materials pass; with photos also
`blender-skills:blender-director` and its photo-match guide
`reference-image-match.md`), as `3d-modeler` details; Blender goes through
Braxil's tools (`build_model3d`), not their MCP. The tool places, fits,
colours and lights the parts itself (`"at": "auto"`, the room included):
2–3 builds. Used by id: a prop `{ shape: "racecar", model: "<id>", … }`
(the model replaces the library shape at its modeled size; `size` scales it
uniformly) or `set.model: "<id>"` (replaces the procedural floor / walls /
ceiling; the set model is in scene coordinates). `get_model3d` lists what
exists: reuse it in every scene of that place / object.

**Vehicles drive, people ride.** Move a vehicle with `drive` actions (`prop`,
`to`, times — chain legs for curves, about one waypoint per second; it turns
nose-first along the path) and seat its driver / passengers with `ride`
(`character`, `prop`; no times = the whole scene). Never fake it with a
character running while "holding" the vehicle.

**One action clock per scene.** Actions run on the scene clock once; the
shots are only windows on it (who sees the action, from where). Never
re-time the action to fit a camera, and never repeat a moment in two shots
that follow each other — shot windows of a scene follow on from each other.

### Translate EVERY storyboard field — this is what makes the previz match

The script of each shot has `shot`, `camera`, `composition`, `lighting`,
`action`. Map ALL of them, field by field — a vague "dolly_in, 35mm" is not a
translation of a paragraph:

| storyboard field | scene3d |
|---|---|
| `shot` ("MCU frontal, ligero contrapicado", "WS altura de pecho") | `camera.subject` + `shotSize` + `angle` + `height` |
| `camera` ("Dolly In muy lento, 35mm", "Rack Focus de A a B", "Estática") | `move` + `speed`, `lens`, `focus` / `focusOn` + `dof` |
| `composition` ("descentrado al tercio izquierdo con aire a la derecha", "en primer término, de espaldas y desenfocadas, tres personas enmarcan…") | `frame.at` for the subject, `ots` / foreground characters placed between camera and subject, `dof` |
| `lighting` ("luz de ventana desde la izquierda del cuadro", "contraluz que dibuja un filo") | `light` on the FIRST shot that describes it: `key` (`screen_left`, `back`…), `quality`; later shots only `rim` |
| `action` | ONLY positions, facing, sit/stand, and object interactions (`hold`/`grab`/`give`/`put`/`kick`) |

The light belongs to the SCENE, fixed in the world: the key (direction,
quality, colour, intensity) is read from the first shot with a `light`,
against THAT shot's camera, and every other shot keeps it — cutting to
another camera never moves the sun or the window. A later shot's `key` /
`quality` is ignored; its `rim: true` (a camera-side accent) is honoured.
So write the key on the shot that best establishes the place (usually the
first wide), in that shot's screen terms.

ALWAYS frame declaratively (`subject` + `shotSize` + `angle` + `height` +
`frame.at`), never by guessing `position`/`target` coordinates — the solver
keeps the camera inside the room and clear of furniture; guessed coordinates
don't. Explicit `position` only for a frame the vocabulary can't express.

### Be faithful to the shot description — every word

The previz is only useful if it shows THE shot that was written. Translate
every descriptor, not just the move type:

- speed words → `speed`: "muy lento / imperceptible / muy suave" → `very_slow`,
  "lento / suave / continuo" → `slow`, "normal" → `medium`, "rápido / brusco" → `fast`;
- "dolly / travelling / push in" (the camera MOVES) ≠ "zoom" (the lens changes):
  never use `zoom_*` for a dolly or vice versa;
- the lens written in the shot (35mm, 85mm…) → `lens`, exactly;
- "profundidad de campo corta / bokeh / foco en X" → `dof: true` + `focusOn: X`;
- "rack focus / cambio de foco / el foco pasa a… y vuelve" → `dof: true` +
  `focus` as a LIST of keys, never a single target: e.g. "rack focus al fondo
  y vuelta a la manzana" in a 2.5 s shot = `[{t:0,target:apple},
  {t:600,target:apple}, {t:1050,target:frutera}, {t:1550,target:frutera},
  {t:2050,target:apple}]` (hold, travel ~450 ms, hold, travel back);
- framing ("altura de pecho", "ligero contrapicado", "perfil tres cuartos",
  "descentrado") → `height` / `angle` / an explicit `position`.

If a descriptor has no field, choose the closest and say so in one line.

## The previz is PART of the storyboard (mandatory)

Every storyboard shot must have a 3D shot built from its CURRENT content. The
storyboard tools (`save_storyboard`, `update_storyboard`) and the scene3d tools
return a `previz3d` block whenever that is not true — shots `missing`, `stale`
(the storyboard shot changed since its 3D shot was built) or `orphans` (3D
shots whose storyboard shot was deleted). When you see it, bring the previz back
in sync BEFORE telling the user you're done:

- missing → add the shots (`update_scene3d addShots`, or `save_scene3d` for a new scene);
- stale → re-block ONLY those shots from the new description; if the change
  doesn't touch the blocking (e.g. reworded action, same staging) use
  `update_scene3d { confirmShots: [...] }`;
- orphans → `removeShots`.

**Speed:** storyboard scenes are independent sets. Delegate each one that needs
work to a `previz-creator` subagent — ALL IN PARALLEL, in ONE message with one
Agent call per scene (brief: storyboard id, storyboard scene id, scene3d id if
any, what to do: build / re-block shots X / rebuild the set from new photos).
Never block scenes one after another yourself. Each scene renders all its
cameras in one Blender pass and the cards appear as they land.

## Characters = toy figures (they act simply)

Everyone is a TOY FIGURE, like a film shot with toy figures: a big round
head with a face printed on it (TWO EYES that say where the person looks,
brows and a mouth that show the emotion), a rigid block trunk dressed with
the details of its clothes (lapels, collar, buttons, pockets, belt), two arms
bent at the elbow with round hands, two legs in shoes planted on the floor. 🔴 **Each one is built as WHO THEY REALLY
ARE** through its `look` (schema in the scene3d contract): build (man /
woman / boy / girl / baby), skin, hairstyle and hair colour, facial hair,
headwear, top (with what is worn under an open jacket), bottom, shoes and
accessories, every colour as hex. A policeman wears the peaked cap, the
uniform and the tie; a builder the hard hat, the reflective vest and the
gloves; give each top the `trim` colour of its real details (dark lapels on a
beige jacket, a white collar) and `pattern: "stripes"` when it is striped, so
the costume reads as the real one, never one flat colour; a girl in a green dress and a bob reads as her at a glance.

The look lives on the CHARACTER CARD (`save_character`, field `look`), so
every scene builds that person the same: a scene character linked to its card
(`characterId`, or its name in the story's cast) takes it by itself. Before
blocking, check each cast member's card: when it has no `look`, WRITE one
from what the card says and shows (its description, sex, age, its sheet's
clothes and hair) and save it on the card. Extras with no card (a crowd, a
passer-by) get their own `look` on the scene character, varied the way real
people are (different builds, hair and clothes), never all the same. **The trunk never bends** (crouching tips it over the planted boots).
The arms, bent at the elbow, swing only forwards / backwards at the shoulder
(never out to the sides): to hold / grab / give an object, for a body pose,
and for the GESTURES the script gives. They exist to say WHERE each person
is, which way they face / look, the body POSE of the moment, and how they
play the script, simply:

- 🔴 **Every line of dialogue is a `speak`** on the character who says it,
  from when they start to when they finish (the mouth moves syllable by
  syllable; the shot's duration shared among its lines as they are said).
  Each `speak` lasts the real time to say it: about 2.5 words per second,
  +0.3 s per pause, +0.5 s between speakers (golden rule in `story`). A line
  that does not fit its shot is never squeezed: the shot gets longer.
- **A gesture the script gives is a `gesture`**: an arm (or both) raised
  forward by `raise` (a hand to the chest, an open hand stressing a line,
  pointing, a hand up, both arms up), `move: "beat"` for the small rhythmic
  swings of someone talking with their hands, `"wave"` to wave. Only what the
  script says or clearly implies, never fidgeting.
- An `expression` on every beat where what they feel changes.

No walk cycles (a walk glides), no nods or shrugs: the video model performs
the rest from the script. Never try to fake limbs with props or extra
volumes. Interactions with an OBJECT still exist, with no arm to show them:

- `hold` (the coach holds the ball at chest / chin / waist — the prop floats
  where the hands would be, in front of the body),
- `grab` (the prop jumps to the body and stays), `give` (it passes to another
  character), `put` (leave it somewhere), `kick` (sends the prop `to` a point).

Everything else in an `action` line ("asiente tres veces", "sonríe",
"manos en los bolsillos") is performance: leave it to the video model.

A jump is the one exception, because it changes where the body is: use
`{ character, type: "jump", to: [x, y, z], startMs, endMs }`. The rigid body
flies a real ballistic arc and lands (no crouch); the duration sets the height (about 1 s is a
strong leap). Give `z` when landing at another height. Someone on a raised
surface (a bridge, a train roof) is a character with `position: [x, y, z]`;
walks and jumps stay at that height unless `to` has its own `z`.

### Real physics (🔴 nothing superhuman)

The rules per situation (running, jumping, falls, moving surfaces, fights,
vehicles, objects, several bodies, water) live in the `physics-of-motion` skill:
🔴 activate it whenever a shot holds real physical action, and run its method.

A body that loses its footing is an **impact**, simulated with real physics:
`{ character, type: "impact", contact:"feet"|"left_side"|"right_side"|"back"|"front"|"head", speed, startMs, heading?, facing?, fallSpeed?, friction?, to? | offset?, tolerance?, restPose?, surfaceZ?, aboard?, slowMotion? }`.
How it turns comes from what touches first; `endMs` and where it rests come out of
the simulation (`simReport`). `to` / `offset` ask for a destination and it repeats
until it gets there; `reached:false` means that spot is impossible. It simulates a
flat surface: no roof edges, gaps or obstacles, so keep the path clear of them.
`slowMotion` slows this body only: divide every vehicle's speed in the shot by the
same factor. Use the older **tumble** only when an impact cannot do it:
`{ character, type: "tumble", to, startMs, endMs, aboard?, roll?:"forward"|"backward"|"side", turns?, pose? }`.
The figure really turns over along one line, its speed dying off to zero at
`endMs`, and ends in `pose` (default `lying_front`). `aboard` makes the stop
relative to a moving vehicle, with `to` in world coordinates. Distance and time
come from `v²/(2a)` and `v/a` at about 5 m/s²: never a slide in a held pose or a
chain of short walks.

Everything moves the way it really can, unless the script explicitly asks for
a superhuman feat. Work the numbers out from distance and time:

- **Walk** 1.2-1.8 m/s. **Run** 3-6 m/s (a tired or ordinary person), 7+ only
  an all-out sprint, never above ~10 m/s. A run of 20 m takes 4-6 s, not 1.
- **Jump**: the arc comes from the DURATION (gravity sets the height). Air time
  0.5-0.7 s, so a jump action lasts ~1.1-1.3 s; the body rises 0.5-0.9 m and
  a running jump covers 2-4 m. A longer duration is a higher jump, never a
  slower one. Dropping more than ~4 m hurts a person.
- **On a moving vehicle** (a train roof, a deck): walks and jumps are in world
  coordinates, so they include the vehicle's travel; add `aboard: "<propId>"`
  so only the person's own effort is judged, and keep THAT effort human.
- **Vehicles** at their real speeds (bicycle ≤ 16 m/s, car ≤ 70, motorbike ≤ 60,
  bus ≤ 35). **Falling things** take √(2h/9.81) s to drop h metres (2 m ≈ 0.64 s);
  a kicked ball flies ~20-30 m/s.

- **Body cadence**: a walking step takes ~0.5 s (~2 steps/s, 0.6-0.8 m each;
  backwards shorter and slower), a running stride ~0.33 s (~3/s). "Two steps
  back" is ~1 s, not 0.45. **Pose changes take time on screen**: getting up
  from lying ~1.5-2.5 s, from a knee ~0.8-1 s, sitting down ~0.7-1 s, lying
  down ~1 s, a fall ~0.5 s; or put the switch on a cut. A body that is lying,
  sitting or kneeling does not travel unless it slides or rolls off momentum
  (slowing down) or crawls, and the script says so.
- 🔴 **Inertia**: a body off its feet (falling, sliding, rolling, thrown) keeps
  its direction and only slows down, steadily, until something acts on it. Its
  path is ONE straight line or smooth arc and its heading ONE slow turn. It
  changes only at an event the script states and the viewer sees: a blow, an
  obstacle, a hand gripping a seam. No event, no change. NEVER weave the path
  or flip `face` leg by leg to fake "swinging", "tumbling" or a rough slide: a
  zigzag with no cause is physically impossible, and the video copies it. When
  the script's wording asks for that, the wording is what gets fixed. The same
  on a moving vehicle: judge the line relative to the vehicle (`aboard`).

`save_scene3d` / `update_scene3d` (and `prepare_scene3d_video`) check this and
return `physics.warnings` plus `physics.motion`: every movement's distance,
time, speed and natural step count, and every pose change with its duration.
🔴 Fix every warning, then reconcile `motion` with what the script SAYS for
those moments (counted steps or strides, "slowly", "in one leap", how long
getting up takes): they must match exactly. Do it yourself, no question asked:
re-time the 3D when the script is right, or rewrite the wording with the
`cinematic-video-prompt-engineer` skill when the 3D timing is right. Ask the
user only when the fix would change something they decided (a shot length, a
cut, an action they asked for), saying both options with their numbers.

**A person is ALWAYS a character.** NEVER build a person as a prop or `group`
of body parts, NEVER swap "pose" statues, and NEVER hide things with a
near-instant `drive` to a far point: every swap reads as a teleport in the
previz, and in the video made from it. A character may change place abruptly
only exactly on a cut between shots. Before delivering a shot with a jump or a
fall, step through its frames: the body must move continuously.

`color` only tints the clay so the cast stays apart; `height` sets the build.
Characters are rigid figures (head with two eyes + one rigid column, no
limbs). The figure says WHERE the actor is and, as exactly as a rigid body
can, the **body pose of each moment**, held still: a pose only lowers or
tilts the whole column — seated / riding / driving sinks it into the seat,
kneeling / crouching / sitting on the ground sinks it so the head is at the
real height, lying lays it down. Walks and runs glide and a jump is the
whole body on its arc; it speaks (`speak`), gestures with its arms (`gesture`)
and shows what it feels (`expression`) as the script says.

🔴 Match the pose to the script in EVERY shot, as precisely as the library
allows. Poses: `standing` (default), `sitting` (chair), `riding` (motorbike,
bicycle, horse: `ride` picks it by itself), `driving` (car, van, truck: also
automatic), `lying` (flat on the back), `lying_front`, `lying_side`,
`on_elbow` (lying, raised on one elbow; `side` picks which),
`sitting_ground`, `kneeling` (one knee down), `kneeling_both`, `crouching`,
`all_fours`. Set the starting one with `pose` on the character; change it with
`{ character, type: "pose", pose, startMs, endMs }` (`sit` / `stand` / `lie`
are shortcuts): the body switches in ONE step at `endMs`, no in-between, so
put the switch on the cut or at the moment the script lands in the new pose.
Never leave someone standing when the script has them seated, riding, lying,
kneeling or getting up from the floor.

A hand-placed camera (`position` / `target` / `keyframes`) is aimed for the
pose the figure had when you placed it: after changing a pose, frame the shot
with `subject` + `shotSize` (the solver aims at where the head really is, and
for a body lying down it shoots from above the face) or re-aim it.

## Places and objects: AS FAITHFUL TO THE PHOTOS AS POSSIBLE (MANDATORY)

🔴 When the place or an object has reference images (storyboard scene/shot
`references`, the plate / photos / views of its saved location — 
`previz3d.layout` lists them — object cards, photos the user gave), the 3D
set and its objects MUST reproduce those images as faithfully as the tools
allow. A generic room "of the same kind" is a FAILURE: the user must
recognise THE room of the photo at a glance, from the photo's own viewpoint.
READ every image before blocking, and work from it, never from the scene's
text description:

1. **Inventory.** List EVERY object visible in each photo, big and small:
   furniture, curtains, rugs, plants and pots, shelves, pictures / maps on
   the walls, lamps, things on the window sill or the desk. Each one goes in
   the set (library shape or a `group` with its real silhouette). Nothing is
   dropped because it is "decoration".
2. **Nothing invented.** No object, door, window or furniture that the photos
   don't show. Only what the action needs and the photos can't show (the
   wall behind the photo's camera) may be added, consistent with the rest.
3. **Geometry.** The room's proportions and shape; WHICH wall each window
   and door is on, its width, height and sill height; each object's position
   measured against the walls and its neighbours (the desk under the window,
   the wardrobe to its right, the bed against the right wall, its headboard
   on the back wall…), its orientation and its REAL dimensions.
4. **Colour.** `wallColor`, `floorColor` and each prop's `color` sampled from
   the photo (pale blue walls, light oak floor, white bed linen, pink rug):
   never the default beige / grey when the photo shows another colour.
5. **Photo cameras (`set.photoCams`), MANDATORY.** For EVERY photo of the
   place, estimate where it was taken from, in the scene's metres, and save it
   with the set: `{ image, camera: { position, target, lens } }`.
   - `lens` from the field of view: a phone's main camera ≈ 26 mm, an interior
     shot that shows two walls and the corner ≈ 16–20 mm, a normal view ≈ 35–50;
   - `position`: where the photographer stands (usually against the wall
     opposite what the photo shows, ≈ 1.4–1.6 m high);
   - `target`: the point at the centre of the photo.
   Lay the room out FROM the camera: the wall the photo faces is the wall in
   front of that camera; what is on the left of the photo is on the camera's
   left. Each save / update / render then returns a **photo check**
   `[photo | the set from that camera | both blended]`, attached as an image.
6. **Match ON the photo.** In the blend the set must sit on the photo: room
   corners on the photo's corners, the door / window on their openings, every
   piece of furniture outline over outline, the same colours. If everything is
   off the same way, the camera is wrong → fix `photoCams`; if one thing is
   off, move / resize it. Repeat `update_scene3d` until the blend matches. A
   set is NOT done while its photo check shows a wall, door, window or big
   piece of furniture in the wrong place. Then check the shot sheets too.
7. Set `set.layoutFrom` to all the reference images you matched.

The same applies to every object with references: its proportions, parts and
colours come from its photos / card views, measured, not guessed. A prop that
is a story object (`object`) with a modeled `model`: set its `modelFrom` to the
object card's views the model was built from (the sheet's three crops,
`threeQuarter` / `front` / `side`, plus any extra views). When the card gets
new views, `previz3d.objects` lists the prop: rebuild the model from ALL the
views, save it on the card and update `model` + `modelFrom`. When the library
shapes and groups cannot get close enough to the photo (a very particular
room, a distinctive object), model it with `build_model3d` (skill
`3d-modeler` + the `blender-skills` craft skills it requires) instead of
settling for an approximation.

Pick a shot's camera from the photo's own viewpoint when the storyboard shot
frames the place the same way. When NEW reference images arrive later (the
user attaches a photo of the real location — "it's an imperial salon, not a
room"), the scene's `previz3d.layout` flags it: rebuild / adjust the set from
them, never keep the generic one. Without images, still furnish the place with
the objects the action needs plus a few that orient the viewer (doors,
windows, the big furniture), all at real size.

## From a storyboard (the main flow)

🔴 **Places first (strict order).** The places are built before any scene
is blocked in them: their location cards, their views
(`generate_location_plate`), then their 3D sets (one `model-builder` per
place, all in parallel; WAIT for all of them). Only when every place of the
story has its set do the `previz-creator`s block the scenes. The `previz3d`
block lists the places still missing views or a set (`places`, with the
story scenes set in each). A big place (a street, a square) is modelled
faithfully in its PLAYING AREAS (where each scene plays, each area with a
view of its own), and each scene is blocked THERE, never in a part of the set
no picture shows.

**Before blocking:** when the story has places or key objects with
reference photos (saved locations, photos the user gave, a specific
vehicle, and EVERY entry of the storyboard `objects` roster: the views of its
object card (`objectId` → `<project>/objects/<id>.json`, its `views` (the sheet's
three crops first) + `photos`)
are its references; a legacy entry without a card uses its `image`), spawn
one `model-builder` per place / object, all in parallel, and wait for their
ids; then pass those ids to the previz-creators so the sets and props use the
models. Each model-builder gets the card it models (`locationId` /
`objectId`), so the model lands on the card and every scene takes it from
there; when a card already has a `model`, it is reused (rebuild it only on
new references or when the user asks). Vehicles and machines the story is
about (a train, a motorbike) are never skipped: they matter as much as the
set and the cast. Each prop that IS a roster object carries
`object: <its roster name>` (and `model: <id>`): that is what puts its
object card's sheet and views (or its legacy `image`) on the real-video takes. Secondary objects and extras stay library
shapes. Modeling, blocking and rendering the previz are local and free: never
ask the user for permission to do them.

1. `get_storyboard` → its scenes, shots, aspect, characters, locations.
   If `get_scene3d { storyboardId }` already lists scenes, UPDATE them; never duplicate.
2. **One `save_scene3d` per storyboard scene** (a scene = one set).
3. Set: if the scene has reference images of the place, reproduce them as
   faithfully as possible (section above: inventory, nothing invented,
   geometry, colour, `photoCams` and its photo check until the blend matches). Otherwise size the room to the action (a kitchen ~5×4 m, a
   bar ~10×8 m) with the props the action touches plus the ones that orient the
   viewer, at real size.
4. Characters: one per cast member present. `characterId` from the storyboard
   roster; `color` (wood tint) / `height` from their descriptions.
5. Blocking: read the shots IN ORDER and write the action once on the clock —
   entrances, crosses, sits, turns, looks. Durations come from the shots
   (`duration` seconds × 1000).
6. Shots: one per storyboard shot, `storyboardShotId` set, window on the clock
   (consecutive). Translate the shot field:
   "PG / plano general" → `wide`, "PE / plano entero" → `full`, "PA / americano" → `medium_full`,
   "PM / plano medio" → `medium`, "PMC / plano medio corto" → `medium_close`,
   "PP / primer plano" → `close_up`, "PPP / detalle" → `extreme_close_up`;
   "contrapicado" → `height: low`, "picado" → `high`, "cenital" → `overhead`,
   "escorzo / sobre el hombro" → `ots`; movement → `move`.
7. **Review** (see "Review loop"): every returned sheet against its script;
   fix with `update_scene3d` until they match, then tell the user the cards
   now play on hover.

Keep the 180° rule: for a two-person exchange keep every camera on the same
side of the line between them (same sign of `angle` relative to each subject).

## A change to the place goes to the place

🔴 **A change to a PLACE is made in the place, never only in one scene's 3D.** When the user adds, removes or changes something that belongs to a place ("pon en la cocina una olla con espaguetis", "quita esa mesa", "la pared roja"), the place's card is the source of truth, and ALL of it changes, in this order: (1) its `description` (`save_location`); (2) its 3D set: rebuild the card's `model` with the `model-builder` agent (same id, `locationId`), so every scene in that place gets it; (3) EVERY view (plate) of the card that shows that spot: `generate_image` in EDIT mode on that view with the change (the same exact resolution), then `save_location` with the new path in that entry of `views`; (4) the scenes: they take the set from the card; re-check the shots that see the change. Only something that belongs to ONE moment of the story and is not part of the place (an object a character brings in and takes away) is a prop of that scene. When unsure, it is the place. Never leave the 3D, the card and its pictures saying different things. (Activate `locations` for steps 1 and 3.)

## Edits (incl. the timeline's floating bar)

A request with a `[3D previz shot — scene3d id …, shot id …]` preamble targets
that shot. "Plano N" / "shot N" from the user is the story's shot
`number`, the one drawn on the timeline clip and by its camera on the stage (a
continuous take shares one number), NOT the shot id (`sh6` can be "plano 5"). `get_scene3d` first, then the SMALLEST `update_scene3d` patch:

- framing / lens / camera height → `shots: [{ id, set: { camera: { … } } }]` (camera merges one level deep);
- move → `shots: [{ id, set: { move: … } }]`;
- "que entre por la derecha" / blocking → `characters` / `addActions` / `removeActions`;
- "más largo" → the shot's `durationMs` (and the actions it contains).
- More happens in a shot, or the user says to lengthen what it needs → first
  time each beat of the script at real speed, sum them, and that sum is the
  shot's `durationMs`. Then move everything later on the scene clock by the
  difference: actions, vehicle legs (a train keeps its speed, so it travels
  further), other shots. Never fit new content into the old window: a shot or
  montage that keeps its old length after a big change is a mistake unless the
  beats really fit. Report each changed shot's old and new length.

Unchanged shots are never re-rendered; the timeline clips and storyboard cards
update by themselves. Don't call add_scene3d_to_timeline again for an edit.

🔴 **Rewrite or refine: two different jobs.** When the user changes a part of the
script radically, rewrite that part from zero: remove its shots and clips and
create the ones the new version needs, with as many shots and as much time as it
takes. The old shots, clips, durations and blocking are not a starting point to
preserve. Only when the user refines a clip or a group of clips make small
changes inside them, keeping the rest as it is. Clips the user locked stay
untouched in both cases.

🔴 **The user's change is the truth.** A change the user asks for (a pose, a
speed, a camera, a duration, an action) is carried into EVERY place that
describes that moment: the 3D scene AND the story script (`update_storyboard`:
`action`, `shot`, `camera`, `composition`, `duration`). The new
wording is never improvised: it is written with the
`cinematic-video-prompt-engineer` skill (poses, faces, acting, movement,
camera, lenses, staging), exactly like the rest of the story, and the 3D and
the take prompts follow that wording. The old script wording is what is out of
date: never warn that "the script says otherwise", never revert the change to
match it. Ask only when two of the user's own requests contradict each other.

## Montage: the storyboard's own timeline (automatic, both ways)

**Merging shots into ONE** ("fusiona los planos 4 y 5", or "Delete Through
Edit" on the cut between two 3D clips): `update_scene3d { id, mergeShots:
[ids] }`. The FIRST shot keeps its own camera over the whole window (the
action already runs on the scene clock), the others leave the scene and the
story, and the story's first shot absorbs their action / dialogue / sound.
Then rewrite that merged script wording with the
`cinematic-video-prompt-engineer` skill so it reads as one shot seen through
the first camera.

🔴 **Timing belongs to the MONTAGE.** Once a story has its 3D montage, each
shot's `duration` in the script is copied from the montage automatically (a
continuous take keeps one duration per shot, never the whole take on its
first shot). To change how long something lasts, change the 3D shot
(`update_scene3d` `durationMs`) or trim it on the montage; never edit the
script's `duration` to do it, and never ask the user about a script-vs-montage
time mismatch: the montage wins, always.

Each storyboard has ONE montage timeline (`role: "storyboard"`), created and
kept by the engine — never build it yourself and never `add_scene3d_to_timeline`
a storyboard's shots onto it. V1 holds one clip per linked 3D shot, in script
order, a live window on the shot's scene clock. It follows every save (new
shots join, windows and order track the script), and the user's edits on it
flow back: a trim / slip changes the storyboard shot's `duration` and the 3D
shot's window, a reorder reorders the storyboard's shots and scenes. Its id:
`get_scene3d { storyboardId, storyTimeline: true }` → `storyTimelineId`.

When the user is on that view, the WORKING AREA names the 3D shot they picked —
"este plano", "la cámara", "que entre antes" mean that shot: the smallest
`update_scene3d` patch, then the review loop.

## What each camera sees (internal continuity)

Every rendered shot carries `preview.inFrame` (mirrored on the storyboard shot
as `_preview3d.inFrame`): the characters (id, name, `characterId`, `share` =
fraction of the frame height they fill, `x` = horizontal screen position 0–1)
and props the camera actually sees over its window, computed from the 3D. It
is the per-shot traceability the old continuity matrix kept by hand — use it
internally (which references a generation needs, who is where on screen); the
user never sees it as a table.

## Look and passes

One look: **lit** (clean real-time EEVEE — real light, shadows, focus; day
scenes under Blender's physical sky). `passes: ["depth", "mask"]` adds
structure videos: depth (white =
near) and mask (each character a flat colour in `characters[]` order:
red, green, blue, yellow, magenta, cyan).

## Review loop (mandatory, every time)

`save_scene3d` / `update_scene3d` / `render_scene3d` return `review`: for each
rendered shot its storyboard `script` and a 3-frame sheet (start | middle |
end) attached as an image. LOOK at every sheet and check it against its
script before moving on — framing, angle, lens, the camera move between the
three frames, composition (screen positions, lead room, foreground), staging
and props, light direction. A shot is done only when its sheet matches; fix
with update_scene3d and look again (max 3 rounds per shot). Report anything
the vocabulary can't express.

## Generating the real shot from the previz

The 3D is the SOURCE of the real video: each take is rendered FROM it and
lands on the same clip(s). "Pásalo a vídeo" on one 3D clip, on several, or on
the whole montage: activate **`previz-to-video`** and follow it (resolution
asked first, `prepare_scene3d_video`, the take prompt, review, landing). Never
improvise that flow from here.

## 🔴 Video only when the user asks

Generate or regenerate real video ONLY when the user's latest request asks for
it. Recalculating, fixing or approving the 3D is not that request: show the 3D
and stop. Out-of-date takes, a stale clip or an earlier "make the video" never
authorize a new one. Say in one line that the take no longer matches the 3D,
and wait.

## Limits (say them when relevant)

Characters are rigid figures (head with eyes + one column, no limbs) that hold a pose but never act; props are simple
volumes unless modeled with `build_model3d`. Previz is for space, timing, camera and staging — not for look.
