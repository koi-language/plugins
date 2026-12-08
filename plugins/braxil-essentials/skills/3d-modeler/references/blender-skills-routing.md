# blender-skills: which of its 94 skills to activate, and when

Every skill is `blender-skills:<name>`, activated with the Skill tool. Braxil
models ONE object or ONE set for the previz, matching its reference photos,
with `build_model3d` (Blender through Braxil's tools, never their "Blender
MCP"). NOT for the first version of a model (the tool places, fits,
colours and lights it from the photo): only for a shape the kit lacks, a
non-photographic style, or a second round the user asked for — then the
row that applies, and only skills from these tables. Their
pipeline steps that Braxil does itself (export, UVs, render settings) are
skipped even inside a skill you activate.

## 1. Modelling by hand

| Skill | When |
|---|---|
| `blender-modeler` | Only when you write an extra script (a shape the kit lacks). |
| `blender-director` | Not used: `build_model3d` runs its photo-compare loop itself. |

## 2. What you model (the discipline: one or more)

| Skill | When |
|---|---|
| `archviz` | An interior or a building: a room, a hall, a house, a facade, a church, a shop. |
| `environment-artist` | An exterior set or a large place: a street, a square, a circuit, a port, a landscape, a village. |
| `set-dressing` | A set the photo shows FURNISHED or full of things (shelves, tables with objects, a market, a cluttered workshop): where and how densely things stand. |
| `prop-artist` | Furniture and everyday objects: a table, chairs, a barrel, a lamp, a dresser, tools, a suitcase; in a set, whenever the photo shows such things in detail. |
| `hard-surface` | Mechanical / industrial / man-made objects with hard edges: a machine, a weapon, a device, an engine, a robot, industrial fittings. |
| `vehicle-artist` | Any vehicle: a car, a truck, a motorbike, a train, a plane, a boat, a carriage, a cart. |
| `vegetation-artist` | Trees, bushes, hedges, grass, plants, flowers the photo shows. |
| `procedural-modeling` | Many repeated or parametric parts: railings and balusters, fences, tiles, rows of seats, roof tiles, cobbles, pipes, cables, rocks. |
| `geometry-nodes` | With `procedural-modeling`, when the repetition is best built as nodes in the script (scatter, arrays along a curve). |
| `scene-assembly` | A set built from PIECES in parallel: the assembly step (placing the pieces into the set). |
| `creature-artist` | Only an animal or a creature that is an OBJECT of the set (a stuffed animal, a statue of a horse, a dragon sculpture). Never a character of the story (the previz uses mannequins). |
| `character-artist` | Only a human figure that is an OBJECT (a statue, a mannequin in a shop window, a bust). Never a character of the story. |
| `cloth-sim` | Only draped fabric the photo shows as a SHAPE (a tablecloth hanging, curtains, a flag, a sheet over furniture): simulate and apply it in the script. |
| `physics-sim` | Only a pile the photo shows (rubble, fallen boxes, logs, debris): settle it in the script and apply. |

## 3. Materials and light (pass 5)

| Skill | When |
|---|---|
| `materials` | Every model, at the materials pass. |
| `lighting` | Every set, and every object with its own lights, at the materials pass: its craft goes into `light()` / `lamp(light_power=)`. |
| `lookdev` | Only in a SECOND round the user asked for (closer materials / light): its compare loop. Never in the first, proportions version. |
| `realistic-style` | The photo is photographic / photoreal (nearly always). |
| `qa-review` | Before `final`: its visual QA (nothing broken, floating, flickering) on the review images. Skip its naming / export audits. |

## 4. Style of the photo (only when the photo has that look)

| Skill | When the photo / the project looks like… |
|---|---|
| `stylized-style` | Stylized, non-photoreal 3D. |
| `cartoon-style` | Cartoon, bold shapes and colours. |
| `anime-style` / `manga-style` | Anime / cel-shaded; manga. |
| `chibi-style` | Chibi / super-deformed. |
| `comic-book-style` | Comic / graphic novel. |
| `lowpoly-style` / `psx-horror-style` / `visual-console-eras` | Low-poly, PS1/PS2 look, a console era. |
| `pixel-art-style` / `retro-8bit-style` / `retro-16bit-style` / `hd-2d-style` | Pixel art, 8-bit, 16-bit, HD-2D. |
| `voxel-style` / `isometric-style` | Voxels; an isometric diorama. |
| `painterly-style` / `hand-painted-style` | Watercolour / oil painting; hand-painted textures. |
| `stop-motion-craft-style` | Claymation, paper craft. |
| `vector-style` / `minimalist-style` | Flat vector; minimalist. |
| `noir-style` | Film noir, high contrast. |
| `frutiger-aero-style` / `neon-retrofuturism` | Glossy 2000s aero; neon, synthwave, vaporwave. |

## 5. The world and the mood of the place (only when it is that world)

| Skill | When the set / object belongs to… |
|---|---|
| `historical-worlds` | A period: medieval inn, western, pirate, samurai, Viking, ancient, Victorian, 19th–20th century, military. |
| `fantasy-worlds` | Medieval / high / dark / urban fantasy. |
| `sci-fi-punk-worlds` | Sci-fi, space, cyberpunk, steampunk, dieselpunk… |
| `apocalypse-worlds` | Post-apocalyptic, zombie, dystopian. |
| `biome-worlds` | Underwater, desert, arctic, jungle, underground, floating islands. |
| `brutalist-mood` | Raw concrete, monumental architecture. |
| `dark-gritty-mood` | Dark, rusty, abandoned, decayed, industrial. |
| `cozy-wholesome-mood` | Cosy, warm, wholesome. |
| `dream-surreal-mood` / `dream-weirdcore-style` / `liminal-space-style` | Dreamlike, surreal, weirdcore, liminal / backrooms. |
| `horror-style` / `indie-horror-aesthetics` / `folk-horror-style` / `analog-found-footage-horror` / `body-horror-style` / `cosmic-eldritch-horror` / `mascot-puppet-horror` | That kind of horror. |

The mood packs steer materials, wear and light; the PHOTO still decides:
never add wear, fog or decay the photo does not show.
