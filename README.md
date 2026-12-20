# Pig-War-Video-YT

"The War Over One Pig": a ~66 s vertical (9:16) cartoon short about the 1859 Pig War on San Juan Island.
Flat 2D cartoon characters in a colourful 3D toon world, rendered with three.js inside Remotion, with synthesized
narration, sound effects and an original score.

## Make another short like this
The `cartoon-3d-short` skill is in `.claude/skills/cartoon-3d-short/` (Claude Code picks it up in this repo). Ask Claude
for "a short like the pig war video about ..." and it follows the skill: facts and script (you approve it), voice, shot
plan, stills, sound, 2K render, captions and QA. New shorts go in `video/src/videos/<slug>/` and `shorts/<slug>/`:
```bash
cd video && ./scripts/new_short.sh <slug> <Name>      # scaffold from the Pig War short (or add: bridge)
./scripts/render_chunks.sh <Name>Short <slug> <frames> # resumable 2K render
./scripts/finish.sh <slug> ../shorts/<slug>/audio/mix.wav [captions.ass]
```

## Layout
| Path | What it is |
|---|---|
| `production/SCRIPT.md` | The approved script, with the facts and their sources at the top |
| `production/NOTES.md` | Production notes: voice, picture, sound, render settings and gotchas |
| `production/voice/` | `voice.wav` (48 kHz narration) and `words.json` (word timings everything is cut to) |
| `production/tools/make_voice.py` | Offline narration with Piper TTS (voice model not included, see below) |
| `production/audio/` | `pw_audio.py` (score + SFX + mix) and the synth/DSP modules it uses; `cues.md` |
| `video/` | The Remotion project: composition `PigWarShort` in `src/videos/pigwar/` (the `bridge/` template it was built from is kept alongside) |
| `video/public/bridge/kenney/` | Kenney Nature Kit + Fantasy Town Kit models (CC0, licence files included) |
| `video/scripts/` | Scaffold (`new_short.sh`), stills, side-by-side sheets, chunked 2K render, join/mux (`finish.sh`), frame QA |
| `.claude/skills/cartoon-3d-short/` | The skill: full pipeline, rules, look values, style references |

## Rebuild
```bash
cd video && npm ci
```
```bash
cd video && COMP=PigWarShort REMOTION_GL=swangle node scripts/bridge-stills.mjs out/pigwar/x_ 100,400 0.5
```
```bash
cd video && ./scripts/render_pigwar_chunks.sh
```
```bash
cd production/audio && python3 pw_audio.py
```
Then join the chunks and mux `production/audio/mix.wav` with `-map 0:v:0 -map 1:a:0`.

Requirements: Node 22, Python 3 with numpy, scipy and Pillow, ffmpeg. The narration was made with `piper-tts` and the
"en-us-ryan-high" voice (GitHub release rhasspy/piper v0.0.2); the model files are not stored here.

## Licences
The template code in `video/src/videos/bridge/` and the helper scripts come from the MIT-licensed "claude-animated-shorts"
skill (`video/LICENSE-template-MIT.txt`). Kenney models are CC0.
