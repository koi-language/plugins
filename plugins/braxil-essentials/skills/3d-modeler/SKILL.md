---
name: 3d-modeler
description: "MANDATORY before build_model3d. Models ONE object (a specific car, a boat, a machine, a piece of furniture, a landmark) or ONE set (a street, a room, a circuit, a square) in Blender for the 3D previz, so it has the SAME proportions as its reference photos and reads at a glance as what it is. Use it when the previz needs a specific object or place that the scene-3d library shapes / groups cannot reproduce faithfully — above all when there are reference photos (location photos, a character's vehicle, a product). Triggers (any language): \"modela\", \"modelo 3D\", \"que se parezca a la foto\", \"como en la foto\", \"más realista el coche / el sitio\", build_model3d, get_model3d."
---

# 3D modeler (build_model3d)

> The method of 9 November 2026 (user, 08/12/2026: faster and closer to the
> photo than the later inventory / clay / anchor flows). A model built from
> YOUR script is built exactly as written: your camera, your flat colours,
> no automatic fitting or colouring, and `final` closes it.

You model in **Blender Python**: you write a script, `build_model3d` runs it
in a clean Blender, exports the result as `.glb` and returns a review you
LOOK at and correct against. It runs locally: free, a few seconds per build.
**Never ask the user for permission to model:** it costs nothing, so when the
previz needs a model, build it and say what you are doing.

## What matters, in this order

1. **Proportions identical to the photos.** Overall length : width : height,
   where every part starts and ends, the size of each part relative to the
   others. This is what the review checks first.
2. **It reads at once as what it is**, and as THAT one (this car, not a car):
   every telling part present with its real shape: a Formula 1 has its
   needle nose, front and rear wings with endplates, sidepods, airbox, halo,
   exposed wheels; a building has its storeys, windows, balconies, roof line.
3. **Colours and materials** that identify it (livery, facade colour, glass,
   chrome, rubber).

Detail is NOT a goal. Model the parts that make it recognisable and keep
the silhouette right; skip bolts, panel gaps, textures, logos. Never model
SURFACE marks as geometry or colour: weathered patches, stains, cracks,
painted lines, tile or plank patterns, dirt. A surface is ONE flat colour.
The video model copies whatever pattern the previz shows. Typical
budget: an object 2k–30k triangles, a set up to ~150k.

**A big set (a street, a square, a city block, a station) is faithful where
the story plays.** The caller names the playing areas: which scene plays
where in the place, and the views of each area. There the set follows its
pictures closely: every facade with its storeys, openings and shop fronts,
every doorway, tree, kerb, bench, lamp post and awning at its real place and
size, because the shot cameras stand right there and the video model copies
what they see. Away from the playing areas it can stay simple (the masses of
the buildings, the street's lines). Check the playing areas from the overview
views too (corners and top), not only from the photo's camera: a place only
reads right when it is right from every side the scenes look from.

## Workflow

1. **Reuse first:** `get_model3d` (list, or by `locationId`). If the object or
   place is already modeled, use it; rebuild only on new references.
2. **Read every reference photo** (the location's photos / plate, the
   storyboard references, the photos the user gave). From them write down,
   as constants at the top of the script, the real dimensions of the whole
   and of every telling part. Anchor them on a known real size (F1 car
   5.6 × 2.0 × 0.95 m, wheel Ø 0.72 m; saloon car 4.5 × 1.8 × 1.45; door
   2.05 m; storey 3–3.5 m; person 1.75 m; lane 3.5 m; kerb 0.15 m) and
   derive the rest by measuring ratios in the photo (pixels of part / pixels
   of the anchor, corrected for perspective).
3. **Estimate each photo's camera** in the model's frame, and pass it with
   the photo in `references`:
   - `lens` from the field of view: phone main camera ≈ 26 mm, normal ≈ 35–50,
     strong compression (background huge behind the subject) ≈ 85–200.
   - Height: where the horizon line crosses the subject (the horizon is at
     the camera's height); eye level ≈ 1.6 m, trackside photographers ≈ 1 m.
   - Pitch: horizon in the middle of the frame = level camera.
   - `position` / `target` from where the subject sits in frame and how big
     it looks for that lens (distance ≈ real size × focal / (frame size on
     the 36 mm sensor)).
4. **Write the script** to a `.py` file (see "Script contract"), BUILT FROM
   THE KIT (see "The kit") wherever a piece fits — a room is `room()`, a
   doorway `wall(openings=…)`, a stair `stairs()`, a table `table()` — at the
   measured sizes; your own bmesh geometry only for shapes the kit has not
   (a car body, a hull, an odd sculpture). Block the main volumes first at
   the measured sizes, then the telling parts.
5. **`build_model3d`** with `name`, `kind`, `scriptFile` (or `script`) and
   `references`. ALWAYS pass `name` (what it is, in the user's language:
   "Coche de F1", "Fachada de la juguetería") and a one-line `description`
   of what THIS build does ("Bloqueo de volúmenes a escala real",
   "Alerón delantero más ancho, morro más bajo"), on every rebuild too: the
   user sees them on the progress card, it is how they follow the work.
   LOOK at every attached image:
   - turnaround (objects: front / side / back / three-quarter; sets: three
     corners + top): proportions and that it reads as what it is;
   - per photo: `[photo | model from the photo camera | blend | difference]`.
     In the blend the model must sit ON the photo, outline over outline.
   - Whole model off the same way (shifted, larger, smaller, tilted) → the
     **camera** estimate is wrong: fix the camera, not the model.
   - One part off → fix that part's numbers in the script.
6. **Iterate**: Edit the script file and rebuild with the same `id`. Repeat
   until the blend matches (outline errors of a few percent), up to ~5
   rounds. Then **`build_model3d { id, final: true }`**: the card stops
   showing "building" and shows the model. Say what still differs.
7. **Use it** in the scene: a prop `{ shape: "racecar", model: "<id>", … }`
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
  - `photo_color(photo, points)` → the colour of ONE surface as the photo
    shows it (`"#hex"` for `pbr`): `points` are a few `(x, y)` ON that
    surface (0..1, y DOWN), away from edges, highlights and things in front.
    Measure every surface's colour this way instead of guessing.
  - The kit pieces (next section): their colours go in `mat=` (or the piece's
    own `*_mat=` / `floor=` / `walls=` args) as `"#hex"` or a `pbr()`.
  - `photo_material(name, photo, corners, size=512)` → a material that shows
    a piece of a reference photo: `corners` are the thing's four corners in
    the photo (0..1, y DOWN; top-left, top-right, bottom-right, bottom-left),
    un-warped to a flat rectangle. For FLAT PRINTED things only: posters,
    framed pictures, screens, book covers, a rug's pattern, a sign. Put it on
    a plane (`primitive_plane_add`, UVs 0..1) sized and turned like the real
    thing. Never on furniture or walls (those are modeled, with `pbr`).
- Otherwise only scalar material inputs (no node graphs): the export keeps
  those.

## The kit: build fast from pieces

Ready-made parametric pieces, at real sizes in metres (each returns its
objects; `at` = bottom centre, `rot` in degrees round z). A set script is a
few dozen lines of these, placed where the photo shows them:

- Enclosures: `room(width, depth, height, at, rot, thickness, floor, walls,
  ceiling, …)` (interior: each wall and the ceiling a separate object),
  `wall(length, height, at, rot, thickness, mat, openings=[…])` with door /
  window / arch openings cut, `house(width, depth, height, …, roof="hip" |
  "gable")`, `gable_roof()`, `hip_roof()`, `ground(width, depth, mat)`,
  `road(points, width)`, `disc(rx, ry)`.
- Openings and fittings: `door(width, height, …, open, leaves, arch)`,
  `window(width, height, …, bars, panes, sill)`, `arch_ring(width, height, …)`,
  `stairs(width, height, run, …, railing)`.
- Furniture and props: `table(width, depth, height, …, turned)`, `chair(…)`,
  `bench(length, …)`, `barrel(radius, height)`, `tree(height, crown)`,
  `stone_cross()`, `lamp(at, …, light_power)`, `light(at, kind, power)`.
- Primitives: `box(size, at, rot, mat)`, `cylinder(radius, height, …)`,
  `sphere(radius)`, `lathe(profile)` (a turned profile: vases, balusters,
  columns), `extrude(profile, depth)`, `sweep(path, radius)` (pipes, rails,
  cables), `beam(a, b, radius)`, `repeat(fn, count, step, …)` (rows of the
  same thing), `place_model(model_id, at, rot, fit)` (another model).

Colours are FLAT: one `pbr()` per surface, its colour measured with
`photo_color`. No textures, no patterns.

## Sets: modeled like the photo, never a diagram

A set is the PLACE in the photo, not a schematic of it. The user must look
at it and recognise the photo. So, for every set with photos:
- **Every visible thing is in it**, big and small: furniture, doors, windows,
  curtains, rugs, shelves, lamps, what is on the desk and on the bed, what
  lies on the floor (clothes, shoes, a bag, papers), what hangs on the walls.
- **Built from its parts, with its real shape**: a bed = base + mattress +
  pillow + a lumpy duvet (a subdivided, displaced mass, never a box); a desk
  = top + legs (+ drawers); an office chair = seat + back + column + five
  wheeled legs; a door = frame + panelled leaf + handle; a window = frame +
  sill (+ curtains with folds); a pile of clothes = soft irregular lumps.
  Skirting boards, the light switch, sockets, the door frame.
- **No raw boxes**: bevel the edges (bevel modifier), round what is round.
- **Colours per part**, sampled from the photo (the duvet's grey, the desk's
  pale wood, the black chair).
- **Printed surfaces from the photo** with `photo_material`: every poster,
  picture and screen shows its crop of the photo.
- Use the budget: a room is 30k–150k triangles. Check the
  `[photo | model | blend]` reviews for detail too: a thing in the photo that
  is missing or reads as a block in the model is a mismatch.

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
- Never invent a shape when there is a photo: measure it.
- Characters are not modeled here (the previz uses mannequins).
- Internal text (script names, comments) in English.
- Never show the user the review images or their paths: they see the model
  in 3D on the card.
- Blender's own add-ons and techniques beyond the kit: see
  `references/blender-skills-routing.md`, only when the model needs them.
