# API Reference

## Two-phase model

Pretext is built around two phases:

1. `prepare()` does the expensive segmentation and measurement work once.
2. `layout()` or its line-level variants reuse that prepared data cheaply.

This is the core pattern to preserve in every integration.

## Installation

```bash
npm install @chenglou/pretext
```

CDN-style usage is also common in demos.

## Main functions

### `prepare(text, font)`

Prepare text for later layout.

Use it when you only need total height or line count.

### `layout(prepared, maxWidth, lineHeight)`

Return the final wrapped result for a fixed width and line height.

Use this when you only need the overall height or number of lines.

Important:

- `lineHeight` must be absolute pixels, not a multiplier.
- If your CSS says `line-height: 1.5` on a 14px font, pass `21`.

### `prepareWithSegments(text, font)`

Prepare text while keeping segment-aware detail for richer rendering.

Use this when you need glyph-level or line-level animation, custom wrapping, or obstacle-aware layout.

### `layoutWithLines(prepared, maxWidth, lineHeight)`

Return line objects with text and position data.

Use this when you want to render or animate each line yourself.

### `layoutNextLine(prepared, cursor, width)`

Return one line at a time with an updated cursor.

Use this when width changes per line, such as around shapes or in streaming flows.

### `walkLineRanges(prepared, maxWidth, callback)`

Walk line ranges without materializing strings.

Use this when you only need widths and ranges, not line text.

### `clearCache()`

Clear internal measurement caches.

Use this when switching fonts or locales in a long-lived app.

### `setLocale(locale?)`

Set locale and refresh internal caches.

Use this when segmentation rules need to change for language-specific layout.

## Common types

```ts
type LayoutCursor = {
  segmentIndex: number
  graphemeIndex: number
}

type LayoutLine = {
  text: string
  width: number
  start: LayoutCursor
  end: LayoutCursor
}

type LayoutLineRange = {
  width: number
  start: LayoutCursor
  end: LayoutCursor
}
```

## Practical notes

- The same text and font should always use the same prepared object when possible.
- Fonts should be loaded before measurement.
- Named fonts are safer than `system-ui` on macOS.
- `layout()` is arithmetic after preparation, so it is safe to call often.
- `walkLineRanges()` is the cheapest path when you do not need line strings.
- Keep the exact font string in sync between measurement and rendering.

## Minimal usage pattern

```js
import { prepare, layout } from '@chenglou/pretext'

const prepared = prepare('Hello world', '16px Inter')
const result = layout(prepared, 400, 24)

console.log(result.height, result.lineCount)
```

## Rendering pattern

```js
import { prepareWithSegments, layoutWithLines } from '@chenglou/pretext'

const prepared = prepareWithSegments(text, '700 48px Space Mono')
const result = layoutWithLines(prepared, width, 56)

ctx.font = '700 48px Space Mono'
for (const line of result.lines) {
  ctx.fillText(line.text, 0, line.y)
}
```
