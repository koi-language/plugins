---
name: 3d-modeler
description: "MANDATORY before build_model3d. Models ONE object (a specific car, a boat, a machine, a piece of furniture, a landmark) or ONE set (a street, a room, a circuit, a square) in Blender for the 3D previz, so it has the SAME proportions as its reference photos and reads at a glance as what it is. Use it when the previz needs a specific object or place that the scene-3d library shapes / groups cannot reproduce faithfully — above all when there are reference photos (location photos, a character's vehicle, a product). Triggers (any language): \"modela\", \"modelo 3D\", \"que se parezca a la foto\", \"como en la foto\", \"más realista el coche / el sitio\", build_model3d, get_model3d."
---

# 3D modeler (build_model3d)

You model in **Blender Python**: you write a script, `build_model3d` runs it
in a clean Blender, exports the result as `.glb` and returns a review you
LOOK at and correct against. It runs locally: free, a few seconds per build.
**Never ask the user for permission to model:** it costs nothing, so when the
previz needs a model, build it and say what you are doing.

## The Blender craft skills (blender-skills plugin): ONLY WHEN NEEDED

The first version needs NONE of them (25/11/2026: loading ten of them and
their photo-match guides cost two minutes and 26k tokens before the first
build, and the context they filled slowed every later round). The tool
already does what they teach for the first version: it places every part
from the photo, fits its size and shape, squares it to the room, settles it
in 3D, colours it from the photo and lights it like the photo, and reviews
it against the photo on every build. So go STRAIGHT to the first build.

Activate one (Skill tool, `blender-skills:<name>`, only from
`references/blender-skills-routing.md`) only when the model needs what the
tool cannot give by itself:
- a shape the kit has no piece for, built in an extra script or from
  `lathe` / `sweep` / `extrude` profiles: the discipline of that shape
  (`hard-surface`, `vehicle-artist`, `prop-artist`, `vegetation-artist`,
  `procedural-modeling`…);
- a photo that is NOT photographic: its style (`cartoon-style`,
  `lowpoly-style`, `painterly-style`…);
- a SECOND round the user asked for (finer detail, closer materials or
  light): `lookdev`, `materials`, `lighting`, the world / mood packs.
Never the photo-match guides of `blender-director`: `build_model3d` runs that
compare loop itself. Their "Blender MCP" is Braxil's `build_model3d` here
(their bpy goes in the extra script; their screenshots are its review).

## 🔴 The goal: THE PHOTO'S PROPORTIONS, FAST (user rule, 24/11/2026)

"Que se centre en hacer algo más proporcionado, y que tarde muuuucho menos."
A hall built in 24 builds, chasing detail and colour, still had an arch that
did not read like the photo. So: **every big part the right size and in the
right place as the photo shows it, in a FEW builds (aim for 6–10)**. Fine
detail and exact colour are a second round, only when the user asks.

**THE TOOL PLACES THE PARTS** (24/11/2026). Every inventory line with a
box is placed by the tool (no coordinates):
the tool puts it where the photo has it — a part on the floor where the ray
through its foot meets the floor, one off the floor (flag `wall` on its
inventory item: a wall lamp, beams, a shelf, a window) at the photo's depth
(an AI depth map of the photo), against the wall / ceiling it hangs on — and
fits its size. Name inventory items in plain words of what
they are ("brick arch", "barrel", "wooden staircase").
**READY-MADE ASSETS FIRST for furniture and props: kind `asset`**
(25/11/2026). A chair, a table, a barrel, a lantern, a cabinet, a plant, a
tree, a rock: look in the library first — a line of kind `asset` with what
it is (head noun last) and its real height:
`barrel asset "wooden barrel" h=0.9 [box]`, `chair asset "ladder back chair"
h=0.95 [box]`. `h=` is REQUIRED (library models
come at any scale). The tool searches ~6,900 library models
(Poly Haven + a curated Objaverse: furniture, lamps, lanterns, candles,
containers, kitchenware, clocks, signs, street furniture, carts, vehicles,
plants); a PINNED one is scaled UNIFORMLY (never stretched), placed and
fitted to the photo like any part, and keeps its own textures. NOTHING FROM THE LIBRARY
THAT IS NOT EXTREMELY LIKE THE PHOTO (user rule, 25/11/2026): the tool never
builds an asset from the search alone — on the first build the part is NOT
built and THE FIRST REVIEW IMAGE is a candidates sheet (the photo's crop of
the item and the libraries' candidates with their ids). Pin one
(edit line `<id> id=<asset id>`) ONLY if it is
the same kind of thing with the same silhouette, proportions, style, period
and material as the photo; "nearly alike" is not enough (a painted modern
chair for a rush-seat ladder-back one, an industrial sconce for a glass oil
lamp: NO). If none is that close, replace the part with kit pieces. The
architecture (room, walls, arch, doors, windows, stairs, beams) stays kit
pieces: it is specific to the place.
**BY EYE, STRUCTURE FIRST** (26/11/2026, user: "se hará a ojo el modelado,
de lo que se trata es que sea muy parecido a nivel de estructura, no de
detalle"). Read the photo by eye: which walls, how deep, where each big
thing stands and how big it is against the others. The model must have the
SAME STRUCTURE as the photo (the room's shape, the openings, the arch, the
stair, the furniture in their places and sizes) and make full sense in 3D;
detail is not the goal. An AI photo's perspective may be off: never copy it
to the letter. The tool judges it the same way: the STRUCTURE (room, walls,
arch, doors, windows, stairs, beams) must fit the photo closely; furniture
and props only need to be ALIKE (about 20 % in size, 8 % in place) and
never wrong in 3D. Do not spend rounds polishing a chair or a barrel.

**STRUCTURE FIRST, IN CLAY; THEN MATERIALS** (26/11/2026, user: "antes de
aplicar colores y materiales, tener la estructura de la malla de todo… igual
100 % no, pero no distinto"). A set from a photo is built in plain grey CLAY
(the tool sets the pass) until its STRUCTURE matches the photo: every
structural part (room, walls, arch, doors, windows, stairs, beams) within
about 12 % in size and 4 % in place, nothing wrong in 3D. Each build says
`structure: NOT YET` + `structureOff` (what to fix) or `MATCHES`; then the
NEXT build dresses it (materials and lights from the photo) and can finish.
Spend the clay rounds on the structure only, never on colour.

**THE LIGHT IS THE SET'S** (26/11/2026). The set carries its own lights
(yours + a soft fill the tool spreads in the room); the review shows exactly
what Braxil will show. `lightZones` lists the ninths of the photo view that
are much darker / brighter than the photo, with the things in them: light
them with the source the photo shows there (a lamp / light line by a window,
a door ajar, a lamp), less power near a bright one. A zone 2.5x off blocks
the final.

**THE SET IS YOURS, THE CAMERA IS THE TOOL'S** (26/11/2026). You build the
set in 3D BY EYE, with its own logic: the room, where each thing stands,
its size against the others. The ROOM is built at the w= d= h= you give
it (never re-sized by the tool: give its real proportions, a wall that
closes it wall to wall has the room's width). The tool places each part from its box ONCE
(its first build, or when you redraw its box) and then NEVER moves or
resizes it. On every build it solves the ONE camera (place, heading, tilt,
lens) from which your set looks most like the photo — all parts at once,
the structure weighing most, the tilt kept near the photo's verticals, the
camera inside the room (the unseen front wall follows it) — `cameraSolve`.
`partFits` are measured from THAT camera: what is still off there is YOUR
SET's error (a stair too narrow for the arch, furniture a third too small
for the room): fix that part in 3D, by eye — never to copy an odd
perspective. Give each photo only `camera: { lens }` (your estimate).
The export is scaled to real size for the previz (`exportScale`).

**RIGHT IN 3D, NOT ONLY IN THE PHOTO** (25/11/2026). A part whose rectangle
fits the photo can still be wrong in 3D (a 3 m door 8 m deep, a flight
floating, a door turned across the room): every part is also checked in
3D (`issues3d`: floating, hanging on nothing, outside the room, off its
wall or turned from it, a size that is not its kind's) and counts as OFF
until those are gone. A door / window seen edge-on (`edgeOn`) has its width
NOT judged: never widen it for the photo. Fix a part's place by `at=x,y,z`
(or redraw its box to have the tool place it again), its turn by `rot=`,
its size by its args.

**THE FAST LOOP: `tweak_model3d`** (25/11/2026). After a build, fix parts
with `tweak_model3d` { id, edit: "<one line per part still off>" } — NOT a
build per fix, NEVER a new inventory (starting over is refused once built). It keeps the model's scene open in Blender,
rebuilds only those parts, fits their inventory items to the photo again and
answers in seconds with ONE image per item: [photo | model | both blended],
cropped
to that item's box through the photo camera, plus its fit numbers, a ready
`fix` and its 3D issues. Correct in 3D what is off
— place, width, depth, height, turn — and tweak again, object by object. Look at that image, adjust, tweak again: many small
rounds. The parts are saved as you go; when the items fit, ONE
`build_model3d` with no `edit` reviews the whole model (orbit,
sanity, lights) and can make it final. The room is changed only by
build_model3d.
READ THE PHOTO BEFORE CHOOSING (a hall came out "nothing like it" from
these): each surface gets the material the photo shows ON IT — a plaster wall
with a brick arch is a PLASTER wall + an `arch_ring` in brick, never a brick
wall; beams run the way the photo shows them (across the view or along it:
`rot`); every door, window and lamp the photo shows is a part (with its
inventory item), none left out; a wall lamp / sconce is its bracket + glass
(`lathe`, `box`) with a small `lamp` or `light` at the flame, not one big
glowing ball. Look at the first build's review against the photo and fix
what reads wrong (a kind, a shape, an orientation, a missing piece) in the
second build. Judge each part's SHAPE on its crop (photo | model): a stair climbing the
wrong way, a squashed window, a slab for a double door, an arch ring too
thin — fix it by its kind, its `args` (sizes, ring thickness, steps) or its
`rot`, never by moving it; a kit piece that cannot take that shape is
replaced by a `lathe`, `sweep` or extruded profile traced from the photo.
An `arch_ring`'s curve is
traced from the photo by the tool (`intrados`, folded into its args): never
force it back to a semicircle.

A SET's enclosure is ALWAYS ONE `room` part with `"at": "auto"` — never
loose `wall` / `box` walls (refused): the tool fits its walls to the photo
and holds every piece inside it. A `wall` part is only a partition inside
the room (the arch's wall).

THE STAGE MUST HOLD UP IN 3D, not only through the photo camera: `sanity`
lists what is FLOATING, SUNK, OUTSIDE the room, THROUGH a wall (mesh against
mesh) / the ceiling, a door or window WALLED IN (another wall in front of
it), or INSIDE another piece — the photo forgives it (a part slides along its own
ray), every other camera of the previz will not. It ALWAYS blocks `final` (no plateau excuse); fix each
one, and LOOK at the orbit grid's views from above and the sides before
calling anything done.

EVERY PIECE IS SOMETHING THE PHOTO SHOWS: each part belongs to an
inventory item (its own line with a box, or indented under one), or it is invented — `unlisted` in the build,
and `final` is refused while one is left. Never a filler piece (a "return"
wall, a patch) to close a gap: resize the pieces the photo shows until they
meet.

FINAL IS AUTOMATIC: a pass-5 build that passes every check comes back
`final: true` (the model is done: stop and report); one that does not
carries `finalBlockedBy` — what still blocks it, to fix in the next patch.
Each build returns only the photo comparison, the orbit grid and the
close-ups of the 3 worst parts: fix those first.

THE TOOL SETTLES THE PIECES ITSELF before that check: a piece through a
ROOM wall is pushed back into the room (exactly as far as it went in), one
outside the room brought in, one floating or sunk set on the floor
(`autoFit.changedThisBuild` lists each `settled` move). So a piece that
REALLY goes into a room wall — a fireplace, a niche, a built-in cupboard, a
recessed shelf, anything sunk into the masonry — MUST say so: put
the flag `inwall` on its inventory line. Then the tool FIRST CUTS its hole in
that wall (only as deep as the piece goes) and never pushes it out.
Without the mark it is pushed back into the room. Doors and windows need
no mark (they always get their opening, right through the wall). Partition
walls (`wall` parts) are not settled: a piece through one is yours to fix.

A kit call with a parameter the piece does not take (`window(sill=…)`)
still builds, WITHOUT it, and `kitWarnings` names it and the parameters it
does take: fix that call in the next patch.

The ROOM too: a `room` part with `"at": "auto"` is sized by the tool from
the photo's depth (width, depth, ceiling height, the camera inside, every
floor part within it). You give the pieces' kind and rough size (`args`),
never their coordinates.
So the FIRST build is already pass 5 (placed, fitted, coloured, lit); the
second patches what `partFits` still shows off; then `final`.

**The model is LINES, never JSON** (25/11/2026, user: "quita el json").
The first build gives the `inventory`: ONE LINE per thing the photo shows,
`<id> <kind> "what it is" [x0,y0,x1,y1] key=value flags`; later changes are
`edit` lines (in `tweak_model3d`, or `build_model3d` for many at once). JSON
`parts` / `partsPatch` / `checklist` are refused.

```
hall room walls=#d9b88a/plaster floor=#8a4a2e/tiles ceiling=#7a5532/planks beams=6
arch_wall wall "wall of the arch" [0.33,0.05,0.82,0.78] h=3 mat=#d9b88a/plaster
  arch arch_ring ring=0.35 depth=0.5 mat=#9a5a3a/brick
stair stairs "wooden staircase" [0.41,0.44,0.55,0.70] steps=7 rot=90
newel lathe "turned newel post" [0.55,0.33,0.58,0.69] profile=[[0.09,0],[0.06,0.4],[0.09,0.8],[0.05,1.2],[0,1.35]]
balusters cylinder "balusters" [0.57,0.20,0.73,0.49] r=0.025 h=0.8 wall
table asset "long rustic wooden table" h=0.78 [0.00,0.69,0.69,1.00]
lamp asset "oil lamp on iron bracket" h=0.5 [0.17,0.11,0.25,0.31] wall
  lamp_flame lamp color=#ffb060 light_power=30
```
- `<id>`: lower_snake_case, stable. `<kind>`: a kit piece (room, wall, door,
  window, arch_ring, stairs, table, chair, bench, barrel, box, cylinder,
  sphere, lathe, extrude, sweep, beam, lamp, light, tree…) or `asset`.
- `"what it is"`: plain words (for an `asset`: its library search).
- `[x0,y0,x1,y1]`: its box on the photo (0..1, y DOWN, tight), by eye. A line with a box is an INVENTORY item: the tool places it
  from that box and fits it. A line without one (the room, a loose light)
  is a part only.
- `key=value`: the piece's args (see "The kit"); `h= w= d= r= l=` for
  height, width, depth, radius, length; numbers, `1,2,3` lists, `[[…]]`
  profiles; materials `#hex/texture` (wood, planks, brick, tiles, plaster,
  stone, cobble, metal, fabric, earth, grass, leaves, roof_tiles).
  Left-out sizes take kit defaults — the tool sizes every part to its box —
  so give only what shapes it (steps, ring, profile, an asset's h=).
- `faces=camera|away|left|right`: WHICH WAY ITS FRONT LOOKS, as you see it
  in the photo (a chair whose back is toward you faces=away; a cabinet you
  see from the front faces=camera). The tool turns it so, from the photo
  camera — never leave a thing with a front (chair, sofa, cabinet, car,
  bed, fireplace) without it: its rectangle in the photo is the same back
  to front, nothing else can tell.
- A stair flight that starts above the floor (`at` z > 0, off a landing) is
  built OPEN: treads on a sloped stringer, room underneath; give it
  `railing=left|right|both` when the photo shows balusters.
- flags: `wall` (hung off the floor: lamp, beams, shelf, window high up),
  `inwall` (set INTO a room wall: its recess is cut), `at=x,y,z` (placed by
  hand, not by the photo), `rot=deg`.
- An INDENTED line is one more part of the item above (a lamp's flame, the
  arch ring of its wall). An `arch_ring` indented under its `wall` OPENS its
  arched hole in that wall by itself (its width / height): write no
  `openings`.
- `edit` lines: `barrel h=1.0` (args merged; `rot=`, `at=`, `kind=`), `chair faces=away`,
  `stair [0.40,0.42,0.56,0.68]` (its box), `chair id=<asset id>` (pin an
  asset), `- lamp` (remove), `+ <inventory line>` (add).

Turned / curved pieces: `lathe profile=[[r,z],…]` (bottom up: baluster,
newel, turned leg, column, vase); `sweep path=[[x,y,z],…] r=0.03` (handrail,
pipe); `beam a=x,y,z b=x,y,z r=0.06 square=true` (post, strut, rafter);
`arch_ring w= h= ring= depth=` (a masonry arch of voussoirs + piers: with
its wall's arched opening of the same size); `repeat=[…]` is not needed —
give a row as one `cylinder`/`box` line with its box, or several lines.
A script (`scriptFile`) only as the EXTRA for a shape no kit piece has.

**The tool does the precise work itself** (so a model takes 2–4 builds):
- **AUTO-LOOK** (materials pass): every surface the photo camera sees takes
  the photo's own colour there (its texture kind kept, or guessed from the
  object NAME: wall, floor, beam, door, arch, stair, table…), lights are put
  where the photo glows (flames, lamps, windows) and every light is scaled
  to the photo's brightness. Your `pbr()` colours are the fallback for
  surfaces the photo does not show. So: NAME the pieces, place them roughly,
  let the tool fit and colour them.

How proportions are measured (and what `final` needs):
- **The INVENTORY of BIG parts** = the inventory lines WITH a box, from the
  FIRST build: a set 6+ (the arch, each door and window, the stair, the
  beams, each big piece of furniture), an object 4+ (its main masses).
- **`partFits`**: every build projects each part through the photo camera
  and compares it with its box: `sx` / `sy` (model size / photo size), `dx` /
  `dy` (how far its centre is off), and a ready `fix` ("8% too WIDE, 3% of
  the photo's height too LOW"). **Apply each fix to THAT part directly, with
  the numbers** (scale its size by 1/sx, 1/sy; move it), never re-guess by
  eye. A part is ok within 6 % in size and 2.5 % in place. `final` is refused
  while one is off (unless the fits stopped improving).
- The camera: measured by the tool (tilt from the photo's verticals, height
  from the objects' `h=`): give only `camera: { lens }`.
- An AI-made photo can have impossible perspective: fit each part to how the
  photo SHOWS it (its box), even if that means a part is a little skewed;
  never fight the camera for one part.

**Speed comes from the KIT** (see "The kit"): place ready-made pieces (room,
walls with doors / windows / arches, stairs, table, chair, barrel, house with
its roof, ground, road…) at their real sizes, NAMED. 🔴 Never do camera maths
by hand (pixel grids, your own pinhole projections, vanishing points in
Python), never measure "tone mixes" or stripes of colour: one `photo_color`
per surface and its `texture=` kind give the look.

**The passes, short** (each change is `edit` lines, never the whole inventory again):

1. **Blocks + proportions** (the first build within ~3 minutes): every big
   part as a NAMED kit piece at roughly its size and place, the
   inventory lines with their boxes. The tool fits them; you fix only what `partFits`
   still shows off (often nothing). One or two builds.
2. **Shapes of the big parts** (one or two builds): the arch's curve and its
   ring, the stair's flights, door leaves, table legs, roofs. Keep the fits
   ok.
3. **Detail that reads at a glance only** (one build at most): a newel
   post, a balustrade as a simple row, window bars, beams. Not carving,
   studs, hinges or grain.
4. **Assembly** (a set built from pieces in parallel only).
5. **ONE materials-and-lights pass**: the tool colours the surfaces from the
   photo and lights the set (auto-look); add `light()` only for a light the
   photo shows that it missed; then `final`. In this pass patch ONLY
   materials (mat / walls / floor… colours, textures) and add lights: shape
   edits (at, rot, scale, sizes, add / remove pieces) are refused, the shapes
   are done. At most 2 builds; the third is refused: call `final`.
   The tool also refuses more shape builds once every part has fitted for 2
   builds in a row, and a new `inventory` once the model has one (without `startOver`).

Pass `pass: <n>` on every build. Passes 1–4 build in plain CLAY. Do not
chase `photoMatch` (detail / colour): it is reported, never blocking.

## A detailed set: PIECES IN PARALLEL, then a careful ASSEMBLY

Only when the USER asks for more detail after the proportions version (the
second round): complex pieces the photo shows in detail (a staircase with
turned balusters, a carved door, a dresser, a vehicle in it) are refined in
parallel by the chat that orders the set (sub-agents cannot start
sub-agents):

1. **One model-builder does pass 1 (blocks) of the SET**: every big mass and
   one BOX per complex piece, at its measured size and place, the camera
   solved, the inventory listed. It replies with the list of piece blocks:
   `{ piece id ("<set>-<piece>", e.g. "zaguan-escalera"), at (bottom
   centre), rot, size (w, d, h) }` and the photo camera in the set's frame.
2. **In ONE message, in parallel**: one model-builder per complex piece
   (`kind: "object"`, `id` = its piece id, its block size as its real size,
   the set's photo as reference with the set camera and `inSet: { at, rot }`
   so the tool turns it into the piece's frame) AND one model-builder that
   goes on with the SET's passes 2–3 (walls, floor, ceiling, beams, arch),
   keeping the piece blocks as they are. Each sculpts in passes until its
   own inventory is "ok".
3. **ASSEMBLY, with care** (one model-builder on the set, once every piece
   is final): replace each block by `place_model("<piece id>", at, rot,
   fit=(w, d, h))`, then build and check piece by piece:
   - `pieces[].fitOff` (how far the piece still differs from its block
     after a uniform fit): over ~5 % on any axis means the piece or the
     block is wrong; look at the photo and fix THAT one, never stretch;
   - on the floor (not sunk, not floating), against its wall where the
     photo has it touching, facing the right way, through nothing (another
     piece, a wall, the stair), no `zFighting` with the set;
   - from the photo camera AND from the orbit views: the pieces read as one
     place with the set (same light, same colour family, same scale).
   Then pass 5 (materials and lights), and `final` once the tool accepts it.

**When it is final**, tell the user in a few words that it is done and how
close it is to the photo (`fidelity`); if `pending` lists something still
different, name it. No question is needed.

## The photo's light

A set is lit like its photo, by its OWN lights, which travel with the model
into every previz scene: `light(at, "point", color, power)` for a candle
(~20 W), an oil lamp or lantern (~40 W), a bulb (60–150 W); `light(at,
"spot", color, power, target=…, cone=…)` for a light that points;
`light(at, "sun", color, 2–6, target=…)` for the daylight through a window
or of an exterior; `lamp(at, color, light_power=W)` models a flame / bulb
that glows AND lights. Put them where the photo has them, in the colours the
photo shows (warm flame #ffb060, cold daylight #dfe8ff), from the materials
pass on; the review of a lit build is rendered by them alone (plus a dim
ambient in the photo's colour) so you see whether it is lit like the photo:
compare the light pools, the dark corners, the warm and cold sides. Only a
photo with no light source at all closes without them (`photoHasNoLights`).

## Workflow

1. **Reuse first:** `get_model3d` (list, or by `locationId`). If the object or
   place is already modeled, use it; rebuild only on new references.
2. **Read the reference photos** once (the whole photo; no crops, no grids)
   and write, as constants at the top of the script, the real size of the
   whole and of its big parts. Anchor them
   on a known real size (door 2.05 m, storey 3–3.5 m, person 1.75 m, car
   4.5 × 1.8 × 1.45, F1 5.6 × 2.0 × 0.95, lane 3.5 m) and derive the rest by
   ratios in the photo. A short comment block lists the big parts.
3. **Each photo's lens** in `references`: `[{ image, camera: { lens } }]`
   (phone ≈ 26 mm, wide interior 16–24, normal 35–50, compressed 85–200).
   No position, no anchors: the tool measures the camera (tilt from the
   photo's verticals, height from the objects). Each image ONCE.
   Object card sheets: `front` / `side` are level elevations from far with a
   long lens (≈ 200 mm); `threeQuarter` ≈ 45° round and 25–30° above.
4. **Write the model as `inventory` lines** (see "The model is LINES" and "The kit"):
   only the big pieces, named, at their measured sizes, and build it at
   once in PASS 5 (a set from a photo is always pass 5: the tool turns any
   other pass into 5). Then small fixes with `tweak_model3d`, never a build
   per fix. Hand-made geometry only for what the kit has no piece for (a
   car body, a boat hull).
5. **`build_model3d`** with `name` (in the user's language), a one-line
   `description` of what this build does, `kind`, `inventory` (then `edit`
   lines), `references`, and the card it belongs to (`locationId` /
   `objectId`). Read `partFits` and apply every `fix` to its part, with the
   numbers; look at the review images (photo | model | blend | differences,
   and the orbit grid) for what the fits cannot say (a part missing,
   floating, broken). Fix every `zFighting` and `stretchedTextures`. Each
   build is one PASS (see "The passes, short"); its one-line `description`
   names it ("pasada 1: bloques", "pasada 1: corrijo el arco 8% más
   estrecho"…). As soon as every part fits, the shapes and ONE materials
   pass, then `build_model3d { id, final: true }` with no script, and tell
   the user it is done: the proportions match the photo, and if they want
   more detail or closer colours, that is a second round (a model-builder
   sub-agent ends its reply with that summary for the caller).
6. **Use it** in the scene: a prop `{ shape: "racecar", model: "<id>", … }`
   (keep the closest library `shape` as fallback; the model replaces it, at
   its modeled size; `size` scales it uniformly), or `set.model: "<id>"`
   (replaces the procedural floor / walls / ceiling). **A model of a saved
   card is attached to the card**: pass `locationId` (a set of a saved
   location) or `objectId` (a saved object card) to `build_model3d`. The
   card's `model` is then THE model of that place / object: every previz
   scene in that place, and every prop that is that roster object, takes it
   from the card by itself — and follows every rebuild (same `id`) or a new
   model attached to the card. Never copy a card's model id into scenes by
   hand.

## The kit

Ready-made pieces, all available by name in the script. Metres; `at` = the
piece's bottom centre (x, y, z); `rot` = degrees about z (counter-clockwise
seen from above); `mat` = a `pbr(...)` material or a colour `"#hex"` (e.g.
from `photo_color`). The front of a piece faces +y. They never leave two
faces on one plane. Each returns the objects it made (a list; `room` /
`house` / `stairs` also name their parts: `r.floor`, `r.walls`,
`r.walls.left`, `r.ceiling`, `r.beams`, `h.roof`, `s.steps`, `s.railing`),
each of the kit's material parameters has a default texture kind (table,
chair, stairs: wood; door, barrel: planks; walls: plaster; room floor:
tiles; roofs: roof_tiles; ground: earth; road: cobble) used when you give it
a plain colour or a `pbr` without `texture=`; say `texture=` to change it.

- `room(width, depth, height, at, rot, thickness=0.25, floor, walls,
  ceiling, openings={...}, beams=0, beam_mat)`: floor (top at z 0), four
  walls (each its own objects), ceiling (`ceiling=None`: open), beams.
  Sizes measured INSIDE. `openings = {"front": [...], "back": [...],
  "left": [...], "right": [...], "skip": ["back"]}`: front = the +y wall,
  back = -y, left = -x, right = +x.
- **An opening**: `{x, w, h, sill=0, arch=False, ring=None, door={...},
  window={...}}`. `x` = its centre along the wall (front / back walls: the
  room's x; left / right walls: the room's y, both from the room's centre),
  `w` = width, `h` = its TOP (an arch's crown), `sill` = its bottom.
  `arch=True` rounds the top; `ring={"width": 0.3, "mat": brick}` adds a
  brick ring round the arch. `door={"mat": oak, "leaves": 2, "open": 30}`
  or `window={"bars": 3, "panes": 2, "frame_mat": ..., "glass": ...}` fill it.
- **Two rooms side by side** (a dining room seen through a door): the second
  one `skip`s the wall it shares, and its floor sits 1 cm lower and its
  height 1 cm less, so floors and ceilings never lie on one plane.
- `wall(length, height, at, rot, thickness=0.25, mat, openings=[...])`: a
  free-standing wall along x (an arch wall across a hall, a yard wall).
- `house(width, depth, height, at, rot, thickness=0.45, walls, roof="hip"
  | "gable" | None, roof_mat, pitch=28, overhang=0.35, openings={...},
  chimney=(x, y, w, h))`: a building seen from outside (outer sizes).
- `gable_roof(...)`, `hip_roof(width, depth, pitch, at (top of the walls),
  rot, mat, overhang)` on their own.
- `stairs(width, height, run, at, rot, steps=None, mat, railing="left" |
  "right" | "both", rail_mat)`: a solid straight flight climbing to +y (first
  riser at y 0). A landing is a `box`; a turn is a second flight with its
  own `rot`.
- `table(width, depth, height=0.76, at, rot, mat, turned=False)`,
  `chair(at, rot, mat, seat_mat, seat_h=0.45, back_h=0.95)`,
  `bench(length, at, rot, mat)`, `barrel(radius, height, at, mat)`,
  `lamp(at, color, radius)` (a glowing bulb / flame, centred on `at`).
- `ground(width, depth, at, mat)` (top at `at`), `road([(x, y)…], width,
  mat)` (a path, track, river: a strip just above the ground), `disc(rx,
  ry, at, mat)` (a puddle, a rug, a patch), `stone_cross(at, rot, height)`,
  `tree(at, height, crown, trunk_mat, leaf_mat)`.
- `place_model("<model id>", at, rot, fit=(w, d, h))`: ASSEMBLY, a piece
  modeled on its own (kind "object") put where its block was, scaled
  uniformly to fit the block (never stretched); the result's `pieces` says
  how well it fits. Fails clearly when the piece is not built yet.
- `box(size, at, rot, mat)`, `cylinder(radius, height, at, mat,
  radius_top=None)`, `sphere(radius, at, mat)`, `extrude([(x, z)…], depth,
  at, rot, mat)` for anything else.

```python
# A hall (interior set) with the kit: ~20 lines.
P = REF_CAMS[0]["path"]
plaster = pbr("plaster", photo_color(P, [(0.05, 0.55), (0.62, 0.45)]), rough=0.95, texture="plaster")
oak = pbr("oak", photo_color(P, [(0.3, 0.62), (0.88, 0.5)]), rough=0.75, texture="wood")
tile = pbr("tile", photo_color(P, [(0.5, 0.85), (0.7, 0.9)]), rough=0.6, texture="tiles")
brick = pbr("brick", photo_color(P, [(0.45, 0.2), (0.37, 0.4)]), rough=0.9, texture="brick")
r = room(3.7, 7.9, 3.2, at=(0, 0.95, 0), floor=tile, walls=plaster, ceiling=oak, beams=6, beam_mat=oak,
         openings={"left": [{"x": -1.75, "w": 0.52, "h": 2.26, "sill": 1.21, "window": {"bars": 3}},
                            {"x": -0.05, "w": 1.03, "h": 2.08, "door": {"mat": oak}}],
                   "right": [{"x": -0.53, "w": 1.26, "h": 2.12, "door": {"mat": oak, "leaves": 2, "open": 25}}]})
a = wall(3.7, 3.2, at=(0, 1.8, 0), thickness=0.4, mat=plaster,
         openings=[{"x": -0.5, "w": 1.7, "h": 2.62, "arch": True, "ring": {"width": 0.3, "mat": brick}}])
s = stairs(1.3, 1.44, 1.84, at=(-1.2, 2.2, 0), mat=oak, railing="right", rail_mat=oak)
t = table(2.41, 0.62, 0.78, at=(-0.6, -0.8, 0), mat=oak, turned=True)
chair(at=(-0.4, -1.35, 0), mat=oak, seat_mat="#a08050")
barrel(0.36, 0.95, at=(0.9, 4.3, 0))
lamp((-1.75, -1.6, 2.1))
```

```python
# An exterior with the kit.
P = REF_CAMS[0]["path"]
ground(200, 200, mat=pbr("earth", photo_color(P, [(0.2, 0.9), (0.8, 0.85)]), rough=0.95, texture="earth"))
road([(0, -60), (0, -8), (0, 0)], 3.0, mat=pbr("mud", "#4a423c", rough=0.2))
h = house(24, 10, 6.5, at=(0, 6, 0), rot=180, roof="hip", walls=pbr("stone", photo_color(P, [(0.3, 0.6)]), rough=0.95, texture="stone"),
          roof_mat=pbr("tile", photo_color(P, [(0.3, 0.45)]), rough=0.8, texture="roof_tiles"), chimney=(-6, 0, 0.8, 1.6),
          openings={"front": [{"x": 0, "w": 3.2, "h": 4.2, "arch": True, "door": {"leaves": 2}},
                              {"x": 5, "w": 1.0, "h": 2.2, "door": {}}]})
stone_cross(at=(9, -6, 0))
photo_sky(ref=0, clear=0.3)
```

**SHAPES FIRST, THEN MATERIALS** (user rule, 19/11/2026). Laying the
photo's own pixels on the 3D pasted whatever stood in front in the photo
(the chair painted on the table, smears on the floor). So:

1. Passes 1–4 build every SHAPE, in plain clay (the tool greys everything).
   Before going on, check from the photo camera AND the orbit views that
   EVERY shape is there and in its place: walls, openings, arch, stairs,
   furniture, beams, doors. A missing or misplaced shape is fixed here.
2. Pass 5, MATERIALS, looking at the photo: for each surface decide what
   it is made of as the photo shows it and measure its colour ON it:
   `pbr("oak", photo_color(P, [points on the table top, off highlights]),
   rough=0.6, texture="wood")`. Kinds: wood, planks, brick, tiles,
   plaster, stone, cobble, metal, fabric, earth, grass, leaves, roof_tiles.
   The tool GENERATES that texture in that colour, repeated at its real
   size, never the photo's pixels. One material per different surface (the
   arch's brick, the plaster, the floor tiles, the table's oak, the dark
   beams, the rush seat).
3. `final` is refused on a clay build: the materials pass comes first.

**PROPORTIONS PROVEN before asking the user** (user rule, 19/11/2026): for a
SET, `final` is refused until every big part FITS the photo (`partFits`) and
it is right in 3D (no `issues3d`). The camera behind them is
the tool's (no anchors).

**Never show the user the review images** (orbit grids, compares,
turnarounds) nor their paths: they are for you. The user looks at the 3D
on the card.

`photo_project` is retired (it only assigns its `fallback` now). A flat
printed thing (a poster, a framed picture, a sign) still takes
`photo_material`, and an exterior its `photo_sky`.

**Done for you after your script**: an open-air set gets the photo's sky
(`photo_sky`) if you did not add it.

## Script contract

- Clean scene. Your script creates the geometry; cameras and lights it makes
  are dropped. Modifiers are applied on export (bevel, mirror, subdivision,
  solidify… are fine).
- Units: metres. Axes: x right, **y forward: the object's FRONT faces +y**
  (vehicles: nose at +y), z up.
- `kind: "object"`: modeled anywhere; it is re-centred on x/y with its
  bottom at z = 0 (the reference cameras move with it). Your cameras must be
  in the same frame you modeled in.
- `kind: "set"`: authored in SCENE coordinates (floor at z = 0, the playable
  area around the origin, y towards the back) and NOT moved. Include the
  ground. Exterior ground ≥ 80 × 80 m so no edge shows.
- An INTERIOR set: every wall is its OWN object (`wall_back`, `wall_left`…,
  one slab each, full height, a few cm thick) and so is the ceiling
  (`ceiling`); never one merged shell. The 3D stage hides the walls between
  the view and the room (and the ceiling from above) so the user can look in
  from outside — it can only hide whole objects.
- Available names: `bpy`, `bmesh`, `math`, `Vector`, `Matrix`, `KIND`,
  `REF_CAMS` (the reference cameras: `[{obj, path, w, h}]`), and:
  - `pbr(name, color="#hex", rough=0.5, metal=0.0, coat=0.0,
    transmission=0.0, ior=1.45, emission=None, emission_strength=3.0,
    alpha=1.0)` → a material that survives the export exactly. Car paint:
    `rough=0.3, coat=1`; chrome: `metal=1, rough=0.15`; glass:
    `transmission=1, rough=0.05` or dark `#1a1f24, rough=0.1`; rubber:
    `#151515, rough=0.85`; carbon: `#1e2125, rough=0.35`.
  - `assign(obj, mat)` → gives a mesh exactly that material.
  - `photo_color(photo, points, radius=0.012)` → "#hex", the median colour
    of the photo around `points` [(x, y) 0..1, y DOWN] picked ON one surface
    (several points, away from edges, highlights and things in front). Use
    it for EVERY material of a model with photos: `pbr("brick",
    photo_color(P, [(0.37, 0.45), (0.77, 0.5)]), rough=0.9)`.
  - `photo_sky(ref=0, clear=0.35)` → an EXTERIOR's sky: a big self-lit
    dome round the set with the photo's own sky (clouds, light, colour),
    continued all round, so the set never stands on black. `clear` = the
    photo's lowest line (0..1, y down) that is clean sky across the whole
    width (above roofs, trees, hills). Call it once in every exterior whose
    photo shows sky; never in an interior. It is background: it does not
    count in the model's size or checks.
  - `pbr(name, color, rough, ..., texture=None)`: `texture` = the kind of
    surface the photo shows (see SHAPES FIRST, THEN MATERIALS); generated in
    `color` at its real size on the materials pass.
  - `photo_material(name, photo, corners, size=512)` → a material that shows
    a piece of a reference photo: `corners` are the thing's four corners in
    the photo (0..1, y DOWN; top-left, top-right, bottom-right, bottom-left),
    un-warped to a flat rectangle. For FLAT PRINTED things only: posters,
    framed pictures, screens, book covers, a rug's pattern, a sign. Put it on
    a plane (`primitive_plane_add`, UVs 0..1) sized and turned like the real
    thing. Never on furniture or walls (those are modeled, with `pbr`).
- Otherwise only scalar material inputs (no node graphs): the export keeps
  those.

## Sets: the place as the photo shows it

- The big parts, at their real size and place, each a NAMED piece in the
  inventory: floor, walls (one object each in an interior), ceiling and
  beams, arches, doors and windows (frame + leaf, as openings in the walls),
  stairs, the main furniture, an exterior's facades and roofs, the ground.
- Detail only where it reads at a glance; the rest is a second round, on
  request.
- Materials and lights in ONE last pass: `photo_color` per surface plus its
  `texture=` kind; `light()` / `lamp(light_power=)` for the photo's light;
  `photo_sky` for an exterior with sky.

### Building shapes that read

- **Side profiles** for anything streamlined (car bodies, noses, hulls): a
  closed outline of `(y, z)` points from the photo, extruded across x with
  bmesh, a bevel modifier on the edges and smooth shading. Narrow the top
  (tumblehome) by scaling the upper vertices in x.
- **Mirror** symmetric objects: model one half, `MIRROR` modifier on x.
- **Revolve** round parts (wheels, tyres, rims, columns, lamps) with
  `bmesh.ops.spin` or cylinders; a tyre is a torus-like ring, a rim a
  lighter disc inset in it.
- **Thin parts** (wings, endplates, fins, railings, awnings) as thin boxes or
  `SOLIDIFY` planes: they carry the identity, never skip them.
- **Buildings / facades**: a box per volume; windows as dark inset boxes in
  rows at the measured spacing; balconies, cornices and the roof line as
  thin boxes. Background buildings: plain volumes with the right heights.
- Separate object per part, named (`front_wing`, `halo`, `facade_east`…).

```python
# Example skeleton (object)
L, W, H = 5.6, 2.0, 0.95          # measured
paint = pbr("paint", "#c8102e", 0.3, coat=1.0)
carbon = pbr("carbon", "#1e2125", 0.35)
tyre = pbr("tyre", "#151515", 0.85)

def profile(name, pts, width, mat, top=1.0, bevel=0.03):
    bm = bmesh.new()
    z0, z1 = min(z for _, z in pts), max(z for _, z in pts)
    vs = []
    for side in (-1, 1):
        for y, z in pts:
            k = 1 + (top - 1) * (z - z0) / max(1e-6, z1 - z0)
            vs.append(bm.verts.new((side * width * k / 2, y, z)))
    n = len(pts)
    bm.faces.new(vs[:n][::-1]); bm.faces.new(vs[n:])
    for i in range(n):
        j = (i + 1) % n
        bm.faces.new((vs[i], vs[j], vs[n + j], vs[n + i]))
    bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
    me = bpy.data.meshes.new(name); bm.to_mesh(me); bm.free()
    ob = bpy.data.objects.new(name, me); bpy.context.collection.objects.link(ob)
    for p in me.polygons: p.use_smooth = True
    m = ob.modifiers.new("bevel", "BEVEL"); m.width = bevel; m.segments = 2
    assign(ob, mat)
    return ob

profile("chassis", [(2.78, 0.12), (1.6, 0.33), (0.45, 0.63), (-0.28, 0.99), (-2.32, 0.32), (-2.32, 0.1)], 0.62, paint, top=0.5)
```

## Hard rules

- Never call image / video generation to make a model: the model is built by
  your script.
- Never invent a shape when there is a photo: take its size from it.
- Characters are not modeled here (the previz uses mannequins).
- 🔴 **Never two faces on one plane.** Two surfaces that lie on the same plane,
  facing the same way and overlapping (a door frame flush with the wall's
  reveal, a beam end flush with the wall, a rug on the floor at z = 0, a
  table apron flush with its legs) flicker in stripes whenever the camera
  moves (z-fighting). Pull what is in front out by 5 mm or more, or trim one
  so they only meet at an edge. Every build returns `zFighting` (pairs of
  objects, where, how much): fix EVERY one before `final`.
- 🔴 **Right from EVERY side, not just the photo's.** From the photo's own
  camera a model nearly always looks perfect: that view proves little. Look
  at the orbit views. Never lay photo crops on 3D surfaces (only
  `photo_material` on a flat printed thing). Every build returns
  `stretchedTextures`: fix EVERY one before `final`.
- 🔴 **Shine is real, never painted.** Where the photo shows a highlight (a
  polished table top, a wet road, glazed tiles, varnished wood, metal), make
  it a REAL highlight: the material's roughness (polished wood ~0.3, wet mud
  ~0.15, glaze ~0.2) so it moves with the camera like the photo's. Never leave
  it painted in the texture: a highlight in the pixels stays put as the camera
  moves and reads as a stain. So measure `photo_color` OFF the highlight. Matte
  surfaces (plaster, brick, dry earth, rough wood) stay `rough=0.9`–`1`.
- Internal text (script names, comments) in English.
