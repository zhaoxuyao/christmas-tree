# Aurora Noël · 3D Particle Christmas Tree

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://zhaoxuyao.github.io/christmas-tree/)
[![Single File](https://img.shields.io/badge/single%20file-index.html-blue)](index.html)
[![No Dependencies](https://img.shields.io/badge/dependencies-none-lightgrey)](index.html)

A single-file web page recreating the glowing particle Christmas tree from a set of Douyin screenshots: open it and watch the tree **assemble itself grain by grain** — starting from the star on top, a spiral stream of particles rotating downward into place — then a **flowing wash of colour** sweeps across the tree, and finally the scene settles into its showcase state.

> 中文说明见 [README.zh-CN.md](README.zh-CN.md)。

**Live demo:** https://zhaoxuyao.github.io/christmas-tree/

- Everything lives in **one `index.html`** — no CDN, no images, no fonts, no build step. Double-click and it runs offline.
- The 3D is **hand-written WebGL1** (no three.js). Particles, textures and the music are all generated procedurally at runtime.

## How to open

1. Double-click `index.html` (or open it in any modern desktop browser: Edge / Chrome / Firefox / Safari).
2. Browsers require a click before audio is allowed — click anywhere once. The `Jingle Bells` pill at the bottom-left also toggles the music manually.

## What happens after opening (~6 seconds)

| Time | Scene |
|---|---|
| 0.0 s | Night sky, distant ridge, drifting snow dust; the small title fades in at the top-left |
| 0.1 – 1.0 s | The star on top lights up, with a cross-shaped flare |
| 0.3 – 3.3 s | **Auto-build · spiral descent from the top**: instead of stacking upward from the base, a whole ring of particles spirals down from above the tree tip — rotating around the tree axis while settling into its own height and radius, so the sweeping front itself is a rotating helix. In flight the particles are cool-blue and slightly transparent; on landing they return to their own colours (ice blue / white / mint / lake cyan / lavender / gold / amber / rose + pine dark green / emerald / sprout green — 13 colours at random) |
| 2.2 – 3.8 s | Spiral light ribbons wrap around the tree from top to bottom |
| 2.8 – 4.2 s | Floating gift boxes fly in from above onto their orbits, while **132 small gift boxes settle on the tree** and then sway gently |
| 3.1 – 5.3 s | **Colour diversity**: colours unfold from the tip downward. Hue is chosen by *angle around the tree + height* (not randomly per particle), so the whole surface carries a slowly drifting rainbow sheen (cyan-green left / magenta right / warm gold top) — and every particle also breathes and twinkles on its own |
| 2.6 – 5.6 s | Camera slowly dollies in (from slightly higher and farther) |
| After 5.6 s | **Showcase**: slow orbit, particle breathing, snow, bokeh — free to drag and explore |

You can **tap/click once anywhere during the build to skip it** and jump straight to the finished tree.

## Interactions

| Action | Effect |
|---|---|
| Drag / one-finger swipe | Orbit the camera |
| Mouse wheel / pinch | Dolly (distance 9 – 38) |
| Double-click / double-tap | Reset the view |
| Move the mouse | Subtle parallax |
| Bottom-left pill | Play / stop Jingle Bells (Web Audio synthesized music-box timbre + reverb) |
| Three buttons bottom-right | Snow on/off, save the current frame as PNG, fullscreen |
| **Click a gift box** | **Open it: the box pops, a blessing bubble appears above it, plus a small ripple. Hovering a box turns the cursor into a pointer and scales it up slightly** |
| Space | Play / stop the music |
| `Esc` | Exit fullscreen (native browser behaviour) |

> **Click / tap anywhere**: a particle shockwave radiates from the clicked point — the front is a thin shell of light that pushes particles away, briefly brightens them and leaves a trailing wake, while the whole field shivers vertically. Click repeatedly for repeated waves. During the build, a click skips to the finished tree instead.
>
> **Gift boxes** (132 small ones on the tree + 16 big ones in the air): a box pops first, then a bubble shows a blessing above it for 7 seconds; click empty space to dismiss it. Each box has a fixed blessing (indexed by box number), cycling through 14 lines.

## Make it your own (edit the `CONFIG` at the top of the file only)

```js
const CONFIG = {
  name:     '圣诞快乐',                         // salutation (highlighted in gold)
  message:  '愿你平安喜乐 · 万事顺遂',          // blessing text, rendered as "圣诞快乐，愿你平安喜乐 · 万事顺遂"
  showFrame: false,                      // the photo frame at the tree core: false = tree only (current setting)
  photoUrl: '',                          // when showFrame = true, put an image URL here → shown in the frame; empty = warm bokeh
  particleScale: 1,                      // particle density multiplier (set 0.6 on phones)
  autoRotate:   0.05,                    // auto-rotate speed in rad/s (0 = off)
  treeHeight:   10,                      // tree height
  treeRadius:   4.2,                     // base radius (bigger = fatter tree)
  snow:         true,
  musicOnStart: false                    // true = start the music on the first click
}
```

To change the timing, edit the `TL` table — every stage's `[start, end]` in seconds can be tuned directly:

```js
const TL = {
  star:   [0.10, 0.95],   // star lights up
  build:  [0.30, 3.30],   // top-down spiral build
  color:  [3.05, 5.30],   // colour diversity (unfolds from the tip downward)
  ribbon: [2.15, 3.75],   // spiral light ribbons
  gift:   [2.75, 4.15],   // gifts fly in
  frame:  [3.45, 4.55],   // photo frame lights up (inactive when showFrame = false)
  snow:   [0.80, 3.60],   // snow
  settle: [2.60, 5.60]    // camera dolly-in
};
```

## Debug URL parameters

- `index.html?skip=1` — skip the build, jump straight to the finished tree
- `index.html?t=3.2` — freeze at the 3.2-second frame (for screenshot comparisons)
- `index.html?fz=3.6` — zoom the central photo frame 3.6× to inspect its texture (requires `showFrame: true`, off by default)
- `index.html?t=8&click=0.5,0.55&pt=0.55` — trigger one shockwave at 50% / 55% of the viewport, frozen 0.55 s after it fires
- `index.html?t=9&lod=1` — lock full particle count (no auto-degrade), for screenshot comparisons
- `index.html?t=9&autotap=1` — automatically open one on-screen gift box to check the bubble style
- `index.html?t=9&autotap=1&tapoff=40` — "click" 40 px off the box centre to measure the hit radius (prints HIT/MISS to the console)

## Technical notes

- **Particles**: ~52k tree points + ~17k pine needles (generated in clusters) + drooping branches / spiral ribbons / star cluster / dust / reflections / snow / bokeh / 52 glowing baubles / 148 gift boxes — about 90k points in total, all drawn with a single `drawArrays(POINTS)`, additive blending, round sprites, point size scaled by perspective.
- **Colour**: weighted palette pick (13 colours, greens ~26%), then a warm/cool shift by height (gold/amber at the base, cyan/violet at the top), per-particle jitter and saturation boost (`satC`, because additive blending washes out to white easily), plus 5% larger/brighter "fairy light" particles.
- **Green elements**: ① ~17k pine-needle particles in clusters on the cone surface, dark green to sprout green, so the tree really is a fir; ② 52 small glowing baubles (emerald / gold / rose, with outer glow); ③ one of the three spiral ribbons is holly green; ④ a green aurora curtain over the upper sky; ⑤ two gift papers in dark green.
- **Build animation (top-down spiral)**: every particle carries `aGrow` (0 = base, 1 = tip) and an angle around the tree. The shader computes `delay = gh*0.78 + angP*0.20 + jitter` (`gh = 1-aGrow`, so the tip has the smallest delay and forms first), and `uBuild` yields the arrival factor `e`. Before landing, a particle sits at "its own position + 1.15–2.1 units up, radius ×1.22–1.56, rotated 0.55–1.1 extra turns around the axis" and spirals into place as `e` goes 0→1; in flight it is cool-blue, smaller and more transparent.
- **Colour diversity**: as `uColorMix` goes 0→1, hue = `fract(angle*0.85 + height*0.085 + time*0.075 + per-particle jitter)`. The key point: **hue depends on position, not on a random seed**, so neighbouring particles share similar colours and additive blending does not wash everything to white — the tree gets a slowly flowing rainbow band, and `cm` is multiplied by a height-decreasing factor so colour unfolds from the tip downward. Background bokeh / snow / dust / star do not take part (the `colorMix` argument of `drawCloud` controls this per layer); only the tree, drooping branches, pine needles, ribbons, baubles and ground reflections change colour.
- **Click shockwave**: pointer coordinates are converted to a point on the plane through the tree core parallel to the screen (`emitPulse`, ray/plane intersection using the current camera basis), then passed as uniforms. The vertex shader computes each particle's distance `d` to the origin and uses a Gaussian ring `exp(-((d-R)*2.1)²)` for displacement and brightening (keep the ring thin — too thick and the whole tree is blown apart into white light), plus a distance-decaying wake and high-frequency jitter — together the "particle quake".
- **Bloom**: scene renders to an FBO → bright-pass (threshold 0.31) → two separable Gaussian passes (second pass radius 2.6×) → ACES tone mapping + cool shift + vignette + film grain, composited to screen.
- **Textures**: glow, cross flare and gift wrapping paper are all drawn with Canvas 2D on the fly — no external assets at all.
- **Photo frame (currently off)**: the code is still there; with `CONFIG.showFrame = false` `frameA` is forced to 0, so the frame's glow quad, the two quads and the "hidden by the frame ⇒ unclickable" hit exclusion all skip automatically. To re-enable: `showFrame: true` and put a photo as a data URL into `window.PHOTO_DATA` (with `file://`, external images taint the canvas, so it must be embedded). The frame texture is 1024×1024 (power-of-two) with a 4:5 picture centred; a UV sub-rect samples only the middle strip, so no moiré even at 150 px width.
- **Blessing bubble**: every gift box's world position is stored on `g._wp` each frame; on click, 1600+ candidate boxes are projected to screen for a radius test (nearest first). The bubble is a `position:fixed` DOM card that follows the box's projected position each frame, so it tracks the box while you drag the view.
- **Music**: Jingle Bells synthesized live with Web Audio — triangle-wave music-box timbre + generated convolution reverb; no audio files needed.
- **Adaptive performance**: frame rate is sampled once per second; below 38 fps the drawn particle ratio is lowered automatically (down to 45%) and raised back above 55 fps.

## Notes

- **The photo frame is now off** (`CONFIG.showFrame = false`): only the tree remains, and no photo is embedded in the file (that's why `index.html` is only ~100 KB). To bring it back: set `showFrame: true`, crop your photo to 4:5, compress it to about 800×1000 and convert it to base64, then paste it into the `window.PHOTO_DATA = 'data:image/jpeg;base64,...'` line near the top.
- With `photoUrl` empty (or `showFrame = false`) the frame never appears and nothing errors.
- The save button captures the current canvas image (without the top-left text UI), filename stamped with the time.
- The file keeps the `?t=` / `?skip=1` / `?fz=` debug parameters; normal opening is unaffected.
