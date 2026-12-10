# HyperFrames — Agent Guide

**Status: TRIAL PASSED (2026-12-10).** Verified end-to-end in sandbox: init → lint → check →
render → visual frame inspection → user approval. This note records everything an agent needs
to produce a clean MP4 on the first attempt.

Reference project (working, user-approved): `/home/user/trial-video/`
Approved render: `renders/trial-video_2026-12-10_06-20-39.mp4` (5.0 s, 1920×1080, 349 KB, rendered in 14.4 s).

---

## 1. What HyperFrames is (one paragraph)

HeyGen's open-source (Apache 2.0) HTML→deterministic-MP4 framework. You write one `index.html`
with CSS + a paused GSAP timeline; headless Chrome captures frames; FFmpeg encodes. No React,
no build step. Adapters: GSAP (primary), CSS, Lottie, Three.js, Anime.js, WAAPI. It ships its
own `AGENTS.md`/`CLAUDE.md` inside every `init` project — read those too.

## 2. Environment setup (required after EVERY sandbox reset)

The sandbox resets wipe Node 22, ffmpeg, chrome libs, and the chrome cache. Re-run:

```bash
# 1. Node 22+ (sandbox default Node 20 is TOO OLD — hyperframes requires 22+)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt-get install -y nodejs

# 2. FFmpeg
sudo apt-get install -y ffmpeg

# 3. Chrome-headless-shell runtime libs (chrome itself auto-downloads to ~/.cache/hyperframes)
sudo apt-get install -y libnspr4 libnss3 libasound2t64 libatk1.0-0 libatk-bridge2.0-0 \
  libcups2 libdrm2 libxcomposite1 libxdamage1 libxrandr2 libgbm1 libpango-1.0-0 libcairo2
```

## 3. Workflow (always in this order)

```bash
npx -y hyperframes init <project>   # scaffold with AGENTS.md, hyperframes.json, index.html
# ... write/edit index.html ...
npx hyperframes lint                # static checks: fonts, GSAP misuse, determinism
npx hyperframes check               # runs the page in chrome: overlap, WCAG contrast, audio
export TMPDIR=/home/user/.cache/hftmp   # MANDATORY — see trap T1
npx hyperframes render              # → renders/<name>_<timestamp>.mp4
# then ALWAYS extract a frame and LOOK at it (trap T5)
ffmpeg -y -ss 3.0 -i renders/<latest>.mp4 -frames:v 1 /tmp/frame.png
```

## 4. Composition contract (what index.html must contain)

- `#root` element with `data-composition-id`, `data-duration`, `data-width`, `data-height`.
- Each clip: `class="clip"` + `data-start` + `data-duration` + `data-track-index`.
- Exactly one **paused** GSAP root timeline registered on `window.__timelines["main"]`.
- Determinism: no `Date.now()`, no unseeded `Math.random()`, no render-time `fetch()`.
- Fonts: every `font-family` you use MUST have a local `@font-face` (`src: url(...)` pointing
  at a file inside `capture/assets/fonts/`). Google-Fonts `<link>` tags fail lint.

Font sources that worked:
- Noto Serif Bengali → raw file from `github.com/google/fonts` (ofl/notoserifbengali).
- CMU Serif (cmunrm.otf / cmunti.otf) → CTAN `fonts/cm-unicode` (cmunrm needed one retry).

## 5. Traps found in the trial (ALL hit for real — do not rediscover them)

**T1 — Low-disk abort.** `render` refuses if /tmp has <~1 GB free
("Low disk space 0.9 GB free at /tmp"). Fix: `export TMPDIR=/home/user/.cache/hftmp`
on its **own line** — `TMPDIR=... time npx ...` breaks ("time: command not found").

**T2 — content_overlap is a REAL error, never suppress it.**
`data-layout-allow-overlap` silences the check, but extracted frames proved the subtitle was
genuinely clipped under the title. Root cause: Bengali fonts have very tall line-boxes, so
stacking title+subtitle in one flex column overlaps even with 70 px margins.
**Correct fix = poster layout:** give every element its own absolute vertical zone:

```css
#root     { position: relative; }           /* no flex column for text stacks */
#barwrap  { position: absolute; top: 368px; left: 0; width: 100%;
            display: flex; justify-content: center; }
#title    { position: absolute; top: 400px; left: 0; width: 100%; justify-content: center; }
#subtitle { position: absolute; top: 640px; left: 0; width: 100%; text-align: center; }
#eq       { position: absolute; bottom: 10%; left: 0; width: 100%; text-align: center; }
```

**T3 — CSS `transform: translateX(-50%)` + GSAP = broken centering.**
Lint catches this (`gsap_css_transform_conflict`): GSAP overwrites the whole CSS transform the
moment it animates `y`. Fix: center with a full-width wrapper (`left:0; width:100%` +
flex/text-align), NOT with CSS translate. (Alternative: GSAP `xPercent: -50` in a `fromTo`.)

**T4 — `render` runs even when `check` FAILS.** A green MP4 file is not proof of a clean
composition. Always confirm "Check passed" separately before trusting any render.

**T5 — Always eyeball a frame.** Extract 1–2 frames with ffmpeg and actually look at them
before showing the user. The check-pass + visual-pass combo is the only real guarantee.

**T6 — Chrome cache is ephemeral.** `~/.cache/hyperframes/chrome/` is wiped on reset;
chrome-headless-shell re-downloads automatically on first check/render (adds ~30 s once).

## 6. Measured performance (sandbox, software GPU — no hardware acceleration)

| Metric | Value |
|---|---|
| 5 s @ 1920×1080, GSAP title animation | 14.4 s render (~2.9× realtime) |
| Output size | ~350 KB |
| check (chrome warm) | ~4 s |
| On a real GPU / CI machine | expect faster; this is the floor |

## 6b. GPU mode (for heavy three.js scenes) — VERIFIED IN SANDBOX, COLAB PENDING

HyperFrames has **first-class GPU support built in** — no manual Chrome-flag wrestling needed:

- CLI: `npx hyperframes render --browser-gpu` → force hardware GPU
  (`--no-browser-gpu` → force deterministic SwiftShader).
- Env: `PRODUCER_BROWSER_GPU_MODE=hardware|software|auto` (default auto: probes on first
  launch, falls back to software **with a printed warning** — the silent-fallback trap is
  already handled upstream).
- On Linux hardware mode it launches Chrome with `--use-gl=angle --use-angle=gl-egl
  --enable-gpu-rasterization` — the same EGL path we fought for with Blender EEVEE.
- Debug the probe with `HYPERFRAMES_DEBUG_GPU_PROBE=1`.

**Truth-telling probe scene:** `gpu-probe/` renders a deliberately heavy three.js scene
(4000 instanced cubes + dense torus knot, three.js r170 vendored locally) that prints the
real WebGL renderer name INSIDE the frame (via `WEBGL_debug_renderer_info`) with a
color-coded verdict: green "HARDWARE GPU" vs orange "SOFTWARE (fake GPU)". One extracted
frame = certain knowledge of what actually rendered it.

Three.js composition rules (from the built-in `runtimes.md` skill):
- Draw every frame from `e.detail.time` in a `window.addEventListener("hf-seek", ...)` listener.
- Root element gets `data-no-timeline` (no GSAP timeline needed).
- Heavy setup registers `window.__hf.buildReady["<key>"]` promise; await
  `renderer.compileAsync(scene, camera)` inside it.
- No `Math.random()` — use a seeded hash. No `performance.now()` in page code (lint error).

**Measured results (10 s heavy three.js scene @1080p, 2026-12-10):**

| Where | Renderer | Time |
|---|---|---|
| Colab T4 VM | software (SwiftShader) | 400 s |
| Colab T4 VM | **hardware (Tesla T4)** | **134 s** (2.9× vs Colab CPU) |
| Sandbox | software (SwiftShader) | 158 s |

Frame-verified on Colab: "ANGLE (NVIDIA Corporation, Tesla T4/PCIe/SSE2, OpenGL ES 3.2)"
+ green HARDWARE verdict — Chrome really used the T4 (EGL path worked first try, thanks to
the NVIDIA EGL ICD fix from the Blender EEVEE battle, baked into cell 1 of
`colab/HyperFrames_GPU_Colab.ipynb`).

**Why only 2.9×:** the pipeline is capture-bound, not draw-bound — every frame must be read
back from the GPU (ReadPixels stall), PNG-encoded and muxed by the CPU, and Colab's ~2-core
CPU is weak (2.5× slower than the sandbox CPU: 400 s vs 158 s). GPU only accelerates the
draw share (Amdahl).

**Round 2 (agent-run via colab CLI, same scene, 30 fps = 300 frames):**

| Colab T4 run | Render time | Notes |
|---|---|---|
| `--browser-gpu` (forced) | 134 s | forces SLOW screenshot path — **never force** |
| auto (no flag) | **124.6 s** | "beginframe capture · hardware gpu" — fast path |
| + `PRODUCER_EXPERIMENTAL_FAST_CAPTURE=true` | ~114 s wall | falls back to beginframe (self-verify has no BeginFrame driver) |

Render-summary breakdown showed `capture 2m0s · encode (during capture) 2m0s, workerCount 2`
→ the floor is **capture/encode-bound at ~400 ms/frame on Colab's 2-core CPU**, not
draw-bound. T4 draw time is negligible; a stronger-CPU machine tier (paid) or fewer frames
are the only remaining levers for THIS scene weight. GPU's advantage grows as per-frame
draw cost grows (software collapses, hardware doesn't: 400 s vs 125 s already at this weight).

**KEY TRAP:** `--browser-gpu` (forced hardware) DISABLES the fast BeginFrame capture path
(source: render plan only sets `forceScreenshot:false` when `browserGpuMode === "auto"`).
On a GPU machine always render in auto mode; the probe finds the GPU by itself.

**Agent-run Colab pipeline (no human in the loop):** the `colab` CLI (google-colab-cli,
OAuth backup at /home/user/.colab-cli-backup/keyring_pass.cfg → restore to
~/.config/keyring_pass/keyring_pass.cfg) can create a T4 session (`colab new -s NAME --gpu T4`),
run setup + renders via `colab exec -s NAME -f script.py --timeout 1500`, and
`colab stop -s NAME` when done. The notebook in colab/ remains for human-run sessions.

**STANDING RULE (user-ratified):** render HyperFrames in the sandbox by default — even
moderately heavy three.js (this 4000-cube scene) is fine on CPU (158 s vs Colab-GPU
~125 s: margin too small to justify the hop). Reach for the Colab GPU path ONLY when a
specific scene measures unacceptably slow in the sandbox (expected when per-frame draw
cost grows far beyond this scene: shadows, post-processing, very high vertex counts).
Decide by measurement against the tables above, never by assumption.

## 7. Why it earned its Tier-1 slot

Its lint/check gates caught **two real bugs by themselves** (text overlap + the GSAP transform
conflict) that would have shipped silently in any other HTML-video tool. That is exactly the
"agent has eyes" property the pipeline needs.

## 8. Division of labour (from ARSENAL.md)

- Math objects/equations/graphs → ManimCE/GL/GX
- 3D cinematic shots → Blender
- **Titles, intros, lower-thirds, infographic motion, text-driven scenes, Three.js web-style 3D → HyperFrames**
- Geo/maps → CesiumJS (shelf) · Physics/interactive → Godot (shelf) · Glue → ffmpeg
