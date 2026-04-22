# Organic Blob Trail Effect — Design Spec

**Date:** 2026-04-22
**Status:** Approved
**Format:** Standalone HTML demo

## Overview

A mouse-following organic blob that morphs and trails based on movement velocity. Soft metaball-style shapes merge and stretch, creating a lava-lamp-like visual effect over a dark gradient background with purple accents. Inspired by Typeform's dark gradient + glass card aesthetic.

## Visual Behavior

- **Idle:** Blob sits at cursor position with a gentle pulsing animation
- **Slow movement:** Round, compact blob with short translucent trail
- **Fast movement:** Elongated, stretched blobs that smear along the velocity vector. Trail is longer and more dramatic
- **Trail fade:** Older trail points fade out over ~1-1.5 seconds (60-90 frames at 60fps)
- **Color palette:** Dark charcoal background (#1a1a2e) → purple gradient fill (#4a1a6b → #a064ff) with soft glow

## Architecture

Single HTML file with Canvas 2D rendering. Three logical systems:

### 1. Trail System

Stores an array of trail points. Each point contains:

```
{
  x, y,        // position
  vx, vy,      // velocity at capture time
  age,         // frames since creation
  radius       // base radius, scales with velocity
}
```

- On each frame, current mouse position is appended with interpolated velocity
- Mouse following uses lerp (linear interpolation) toward cursor for smooth inertia
- Points exceeding max lifetime are pruned from the array

### 2. Metaball Renderer

Uses Canvas 2D compositing to create organic blob shapes:

1. Draw radial gradient circles (white center → transparent edge) for each trail point onto an offscreen canvas
2. Apply alpha threshold: pixels above cutoff become blob body, below are discarded
3. This produces smooth organic silhouettes where overlapping circles merge seamlessly

Velocity-based deformation:
- High velocity: stretch circle into ellipse along velocity vector
- Low velocity: round circles

### 3. Visual Polish

- Purple gradient fill applied to the thresholded silhouette
- Glow layer rendered with `ctx.filter = 'blur()'` on a separate compositing pass
- Background: CSS gradient from dark charcoal to deep purple

## Key Parameters

All tunable at top of script:

| Parameter | Default | Purpose |
|-----------|---------|---------|
| Trail lifetime | 70 frames | How long trail points persist |
| Metaball base radius | 50px | Size of each blob point |
| Velocity scale factor | 0.3 | How much velocity stretches the blob |
| Threshold cutoff | 0.5 | Blob silhouette sharpness (lower = rounder) |
| Glow blur radius | 25px | Soft glow intensity |
| Lerp factor | 0.15 | Mouse following smoothness (0-1) |
| Idle pulse amplitude | 8px | Gentle pulsing when cursor is still |
| Gradient start | #4a1a6b | Deep purple |
| Gradient end | #a064ff | Bright purple |

## Interaction

- **Mouse move:** Blob follows with inertia (lerp). Velocity calculated from frame-to-frame delta.
- **Touch:** Full touch support via touchmove events, same behavior as mouse.
- **Idle:** When cursor stops, blob pulses gently at last position.

## Technical Constraints

- Canvas 2D only (no WebGL dependencies)
- Single file, no build step
- Target 60fps on modern browsers
- Responsive: canvas fills viewport, resizes on window change
- Respects `prefers-reduced-motion` — disables trail, shows static blob only

## File Structure

```
index.html    — Single file containing:
  ├─ <style>    — CSS gradient background, reset, canvas sizing
  ├─ <canvas>   — Full-viewport canvas element
  └─ <script>   — All logic: trail system, renderer, input handling
```
