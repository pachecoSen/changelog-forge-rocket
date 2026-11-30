# Changelog Forge

An agent skill for generating, updating, editing, or bootstrapping a `CHANGELOG.md` from git history, commits, tags, or diffs—strictly following [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning (SemVer 2.0.0)](https://semver.org/).

## Overview

`changelog-forge-rocket` guides an AI agent through an end-to-end, evidence-based release documentation workflow:

- **Self-contained & portable**: Runs inline in a single session across Claude.ai, Claude Code, Cowork, and other agent environments—no external or Python scripts required. Supports optional sub-agent parallelization for large deltas and security reviews.
- **Forensic Git analysis**: Parses Conventional Commits, detects `BREAKING CHANGE` markers and public API changes, applies an Impact Gate for silent commits touching dependencies/infra/config, and scans for CVEs and security fixes.
- **Authoritative SemVer & deduplication**: Applies a deterministic `MAJOR`/`MINOR`/`PATCH`/`NONE` decision tree and runs token-Jaccard (`>= 0.80`) deduplication against existing `CHANGELOG.md` entries.
- **Flexible output modes**: Supports Final Release / RC (Mode A), Unreleased / WIP / Feature Branch (Mode B), Retroactive Update (Mode C), bootstrap mode for new changelogs, optional auto-commit, and optional GitHub/GitLab release-notes snippets.
- **Bilingual triggers, English output**: Triggers on English and Spanish requests while keeping `CHANGELOG.md` entries strictly in English.

## Structure

```text
.
├── README.md
└── changelog-forge-rocket/
    └── SKILL.md
```

## Installation

### Option 1: Download `.skill` package

Download `changelog-forge-rocket.skill` from the [Releases](https://github.com/pachecoSen/changelog-forge-rocket/releases) page and import it into your agent/IDE.

### Option 2: Install from source

Clone this repository and copy `changelog-forge-rocket/` into your skills directory (for example `~/.gemini/skills/` or `~/.claude/skills/`):

```bash
git clone https://github.com/pachecoSen/changelog-forge-rocket.git
cp -r changelog-forge-rocket/changelog-forge-rocket ~/.gemini/skills/changelog-forge-rocket
```

## Author

Created by Jose Pacheco ([@pachecoSen](https://github.com/pachecoSen)).
