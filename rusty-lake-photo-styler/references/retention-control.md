# Source-retention control

Use source retention as an art-direction budget: how strongly the source photograph constrains identity, content, composition, and environment in the final scene. It is not opacity, pixel blending, denoising strength, or a mathematically measurable similarity score.

## Contents

- Inputs and natural-language normalization
- Retention bands and surreal intensity
- Per-axis overrides
- Brief and prompt construction
- Worked examples and multi-ratio requests
- Validation, repair, and reporting

## Inputs

Accept an integer `source_retention` from `0` to `100`.

If unspecified, use `25`.

Clamp out-of-range input to the nearest endpoint and report the normalization. Examples: `-10%` becomes `0%`; `130%` becomes `100%`.

Normalize natural language conservatively:

| User wording | Target |
|---|---:|
| 完全不要原图 / 只借题 | 0% |
| 只留一点 / 几乎不保留 | 10% |
| 少量保留 / 锈湖接管 | 25% |
| 保留三成 | 30% |
| 四成左右 | 40% |
| 一半 / 各占一半 | 50% |
| 大部分保留 | 70% |
| 尽量保留 / 高度相似 | 85% |
| 只换画风 / 不改内容 | 95% |
| 全部保留 | 100% |

If the wording falls between these examples, choose the nearest reasonable integer. Do not ask a blocking question unless two interpretations would materially conflict.

## Retention bands

Treat exact numbers as targets within these observable bands.

| Target | Source obligations | Creative freedom |
|---|---|---|
| 0% | Keep no visual anchor; retain at most the broad semantic category or mood. | Invent all subjects, roles, objects, setting, era, viewpoint, and composition. |
| 1–20% | Keep 1–2 weak anchors: one color, silhouette, trait, material, or emotional cue. | Replace nearly everything; complete world takeover. |
| 21–35% | Keep 2–4 clear anchors. The source connection is discoverable but secondary. | Rebuild role, scene, period, clothing, camera, and narrative. Default `25%`. |
| 36–55% | Keep the main subject or central idea plus several distinctive anchors. | Create a new role, setting, and composition; source remains recognizable in concept. |
| 56–75% | Keep main subject identity, core action/relationship, and several major objects or spatial cues. | Translate era, costume, atmosphere, supporting objects, and some staging. |
| 76–90% | Keep identity, most content, action, and recognizable layout. | Strongly redraw medium, palette, materials, period treatment, and surreal logic; make selective scene changes. |
| 91–99% | Keep nearly all subjects, objects, relationships, crop, and layout. | Change primarily rendering, palette, texture, atmosphere, and a restrained anomaly. |
| 100% | Keep all visible subjects, object inventory, identity, pose, relationships, camera geometry, crop, and background structure. | Redraw only the representation into the Rusty Lake-inspired medium; do not add, remove, or relocate content unless requested separately. |

At every band, the final image must still exhibit the full hand-drawn medium, muted palette, period-worn material language where compatible, quiet staging, and controlled uncanny atmosphere. `source_retention=100%` means full content retention, not zero stylization.

## Retention and surreal intensity

Unless the user explicitly sets surrealism or authorizes particular changes, use:

| Source retention | Default surreal treatment |
|---|---|
| 0–55% | One major impossible event plus up to two related clues |
| 56–75% | One moderate event plus at most one supporting clue |
| 76–90% | One restrained event integrated into preserved content |
| 91–99% | At most one subtle anomaly that does not displace required content |
| 100% | Atmosphere only; add no visible anomaly or new object |

An explicit user request for a transformation, animal head, body-horror element, new object, or game UI is a separate content-change instruction and may override this table. State the override in the brief.

## Per-axis overrides

Support four optional axes from `0` to `100`:

- `identity_retention`: face, age, hair, body/pet markings, object or landmark identity.
- `content_retention`: people count, object inventory, action, relationships, and semantic subject matter.
- `composition_retention`: crop, viewpoint, pose, placement, scale, perspective, and negative space.
- `environment_retention`: background, location, era, architecture, furniture, lighting, weather, and material context.

Rules:

1. Start every axis at the global `source_retention` target.
2. Replace an axis with its explicit override when supplied.
3. Do not average axes back into a new global score. Each axis creates its own obligations.
4. Resolve conflicts by honoring the more specific axis. Example: global `30%`, identity `85%`, environment `0%` means preserve a highly recognizable person in an entirely new world.
5. For a non-human source, interpret identity as the exact recognizable form of the pet, product, building, landmark, or hero object.
6. Derive scene freedom and composition freedom from `environment_retention` and `composition_retention`; do not add separate qualitative `scene=preserve/rebuild` or `composition=free/preserve` controls.

## Converting a target into a brief

Write this before prompting:

```text
Retention budget:
- global: 30%
- identity: 80% (override)
- content: 30%
- composition: 15% (override)
- environment: 0% (override)

Keep: exact facial structure, mole, gaze, hair shape; one gray color cue.
Release: modern clothes, close crop, seated pose, background, lighting, furniture, location.
Invent: full-figure period records clerk in a lakeside institution, new frontal room, mirror-memory event.
```

Make Keep obligations observable. “Keep 40%” alone is not sufficient; name the subject, objects, relationships, geometry, or environmental traits that represent the budget.

## Prompt block

Insert this near the top of the image prompt:

```text
Source-retention target: [N]%. This is a conceptual and visual constraint budget, not opacity or pixel mixing.
Axis overrides: identity=[N]%; content=[N]%; composition=[N]%; environment=[N]%. [Omit absent overrides.]
Retention-band obligations: [summarize the applicable band for each axis].
Keep: [specific observable anchors and invariants].
Release: [source traits that may change or disappear].
Invent: [new scene, role, period, staging, and event].
Rusty Lake style strength remains immersive regardless of retention target.
```

Repeat critical high-retention obligations in `Constraints:`. Repeat low-retention releases in `Avoid:` to prevent the generator from tracing the source.

## Worked examples

### Default world takeover

```text
source_retention=25%
```

All axes inherit 25%. Keep 2–4 anchors; rebuild the role, scene, period, viewpoint, and narrative.

### Recognizable person in a new world

```text
source_retention=30%
identity_retention=80%
environment_retention=0%
composition_retention=15%
```

Preserve the face and distinguishing traits strongly, replace the background completely, and freely restage the body and camera.

### Same room, new event

```text
source_retention=55%
environment_retention=80%
composition_retention=65%
content_retention=35%
```

Keep the room and much of its geometry recognizable, but replace most object inventory and invent a new activity and surreal event.

### Near-faithful redraw

```text
source_retention=95%
identity_retention=100%
composition_retention=100%
```

Keep nearly all visible content and geometry while fully translating medium, palette, material treatment, and atmosphere.

## Several requested ratios

If the user requests multiple percentages, issue one independent image-generation call per percentage. Use the same source and the same core narrative when comparison is the goal, but adjust Keep / Release / Invent for each target.

Suggested comparison sets:

- two versions: `25%` and `75%`
- three versions: `15%`, `50%`, and `85%`
- five-point study: `0%`, `25%`, `50%`, `75%`, and `100%`

Do not present a montage unless requested; preserve each full-resolution deliverable.

## Validation

Evaluate observable retention by axis, not by pixel distance.

- At `0–35%`, fail if the original crop, clothing, background, object layout, and photographic lighting still dominate.
- At `36–55%`, fail if the main subject or core idea cannot be connected to the source.
- At `56–75%`, fail if identity/action/main relationships disappear, or if the result merely traces the photo.
- At `76–100%`, fail if important subjects, objects, relationships, or geometry are missing beyond the permitted band.
- At every target, fail if the Rusty Lake-inspired medium and world language are weak.

### Repair over-retention

```text
The result retains more source material than the [N]% target allows. Keep only [anchors]. Release [specific crop, pose, clothing, background, object layout, lighting, or viewpoint]. Rebuild the scene and narrative more radically. Do not add more decorative franchise symbols; change the world itself.
```

### Repair under-retention

```text
The result retains less source material than the [N]% target requires. Restore [specific identity, subjects, objects, action, relationships, layout, or environment] while keeping the current Rusty Lake-inspired medium, palette, period atmosphere, and surreal event. Do not revert to photorealism.
```

## Reporting

Report the requested target, not an unverified achieved score:

```text
目标来源保留度：30%；分项：人物身份 80%、构图 15%、环境 0%。保留锚点：面颊痣、侧望、束发和灰色线索。
```
