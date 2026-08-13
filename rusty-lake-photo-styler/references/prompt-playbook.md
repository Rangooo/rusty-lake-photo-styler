# Prompt playbook

Use this file after inspecting the source and reading `visual-language.md`.

## Contents

- Controls and request interpretation
- Core world-takeover prompt
- Source-to-world recipes
- 50%, 95%, and 100% examples
- Targeted repair prompts
- Output summary format

## Controls

| Control | Values | Default | Effect |
|---|---|---|---|
| source retention | 0–100% | 25% | How strongly the source constrains the result; see `retention-control.md` |
| identity retention | 0–100% | inherit | Face, body, pet, object, or landmark identity |
| content retention | 0–100% | inherit | Subjects, objects, action, and relationships |
| composition retention | 0–100% | inherit | Crop, viewpoint, pose, placement, and perspective |
| environment retention | 0–100% | inherit | Background, era, location, lighting, and furnishings |
| surrealism | low, medium, high | medium | Scale of dream logic and transformation |
| macabre | none, mild, dark | mild | Mystery through restrained decay, ritual, or body imagery |
| UI | off, game-screen | off | Whether point-and-click interface elements appear |

Interpret common requests:

- “锈湖化”: `source_retention=25%`, default world takeover.
- “更像游戏截图/更锈湖”: world takeover; optionally `UI=game-screen` only if screenshot chrome is wanted.
- “人还能认出来”: usually `source_retention=40%`, `identity_retention=75%`.
- “只换画风/保持原图”: usually `source_retention=95%`, `identity_retention=100%`, `composition_retention=100%`.
- Any explicit percentage or axis override: follow `retention-control.md`.

## Core world-takeover prompt

```text
Use case: style-transfer
Asset type: original Rusty Lake-inspired surreal puzzle tableau seeded by a photograph
Input images: Image 1 is a source reference for conceptual transformation, not a composition template.

Priority: Rusty Lake-inspired rendering remains fully active, while source-content fidelity follows the numeric retention budget. At this default 25% target, create a new scene that stands on its own and do not trace the source composition.

Source-retention target: 25%. This is a conceptual and visual constraint budget, not opacity or pixel mixing.
Axis overrides: none; all axes inherit 25%.
Keep — source anchors only: [2–4 selected anchors].
Release — may change or discard: [face fidelity, pose, clothing, crop, camera angle, background, location, furniture, object count, light, perspective, time period].
Invent — new scene: [archetype, role/action, period setting, stage composition, narrative premise].

Narrative premise: [one ordinary activity interrupted by one impossible event].
Major surreal event: [one scene-level impossibility].
Supporting clues: [zero to two related motifs that participate in the same story].

Style/medium: Original flat 2D hand-drawn point-and-click game illustration; thin slightly uneven charcoal-brown contours; simplified anatomy and object geometry; broad matte color fills; faint watercolor, pencil, pastel, and aged-paper mottling; minimal shallow shading; flattened frontal or diagrammatic perspective; clean puzzle-readable silhouettes.
World design: Late-19th- to mid-20th-century clothing and furnishings; aged wallpaper, old plaster, dark wood, tarnished brass, cloudy glass, faded cloth, stone, paper, or still water as appropriate. Build a coherent room, stage, landscape, station, laboratory, hotel, estate, or ritual setting.
Lighting/mood: Soft shallow ambient light; calm, melancholic, observant, faintly absurd, quietly disturbing; no action spectacle.
Color palette: Mostly parchment, taupe, fog gray, dead green, lake blue-gray, charcoal, dark wood, and bone white, with one or two restrained rust-red, mustard, teal, or pale-blue accents.

Controls: source retention=25%; surrealism=medium; macabre=mild; UI=off. All retention axes inherit 25%. Rusty Lake style strength remains immersive.
Constraints: Retain only the Keep anchors. The result must read as a coherent Rusty Lake-inspired scene without seeing the source. Use original characters and environments; no copied screenshot, named franchise character, official logo, or puzzle solution.
Avoid: source-faithful redraw, photographic filter, same background and clothing, simple sepia treatment, token cube/moth pasted into the old scene, generic gothic fantasy, Tim Burton imitation, steampunk clutter, photorealism, glossy 3D, anime, chibi, thick vector outlines, cinematic bokeh, jump-scare horror, gratuitous gore, text, watermark, caption, inventory bar, arrows, cursor, border, or UI.
```

## Source-to-world recipes

The recipes below describe the default 25% target. Increase or reduce their Keep obligations according to `retention-control.md` and any axis overrides.

### Portrait → resident of the lake

Keep one or two features such as a mole, gaze, hair shape, glasses, or clothing color. Recast the subject as an original investigator, patient, servant, hotel guest, relative, performer, or traveler. Change clothing to period attire, restage the body, widen the crop, and build a complete room or passage around an ordinary task. Use an evocative resemblance by default, not a near-identical face.

### Group → family or ritual tableau

At the default target, keep one relationship cue and optionally person count when it is the strongest anchor. Recompose as an ancestral portrait, dining scene, waiting room, ceremony, or stage act. At higher content and identity retention, retain every required person and relationship while still translating the world. Give the group one shared mystery.

### Pet → familiar or guest

Keep species and one marking. Recast it as a solemn familiar, messenger, guardian, hotel guest, portrait subject, or specimen. Change pose, scale, surroundings, and optional period clothing. Avoid cute mascot treatment.

### Landscape → lake-world location

Keep one terrain silhouette and one color/weather cue. Recompose into a distant manor or mill beside still water, an island approach, a ferry crossing, a forest shrine, or a wrong reflection. Add architecture or figures when they strengthen the scene. Do not reproduce the original viewpoint.

### Interior → puzzle chamber

Keep one window, doorway, cabinet, chair, or floor pattern. Replace the rest with an ordered hotel room, parlor, laboratory, institutional room, station, theater, evidence room, or box chamber. Center the ordinary task and strange event.

### Still life → ritual or evidence scene

Keep one or two objects. Convert them into a meal, offering, specimen, alchemical experiment, cabinet puzzle, covered dish, or stage trick. Change scale, material, count, and arrangement. Add hands or a character when helpful.

## Example: 50% balanced reinterpretation

Start from the core prompt and change only:

```text
Source-retention target: 50%. Keep the main subject or central idea plus several distinctive anchors.
Controls: source retention=50%; surrealism=medium; macabre=none or mild; UI=off. All retention axes inherit 50%. Rusty Lake style strength remains immersive.
Keep: preserve enough face/object/landmark structure to recognize the source, but rebuild its role, setting, and composition unless separately retained.
```

## Example: 95% faithful redraw

```text
Use case: style-transfer
Input images: Image 1 is the primary edit target.
Primary request: Redraw the complete photograph in a restrained Rusty Lake-inspired 2D illustration style while preserving the source.
Source-retention target: 95%. Preserve nearly all identity, content, relationships, crop, and layout.
Controls: source retention=95%; identity retention=100%; composition retention=100%; surrealism=low; macabre=none; UI=off. Content and environment inherit 95%. Rusty Lake style strength remains immersive.
Constraints: Preserve identity, people count, pose, crop, camera angle, key objects, background structure, and relationships. Change primarily medium, palette, texture, and atmosphere.
Avoid: extra people, animalization, gore, motif overload, copied game content, text, watermark, or UI.
```

## Example: 100% content-preserving conversion

```text
Use case: style-transfer
Input images: Image 1 is the primary edit target.
Source-retention target: 100%. All retention axes are 100%.
Primary request: Redraw the entire source as a Rusty Lake-inspired flat 2D hand-drawn illustration while keeping every visible content and geometry constraint.
Constraints: Keep every person, identity, object, count, pose, expression, relationship, crop, viewpoint, placement, scale, perspective, background element, and lighting direction. Do not add, remove, replace, move, or reinterpret visible content. Fully translate linework, shapes, palette, texture, material rendering, and mood into the Rusty Lake-inspired visual system.
Avoid: new anomaly, new motif, period replacement, animalization, altered text, changed object, changed background, changed composition, photographic filter, copied game content, logo, watermark, or UI.
```

## Targeted repair prompts

### Source still dominates the requested percentage

```text
The result exceeds the [N]% retention target. Rebuild it more radically. Keep only [selected anchors]. Release [specific source features]. Create a new [scene archetype] with a clear ordinary activity and one scene-level surreal event. Do not solve this by adding more floating cubes, moths, masks, or symbols.
```

### Looks like generic gothic art

```text
Remove gothic-fantasy spectacle, ornate clutter, dramatic darkness, and exaggerated horror. Restore flat frontal point-and-click staging, faded everyday materials, muted matte colors, simple object silhouettes, neutral expressions, shallow ambient light, and one precise absurd event.
```

### Motifs feel pasted on

```text
Remove decorative motifs that do not affect the scene. Choose one major impossible event and make every remaining prop causally or symbolically support it. Integrate the anomaly into the character's activity, room mechanism, reflection, meal, experiment, or passage.
```

### Identity too exact

```text
Reduce portrait fidelity to an evocative echo. Keep only [mole/gaze/hair/glasses/color], then redesign face planes, period costume, body pose, crop, and role as an original character belonging to this world.
```

### Identity not recognizable enough

```text
Restore only the listed identity anchors: [features]. Keep the new scene, costume, composition, palette, and surreal event unchanged. Do not return to the source background or photographic crop.
```

### Too photographic

```text
Replace realistic textures and cinematic lighting with thin imperfect contours, broad matte fills, faint paper/watercolor mottling, simplified planes, flattened perspective, shallow ambient shading, and clean puzzle-readable silhouettes. Keep the invented scene and narrative unchanged.
```

### Unwanted game UI

```text
Remove all inventory slots, arrows, cursors, borders, captions, and interface elements. Reconstruct the illustration beneath them without changing the scene.
```

## Output summary format

```text
目标来源保留度：[N]%；分项覆盖：[axes or none]；保留锚点：[anchors]。已按沉浸式锈湖世界重构。
```
