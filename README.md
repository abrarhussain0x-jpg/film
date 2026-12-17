# how-a-seatbelt-locks-in-a-crash

A 9:16 vertical 3D explainer reel ("How a Seatbelt Locks in a Crash") rendered **entirely by GitHub Actions** as a sharded parallel render farm.

![render](https://github.com/abrarhussain0x-jpg/film/actions/workflows/render.yml/badge.svg)

## How the render farm works

The engine is a deterministic Three.js + Playwright (headless Chromium, SwiftShader software WebGL) frame renderer. One 30-second reel at 30 fps = 900 frames.

- **9 shard jobs** run in parallel (ubuntu-latest runners). Each renders a disjoint 100-frame range directly to H.264 (`node render.mjs video shard-N.mp4 30 <from> <to> --fast`) and uploads it as an artifact.
- **1 merge job** downloads all 9 shards, concatenates them (`ffmpeg -f concat`), regenerates the Kokoro-82M voiceover (deterministic, `am_michael @ 0.95`), synthesizes the procedural SFX cue bed, upscales to native 1080x1920 with Lanczos, applies 2-pass EBU R128 loudness normalization (-14 LUFS), and publishes the final MP4 to the `v1` release and the `final-reel` artifact.

Wall-clock time is roughly the slowest shard + merge (~20 minutes) instead of the ~40+ minutes a single sequential run would take.

## Re-rendering

Every push to `main` (or a manual `workflow_dispatch` run of **render-reel**) re-renders the full reel. The finished video lands at:

- Release: https://github.com/abrarhussain0x-jpg/film/releases/tag/v1
- Artifact: `final-reel` on the run page.

## Files

- `src/shots.js` — the scene (cutaway seatbelt retractor: spool, sawtooth ratchet ring, pendulum, pawl, centrifugal fly lever, rewind spring X-ray reveal, webbing + brand signatures)
- `src/captions.js` — word-synced gold-accented captions + safe-zone callout cards
- `render.mjs` — deterministic headless renderer (shard-friendly `video <out> <fps> <from> <to>` mode)
- `scripts/tts_kokoro.py` / `sfx_mix.py` / `mux.py` — voice, procedural SFX, and calibrated mux pipeline
- `bundle.b64.*` — gzipped tar of the engine, split into base64 chunks (decoded at job start)

Everything is procedural — no external assets, no copyrighted material. The wordmark `WonderStoryFilms` is embedded diegetically (engraved housing plate + woven webbing label) via multi-map PBR decals.
