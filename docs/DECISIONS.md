# Decisions — llm-compiler

Choices that close off an alternative, newest last (`~/dev/CLAUDE.md` § Session workflow, step 3).

## 1 — Secret scanning runs only through the shared security workflow · 2026-11-30

**Decision.** `.github/workflows/gitleaks.yml` is removed. `security.yml` calls the shared
security workflow (`pieteradejong/dotfiles` `security-reusable.yml`: gitleaks at a pinned version
over full history, plus the gate) on push and pull request. It now also runs on the removed
workflow's schedule, Mondays 06:00 UTC.

**Why.** `gitleaks.yml` ran `gitleaks/gitleaks-action@v2`, which calls the GitHub API without a
token before it scans. On 2026-11-16 and 2026-11-30 the scheduled run hit the shared runner's rate
limit and failed without scanning anything, on a commit that hadn't changed since October. The
workflow audit read those runs as "CI red: Gitleaks", and that blocks `deploy` everywhere. The
workflow also pinned its actions by tag, against the SHA-pin rule, and repeated a scan that
`security.yml` already ran.

**Rejected.** Keeping `gitleaks.yml` and giving the action `GITHUB_TOKEN`. That avoids the rate
limit, but it keeps a second, tag-pinned copy of the same scan.

**Verified: YES.** 2026-11-30: on `8ad4bfb`, the push run (`security / gate`, `security /
gitleaks`), a manual `workflow_dispatch` run (the same path as the schedule: the gate step exits 0
with nothing to judge, and gitleaks scans full history) and Privacy Guard all passed.
`actionlint` is clean.
