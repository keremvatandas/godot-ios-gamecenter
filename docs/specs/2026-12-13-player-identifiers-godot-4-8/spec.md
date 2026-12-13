# Game Center player identifiers and Godot 4.8

## Evidence

GameCenterKit previously exposed the local player's display name. The issue
requests both scoped identifiers and their persistence flag. [Issue #1](https://github.com/keremvatandas/godot-ios-gamecenter/issues/1)

CI previously ran the Godot smoke test with 4.5.2 and 4.7.2.

## Requirements and design

- Expose `game_player_id()`, `team_player_id()`, and
  `scoped_ids_are_persistent()` on the GameCenterKit singleton. Unauthenticated
  calls return empty strings and `false`.
- Read the values directly from GameKit. When the flag is `false` for an
  authenticated player, both identifiers are scoped to the current game session.
  [Apple GameKit documentation](https://developer.apple.com/documentation/gamekit/gkplayer/scopedidsarepersistent())
- Share nil-safe UTF-8 conversion with the display name and GameKit errors.
- Add Godot 4.8-stable to the existing smoke runs. Keep the 4.5 minimum and
  plugin version 1.0.1. [Godot 4.8 release](https://godotengine.org/download/archive/4.8-stable/)

## Milestones and validation

1. Add runtime checks for method bindings and unauthenticated defaults, plus a
   repository contract for the 4.8 download and smoke run.
2. Implement the getters, update the example and document the new API and engine
   coverage.
3. The orchestrator validates the Apple build, Python contracts, and Godot smoke
   runs on 4.5.2, 4.7.2, and 4.8 before committing.

2026-12-13 implementation and contract checks are ready for orchestrator validation.
