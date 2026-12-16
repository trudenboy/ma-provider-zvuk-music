# Reverse-sync: upstream PR #7965

Ported from music-assistant/server#7965 into `zvuk_music`.

## Summary

The provider manifest now declares the media types it provides (`artist`,
`album`, `track`, `playlist`) and uses the lowercase maintainer handle.

## Test Plan

- Manifest validation in CI passes.
