# IGLOO · 3D Hero Renderer

A real-time WebGL hero section in a **single standalone HTML file** — no build step, no server, no network requests.

Open [`Igloo-Hero.html`](Igloo-Hero.html) in a browser. That is the whole project.

---

## The scene

A glacial igloo set into a snowfield, presented as a cinematic intro that hands over to a scroll-driven hero:

1. A terminal-style load indicator ticks over
2. A numbered wireframe index draws itself across the structure
3. The camera descends from the aerial plate down to eye level while the shell separates into individual blocks
4. Scrolling continues the expansion — the pointer drives parallax and a soft focus field that pulls callouts toward the cursor

---

## Renderer

Three layers are composited every frame:

| Layer | Responsibility |
| --- | --- |
| **Scene** | Shell blocks, terrain tiles, haze planes and particles, shaded by one custom GLSL material with three zone variants |
| **Post** | Full-screen shader: 4-tap soft blur, 6-level bloom pyramid, 32³ LUT colour grade, vignette, dithered grain |
| **Overlay** | 2D canvas: projected 3D markers, numbered callouts, proximity graph |

### Geometry

- The shell is cut into ~70 discrete blocks. Each block's pivot, random seed and emission weight live in vertex attributes, so per-block motion and lighting are evaluated **on the GPU** from packed transform data — no per-frame matrix uploads.
- Terrain is a small set of overlapping tiles, plus a snow apron and a floor disc that only becomes visible once the blocks open up.
- Blocks are placed with one instanced draw per zone rather than per-mesh draw calls.

### Shading

- Two baked colour maps per zone are **cross-faded by separation amount**, so the interior lights up as the structure opens.
- Ice response comes from a 3-channel detail kernel plus a rim term sampled from the bloom pyramid.
- Animated wind-noise layers drift snow across the surfaces and get stronger closer to the ground.
- Sky fill, interior fill and the glowing core are driven by separate uniforms, so the intro and the exploded state can hold different lighting.

### Camera

- One authored path, aerial plate → eye level, eased with a double smoothstep and an explicit drop curve.
- Scroll progress feeds travel through frame-rate-independent exponential smoothing.
- Pointer parallax is damped separately at ~3 Hz; FOV widens on portrait viewports so the composition survives phones.

### Overlay

- Marker positions are projected from 3D block pivots every frame, so numbers stay locked to moving blocks.
- Labels fade in/out with hysteresis, and lines are built as a degree-clamped proximity graph so callouts stay readable while everything drifts.

### Payload

- Mesh buffers, textures, audio, the IBM Plex Mono subset and the colour LUT are all inlined into the document as base64.
- **12.2 MB, zero requests after load, works offline** — the file is the app.

### Performance

- Device pixel ratio is clamped against a ~2.45 MP budget, so it holds frame rate on high-DPI laptops instead of rendering at 3×.
- Bloom levels are rendered at half/quarter/eighth resolution from a single downsampling chain.
- `prefers-reduced-motion` jumps straight to the settled state; **R** replays the intro, **Esc** skips it.

---

## Credits

three.js (MIT) and IBM Plex Mono (OFL) are bundled inside the file together with their licenses. Scene artwork and brand assets remain the property of their respective owners; this build is a study/portfolio piece.
