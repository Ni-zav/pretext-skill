# Examples

## 1. Basic prepare + layout

```ts
import { prepare, layout } from '@chenglou/pretext'

const prepared = prepare('Hello world', '16px Inter')
const result = layout(prepared, 400, 24)

console.log(result.height, result.lineCount)
```

## 2. Per-line rendering

```ts
import { prepareWithSegments, layoutWithLines } from '@chenglou/pretext'

const prepared = prepareWithSegments(text, '700 48px Space Mono')
const result = layoutWithLines(prepared, width, 56)

ctx.font = '700 48px Space Mono'
for (const line of result.lines) {
  ctx.fillText(line.text, 0, line.y)
}
```

## 3. Streaming line flow

```ts
import { prepareWithSegments, layoutNextLine } from '@chenglou/pretext'

const prepared = prepareWithSegments(text, '400 20px Georgia')
let cursor = { segmentIndex: 0, graphemeIndex: 0 }
let y = 0

while (true) {
  const width = y < imageBottom ? leftColumnWidth - imageWidth : leftColumnWidth
  const line = layoutNextLine(prepared, cursor, width)
  if (!line) break
  cursor = line.end
  y += lineHeight
}
```

## 4. Glyph bodies with home positions

```ts
const glyphs = []

for (const glyph of laidOutGlyphs) {
  glyphs.push({
    char: glyph.char,
    homeX: glyph.x,
    homeY: glyph.y,
    x: glyph.x,
    y: glyph.y,
    vx: 0,
    vy: 0,
    rotation: 0,
    vr: 0,
    heat: 0,
  })
}
```

## 5. Spring recovery

```ts
for (const g of glyphs) {
  const dx = g.homeX - g.x
  const dy = g.homeY - g.y

  g.vx += dx * 0.04
  g.vy += dy * 0.04
  g.vx *= 0.9
  g.vy *= 0.9
  g.x += g.vx
  g.y += g.vy
}
```

## 6. Local blast

```ts
function blast(cx, cy, radius, force) {
  for (const g of glyphs) {
    const dx = g.x - cx
    const dy = g.y - cy
    const d2 = dx * dx + dy * dy
    if (d2 > radius * radius) continue

    const d = Math.max(1, Math.sqrt(d2))
    const power = (1 - d / radius) * force

    g.vx += (dx / d) * power
    g.vy += (dy / d) * power
    g.heat = 1
  }
}
```

## 7. HiDPI canvas setup

```ts
const dpr = window.devicePixelRatio || 1
canvas.width = containerWidth * dpr
canvas.height = containerHeight * dpr
canvas.style.width = `${containerWidth}px`
canvas.style.height = `${containerHeight}px`
ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
```

## 8. Reduced motion switch

```js
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches

const config = {
  spring: reduceMotion ? 0.02 : 0.04,
  attractForce: reduceMotion ? 0.0 : 0.08,
  particleCount: reduceMotion ? 0 : 120,
}
```

## 9. Progressive enhancement wrapper

```js
function measureTextSafe(text, font, width, lineHeightPx) {
  try {
    const prepared = prepare(text, font)
    return layout(prepared, width, lineHeightPx)
  } catch {
    return null
  }
}
```

Use this when you want a safe fallback path instead of a hard failure.
