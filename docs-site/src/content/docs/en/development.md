---
title: Development Guide
description: Development environment setup, tooling, and workflow for the Zvuk Music provider
---

## Prerequisites

- Python 3.14+
- [uv](https://docs.astral.sh/uv/) — `curl -LsSf https://astral.sh/uv/install.sh | sh`
- ffmpeg 8.0+ (for MA integration tests)
  - macOS: `brew install ffmpeg`
  - Ubuntu: `sudo apt-get install ffmpeg`
- Docker — optional, for running MA locally (see [Docker](dev-docker.md))

## Setup

```bash
./scripts/setup.sh
```

Re-run after `git pull` — MA models version may change.

## Running Tests

```bash
# Unit tests (fast, no MA server needed)
pytest tests/ -m "not integration"

# Full test suite
pytest tests/

# With coverage
pytest --cov=provider --cov-report=html tests/
```

## Day-to-Day Workflow

### Branch naming

```
feat/<description>        # new functionality
fix/<description>         # bugfixes
chore/<description>       # maintenance, dependency updates
```

`<description>` — kebab-case, 2–4 words. Examples:
```
feat/radio-mode-support
fix/seek-position-reset
chore/update-deps
```

### Branch lifecycle

```bash
# 1. Create branch from dev
git checkout dev && git pull
git checkout -b feat/radio-mode-support

# 2. Development + tests
pytest tests/
pre-commit run --all-files

# 3. PR: feat/* → dev
git push origin feat/radio-mode-support
gh pr create --base dev --title "feat: add radio mode support"

# 4. CI passes → merge → delete branch
git push origin --delete feat/radio-mode-support
```

## Running Dev Server

Starts Music Assistant with live provider code:

```bash
docker compose -f docker-compose.dev.yml up
# UI: http://localhost:8095
```

See [Docker](dev-docker.md) for details about the local environment.

## Code Quality

```bash
pre-commit run --all-files
```

Runs: ruff (lint + format), mypy (type check), codespell.

## Conventional Commits

Used in commit history and PR titles; `CHANGELOG.md` is maintained by hand:
```
feat: add radio mode support
fix: fix seek position reset
chore: update zvuk dependencies
test: add streaming test
```

## Release Process

1. Changes land on `dev` through pull requests.
2. The maintainer adds the next version block to `CHANGELOG.md` and bumps `VERSION`.
3. When the new `VERSION` lands on `dev`, the Pipeline workflow runs tests, creates the version tag and GitHub Release. The community catalog registry checks the new release and offers the update on its channels within an hour. The GitHub Release text is shown as "What's new" in the Marketplace.
4. Do not bump `VERSION` in contributor PRs — the file is maintainer-owned.

## Shared Workspace (multi-provider)

For simultaneous development of multiple providers with a shared MA server:

```bash
# From the ma-provider-tools repository:
python3 scripts/dev-workspace.py init --dir ~/ma-workspace --all

# Add a specific provider to an existing workspace:
python3 scripts/dev-workspace.py add zvuk_music

# Connect this repository to a workspace:
./scripts/setup.sh --workspace ~/ma-workspace

# Update everything to latest:
python3 scripts/dev-workspace.py update --dir ~/ma-workspace

# Start MA server:
python3 scripts/dev-workspace.py run --dir ~/ma-workspace

# Workspace status:
python3 scripts/dev-workspace.py status --dir ~/ma-workspace
```

The workspace uses official `music-assistant/server@dev` and a shared Python 3.14 `.venv`. Existing checkouts and environments are reused; migrate older workspaces separately.
Each provider is connected via symlink into `ma-server/music_assistant/providers/`.

## Debug Logging

Enable debug logging for the Zvuk Music provider in Music Assistant (its logger is a child of the Music Assistant logger, for example `music_assistant.zvuk_music`) and for the `zvuk_music` library logger. Debug logs include:

- API operation names, request method and path (query strings stripped), HTTP status, duration, and result counts;
- GraphQL operation names and returned errors;
- library sync batch progress, missing item counts, recommendations, playlist edits, and stream selection details;
- anti-bot response status, `x-sp-crid`, and safe `Referer` values for ServicePipe diagnostics.

Tokens, authorization headers, query strings, response bodies, and audio URLs are never logged.

## Troubleshooting

**Port 8095 already in use**

```bash
lsof -i :8095
kill <PID>
```

## E2E Checklist

Run before a release:

- [ ] Provider connects successfully
- [ ] Browse → Zvuk Music opens, library displayed
- [ ] Track/artist/album search returns results
- [ ] Track plays correctly, seek works
- [ ] Favourite tracks sync to library
