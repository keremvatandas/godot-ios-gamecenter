# Status: Player identifiers and Godot 4.8

Branch: `feat/player-ids-godot-4-8`
Issue: [#1](https://github.com/keremvatandas/godot-ios-gamecenter/issues/1)

## Implementation

- Implemented by Codex CLI (`gpt-6.2-sol`, high reasoning) and refined after independent reviews from Astra (`gpt-6.3-astra-high`) and Gemini Neon (`gemini-4-neon-high`).
- Added `game_player_id() -> String`, `team_player_id() -> String`, and `scoped_ids_are_persistent() -> bool` on `GameCenterKit` with unauthenticated guards (`""`, `""`, `false`).
- Unified nil-safe UTF-8 conversion via `gck_from_ns` / `gck_error_text` across `player_display_name()`, scoped player IDs, and GameKit error signals (including iOS panel failure errors).
- Updated `tools/download_godot_macos.sh` to select architecture-specific macOS archives (`Godot_v4.8-stable_macos.<arch>.zip`) for Godot 4.8+ while preserving `macos.universal.zip` for Godot 4.5–4.7.
- Added Godot 4.8-stable smoke coverage to `.github/workflows/build.yml` and repository contract tests.
- Updated `README.md`, `example/addons/gamecenter/README.md`, `CHANGELOG.md`, `example/main.gd`, and `example/tests/runtime_contract.gd`.

## Reviews addressed

- **Astra (blocking):** Fixed `tools/download_godot_macos.sh` for Godot 4.8 macOS arch-specific release assets (`macos.arm64.zip` / `macos.x86_64.zip`); added unit test coverage.
- **Astra (non-blocking):** Clarified add-on binary minimums vs Godot 4.8 engine OS minimums in docs; avoided printing raw persistent IDs in `example/main.gd`.
- **Gemini Neon (non-blocking):** Grouped `GITHUB_OUTPUT` redirects in `.github/workflows/build.yml` so `actionlint` (`SC2129`) passes; moved `gck_from_ns`/`gck_error_text` above `#if TARGET_OS_IOS` and wired `gck_emit_panel_failed` to UTF-8 `String`; removed `== YES` on `BOOL` return in `scoped_ids_are_persistent()`; added authenticated type checks in `example/tests/runtime_contract.gd` and `### Fixed` note in `CHANGELOG.md`.

## Validation (2026-12-13)

- PASS: `tools/run_cpp_tests.sh`
- PASS: `tools/build_xcframework.sh` (iOS arm64, iOS universal simulator, macOS debug/release universal)
- PASS: `python3 -m unittest discover -s tests -p 'test_*.py' -v` (11/11 tests)
- PASS: `tools/package_addon.sh` (`validate_release.py` passed for 1.0.1 contract)
- PASS: `tools/run_godot_smoke.sh /Applications/Godot-4.7.2.app/Contents/MacOS/Godot` (Godot 4.7.2-stable)
- PASS: `tools/run_godot_smoke.sh /Applications/Godot.app/Contents/MacOS/Godot` (Godot 4.8-stable)
- PASS: `actionlint .github/workflows/build.yml`
- PASS: `git diff --check`
- SKIPPED (local environment): `tools/run_ios_callback_test.sh` (no iOS Simulator runtime installed locally; covered by CI), Godot 4.5.2 local smoke (not installed locally; covered by CI), authenticated physical-device sandbox check for non-empty `game_player_id()` / `team_player_id()`.
