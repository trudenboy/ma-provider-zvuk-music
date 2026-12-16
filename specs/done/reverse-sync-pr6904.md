# Reverse-sync: upstream PR #6904

Ported from music-assistant/server#6904 into `zvuk_music`.

## Summary

Annotates the token configuration key with `# noqa: S105` so ruff's
hardcoded-password lint accepts the config key.

## Test Plan

- `pre-commit run --all-files` passes the ruff S105 check.
