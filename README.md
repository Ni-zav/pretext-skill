# Pretext Skill

This skill helps agents use [@chenglou/pretext](https://github.com/chenglou/pretext) correctly.

## Pick a mode first

- **Pretext-only** for exact text measurement, wrapping, auto-fit sizing, and obstacle-aware flow.
- **Pretext + Three.js** for spatial heroes, particles, depth, or typographic scenes that need camera staging.

If the task is only layout, stay in Pretext-only mode. Add Three.js only when motion or spatial composition materially improves the result.

## Included files

- [SKILL.md](./SKILL.md) — main instructions and mode selection
- [references/api.md](./references/api.md) — API reference and usage shapes
- [references/gotchas.md](./references/gotchas.md) — critical bugs and pragmatic pitfalls
- [references/patterns.md](./references/patterns.md) — layout and motion patterns
- [references/when-not-to-use.md](./references/when-not-to-use.md) — guard rails for simpler solutions
- [CHECKLIST.md](./CHECKLIST.md) — build acceptance checks
- [TASK.md](./TASK.md) — mission brief for generating a prototype
- [PROMPTS.md](./PROMPTS.md) — reusable prompts for common tasks
- [EXAMPLES.md](./EXAMPLES.md) — compact starter patterns

## Discovery phrases

Use this skill when the request mentions any of the following:

- pretext
- @chenglou/pretext
- text measurement without DOM
- text layout without DOM
- canvas text rendering
- layoutNextLine
- auto-fit font size
- obstacle-aware reflow
- Textura-style layout
- Breaker
- Pinch-Type
- Dokobot
- Three.js typographic hero

## Practical rule

If the output only needs a correct text layout, do not add scene complexity.
If the output needs a screen-recordable artifact, add Three.js only where it gives the text system a real advantage.

## Quick start

Install manually in a compatible coding agent's skill directory, for example:

```sh
git clone https://github.com/Ni-zav/pretext-skill.git ~/.claude/skills/pretext
```

For other agents, use their documented skill location and inspect the files before enabling. Install the upstream Pretext package in the target JavaScript project according to its current documentation. This repository supplies instructions and snippets, not a prebuilt application.

Try measuring a paragraph at several widths and compare line count and height against rendered text with fonts loaded. Next try obstacle-aware layout. Add Three.js only for genuine spatial interaction. Use [EXAMPLES.md](EXAMPLES.md) and [CHECKLIST.md](CHECKLIST.md).

## Demo verification

Record upstream version, browser, font, expected and observed layout before publishing visual samples. Existing snippets are not a verified packaged demo. Confirm code and asset licensing before redistribution; this documentation change assigns no license.
