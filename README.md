# Rusty Lake Photo Styler

A Codex skill that reimagines a photograph as an original, Rusty Lake-inspired 2D surreal puzzle scene.

The skill treats the source image as an adjustable creative constraint rather than a fixed composition. Users can choose a global source-retention target from `0%` to `100%`, or override identity, content, composition, and environment separately.

## Highlights

- Defaults to `25%` retention for a strong world-takeover transformation.
- Supports portraits, groups, pets, objects, food, interiors, buildings, and landscapes.
- Separately controls identity, content, composition, and environment retention.
- Converts natural-language requests such as “keep about half” or “keep the person, replace the background.”
- Validates under-retention and over-retention, then supplies targeted repair prompts.
- Avoids copying official screenshots, characters, rooms, puzzle solutions, or logos.

## Install

Copy the skill directory into your Codex skills folder:

```sh
git clone https://github.com/Rangooo/rusty-lake-photo-styler.git
cp -R rusty-lake-photo-styler/rusty-lake-photo-styler ~/.codex/skills/
```

Restart Codex if the skill does not appear immediately.

## Use

Examples:

```text
Use $rusty-lake-photo-styler to transform this photo with 25% source retention.

锈湖化这张照片，原图保留 50%。

原图保留 30%，人物身份保留 80%，背景保留 0%，构图保留 15%。

分别生成原图保留 15%、50%、85% 的三个版本。
```

Retention percentages are art-direction targets, not opacity values or measurable pixel-similarity scores.

## Structure

```text
rusty-lake-photo-styler/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── prompt-playbook.md
    ├── retention-control.md
    └── visual-language.md
```

No source photographs, generated examples, copyrighted game screenshots, or official game assets are included.

## Disclaimer

This is an unofficial fan-made workflow and is not affiliated with, endorsed by, or sponsored by Rusty Lake. “Rusty Lake” and “Cube Escape” are used only to identify the requested visual inspiration. Users are responsible for having permission to transform and publish their input photographs.

## License status

No open-source license has been granted in this initial release. The repository is public for viewing and evaluation; all rights remain with their respective owners unless stated otherwise.
