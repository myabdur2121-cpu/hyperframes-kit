# hyperframes-kit

Agent-first starter kit for [HyperFrames](https://github.com/heygen-com/hyperframes) —
HeyGen's open-source (Apache 2.0) HTML → deterministic MP4 framework.

Part of a 9-tool video arsenal for an agent-driven YouTube math/science pipeline
(ManimCE/GL/GX for math, Blender for 3D cinematics, **HyperFrames for titles,
intros, lower-thirds and infographic motion** — with Three.js available inside it).

## What's here

| Path | What it is |
|---|---|
| **`AGENT-GUIDE.md`** | The main deliverable. Environment recipe, workflow, composition contract, and the **6 real traps** hit during the verification trial — with fixes. Read this first. |
| `example/` | A complete, check-passing composition: 5 s / 1920×1080 Bangla title animation ("গণিতের সৌন্দর্য") with GSAP letter stagger, local `@font-face` fonts (Noto Serif Bengali + CMU Serif), and the poster-style absolute layout that solves Bengali tall-line-box overlap. |
| `sample-output/bangla-title-5s-1080p.mp4` | The verified render produced from `example/` (rendered in 14.4 s on a software-GPU sandbox). |

## Quick start

```bash
# Prereqs: Node 22+, ffmpeg, chrome runtime libs (exact apt list in AGENT-GUIDE.md §2)
cd example
npm install
npx hyperframes lint
npx hyperframes check          # must say "Check passed" — never suppress overlap errors
export TMPDIR=$HOME/.cache/hftmp   # avoids the low-disk /tmp abort
npx hyperframes render         # → renders/<name>_<timestamp>.mp4
```

Then extract a frame with ffmpeg and **look at it** before trusting the output —
that rule is non-negotiable (see trap T5 in the guide).

## Trial verdict

✅ **PASSED** (2026-12-10). All three acceptance criteria met: clean MP4 render,
acceptable speed (~2.9× realtime without GPU), and excellent agent experience —
its lint/check gates caught two real bugs (text overlap + a GSAP/CSS transform
conflict) entirely on their own.

## Sister kits

- [manimgl-colab](https://github.com/myabdur2121-cpu/manimgl-colab) — ManimGL on Colab
- [Manimgx-colub](https://github.com/myabdur2121-cpu/Manimgx-colub) — ManimGX on Colab
- [blender-colab-kit](https://github.com/myabdur2121-cpu/blender-colab-kit) — Blender headless on Colab T4
