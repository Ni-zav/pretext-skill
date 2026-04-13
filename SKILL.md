---
name: pretext
description: "Build with @chenglou/pretext for either pure text-layout work or Pretext + Three.js hero systems. Use when working on text measurement, text layout without DOM, canvas text rendering, layoutNextLine, auto-fit font size, obstacle-aware reflow, Textura-style DOM-free layouts, glyph physics, editorial flow, Breaker, Pinch-Type, Dokobot, or Three.js-based typographic scenes."
argument-hint: "[goal] [stack] [constraints]"
---

# Pretext Skill

Pretext is a text measurement and layout engine. It measures once, then lays out cheaply. Use it when exact text dimensions matter before or during rendering.

## Choose the mode

- **Pretext-only**: use for measurement, wrapping, auto-fit, obstacle-aware flow, or any layout problem that does not need depth or scene rendering.
- **Pretext + Three.js**: use when the text system needs spatial staging, particles, camera depth, or a viral hero scene.

Start with Pretext-only unless Three.js materially improves the result.

## When to use

- text measurement without DOM
- responsive line wrapping with exact control
- auto-fit font sizing
- obstacle-aware or variable-width flow
- canvas/WebGL text systems that need home positions
- hero interactions where text remains readable at rest
- DOM-free layouts or editorial systems
- text-aware gameplay, destruction, or recovery

## When not to use

- CSS already solves the layout
- the content is HTML, not plain text
- you only need styling, not measurement
- you need a normal article or form page
- the integration depends on a fragile virtualizer
- fonts cannot be loaded before measuring

## Core workflow

1. Decide which API answers the question.
2. Load fonts first and keep the font string exact.
3. Convert CSS line-height to pixels before calling layout.
4. Cache prepared text by text + font.
5. Re-layout only when width, font, or content changes.
6. Keep home positions separate from live motion.
7. Use reduced motion and lower density on mobile.
8. Reference the deeper files only when needed.

## API choice

| Need | API path | Notes |
|---|---|---|
| Height or line count | `prepare` + `layout` | Best when you only need total size. |
| Per-line text and positions | `prepareWithSegments` + `layoutWithLines` | Best for rendering or animation. |
| Text flowing around obstacles | `prepareWithSegments` + `layoutNextLine` | Best for variable-width editorial flow. |
| Tight range walk | `walkLineRanges` | Best when you do not need string materialization. |
| Font or locale changes | `clearCache` / `setLocale` | Refresh measurement state when needed. |

## Architecture defaults

- Use a DOM shell when the page needs navigation, accessibility, or product copy.
- Use Canvas 2D for hot glyph loops, destruction, or fast per-frame motion.
- Use Three.js only when depth, lighting, or spatial choreography materially improves the result.
- Use a Textura-style layout when text must flow around regions or across multiple blocks.
- Use R3F only when the project already lives in React.

## Pretext-only vs Pretext + Three.js

### Pretext-only

Use this path when the main problem is layout.

- auto-fit headlines
- line wrapping and exact height measurement
- paragraph flow around shapes
- DOM-free editorial layouts
- text-sized cards, labels, or bubbles

### Pretext + Three.js

Use this path when layout is only part of the experience.

- spatial heroes
- depth, particles, or layered cards
- typographic organisms with camera motion
- screen-recordable launch visuals
- scenes where text needs force, volume, or parallax

Prefer the smallest scene that still makes the text system legible.

## Ecosystem patterns

- Textura: DOM-free block layout with Pretext handling text measurement.
- Pinch-Type: resize the text system itself on mobile instead of zooming the page.
- Breaker: words or glyphs become bricks, then recover after impact.
- Dokobot: obstacle-aware relayout playground with draggable shapes.
- Variable ASCII: proportional ASCII or signal text used as a secondary system.

## Resources

- [API reference](./references/api.md)
- [Gotchas](./references/gotchas.md)
- [Patterns](./references/patterns.md)
- [When not to use](./references/when-not-to-use.md)
- [Checklist](./CHECKLIST.md)
- [Task brief](./TASK.md)
- [Reusable prompts](./PROMPTS.md)
- [Examples](./EXAMPLES.md)
