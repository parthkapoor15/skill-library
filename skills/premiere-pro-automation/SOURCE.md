# premiere-pro-automation

- **Source:** https://github.com/MarinadedDuck/premiere-pro-automation (whole repo; `SKILL.md` at its root)
- **Author:** Kevin Luttman — MIT licence; its `LICENSE` ships inside the skill folder
- **Taken at commit:** `e03bc7b` (2026-12-04), the commit the scout reviewed; no upstream changes since.
- **Queued:** 2026-12-14 at Parth's request ("install all the relevant skills") — not installed yet.
- **Safety read (2026-12-14):** SKILL.md and scripts checked; nothing was run. Subprocess calls are local
  ffmpeg/ffprobe/whisper.cpp/parakeet. The only network references are documented, optional ones: the whisper
  model download (printed, not run) and ElevenLabs/Higgsfield music notes in `references/`. No credential access,
  no instructions aimed at the host agent.
- **Know before using:** verified on Premiere 26.5 / macOS; transcript panel backup/restore marked unverified.
  Close the project in Premiere before editing the .prproj.

## Install in Claude
Customize → Skills → **+** → Upload a skill → `dist/premiere-pro-automation.zip` (code execution on).
