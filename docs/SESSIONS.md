# Sessions — llm-compiler

One dated section per session that changed this repo, newest first. This repo is public: nothing
private goes here.

## 2026-11-30 — Weekly secret scan moved to the shared security workflow (decision 1)

- **Why:** the workspace security audit reported "CI red: llm-compiler — Gitleaks". It wasn't a
  leak: the scheduled `gitleaks.yml` run hit GitHub's API rate limit before it scanned anything.
- **Changed:** `gitleaks.yml` removed; `security.yml` gains its Monday 06:00 UTC schedule
  (`8ad4bfb`).
- **Verified:** push, `workflow_dispatch` and Privacy Guard runs on `8ad4bfb` all green.
- **Records:** `docs/DECISIONS.md` #1, this log, and `CHANGELOG.md` (new).
- **Not touched:** the uncommitted `ROADMAP.md` edit, and the gitignored vault files.
