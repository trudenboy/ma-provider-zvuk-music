# Reverse-sync: upstream PR #8105

Ported from music-assistant/server#8105 into `zvuk_music`.

## Summary

Marks the broad exception catch around the optional lyrics fetch with a
documented `noqa: BLE001` reason.

## Test Plan

- `uv run pytest` and `pre-commit run --all-files` pass.
