# Changelog

All notable changes to this repo. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed
- CI: secret scanning runs only through the shared security workflow (`security.yml`: pinned
  gitleaks over full history, plus the gate). It runs on push, pull request and now also weekly,
  Mondays 06:00 UTC (decision 1).

### Removed
- `.github/workflows/gitleaks.yml`. Its tag-pinned `gitleaks-action@v2` failed on GitHub API rate
  limits before scanning, and it repeated the shared workflow's scan (decision 1).
