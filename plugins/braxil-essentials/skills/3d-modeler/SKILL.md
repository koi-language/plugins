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

## The goal: a STAGE, fast (user rule, 19/11/2026)

The model is the **stage for the previz**, not a copy of the photo. It must
have the right size and proportions, every big part in its place (walls,
floor, ceiling, openings, stairs, the main furniture, the facade and roofs
of an exterior) and read at once as that place or object. Colours and
textures roughly right are enough: the video takes its look from the photo,
never from the model. **Finish as soon as it is REASONABLY good** (not
perfect, but nothing left looking wrong): there is no fixed number of
builds. Never chase detail (carving, grain, every baluster, exact tones):
skip what is too small to matter at a few metres.

**Speed comes from the KIT** (see "The kit"): place ready-made pieces (room,
walls with doors / windows / arches, stairs, table, chair, barrel, house with
its roof, ground, road…) at their real sizes. A set is a few dozen lines.
🔴 Never write faces by hand for what the kit has, never do camera maths by
hand (pixel grids, your own pinhole projections, vanishing points in Python),
never measure "tone mixes" or stripes of colour: one `photo_color` per
surface and its `texture=` kind give the look.

**SCULPT IN PASSES, never one big script** (user rule, 19/11/2026). Writing
600 lines at once took 10–15 minutes of silence before anything showed, and a
wrong proportion found then meant redoing every detail on top of it. So the
model is roughed out and refined like a sculpture, a SHORT edit per pass,
each pass built and looked at before the next:

1. **Blocks** (the first build within ~3 minutes): every big mass as a box /
   kit piece at its measured size and place, the camera estimated. Check
   ONLY proportions and positions against the photo (blend / differences).
2. **Shapes of the big parts**: the arch's curve, the stair's flights and
   landing, door leaves, table top and legs, roofs and facades.
3. **Detail that reads at 2–3 m**, only where it matters: turned balusters,
   a newel's finial, barrel hoops, window bars, studs.
4. **Assembly** (level 2 only): the pieces built in parallel put in place.
5. **MATERIALS, last** (see "SHAPES FIRST, THEN MATERIALS").

Pass `pass: <n>` on every build. Passes 1–4 build in plain CLAY (no colour,
no texture: the review shows only the forms). 🔴 Budgets (19/11/2026: a
set took 16 minutes polishing its blocks and 10 more assembling): pass 1
takes AT MOST 2 builds: roughly right is enough,
then move on; the assembly AT MOST 3 builds. The tool says when a budget is
spent (`passNote`).

Each pass EDITS the script (Edit a few lines or append a block), never a
rewrite. Fix what the review shows wrong at the pass you are in before
moving on; a later pass never starts on a wrong earlier one. Stop as soon as
it is reasonably good (that may be after pass 2 or 3). This holds even when
you are asked for a detailed / "improve the design" model: then you go on to
pass 4, still pass by pass.

## TWO LEVELS: first "it looks like it", detail ONLY when the user asks

🔴 User rule (19/11/2026): a long, detailed build that still does not match
is worse than a quick one that resembles the photo. So EVERY model (also
"redo it from scratch", also "with detail") starts at LEVEL 1:

- **Level 1, "it looks like it"** (one model-builder, ~3–5 minutes, at most
  3–4 builds): kit blocks at their measured sizes and places, the camera
  right (clay); then pass 5, the materials looked up on the photo; the sky
  for an exterior. No pieces in parallel, no detail passes.
- Then ASK THE USER, with options: "Me vale así" / "Hazlo más parecido a la
  foto" (and, if you saw them, the 2–3 things you would improve first).
- **Level 2, "closer to the photo"**: only on that answer, starting from the
  level-1 model (never from scratch): the pieces that matter, in parallel,
  and the assembly below. Then ask again.

## Level 2: PIECES IN PARALLEL, then a careful ASSEMBLY

Only when the user asked for more after seeing level 1: the set is refined
by several agents at once. The CHAT that orders the
set runs it (sub-agents cannot start sub-agents):

1. **One model-builder does pass 1 (blocks) of the SET**: every big mass and
   one BOX per complex piece, at its measured size and place, the camera
   estimated. It replies with the list of piece blocks: `{ piece id
   ("<set>-<piece>", e.g. "zaguan-escalera"), at (bottom centre), rot,
   size (w, d, h) }` and the photo camera in the set's frame.
2. **In ONE message, in parallel**: one model-builder per complex piece
   (`kind: "object"`, `id` = its piece id, its block size as its real size,
   the set's photo as reference with the set camera and `inSet: { at, rot }`
   so the tool turns it into the piece's frame) AND one model-builder that
   goes on with the SET's passes 2–3 (walls, floor, ceiling, arch, light),
   keeping the piece blocks as they are. Each sculpts in passes.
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
   Fix the placement in the set script and rebuild until all of it holds;
   then pass 5 (materials), and only then `final`. The assembly is the step that makes or breaks the
   set: never close it on a piece that floats, sinks or clips.

**When it is done, ASK THE USER** (one short question, in their language)
whether the 3D works for them as it is or they want the 3D design improved,
naming in a few words what you would improve. Improve only on their answer
(rebuild the same `id`, final again, ask again).

## Workflow

1. **Reuse first:** `get_model3d` (list, or by `locationId`). If the object or
   place is already modeled, use it; rebuild only on new references.
2. **Read the reference photos** once (the whole photo; no crops, no grids)
   and write, as constants at the top of the script, the real size of the
   whole and of its big parts. Anchor them
   on a known real size (door 2.05 m, storey 3–3.5 m, person 1.75 m, car
   4.5 × 1.8 × 1.45, F1 5.6 × 2.0 × 0.95, lane 3.5 m) and derive the rest by
   ratios in the photo. A short comment block lists the big parts.
3. **Estimate each photo's camera** and pass it with the photo in
   `references`: `lens` from the field of view (phone ≈ 26 mm, normal 35–50,
   compressed 85–200), height from where the horizon crosses the subject
   (eye level ≈ 1.6 m), `position` / `target` from where the subject sits in
   frame. Each image ONCE, with its one camera. Optional `anchors` (6–12
   sharp points `{ label, px:[x, y] 0..1 y down, world:[x, y, z] }`) make the
   tool solve the camera exactly; use them only if the blend is clearly off.
   Object card sheets: `front` / `side` are level elevations from far with a
   long lens (≈ 200 mm); `threeQuarter` ≈ 45° round and 25–30° above.
4. **Write the PASS-1 script with the kit** (see "The kit", "Script
   contract" and "SCULPT IN PASSES"): only the blocks, at their measured
   sizes and places, in a few dozen lines, and build it at once. Later
   passes edit this script. Hand-made geometry only for what the kit has no
   piece for (a car body, a boat hull), and only from pass 2. Materials come LAST (pass 5): until then the build is
   clay whatever colours the script says.
5. **`build_model3d`** with `name` (in the user's language), a one-line
   `description` of what this build does, `kind`, `script` / `scriptFile`,
   `references`, and the card it belongs to (`locationId` / `objectId`).
   Look at the review: per photo `[photo | model | blend | differences]` and
   the orbit grid (the model from aside and from above). Fix ONLY what
   breaks the stage: a wrong size or proportion, a big part missing or out
   of place, something floating or broken, `zFighting` (faces on one plane
   that flicker) or `stretchedTextures` (photo pixels smeared on a surface
   the photo saw edge-on). Then `build_model3d { id, final: true }` with no
   script. Each build is one PASS (see "SCULPT IN PASSES"): its one-line
   `description` names it ("pasada 1: bloques", "pasada 2: formas del arco y
   la escalera"…). **There is no fixed number of builds: stop when it is
   REASONABLY good** (not perfect, but nothing left looking wrong). Fix
   what looks wrong, never chase detail; final is refused only for
   z-fighting or stretched textures. Then **ask the user** whether it works
   for them or they want the 3D design improved (a model-builder sub-agent
   cannot ask: it ends its reply with the question for the caller to ask).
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

**PROPORTIONS PROVEN before asking the user** (user rule, 19/11/2026: "it
looked nothing like it, and it asked me what to do"). For a SET, `final` is
refused until the STRUCTURE is shown to match the main photo: pass 12+ `anchors`
on `references[0]` on EVERY build from pass 1, spread over the whole photo
(at least 7 of its 9 ninths), near and far, TWO OR MORE ON EVERY BIG PART
(a part nobody anchored can be anywhere: a table twice its size passed with
all anchors elsewhere): room
corners at floor and ceiling, door and window corners, the arch's key and
springs, the stair's first and top step, table corners, beam ends. Each
`world` is that point ON the model (the tool checks it lies on a surface:
`anchorsOffModel`). The tool solves the camera from them; the error must be
under 1.2 % of the photo height on average and 2.5 % at worst. `cameraFit.worst`
says which part is off and which way (dx, dy): move THAT part, never fudge
the anchor. Do it in the clay passes, so the materials go on a set that is
already right.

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

## Sets: a stage that reads as the place

- The big parts, at their real size and place: floor, walls (one object
  each in an interior), ceiling and beams, arches, doors and windows (frame +
  leaf, as openings in the walls), stairs, the main furniture, an
  exterior's facades, roofs, chimneys, the ground and what stands on it.
- Built from the kit; small things
  (fittings, ornaments, every baluster, what lies on a table) only if they
  matter to the action.
- Materials last: `photo_color` per surface plus its `texture=` kind;
  `photo_sky` for an exterior with sky.
- A room is 10k–60k triangles; never spend builds on detail.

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
