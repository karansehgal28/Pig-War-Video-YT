# The War Over One Pig — production notes (2026-12-20)

- Script: (this folder) `SCRIPT.md` (approved v1, 232 words, facts + sources at the top).
- Voice: `voice/voice.wav` (48 kHz) + `voice/words.json`. Piper TTS offline, voice "en-us-ryan-high" (GitHub release
  rhasspy/piper v0.0.2), length_scale 0.9 → 66.06 s, 3.5 words/s. Generator: `tools/make_voice.py`.
  Word timings are phoneme-weighted inside each sentence's measured speech span (Piper gives no alignments):
  sentence starts are exact, words inside a sentence are within ~0.1 s.
- Picture: `video/src/videos/pigwar/` (composition `PigWarShort`, 1982 frames, 1080x1920 @30).
  - story.ts: island layout, 17 shots, beats from words.json, cameras, DOF, foreground props.
  - island.ts: island + beach, far shores, farm, redoubt + cannons, ships, jetty, camps, flags, hedges, easel map
    (5 painted states, no words), grave.
  - cast.ts: per-shot staging; toon.ts: new hats (kepi, bicorne, pickelhaube, straw), poses (aim, point, cross,
    cheer, toast, offer, demand, dig, fist), the pig (happy / munch / dead / smug / angel), fx (bang, firework, steam).
  - Cameras looking +z have screen-right = -x (the farm/stand-off/Kaiser layouts depend on it).
  - Dolly pushes toward far look points move the lens metres: use zoom() for shots looking at far targets.
- Sound: `audio/pw_audio.py` (score + SFX + mix, reuses template instruments/sfx_gen/dsp), `audio/timeline.py`.
  Output `audio/mix.wav` 66.067 s, -15 LUFS, -1.8 dBTP; stems + `cues.md`.
- Render: `video/scripts/render_pigwar_chunks.sh` (5 chunks, 2K, swangle, concurrency 3, ~5 s/frame on 4 CPU cores).
  Remotion 4.0.550 rejects --scale 1.3333 (non-integer height): use --scale=1.3333333333333333.

## Final render (2026-12-20)
- 5 chunks, 1982 frames at 1440x2560, ~6 s/frame on 4 CPU cores with software GL (about 3 h in all).
- Chunks that start inside a crossfade build two worlds on their first frame: render with `--timeout=300000`.
- Join: ffmpeg concat (`-c copy`, video only), then mux `production/audio/mix.wav` (AAC 256k, 48 kHz, faststart).
- QA (`scripts/short_qa.py`): 66.067 s, -15.0 LUFS, LRA 2.1, peak -1.8 dB; no black / white / frozen frames, no
  silences. Flagged "pops" at frames 92-93 and 431-436 are the two planned musket shots (flash + camera kick).
- Final file: `video/out/pigwar/final.mp4` (79 MB; not committed: too big for a normal git commit).
