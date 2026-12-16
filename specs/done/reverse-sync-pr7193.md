# Reverse-sync: upstream PR #7193

Ported from music-assistant/server#7193 into `zvuk_music`.

## Summary

Documents why image requests use a browser-like User-Agent matching the Zvuk
website, aligning the provider with the standard User-Agent handling.

## Test Plan

- `uv run pytest` passes.
