# Reverse-sync: upstream PR #8036

Ported from music-assistant/server#8036 into `zvuk_music`.

## Summary

Requests respect Zvuk rate limits: a rate-limit response triggers a shared
cooldown using the server's Retry-After value (capped), and like/playlist
mutations report failure while also applying the cooldown.

## Test Plan

- Rate-limit tests in `tests/test_api_client.py` cover Retry-After, the
  default cooldown, and calls blocked during the cooldown.
