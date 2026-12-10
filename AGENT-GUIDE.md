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

## 7. Why it earned its Tier-1 slot

Its lint/check gates caught **two real bugs by themselves** (text overlap + the GSAP transform
conflict) that would have shipped silently in any other HTML-video tool. That is exactly the
"agent has eyes" property the pipeline needs.

## 8. Division of labour (from ARSENAL.md)

- Math objects/equations/graphs → ManimCE/GL/GX
- 3D cinematic shots → Blender
- **Titles, intros, lower-thirds, infographic motion, text-driven scenes, Three.js web-style 3D → HyperFrames**
- Geo/maps → CesiumJS (shelf) · Physics/interactive → Godot (shelf) · Glue → ffmpeg
