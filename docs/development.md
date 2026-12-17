[← Back to README](../README.md)

# Development Guide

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

## Debug Logging

Enable debug logging for the Zvuk Music provider in Music Assistant (its logger is a child of the Music Assistant logger, for example `music_assistant.zvuk_music`) and for the `zvuk_music` library logger. Debug logs include:

- API operation names, request method and path (query strings stripped), HTTP status, duration, and result counts;
- GraphQL operation names and returned errors;
- library sync batch progress, missing item counts, recommendations, playlist edits, and stream selection details;
- anti-bot response status, `x-sp-crid`, and safe `Referer` values for ServicePipe diagnostics.

Tokens, authorization headers, query strings, response bodies, and audio URLs are never logged.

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

## Working with Local MA Models

When developing alongside `music_assistant_models` changes:

```bash
uv pip install -e /path/to/music-assistant-models \
  --config-settings editable_mode=strict
# Restore after work:
uv pip install "music-assistant-models==<version>"
```

## Troubleshooting

**Port 8095 already in use**

Another MA instance is running. Find and stop it:
```bash
lsof -i :8095
kill <PID>
```

Or use a different data dir to confirm it's a separate instance:
```bash
MA_DEV_DATA=~/.musicassistant-dev-alt ./scripts/dev-server.sh
# Note: port 8095 is still fixed — stop the other instance first
```

**Dev server running + need to run full pytest**

Port 8095 conflicts with the `mass` fixture used in integration tests.
Run only unit tests while dev-server is active:

```bash
pytest tests/ -m "not integration"
# or target specific test files:
pytest tests/test_parsers.py tests/test_api_client.py
```

Stop dev-server first for the full suite: `pytest tests/`

## E2E Checklist: Zvuk Music

Run before a release:

### Setup
- [ ] Provider connects successfully (credentials accepted, no error on load)
- [ ] No errors in MA logs at startup

### Browse
- [ ] Browse → Zvuk Music opens
- [ ] Library / Favourites displayed
- [ ] Playlists / Collections visible

### Search
- [ ] Track search returns results
- [ ] Artist search works
- [ ] Album search works

### Playback
- [ ] Track plays correctly
- [ ] Seek works correctly
- [ ] No stall mid-track

### Library sync
- [ ] Favourite tracks sync to library
- [ ] Album art loads
