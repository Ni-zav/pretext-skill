# Gotchas

## Critical gotchas

1. `lineHeight` is absolute pixels, not a multiplier.
2. `prepare()` takes text first and font second.
3. Do not reuse prepared measurement across different fonts.
4. Wait for font loading before measuring, or accept fallback metrics.
5. Avoid `system-ui` on macOS when you need exact canvas/DOM parity.
6. In Node, Pretext needs a canvas implementation to measure text.
7. A border adds to both sides, so height estimates must include it.

## Pragmatic gotchas

- The font string used for measurement must exactly match the font string used for rendering.
- HiDPI canvases need `devicePixelRatio` handling and a matching transform.
- `prepare()` is cached, so repeated calls with the same font and text are cheap.
- `layout()` is pure arithmetic after preparation, so it is safe in resize handlers and animation frames.
- Inter-line spaces are consumed by line breaks, so character-to-line mapping needs to account for them.
- `walkLineRanges()` allocates less than `layoutWithLines()`.
- The alphabetic baseline usually needs a hand-tuned offset when rendering lines on canvas.
- Reduced motion should also reduce particle count, force, and density.

## Wrapper pattern

A practical integration wrapper should:

- accept line-height in CSS-friendly form
- convert it to pixels before calling Pretext
- return `null` when measurement fails
- keep progressive enhancement as a valid fallback path

```js
function measureText(text, font, width, lineHeightMultiplier = 1.5) {
  const prepared = prepare(text, font)
  const fontSize = 16
  const lineHeight = fontSize * lineHeightMultiplier
  return layout(prepared, width, lineHeight)
}
```

## Failure symptoms

- Tiny heights usually mean lineHeight was passed as a multiplier.
- Drift between DOM text and canvas text usually means the font string is not identical.
- Jumpy layout after resize usually means layout is being rerun too often or too early.
- Fuzzy text usually means the canvas has not been set up for HiDPI.
