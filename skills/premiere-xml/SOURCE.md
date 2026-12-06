# premiere-xml

- **Source:** https://github.com/milesshebar/premiere-xml (whole repo; `SKILL.md` at its root)
- **Author:** Miles Shebar — MIT licence; its `LICENSE` ships inside the skill folder
- **Taken at commit:** `3dac482` (2026-12-03)
- **Queued:** 2026-12-06 by the skill scout — not installed yet; needs Parth's yes.
- **Contents:** `SKILL.md`; `references/` (11 evidence-graded notes on Premiere's FCP7 xmeml importer: structure,
  timecode/pproTicks, audio, motion & speed, captions/SRT, media gating, import verification, Resolve, CapCut,
  .prproj); `scripts/` (~25 stdlib Python CLIs: `fcp7_builder.py`, `build_stringout.py`, `srt_to_premiere.py`,
  `ppro_gate.py`, `xmeml_check/bisect/compare/link/speed/fold_gain/repath/mix_check/frame_check/sync_check`,
  `xmeml_for_resolve.py`, `audio_sync.py`, `sync_stack.py`, `hand_sync.py`… plus two read-only ExtendScripts);
  `bridge/` (optional CEP panel + `prrun`); `tests/`; `evals/`. Copied exactly as upstream (`git archive`).
- **Local changes:** none to any file.
- **Safety read (2026-12-06):** all 61 files read in full; nothing was run. No network code (no urllib.request,
  requests, socket or curl); subprocess calls are local `ffmpeg`/`ffprobe` and, in the bridge, `pgrep`/`ps`/`open`.
  No credential, keychain or SSH access, no binaries, no API keys, no instructions aimed at overriding the host agent.
- **Know before using:**
  - `bridge/` is opt-in and never installs itself: a CEP panel that runs any `.jsx` placed in
    `~/.local/state/premiere-bridge/inbox/` inside Premiere (0700 dirs, owner/symlink/ACL checks, no port).
    Enabling it needs `defaults write com.adobe.CSXS.12 PlayerDebugMode 1`, which lets every unsigned CEP
    extension load. Only turn it on deliberately; the XML tools work without it.
  - `resolve_interop_check.py` deletes all timelines/clips in the Resolve project it's pointed at — scratch
    projects only. `ppro_gate.py --fix` transcodes media in place and moves originals to `z_source/`.
  - `sync_stack` and multicam import are marked unverified in Premiere upstream; tested on Premiere 26.x / macOS.
- **Needs:** Python 3 and ffmpeg/ffprobe (code execution on).

## Install in Claude

1. Settings → Capabilities: turn on "Code execution and file creation".
2. Customize → Skills → **+** → Upload a skill → `dist/premiere-xml.zip`.

## Updating

Re-copy the repo into `skills/premiere-xml/premiere-xml/` from upstream, bump the commit above, and run
`python3 tools/package.py premiere-xml`.
