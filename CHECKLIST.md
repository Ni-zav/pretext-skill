# Acceptance Checklist

## Core

- [ ] Uses Pretext for actual measurement and layout, not just by name
- [ ] Has one clear signature interaction
- [ ] Keeps one stable readable state
- [ ] Has one active or high-energy state
- [ ] Chooses one explicit ecosystem pattern: Textura, Pinch-Type, Breaker, Dokobot, or Variable ASCII

## Text system

- [ ] Text home positions are preserved
- [ ] Re-layout happens only when width, font, or content changes
- [ ] Decorative text does not duplicate key copy excessively
- [ ] Mobile text scaling is intentional
- [ ] The font string is identical between measurement and rendering

## Motion

- [ ] Motion explains hierarchy or force
- [ ] Pointer response is smooth
- [ ] Destruction has recovery or reset logic
- [ ] There is no constant jittery motion everywhere
- [ ] Reduced-motion mode exists

## Performance

- [ ] Glyphs or particles are pooled or bounded
- [ ] Hidden work is minimized
- [ ] Mobile density is reduced
- [ ] Hot loops avoid unnecessary allocations
- [ ] Canvas is used for hot collision loops when simpler than WebGL

## UX

- [ ] There is at least one stable interaction-free zone
- [ ] Important content remains readable when needed
- [ ] Effects do not block navigation
- [ ] The result can be screen-recorded cleanly
- [ ] The calm state still looks intentional

## Code quality

- [ ] Scene logic is separated from content data
- [ ] Tuning values are centralized
- [ ] No dead debug code is left behind
- [ ] File layout is understandable to another agent
- [ ] The chosen ecosystem pattern is visible in the architecture

## Common failure checks

- [ ] Not just particles on a black background
- [ ] Not just a DOM page with a random shader blob
- [ ] Not just a cool hero with a dead rest of page
- [ ] Not just motion without hierarchy
- [ ] Not just five borrowed demos smashed together
