# premiere-pro-projects

- **Source:** https://github.com/KyleTryon/adobe-project-skills (`skills/premiere-pro-projects/`)
- **Author:** Kyle Tryon — MIT licence, kept alongside as `LICENSE`
- **Taken at commit:** `032f88d` (2026-11-04), skill version 3.1
- **Queued:** 2026-11-29 by the skill scout — not installed yet; needs Parth's yes.
- **Contents:** `SKILL.md`, `scripts/` (`prproj.py` CLI, `selftest.py`, `schema_dump.py`), `references/`
  (task guides, class index, generated schema, and the 18-part reverse-engineered `.prproj` spec),
  `evals/` (cases, trigger queries, graders, eight small fixture projects, results). Copied exactly as upstream.
- **Local changes:** none to any file. `LICENSE` sits one level up and is added back into the zip by
  `tools/package.py`.
- **Safety read (2026-11-29):** `SKILL.md` read in full; the three scripts and `evals/graders.py` checked
  for imports, network, shell and file access. `prproj.py` is stdlib-only (gzip, xml, json, base64, uuid…),
  makes no network calls, runs no shell commands, and writes only to the OUT path the command is given
  (validate runs before a write). `graders.py` only calls `prproj.py` as a subprocess. The reference files
  hold no URLs and no instructions aimed at the host agent. Nothing was run.
- **Needs:** Python 3.8+ and code execution. Evidence is from Premiere Pro 26.x projects; run
  `scripts/selftest.py` on a project from his own version first. Premiere must have the project closed
  (or he reopens without saving) or it overwrites the edit.

## Install in Claude

1. Settings → Capabilities: turn on "Code execution and file creation".
2. Customize → Skills → **+** → Upload a skill → `dist/premiere-pro-projects.zip`.

## Updating

Re-copy `skills/premiere-pro-projects/` from upstream, bump the commit above, and run
`python3 tools/package.py premiere-pro-projects`.
