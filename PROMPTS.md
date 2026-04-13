# Reusable Prompts

## 1. Full prototype build

Build a text-centric prototype using Pretext.

Requirements:
- one signature hero interaction
- one readable zone
- one disruptive or playful mechanism
- one ambient system
- reduced-motion fallback
- mobile density reduction

Choose one mode before writing code:
- Pretext-only if layout and typography are the whole job
- Pretext + Three.js if the hero needs depth, staging, or a more cinematic scene

Use Pretext for real text layout.
Keep the architecture simple and readable.
Choose one explicit pattern: Textura, Pinch-Type, Breaker, Dokobot, or Variable ASCII.
Do not add Three.js unless it materially improves the result.

## 2. Hero-only mode

Build only the hero section.

Goal:
Create a typographic hero that starts readable, reacts to input, breaks apart under force, and reforms elegantly.

Rules:
- use Pretext for layout
- preserve readability at rest
- use one dominant visual form
- avoid decorative copy duplication
- add Three.js only if the hero truly needs depth or camera staging

## 3. Auto-fit mode

Build an auto-fit text system.

Goal:
Find the largest font size that fits a text block within a target width or line count.

Requirements:
- use Pretext for measurement
- convert line-height to pixels before layout
- handle loading fonts
- return a safe fallback when measurement fails

## 4. Obstacle-aware layout mode

Build text that flows around a shape or changing object.

Requirements:
- use `layoutNextLine`
- vary width per line
- keep the rest of the composition stable
- make the obstacle visible and intentional

## 5. Text destruction mode

Build a contained text-destruction scene.

Goal:
Turn text into glyph or word bodies with home positions, velocity, rotation, spring return, and damage state.

Requirements:
- local disruption first
- pooled particles only
- graceful reconstruction or reset
- Canvas 2D unless 3D meaningfully improves the result

## 6. Refactor mode

Refactor a Pretext integration for maintainability.

Goals:
- separate layout code from rendering code
- centralize tuning values
- remove dead code
- reduce unnecessary allocations
- keep the visuals unchanged unless readability improves

## 7. Viral polish mode

Make the prototype more memorable without making it more chaotic.

Improve:
- silhouette clarity
- interaction payoff
- recovery timing
- hierarchy
- screen-recording appeal

Do not:
- add random effects
- animate every surface
- harm readability
- combine multiple ideas without hierarchy
