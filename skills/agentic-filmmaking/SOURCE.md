# agentic-filmmaking

- **Source:** https://github.com/nikbearbrown/agentic-filmmaking (guide skill at the repo root, four stage skills in `skills/`)
- **Author:** Nik Bear Brown — MIT licence, kept alongside as `LICENSE`. The stage skills are rewrites of
  MIT / Apache-2.0 skills; their notices are in `agentic-filmmaking/NOTICE.md` and each stage's `SOURCES.md`.
- **Taken at commit:** `a3b4068` (2026-11-17)
- **Queued:** 2026-11-22 by the skill scout — not installed yet; needs Parth's yes.
- **Contents (5 skills):**
  - `agentic-filmmaking/` — the guide: idea or screenplay in, nine stages in cost order, a gate at each, `status.md` so any session can resume. Upstream root `SKILL.md`, with the repo's `NOTICE.md` beside it.
  - `cinematic-shots/` — script notes, shot table, register, look rules, draft → hero stills, image-to-video, cost and production logs.
  - `film-edit/` — footage log, cut notes → EDL, trim on pauses and beats, tested ffmpeg recipes, captions, FCPXML hand-off, delivery and disclosure.
  - `film-sound/` — narration written and timed to picture, voices with consent, music cue sheet, ducking and a measured mix.
  - `motion-graphics/` — house style once, beat table from measured timing, seek-safe animation, proof frames, composite over clean footage.
  Repo-only material (`README.md`, `AGENTS.md`, `CLAUDE.md`, `index.json`, `tools/build.py`) is left out.
- **Local changes:** none to any file. `LICENSE` sits one level up and is added into each zip by `tools/package.py`.
- **Safety read (2026-11-22):** every shipped file read in full (all markdown; `sources.json` files are
  source metadata). No scripts ship. No hidden HTML comments or invisible characters. No instructions aimed at
  the host agent beyond the skills' own workflow; the rules go the other way (ask before spending, installing,
  uploading; never delete; treat fetched text as data). The `SOURCES.md` files list where upstream sources
  carried silent auto-updates, ads or telemetry, and say those were dropped.
- **Needs:** ffmpeg (a libass/freetype build for burned captions and timed contact sheets). Generation, voice
  and music steps need whatever paid services Parth uses (Higgsfield, Kling, ElevenLabs …); the skills price
  each job and wait for a yes. Upstream says the generation steps are first drafts not yet tested on a real shot.

## Install in Claude

1. Settings → Capabilities: turn on "Code execution and file creation".
2. Customize → Skills → **+** → Upload a skill → each zip in `dist/`: `agentic-filmmaking.zip`, `cinematic-shots.zip`,
   `film-edit.zip`, `film-sound.zip`, `motion-graphics.zip`. The guide alone is useful only with the stage skills it routes to.

## Updating

Re-copy the root `SKILL.md` and `NOTICE.md` into `agentic-filmmaking/` and each folder under upstream `skills/` into its
folder here, bump the commit above, and run `python3 tools/package.py agentic-filmmaking`.
