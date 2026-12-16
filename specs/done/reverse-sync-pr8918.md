# Reverse-sync: upstream PR #8918

Ported from music-assistant/server#8918 into `zvuk_music`.

## Summary

Recommendation rows now state explicitly whether they appear on the home
screen by default: "Made for you" stays enabled, while "Collections" is off by
default and can still be turned on by the user.

## Test Plan

- `test_get_recommendations_returns_static_rows_without_backend_calls` asserts
  the default flags for both recommendation rows.
