# When Not to Use Pretext

Pretext is powerful, but it is not the right answer for every text problem.

## Do not use Pretext when

- CSS already handles the layout you need.
- The content is HTML, not plain text.
- You only need styling, not measurement.
- The page is a normal article, form, or documentation layout.
- A fragile virtualizer integration would be harder to maintain than native layout.
- Fonts cannot be loaded reliably before the measurement step.
- The project does not need exact dimensions before rendering.

## Prefer simpler tools when

- flexbox or grid already solves the structure.
- plain canvas text is enough and layout does not need to be precise.
- SVG or HTML semantics matter more than custom measurement.
- the only requirement is responsive typography, not custom wrapping logic.

## Use progressive enhancement when possible

Start with a basic readable layout first.
Then add Pretext only for the parts that need exact measurement, auto-fit logic, or obstacle-aware flow.

That keeps the result robust when measurement is unavailable or incomplete.
