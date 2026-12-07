---
id: "0002"
title: "Reorder playlist tracks"
size: S
status: inprogress
priority: P1
effort_minutes: 10
feature_id: PLAYLIST_TRACKS_MOVE
---

## Problem Statement

Zvuk Music users cannot reorder tracks in their playlists from Music Assistant because the provider does not advertise `PLAYLIST_TRACKS_MOVE` or implement track movement.

## Solution Summary

Advertise `ProviderFeature.PLAYLIST_TRACKS_MOVE` on the Zvuk Music provider and implement `move_playlist_track` (and `move_playlist_tracks` for single-request block moves) by fetching the current ordered track IDs, validating 1-based positions, reordering the list in memory, and writing the updated order back via `update_playlist`.

## Acceptance Criteria

1. `SUPPORTED_FEATURES` includes `ProviderFeature.PLAYLIST_TRACKS_MOVE`.
2. `move_playlist_track(prov_playlist_id, from_position, to_position)` moves a track between any valid 1-based positions (both forward and backward) and persists the new order via `update_playlist`.
3. Moving a track to its current position (`from_position == to_position`) does not call `update_playlist`.
4. Passing a `from_position` or `to_position` outside `1..len(tracks)` (including on an empty playlist) raises `InvalidDataError` without calling `update_playlist`.
5. `move_playlist_tracks(prov_playlist_id, positions, to_position)` moves a block of tracks in a single `update_playlist` call while preserving their relative order, supporting `to_position=None` (move to end) and raising `InvalidDataError` for out-of-range positions.

## Test Plan

- `tests/test_playlist_positions.py`:
  - `test_move_playlist_track_forward`: moves track from position 1 to 3 and verifies `update_playlist` call.
  - `test_move_playlist_track_backward`: moves track from position 4 to 2 and verifies `update_playlist` call.
  - `test_move_playlist_track_same_position_is_noop`: verifies `update_playlist` is not called when `from_position == to_position`.
  - `test_move_playlist_track_out_of_range`: verifies `InvalidDataError` for `< 1`, `> len`, and empty playlist.
  - `test_move_playlist_tracks_block_and_end`: verifies single-call block move (explicit `to_position` and `to_position=None`) and out-of-range error.
  - `test_supported_features_includes_playlist_tracks_move`: verifies `ProviderFeature.PLAYLIST_TRACKS_MOVE` is advertised.
