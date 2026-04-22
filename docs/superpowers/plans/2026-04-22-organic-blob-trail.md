# Organic Blob Trail Effect — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a standalone HTML demo of an organic blob that follows the cursor, morphs with velocity, and leaves a fading trail using Canvas 2D metaball rendering.

**Architecture:** Single `index.html` file with inline CSS and JS. Trail points are captured each frame with position/velocity data, rendered as overlapping radial gradients on an offscreen canvas, then threshold-composited into an organic blob silhouette with purple gradient fill and glow.

**Tech Stack:** Vanilla HTML/CSS/JS, Canvas 2D API. No dependencies.

---

## File Structure

```
index.html    — Single file containing:
  ├─ <style>    — CSS gradient background, reset, canvas sizing
  ├─ <canvas>   — Full-viewport canvas element
  └─ <script>   — All logic: trail system, renderer, input handling
```

---

### Task 1: HTML Scaffold + CSS Background

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create the HTML file with structure, CSS, and canvas**

Create `index.html` with the full page scaffold. The canvas fills the viewport. CSS provides the dark gradient background.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Organic Blob Trail</title>
  <style>
    *, *::before, *::after {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: radial-gradient(ellipse at center, #2d1b4e 0%, #1a1a2e 50%, #0f0f1a 100%);
      cursor: none;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }
  </style>
</head>
<body>
  <canvas id="canvas"></canvas>
  <script>
    // --- Configuration ---
    const CONFIG = {
      trailLifetime: 70,
      metaballRadius: 50,
      velocityScale: 0.3,
      threshold: 0.5,
      glowBlur: 25,
      lerpFactor: 0.15,
      idlePulseAmplitude: 8,
      gradientStart: '#4a1a6b',
      gradientEnd: '#a064ff',
    };

    // --- Canvas Setup ---
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');

    function resize() {
      canvas.width = window.innerWidth * devicePixelRatio;
      canvas.height = window.innerHeight * devicePixelRatio;
      ctx.scale(devicePixelRatio, devicePixelRatio);
    }

    window.addEventListener('resize', resize);
    resize();

    // Placeholder — will be filled in subsequent tasks
    function animate() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      requestAnimationFrame(animate);
    }

    animate();
  </script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `index.html` in a browser. Expected: dark purple gradient background fills the viewport. Cursor is hidden. No errors in console.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: scaffold HTML with dark gradient background and canvas"
```

---

### Task 2: Trail System — Mouse Tracking + Trail Point Management

**Files:**
- Modify: `index.html` (add trail system to `<script>`)

- [ ] **Step 1: Add mouse/touch tracking and trail array management**

Replace the placeholder comment and `animate()` function in `<script>` with the trail system. Insert this code between the `resize()` call and the `animate()` function:

```js
    // --- Input State ---
    const mouse = { x: window.innerWidth / 2, y: window.innerHeight / 2 };
    const blobPos = { x: mouse.x, y: mouse.y };
    let prevBlobPos = { x: blobPos.x, y: blobPos.y };
    let isIdle = true;
    let idleFrames = 0;
    const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    canvas.addEventListener('mousemove', (e) => {
      mouse.x = e.clientX;
      mouse.y = e.clientY;
      isIdle = false;
      idleFrames = 0;
    });

    canvas.addEventListener('touchmove', (e) => {
      e.preventDefault();
      mouse.x = e.touches[0].clientX;
      mouse.y = e.touches[0].clientY;
      isIdle = false;
      idleFrames = 0;
    }, { passive: false });

    canvas.addEventListener('mouseleave', () => {
      isIdle = true;
    });

    canvas.addEventListener('touchend', () => {
      isIdle = true;
    });

    // --- Trail ---
    const trail = [];

    function updateTrail() {
      // Lerp blob toward mouse
      prevBlobPos.x = blobPos.x;
      prevBlobPos.y = blobPos.y;
      blobPos.x += (mouse.x - blobPos.x) * CONFIG.lerpFactor;
      blobPos.y += (mouse.y - blobPos.y) * CONFIG.lerpFactor;

      // Calculate velocity
      const vx = blobPos.x - prevBlobPos.x;
      const vy = blobPos.y - prevBlobPos.y;
      const speed = Math.sqrt(vx * vx + vy * vy);

      // Idle detection
      if (speed < 0.5) {
        idleFrames++;
        if (idleFrames > 10) isIdle = true;
      }

      // Add trail point
      if (!prefersReducedMotion) {
        const radius = CONFIG.metaballRadius + speed * CONFIG.velocityScale;
        trail.push({ x: blobPos.x, y: blobPos.y, vx, vy, age: 0, radius });
      }

      // Age and prune
      for (let i = trail.length - 1; i >= 0; i--) {
        trail[i].age++;
        if (trail[i].age > CONFIG.trailLifetime) {
          trail.splice(i, 1);
        }
      }
    }
```

Then update the `animate()` function:

```js
    function animate() {
      updateTrail();
      ctx.clearRect(0, 0, window.innerWidth, window.innerHeight);
      requestAnimationFrame(animate);
    }
```

- [ ] **Step 2: Add debug visualization to verify trail**

Temporarily add this at the end of `animate()`, before `requestAnimationFrame`:

```js
      // DEBUG: visualize trail points
      trail.forEach((p) => {
        const alpha = 1 - p.age / CONFIG.trailLifetime;
        ctx.beginPath();
        ctx.arc(p.x, p.y, 3, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(160, 100, 255, ${alpha})`;
        ctx.fill();
      });
```

- [ ] **Step 3: Open in browser and verify**

Move the mouse around. Expected: purple dots follow the cursor with inertia. Older dots fade. Trail disappears after ~1 second of no movement.

- [ ] **Step 4: Remove debug visualization**

Delete the debug block added in Step 2.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add trail system with mouse tracking and velocity"
```

---

### Task 3: Metaball Renderer — Offscreen Canvas + Alpha Threshold

**Files:**
- Modify: `index.html` (add metaball rendering to `<script>`)

- [ ] **Step 1: Add offscreen canvas and metaball rendering**

Insert this code after the `updateTrail()` function and before `animate()`:

```js
    // --- Metaball Renderer ---
    const offCanvas = document.createElement('canvas');
    const offCtx = offCanvas.getContext('2d', { willReadFrequently: true });

    function resizeOffscreen() {
      offCanvas.width = canvas.width;
      offCanvas.height = canvas.height;
    }
    window.addEventListener('resize', resizeOffscreen);
    resizeOffscreen();

    function renderMetaballs() {
      const w = window.innerWidth;
      const h = window.innerHeight;
      offCtx.clearRect(0, 0, w * devicePixelRatio, h * devicePixelRatio);
      offCtx.save();
      offCtx.scale(devicePixelRatio, devicePixelRatio);

      // Draw radial gradient for each trail point
      trail.forEach((p) => {
        const alpha = 1 - p.age / CONFIG.trailLifetime;
        const speed = Math.sqrt(p.vx * p.vx + p.vy * p.vy);
        const angle = Math.atan2(p.vy, p.vx);
        const stretch = 1 + speed * CONFIG.velocityScale * 0.04;

        offCtx.save();
        offCtx.translate(p.x, p.y);
        offCtx.rotate(angle);
        offCtx.scale(stretch, 1 / Math.sqrt(stretch)); // stretch along velocity

        const r = p.radius * alpha;
        const gradient = offCtx.createRadialGradient(0, 0, 0, 0, 0, r);
        gradient.addColorStop(0, `rgba(255, 255, 255, ${alpha})`);
        gradient.addColorStop(1, 'rgba(255, 255, 255, 0)');

        offCtx.fillStyle = gradient;
        offCtx.beginPath();
        offCtx.arc(0, 0, r, 0, Math.PI * 2);
        offCtx.fill();
        offCtx.restore();
      });

      offCtx.restore();

      // Threshold the alpha channel
      const imageData = offCtx.getImageData(0, 0, offCanvas.width, offCanvas.height);
      const data = imageData.data;
      for (let i = 3; i < data.length; i += 4) {
        data[i] = data[i] > CONFIG.threshold * 255 ? 255 : 0;
      }
      offCtx.putImageData(imageData, 0, 0);
    }
```

Update `animate()` to call the renderer:

```js
    function animate() {
      updateTrail();
      ctx.clearRect(0, 0, window.innerWidth, window.innerHeight);

      renderMetaballs();

      // Draw thresholded silhouette (debug: white)
      ctx.drawImage(offCanvas, 0, 0, window.innerWidth, window.innerHeight);

      requestAnimationFrame(animate);
    }
```

- [ ] **Step 2: Open in browser and verify**

Move mouse around. Expected: white blob silhouette follows cursor with organic merging shapes. Trail stretches with velocity. Older points fade and disappear. Shapes merge smoothly where they overlap.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add metaball renderer with alpha threshold"
```

---

### Task 4: Visual Polish — Purple Gradient Fill + Glow

**Files:**
- Modify: `index.html` (add gradient compositing and glow to `<script>`)

- [ ] **Step 1: Replace the white debug render with purple gradient fill and glow**

Update the `animate()` function and add a new `renderBlob()` function. Insert this after `renderMetaballs()`:

```js
    function renderBlob() {
      if (trail.length === 0) return;

      renderMetaballs();

      // Create gradient fill
      const w = window.innerWidth;
      const h = window.innerHeight;
      const fillCanvas = document.createElement('canvas');
      fillCanvas.width = offCanvas.width;
      fillCanvas.height = offCanvas.height;
      const fillCtx = fillCanvas.getContext('2d');

      // Draw purple gradient
      fillCtx.scale(devicePixelRatio, devicePixelRatio);
      const gradient = fillCtx.createRadialGradient(
        blobPos.x, blobPos.y, 0,
        blobPos.x, blobPos.y, CONFIG.metaballRadius * 4
      );
      gradient.addColorStop(0, CONFIG.gradientEnd);
      gradient.addColorStop(1, CONFIG.gradientStart);
      fillCtx.fillStyle = gradient;
      fillCtx.fillRect(0, 0, w, h);
      fillCtx.setTransform(1, 0, 0, 1, 0, 0);

      // Mask gradient with thresholded silhouette
      fillCtx.globalCompositeOperation = 'destination-in';
      fillCtx.drawImage(offCanvas, 0, 0);

      // Glow layer
      ctx.save();
      ctx.filter = `blur(${CONFIG.glowBlur}px)`;
      ctx.globalAlpha = 0.6;
      ctx.drawImage(fillCanvas, 0, 0, w, h);
      ctx.restore();

      // Main blob
      ctx.drawImage(fillCanvas, 0, 0, w, h);
    }
```

Update `animate()`:

```js
    function animate() {
      updateTrail();
      ctx.clearRect(0, 0, window.innerWidth, window.innerHeight);

      renderBlob();

      requestAnimationFrame(animate);
    }
```

- [ ] **Step 2: Open in browser and verify**

Move mouse around. Expected: purple gradient blob follows cursor with soft glow halo. Blob merges organically. Trail fades over ~1 second. Purple colors match the spec (#4a1a6b → #a064ff).

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add purple gradient fill and glow effect"
```

---

### Task 5: Idle Animation — Gentle Pulse

**Files:**
- Modify: `index.html` (add idle pulse to trail system)

- [ ] **Step 1: Add idle pulse to the updateTrail function**

In `updateTrail()`, after the idle detection block, add the idle pulse logic. Find this section:

```js
      // Idle detection
      if (speed < 0.5) {
        idleFrames++;
        if (idleFrames > 10) isIdle = true;
      }
```

Replace it with:

```js
      // Idle detection
      if (speed < 0.5) {
        idleFrames++;
        if (idleFrames > 10) isIdle = true;
      }

      // Idle pulse: add a gently pulsing point at current position
      if (isIdle) {
        const pulse = Math.sin(idleFrames * 0.05) * CONFIG.idlePulseAmplitude;
        trail.push({
          x: blobPos.x,
          y: blobPos.y,
          vx: 0,
          vy: 0,
          age: 0,
          radius: CONFIG.metaballRadius + pulse,
        });
        idleFrames++;
      }
```

Also update the idle frame counter initialization in the mouse/touch listeners. Find:

```js
    canvas.addEventListener('mouseleave', () => {
      isIdle = true;
    });

    canvas.addEventListener('touchend', () => {
      isIdle = true;
    });
```

Replace with:

```js
    canvas.addEventListener('mouseleave', () => {
      isIdle = true;
      idleFrames = 0;
    });

    canvas.addEventListener('touchend', () => {
      isIdle = true;
      idleFrames = 0;
    });
```

- [ ] **Step 2: Open in browser and verify**

Move the mouse, then stop. Expected: when cursor stops, the blob gently pulses (expanding and contracting rhythmically). Moving again resumes normal trail behavior.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add idle pulse animation"
```

---

### Task 6: Performance — Reuse Offscreen Canvas in renderBlob

**Files:**
- Modify: `index.html` (optimize fillCanvas allocation)

- [ ] **Step 1: Move fillCanvas to module scope and reuse**

The `renderBlob()` function creates a new canvas every frame. Move it to module scope for reuse.

Find the `renderBlob` function and replace it entirely:

```js
    // Reusable fill canvas
    const fillCanvas = document.createElement('canvas');
    const fillCtx = fillCanvas.getContext('2d');

    function resizeFillCanvas() {
      fillCanvas.width = canvas.width;
      fillCanvas.height = canvas.height;
    }
    window.addEventListener('resize', resizeFillCanvas);
    resizeFillCanvas();

    function renderBlob() {
      if (trail.length === 0) return;

      renderMetaballs();

      const w = window.innerWidth;
      const h = window.innerHeight;

      // Clear fill canvas
      fillCtx.setTransform(1, 0, 0, 1, 0, 0);
      fillCtx.clearRect(0, 0, fillCanvas.width, fillCanvas.height);

      // Draw purple gradient
      fillCtx.scale(devicePixelRatio, devicePixelRatio);
      const gradient = fillCtx.createRadialGradient(
        blobPos.x, blobPos.y, 0,
        blobPos.x, blobPos.y, CONFIG.metaballRadius * 4
      );
      gradient.addColorStop(0, CONFIG.gradientEnd);
      gradient.addColorStop(1, CONFIG.gradientStart);
      fillCtx.fillStyle = gradient;
      fillCtx.fillRect(0, 0, w, h);
      fillCtx.setTransform(1, 0, 0, 1, 0, 0);

      // Mask gradient with thresholded silhouette
      fillCtx.globalCompositeOperation = 'destination-in';
      fillCtx.drawImage(offCanvas, 0, 0);
      fillCtx.globalCompositeOperation = 'source-over';

      // Glow layer
      ctx.save();
      ctx.filter = `blur(${CONFIG.glowBlur}px)`;
      ctx.globalAlpha = 0.6;
      ctx.drawImage(fillCanvas, 0, 0, w, h);
      ctx.restore();

      // Main blob
      ctx.drawImage(fillCanvas, 0, 0, w, h);
    }
```

- [ ] **Step 2: Open in browser and verify**

Same visual behavior as before. No regression. Check that resize still works.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "perf: reuse offscreen canvases instead of allocating per frame"
```

---

### Task 7: Reduced Motion + Final Polish

**Files:**
- Modify: `index.html` (add reduced motion handling, final tweaks)

- [ ] **Step 1: Add static blob for prefers-reduced-motion**

In the `animate()` function, add a reduced-motion branch. Replace the `animate` function:

```js
    function animate() {
      updateTrail();
      ctx.clearRect(0, 0, window.innerWidth, window.innerHeight);

      if (prefersReducedMotion) {
        // Static blob only — no trail
        ctx.beginPath();
        const r = CONFIG.metaballRadius;
        const gradient = ctx.createRadialGradient(
          blobPos.x, blobPos.y, 0,
          blobPos.x, blobPos.y, r
        );
        gradient.addColorStop(0, CONFIG.gradientEnd);
        gradient.addColorStop(1, 'transparent');
        ctx.fillStyle = gradient;
        ctx.arc(blobPos.x, blobPos.y, r, 0, Math.PI * 2);
        ctx.fill();
      } else {
        renderBlob();
      }

      requestAnimationFrame(animate);
    }
```

- [ ] **Step 2: Final browser verification**

1. Move mouse quickly — trail stretches dramatically
2. Move mouse slowly — compact round blob
3. Stop moving — gentle pulse
4. Resize window — canvas resizes correctly
5. Check console — no errors
6. (Optional) Test on mobile viewport / touch

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add prefers-reduced-motion support and final polish"
```
