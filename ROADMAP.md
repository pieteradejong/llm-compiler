# Roadmap: Building the Compiled Second Brain

This is the personal implementation plan for the system described in `README.md`. It's sequenced so trust in the compilation quality is established before anything is automated — automating a bad prompt just rots the vault faster than a human would.

## Phase 0 — Platform decision

Decide the runtime before scaffolding anything.

The README's automation instructions assume Claude Desktop's paid scheduled-tasks feature. Running this from **Claude Code** instead changes that: the daily compile loop can be driven by a native `cron` job (`CronCreate`) that invokes `claude` headlessly against the vault, with no Desktop dependency.

**Decision:** use Claude Code + `cron` for automation, not Claude Desktop scheduled tasks.

## Phase 1 — Scaffold

One sitting, ~30 minutes.

- [ ] Create the vault root and folders: `raw/`, `wiki/`, `output/`, `projects/`
- [ ] Create `CLAUDE.md` at the vault root
- [ ] Run the `CLAUDE.md` interview prompt (see `README.md` → "To build your CLAUDE.md") and answer it for real, one question at a time

`CLAUDE.md` is the highest-leverage artifact in the system — every future compile run reads it first. Get it right before moving on.

## Phase 2 — Manual ingest, no automation

1–2 weeks.

- [ ] Pick 8–10 real sources you actually care about
- [ ] Run the ingest prompt by hand for each one (see `README.md` → "To ingest a new source")
- [ ] Read every wiki page it writes — don't skim
- [ ] Tune the ingest prompt if the compilation style doesn't match how you actually think

Goal here is not volume. It's catching bad compilation habits while they're still cheap to fix.

### Candidate source feeds

- [ ] **X** — no local pull tool yet; likely manual export/copy into `raw/` for now
- [ ] **Google Docs** — `~/dev/projects/google_docs_backup` already exists and looks purpose-built for this; check whether it can drop files straight into `raw/`
- [ ] **Apple Notes** — `~/dev/projects/apple-inotes` already exists likewise; same check

Both `google_docs_backup` and `apple-inotes` were active as of Aug 26, 2026 per the project-recency scan — worth checking whether they can be pointed at `raw/` directly instead of ingesting from an intermediate export location.

## Phase 3 — Build the capture habit

Weeks 2–4.

- [ ] Lower the friction of getting things into `raw/` — hotkey, share-sheet, whatever removes the "I'll add it later" excuse
- [ ] Keep compiling manually, ideally daily
- [ ] Keep reading what gets linked and flagged — this is still the visibility window before automation removes it

## Phase 4 — Automate the loop

Month 2.

- [ ] Set up a `cron` job via `CronCreate` to run the daily compilation prompt (see `README.md` → "To set up the daily compilation loop")
- [ ] Have it write the daily brief to `output/` or send it directly
- [ ] Check token spend after the first week of automated runs — a real daily compile over a growing wiki is not free, and cost should be visible before it's surprising

## Phase 5 — Density and audit

Months 2–3.

- [ ] Track source count toward the 50–100 range — this is roughly where the README claims non-obvious connections start surfacing, and it's the real test of whether the system was worth building
- [ ] Once past that threshold, spend an hour reviewing the graph for bad links or a stale `CLAUDE.md`
- [ ] Confirm the compiler is still finding connections a search engine wouldn't have — if not, something upstream (source quality, prompt drift) needs attention

## Phase 6 — Ongoing maintenance

- [ ] Monthly manual audit — a bad source silently touches everything downstream, so don't rely on the compiler to catch its own errors
- [ ] Revisit `CLAUDE.md` periodically as goals/projects change; it's a living document, not a one-time setup artifact

## Integrity checks (backup_and_synthesize)

Data-integrity checks for `projects/backup_and_synthesize/`, not application tests — there's no app code, just data plus a SQLite index. Priority 1, the git-safety guard blocking any commit of private-data paths, is already built (`.githooks/pre-commit`, independent of `.gitignore`). The rest are one-off manual checks today; worth automating once the pipeline becomes repeated (X export lands, or periodic re-syncs of Google Docs/Apple Notes begin) rather than a single migration.

- [ ] **Manifest-to-file consistency** — for every entry in `index/*.json`, assert the file path it points to actually exists on disk. Would have caught the `attachments/` folder discrepancy automatically instead of by manual inspection.
- [ ] **Row-count parity** — `combined.db` row count should always equal the sum of raw file counts per source (115 + 339 = 454 as of the 2026-08-26 merge). Cheap, catches silent data loss on any re-export or re-merge.
- [ ] **FTS5 search correctness** — pick 2–3 known keywords from specific sheets/notes, assert `MATCH` returns those exact `id`s. Catches index corruption or a schema change silently returning zero results.
- [ ] **Raw-data immutability** — hash `raw/` before and after any script touches the vault; assert unchanged. Turns "raw data is untouched" from a rule followed manually into something enforced.
