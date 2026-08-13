---
name: rusty-lake-photo-styler
description: Reimagine an attached or local photograph as a new Rusty Lake / Cube Escape-inspired 2D surreal puzzle scene with a user-selectable 0–100% source-retention target and optional separate identity, content, composition, and environment retention. Use when the user asks to 锈湖化/锈湖风格化 a portrait, selfie, group photo, pet, object, food, room, building, or landscape; wants a Rusty Lake avatar/poster/wallpaper inspired by a photo; specifies how much of the original image to keep; or wants several retention-level variants. Default to 25% source retention when unspecified, prioritizing the complete visual world, staging, period atmosphere, and dream logic over source fidelity.
---

# Rusty Lake Photo Styler

Use a photograph as a seed, not a template. Build a convincing new Rusty Lake-inspired world first, then carry only enough source anchors to make the transformation feel personally connected. Do not default to redrawing the photograph faithfully and decorating it with franchise motifs.

## Required references

Read all three files before constructing the image prompt:

- [references/visual-language.md](references/visual-language.md) for the researched style system, world-building grammar, scene mappings, and anti-patterns.
- [references/retention-control.md](references/retention-control.md) for interpreting, budgeting, prompting, and validating 0–100% source retention.
- [references/prompt-playbook.md](references/prompt-playbook.md) for preservation controls, prompt recipes, and repair prompts.

## Workflow

### 1. Resolve and inspect the source

- Treat the photograph as the **source reference for transformation**. Use edit mode, but do not treat every pixel as invariant.
- If it has a local path, inspect it with `view_image`. Pass `referenced_image_paths` to `image_gen` when every target image has a local path.
- If it exists only in recent conversation context, pass the smallest `num_last_images_to_include` that includes it, usually `1`.
- If no photograph is available, ask the user to attach one. Do not invent a substitute source.
- Identify its subject category, emotional cue, strongest shape, dominant color, one or two distinctive traits, and possible symbolic reading.
- For several photos, label every role and choose one primary source. Do not merge identities unless requested.

### 2. Set the source-retention budget

- Accept any integer target from `0%` to `100%`. Interpret it with `retention-control.md`; never describe it as opacity, blending, or a measurable percentage of pixels.
- Clamp values below `0` to `0` and values above `100` to `100`, and tell the user that the input was normalized.
- Default to `source_retention=25%` when the user only says “锈湖化这张照片.” This is the world-takeover range.
- Accept natural expressions such as “保留三成,” “大概一半,” “尽量保留,” or “只留一点.” Normalize them to numeric targets using the reference.
- Accept optional axes: `identity_retention`, `content_retention`, `composition_retention`, and `environment_retention`. An explicit axis overrides the global percentage for that axis.
- If the user asks for several percentages, create one independent image per target. Do not combine them into a collage unless requested.
- Keep Rusty Lake style strength immersive at every target. A higher source-retention number preserves more source constraints; it does not authorize weaker styling. Derive scene and composition freedom from the numeric retention band instead of maintaining a second qualitative preservation mode.

Examples:

- `source_retention=15%`: almost complete world takeover.
- `source_retention=40%`: the subject or central idea remains recognizable inside a rebuilt scene.
- `source_retention=70%`: preserve the main subject, action, and several spatial relationships; still translate the period, medium, and atmosphere strongly.
- `source_retention=95%`: preserve nearly all content and composition; perform a faithful Rusty Lake-inspired redraw.
- `source_retention=30%, identity_retention=80%, environment_retention=0%`: keep the face recognizable while replacing the world completely.

### 3. Extract anchors, then release the source

Write an explicit **Budget / Keep / Release / Invent** brief:

- **Budget:** state the global target and every axis override. Translate the applicable percentage band into concrete obligations using `retention-control.md`.
- **Keep:** select the number and type of anchors appropriate to the budget. At 25%, normally choose 2–4 anchors. Examples: a cheek mole and sideways gaze; a pear and tall bottle; a glacier silhouette and turquoise water; a red coat; a pet's white ear.
- **Release:** list what the result may abandon: photographic crop, exact face, pose, garment, background, furniture, object count, lighting, perspective, location, or time period.
- **Invent:** design a new scene whose staging, architecture, costume, props, and symbolic event follow `visual-language.md`.

Do not preserve an element merely because it is visible. Every retained element must serve recognition, mood, or narrative.

### 4. Build a Rusty Lake scene

Scale world-building freedom to the retention budget:

- `0–55%`: choose a new coherent scene archetype and narrative premise.
- `56–75%`: preserve the main subject, action, and key relationships; translate them into a substantially rebuilt Rusty Lake-inspired world.
- `76–90%`: keep the recognizable scene and layout; selectively replace period, materials, supporting props, and narrative context.
- `91–99%`: keep nearly all scene content and geometry; focus invention on rendering, materials, palette, atmosphere, and a restrained anomaly.
- `100%`: do not invent, add, remove, replace, or relocate visible content. Apply the Rusty Lake-inspired drawing system and atmosphere only.

When the budget permits scene invention, choose one coherent archetype before choosing motifs:

- decaying hotel room or dining hall
- timeworn family parlor, garden, laboratory, or ritual chamber built from original layouts and props
- isolated lake, island, mill, boat crossing, forest shrine, or mountain approach
- institutional room, station, train compartment, theater stage, evidence room, or box-like chamber

Then define as much of the following as the budget permits:

1. **Narrative premise** — one sentence explaining what strange event appears to be happening.
2. **Stage composition** — frontal or diagrammatic view; clearly separated figures and clue-like objects.
3. **Period translation** — replace contemporary clothing and surroundings with late-19th- to mid-20th-century forms only to the degree allowed by identity, content, and environment retention.
4. **Material system** — aged wallpaper, dark wood, tarnished brass, cloudy glass, old cloth, stone, paper, still water.
5. **Palette** — muted neutrals with one or two controlled accent colors.
6. **Surreal event** — at `0–55%`, one major impossibility plus up to two supporting motifs; at `56–90%`, scale the event down to fit preserved content; at `91–99%`, use at most one restrained anomaly; at `100%`, add none unless the user separately authorizes content changes. Motifs must participate in the story, not float as stickers.

The result should be identifiable as a Rusty Lake-inspired scene even if the viewer never sees the source photo. This requirement applies at every retention percentage.

### 5. Transform with the built-in image generator

- Use built-in `image_gen` in edit mode.
- Start the prompt with `Use case: style-transfer` and label the input `source reference for conceptual transformation`.
- State explicitly: **Rusty Lake-inspired rendering remains fully active, while source-content fidelity follows the numeric budget**.
- Include the Budget / Keep / Release / Invent brief and the selected archetype.
- At `0–75%`, ask for a complete or substantial scene reconstruction. At `76–90%`, ask for selective scene transformation. At `91–100%`, ask for a full-frame illustrated redraw that respects the high-retention obligations. Never ask for a photographic filter, traced overlay, or decorative motif pass.
- Ask for no logo, watermark, caption, inventory bar, navigation arrows, cursor, or interface chrome unless game-screen UI is requested.
- Preserve exact readable text only when requested. Quote it verbatim; otherwise omit incidental source text.
- Generate one strong result first. Make variants only when requested.

### 6. Validate style dominance

Check the returned image in this order:

1. Would it read as a coherent Rusty Lake-inspired scene without the source beside it?
2. Has the scene, costume, staging, palette, material system, and narrative been rebuilt rather than merely filtered?
3. Does the amount of retained identity, content, composition, and environment match the requested percentage band and any axis overrides?
4. Is there one readable narrative impossibility with related motifs rather than random symbol placement?
5. Is the work a flat, hand-drawn, puzzle-legible 2D tableau rather than generic gothic art, realism, or anime?
6. Are anatomy, object logic, text, and motif count controlled?

Fail the result if it lands outside the requested retention band: either the source dominates too much at low percentages or recognition disappears at high percentages. Use the under-retention or over-retention repair prompt in `retention-control.md`.

### 7. Deliver

- Render the final image inline.
- For project-bound work, copy it into the workspace with a non-destructive versioned name.
- Report the saved path and summarize the target percentage, axis overrides, and retained anchors.
- Describe it as “Rusty Lake-inspired” or “锈湖风格化”; do not imply official affiliation.

## Hard rules

- Do not download or bundle copyrighted game screenshots as style assets. Use the distilled written visual system.
- Do not copy a named character, room, puzzle solution, composition, or official logo.
- Do not use a black cube, moth, or animal head as a substitute for scene-level transformation.
- Do not claim that an exact numeric retention percentage can be measured from the output. Treat it as an art-direction target and validate against its band.
- Do not equate Rusty Lake with indiscriminate gore; use unsettling ritual, memory, transformation, and implication.
- Do not expose private source images beyond the requested image workflow.
