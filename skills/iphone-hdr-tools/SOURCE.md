# iphone-hdr-tools (hdr-to-sdr, hdr-to-apple-log)

- **Source:** https://github.com/randydandy123/iphone-hdr-tools (`skills/hdr-to-sdr`, `skills/hdr-to-apple-log`)
- **Author:** Sharon Gol — MIT licence
- **Taken at commit:** `2ac0fb0` (2026-12-02), the commit the scout reviewed; no upstream changes since.
- **Queued:** 2026-12-14 at Parth's request — not installed yet.
- **Safety read (2026-12-14):** SKILL.md, Swift, Python and the .jsx checked; nothing was run. No network code;
  the .jsx copies a bundled seed .prproj to a temp folder. No credential access.
- **Know before using:** macOS on Apple Silicon only (swiftc + VideoToolbox). Apple Log made from HLG is a
  reconstruction, not camera Log. Resolve tagging is manual.

## Install in Claude
Upload `dist/hdr-to-sdr.zip` and `dist/hdr-to-apple-log.zip`. Best run in Claude Code on the Mac.
