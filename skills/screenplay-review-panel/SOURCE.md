# screenplay-review-panel

- **Source:** https://github.com/zahedsaifi94/screenplay-review-panel (repo root is the skill)
- **Author:** Zahed Al Saifi — MIT licence, kept alongside as `LICENSE`
- **Taken at commit:** `063c361` (2026-11-10)
- **Queued:** 2026-11-15 by the skill scout — not installed yet; needs Parth's yes.
- **Contents:** `SKILL.md`, `README.md`, `references/` (7 specialist guides, scene chart, glossary,
  logline/premise, shorts and features structure frames), `assets/` (specialist brief, decisions-file
  template), `scripts/txt_to_fountain.py`. Repo-only material (`evals/`: 10 test cases with fixture
  scripts, reviews and LLM graders) is left out.
- **Local changes:** none to any file. `LICENSE` sits one level up and is added back into the zip by
  `tools/package.py`.
- **Safety read (2026-11-15):** every shipped file read in full, and the eval fixtures scanned. The one
  script is stdlib-only (`re`, `sys`, `pathlib`): it reads a .txt and writes a .fountain next to it, with
  no network, shell or environment access. The eval `place-files.sh` scripts only copy fixtures into the
  working folder. No instructions aimed at the host agent; it tells the orchestrator to say every round
  that the seven specialists are the same model and their agreement is not independent.
- **Needs:** Claude with subagents (it launches seven reviewers in parallel per round) and Python 3 for
  the Fountain export. Token-heavy: a full round is 7 reviews plus a debate pass.

## Install in Claude

1. Settings → Capabilities: turn on "Code execution and file creation".
2. Customize → Skills → **+** → Upload a skill → `dist/screenplay-review-panel.zip`.

## Updating

Re-copy `SKILL.md`, `README.md`, `references/`, `assets/` and `scripts/` from upstream, bump the commit
above, and run `python3 tools/package.py screenplay-review-panel`.
