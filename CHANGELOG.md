# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [0.8.1] - 2026-11-28

### Added

- `TestModel#wait_for_output` and `TestModel#output_snapshot` let specs wait for
  captured output without consuming the stream; `spec/send_spec.cr` uses them
  instead of a fixed 50ms sleep.
- `Teatest.review!` now returns the pending `*.golden.new` paths (still printed
  for humans) and accepts an optional `io`.
- `Teatest.test_and_review!` now returns the pending snapshot paths and raises
  when the spec command fails, instead of returning an `{"error", message}`
  sentinel tuple.
- Weekly scheduled dependency-drift run in `.github/workflows/ci.yml` (Mondays
  06:00 UTC). Scheduled runs use `shards update` before the gates; push, PR, and
  manual runs keep `shards install`.
- A README usage guide for testing Bubble Tea models, with a complete model and
  spec, the `Golden.init` spec helper, wait strategies, options, and the golden
  workflow.

### Changed

- `Teatest.new_test_model` pins the test program's environment
  (`TERM=xterm-256color`, `TERM_PROGRAM=Apple_Terminal`) so Bubble Tea does not
  emit synchronized-output capability queries; golden captures no longer depend
  on the host terminal. Override with `Teatest.with_program_options`.
- `shard.yml` tracks `bubbletea` from `main` explicitly (it previously resolved
  the newest release tag, `v2.0.8`); the refreshed fixtures reflect `main` and no
  longer contain `ESC[?2026$p ESC[?2027$p`.
- Pending review artifacts (`*.golden.new`) and golden metadata
  (`*.golden.meta`) stay gitignored.
- The `golden` dependency moved to 0.3.1: `.golden.meta` sidecars can carry
  source and expression metadata, settings are bound per fiber, and an
  unreferenced-snapshot audit is available. The interactive review TUI remains
  in `golden` because it needs that shard's `bubbles` dependency.
- Vendored upstream `charmbracelet/x` moved from `8aab43e` to `0c8f306`
  (`ansi/v0.12.0`). `exp/teatest` is unchanged; upstream added only the ANSI
  program-resume protocol.

### Fixed

- `Teatest::VERSION` reports the released version, and a spec fails when it
  drifts from `shard.yml`.

### Removed

- The orphan `spec/testdata/TestRequireEqualOutputUpdate.golden`, which no spec
  or upstream test referenced.

### Documentation

- Corrected the golden update command (`GOLDEN_UPDATE=1`), the non-consuming wait
  guidance in `docs/testing.md`, the upstream test command in
  `docs/development.md`, and the example count in `docs/resuming.md`.

## [0.8.0] - 2026-03-06

- Version bump and tag for the Go v2 parity alignment and vendored-upstream
  refresh. There are no 0.3–0.7 releases; this file recorded 0.1.0 and 0.2.0
  separately.

## [0.2.0] - 2026-07-27

- Added `show_snapshot` to read golden snapshot files
- Added `test_and_review!` to run specs then review pending snapshots
- Added `review!` to list pending golden snapshots

## [0.1.0] - 2026-02-10

- Initial Crystal port of `x/exp/teatest/v2`.
- Added `TestModel`, `WaitFor`, and golden output helpers.
- Ported specs and golden testdata.
