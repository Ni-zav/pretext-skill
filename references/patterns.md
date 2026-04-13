# Patterns

## Architecture patterns

### 1. DOM shell + canvas or Three.js hero

Use this when the page still needs navigation, accessibility, or product copy.

- DOM handles structure and semantics
- canvas or Three.js owns the motion-heavy hero
- Pretext provides line measurements and glyph positions

### 2. Canvas-first editorial scene

Use this when the whole composition is intentionally experimental.

- Pretext measures the text once
- glyphs become dynamic bodies
- one render loop updates positions, force, and recovery

### 3. Textura-style DOM-free layout

Use this when text must flow across regions without relying on browser layout in the hot path.

- Pretext handles text measurement
- a block layout system handles region placement
- rendering is decoupled from layout logic

### 4. Obstacle-aware relayout

Use this when text must wrap around a shape or changing object.

- measure each line with a different width
- recompute only the affected section
- keep the rest of the composition stable

### 5. R3F scene modules inside React

Use this only when the project already lives in React and scene state belongs in components.

Avoid it when the task is a small standalone demo.

## Ecosystem patterns

### Textura
DOM-free multi-block layout. Good for magazines, dashboards, and spatial editorial pages.

### Pinch-Type
Mobile text scaling that changes the actual text system instead of zooming the whole page.

### Breaker
Words or glyph clusters become bricks that can be damaged and rebuilt.

### Dokobot
Obstacle-aware playground with draggable shapes and real-time text reflow.

### Variable ASCII
Use proportional ASCII or signal text as a secondary ambient system.

## Motion patterns

### Glyph bodies

Preserve home positions and animate live positions separately.

```js
const glyph = {
  char,
  homeX,
  homeY,
  x: homeX,
  y: homeY,
  vx: 0,
  vy: 0,
  rotation: 0,
  vr: 0,
  heat: 0,
}
```

### Spring recovery

Use a light spring plus damping so the text can break apart and recover.

### Local blast

Apply force close to the cursor first. Local disruption feels more intentional than global chaos.

### Ambient rail

Use slow side rails, symbols, or signal text to support the hero without competing with it.

## Performance patterns

- pool particles instead of creating them every frame
- batch repeated geometry
- use typed arrays for large mutable systems
- reduce density on mobile
- keep reduced-motion settings wired into the config
