# Rusty Lake visual language

This reference distills recurring traits from a broad sample of official and publicly indexed images across Cube Escape, Hotel, Roots, Paradise, Paradox, The White Door, The Past Within, Underground Blossom, and The Mr. Rabbit Magic Show. Apply the system; do not copy a specific screenshot.

## Contents

- Style hierarchy
- Scene-level world building
- Drawing and surface treatment
- Character and composition grammar
- Palette and motif library
- Intensity ladder
- Mapping by source-photo type
- Anti-patterns
- Research anchors

## Style hierarchy

Prioritize in this order:

1. **World and narrative premise** — the image feels like one moment inside a larger mystery about memory, family, ritual, passage, or transformation.
2. **Quiet frontal staging** — rooms and figures read like a small theater set, evidence board, family portrait, or dollhouse panel.
3. **Period-worn environment** — late-19th- to mid-20th-century clothes, wallpaper, dark wood, brass, old glass, tiled floors, simple institutional or domestic furniture.
4. **Simplified hand-drawn rendering** — thin dark contours, flat matte shapes, mild line wobble, sparse modeling, faint paper/watercolor grain.
5. **Controlled impossibility** — an ordinary scene contains one strong unexplained event, supported by at most two related clues.
6. **Muted color discipline** — most of the frame stays low-saturation; one or two red, mustard, teal, blue, or white cues may carry narrative weight.
7. **Puzzle legibility** — objects are cleanly separated, silhouettes are readable, and clutter is limited.

If only the source composition survives with a cube, moth, mask, or vintage texture pasted into it, the result is not convincing. Rebuild the world, scene, and event.

## Scene-level world building

Construct images from archetype, stage, period, and event—not from filters.

- **Domestic lineage:** faded family parlor, formal dining table, nursery, garden, conservatory, ancestral portraits, roots, seeds, heredity, missing relatives.
- **Investigation and memory:** evidence cabinet, institutional room, telephone, old television, clock, numbered drawer, photographs, mirror, specimen jars.
- **Ritual and alchemy:** laboratory bench, scales, bottles, candle, covered dish, extraction apparatus, altar-like table, botanical or anatomical clues.
- **Passage:** still lake, boat, island, mill, elevator, train station, corridor, curtained stage, locked door, box-like chamber.
- **Transformation:** masks, animal-headed silhouettes, wrong reflections, shadows that detach, objects becoming organs/plants/animals, cubes as memory matter.

Build one ordinary activity—waiting, dining, posing, examining, tending, traveling, serving—then interrupt it with one impossible event. Supporting props should point toward the same mystery.

## Drawing and surface treatment

- Use narrow charcoal, dark-brown, or gray outlines rather than thick comic ink.
- Allow slightly uneven contours and simplified anatomy; keep faces recognizable and emotionally restrained.
- Build color with broad opaque fills plus subtle mottling. Avoid glossy gradients and hyper-detailed brushwork.
- Use modest, mostly ambient lighting. Shadows are soft, shallow, and often secondary to shape readability.
- Keep materials matte: aged paper, faded cloth, old wood, tarnished brass, cloudy glass, plaster, stone.
- Flatten perspective slightly. Objects can feel arranged for inspection rather than photographed through a dramatic lens.
- For outdoor scenes, use watercolor/pencil-like layered planes, mist, still water, distant mountains, sparse trees, and subdued sky.

## Character grammar

- Pose figures frontally or in restrained three-quarter view with quiet hands and limited gesture.
- Favor long, slightly stiff silhouettes and plain geometric garment masses.
- Keep expressions neutral, solemn, tired, or faintly uncanny; avoid exaggerated panic or broad smiles.
- Translate clothing toward vintage cuts only when the user permits scene reinterpretation: buttoned shirts, vests, coats, modest dresses, gloves, bow ties, muted patterns.
- Preserve hair, glasses, facial hair, skin tone, age, and distinguishing features only to the degree required by `identity_retention`; never alter protected personal traits in a demeaning way.
- Anthropomorphic animal heads are a high-intensity narrative device, not a decorative portrait filter. At low identity retention, use one only when the character's role or transformation calls for it; at high identity retention, do not replace the person's face unless explicitly requested.

## Composition grammar

- Favor a centered subject, balanced side objects, and a clear middle-distance plane.
- Let verticals stay vertical and camera height feel eye-level or diagrammatic.
- Use doorways, window frames, arches, curtains, shelves, picture frames, or wall panels as simple nested rectangles.
- Leave breathing room around interactive-looking objects.
- Use symmetry with one subtle disruption: a missing portrait, wrong reflection, black cube, unusual shadow, or displaced object.
- Vignettes, split panels, or top-down/side-by-side views belong to special variants; do not add them automatically.

## Palette

Treat these as anchors, not exact swatches:

- parchment / old plaster: `#D7CCAF`
- taupe / faded wallpaper: `#AFA087`
- charcoal outline: `#2B2925`
- dark wood: `#654936`
- dead leaf green: `#68705B`
- lake blue-gray: `#728B91`
- fog gray: `#B9B7AA`
- restrained mustard: `#AD8A3A`
- faded teal: `#426C6B`
- rust or dried-blood red: `#873631`
- bone / paper white: `#E6DFC8`

Keep roughly 70–85% of the image within muted neutrals. Use saturated accents sparingly.

## Motif library

Choose motifs for meaning and scene fit. Never dump the entire library into one image.

### Memory and time

- black, white, or pale-blue cube
- clock, pocket watch, calendar, numbered drawer
- framed photograph or portrait
- mirror with a slight contradiction
- roots, family tree, seed, flower, egg

### Observation and evidence

- key, envelope, stamped card, matchbox
- jar, specimen, bottle, scale, simple laboratory glassware
- telephone, old television, tape or record player
- eye, moth, crow feather, fish, shrimp

### Place and passage

- still lake, misty mountains, bare island
- elevator, train carriage, station sign, corridor
- wooden door, archway, curtain, birdcage, boat
- patterned wallpaper, red-and-cream checker tile, dark wood cabinet

### Transformation and ritual

- animal mask or animal-headed silhouette
- antlers, bird skull, gloved hand
- candle, wine glass, covered dish
- small impossible shadow, floating object, doubled reflection

## Intensity ladder

### Surrealism

- `none`: no new symbol; rely on staging, medium, palette, and stillness.
- `low`: one subtle anomaly, such as a cube on a table or an inconsistent reflection.
- `medium`: one unmistakable transformation or two related motifs.
- `high`: dream logic may reshape the environment, but preserve the source subject and avoid unrelated lore clutter.

### Macabre intensity

- `none`: melancholy, suspense, and mystery only.
- `mild`: wilted flowers, cracked portrait, empty birdcage, dark liquid, bone-like artifact.
- `dark`: restrained blood, body transformation, or ritual imagery only when explicitly requested. Keep it graphic-design-like rather than realistic gore.

## Mapping by source-photo type

### Portrait or selfie

At the default 25% target, extract one or two facial anchors and an emotional cue, then recast the person as an original resident, patient, investigator, servant, guest, relative, performer, or traveler in a newly built scene. Change pose, crop, clothing, age of surroundings, and viewpoint as needed. Increase identity preservation only through `identity_retention`.

### Couple, family, or group

Apply `content_retention` to person count and relationships, `identity_retention` to recognizable individuals, and `composition_retention` to spacing and pose. At low targets, a group may become a looser family, dinner, ritual, waiting-room, or stage-tableau seed; at high targets, retain every person and relationship. Do not delete or animalize people beyond what those budgets and the user's request permit.

### Pet or animal

Retain species plus one distinctive marking or silhouette, then reinterpret it as a solemn familiar, hotel guest, messenger, portrait subject, specimen, or guardian. Pose and setting may change. Avoid mascot cuteness.

### Interior

Keep one architectural or furniture anchor, then rebuild the room as a frontal puzzle stage: parlor, hotel room, laboratory, institutional cell, station, theater, or evidence room. Replace most contemporary furnishings and reorganize the floor plan for narrative clarity.

### Architecture or street

Keep one facade silhouette, doorway, sign color, or street rhythm; convert the location into an isolated estate, station entrance, hotel, mill, lakeside structure, or deserted passage. Time period, weather, traffic, and viewpoint may change.

### Landscape or travel photo

At low retention, keep one terrain silhouette and one color/weather cue. Recompose freely into an iconic lake-world vista with still water, mist, island, mill, manor, boat, forest path, or impossible reflection when plausible. Preserve the source vista only when the numeric composition and environment targets require it.

### Product, food, or still life

Select one or two recognizable objects and discard the rest as needed. Convert them into meal ingredients, ritual offerings, specimens, alchemical components, evidence, cabinet contents, or stage props. Change scale, material, count, arrangement, and setting to create a puzzle scene.

### Night or low-light photo

Do not crush everything to black. Separate forms with blue-gray, green-gray, brown, and parchment highlights; retain shallow ambient light and readable silhouettes.

## Anti-patterns

Avoid:

- photorealism with a sepia filter
- tracing the source composition and adding one isolated franchise symbol
- preserving contemporary clothes, lighting, background, and camera crop in default world-takeover mode
- timid “style transfer” that changes only linework and palette
- Tim Burton-like spirals, generic gothic castles, steampunk overload, or Victorian clutter
- anime eyes, chibi proportions, thick vector outlines, cel-shaded action poses
- painterly impasto, lush fantasy concept art, neon cyberpunk, glossy 3D, cinematic depth of field
- jump-scare faces, zombie makeup, gratuitous gore, or many horror symbols competing at once
- copying a known room, character lineup, logo, puzzle solution, or screenshot composition
- automatic inventory columns, arrows, cursors, captions, speech bubbles, or fake game UI
- excessive surface noise that makes objects hard to read

## Research anchors

Use these links only for factual/style grounding; do not download their images into the skill:

- Rusty Lake, “Servant of the Lake Devlog 2”: watercolor-and-pencil nature work, layered landscape planes, and the continued hand-drawn 2D approach: https://blog.rustylake.com/servant-of-the-lake-devlog-2-the-canvas-of-servant-of-the-lake/
- Rusty Lake, pastel painting process: https://blog.rustylake.com/pastel-painting-of-rusty-lake-update-2/
- Rusty Lake official press page and collaborator credits: https://press.rustylake.com/
- Official The White Door page: split-screen minimalism and surreal daily routine: https://www.rustylake.com/adventure-games/the-white-door.html
- Official Rusty Lake blog, Paradox room production: hand-painted moth wallpaper and physical prop translation: https://blog.rustylake.com/behind-the-scenes-paradox-studio-shoot/
- Rusty Lake: Roots store page: calm-to-dark tonal shifts and family-tree framing: https://store.steampowered.com/app/532110/Rusty_Lake_Roots/
- Underground Blossom scene coverage: https://www.pocketgamer.com/the-underground-blossom/hands-on/
- The Mr. Rabbit Magic Show overview: restrained stage framing and whimsical-bizarre acts: https://adventuregamehotspot.com/game/1614/the-mr-rabbit-magic-show-freeware

The original research pass also sampled public image-search results for major entries and recurring characters, environments, UI, objects, landscapes, transformations, and color treatments. These written rules are the reusable output of that pass.
