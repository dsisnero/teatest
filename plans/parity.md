# Parity Plan — teatest

Curated feature roadmap for the Crystal port of Go
`github.com/charmbracelet/x/exp/teatest/v2`. Per-symbol state lives in
[plans/inventory/go_port_inventory.tsv](inventory/go_port_inventory.tsv); do not
duplicate it here.

## Where we are

- **Current focus:** none. `0.8.1` is the current patch release; tag `v0.8.1`
  points at the release commit and CI is green on it (`46196886900`). All six
  upstream tests are ported; the only open work is the periodic vendor-drift
  check.

- **Reset check (run first):**

  ```bash
  find .git -name '._*' -delete   # only if git reports a non-monotonic index
  git status --short              # empty
  make format && make lint        # pass
  make test                       # 17 examples, 0 failures
  make inventory                  # 31 items, backend chiasmus-tree-sitter
  ```

  If the inventory output says `PARITY_DISCOVERY_BACKEND=regex`, the Chiasmus
  toolchain is missing and the run is not validating the ledger (see the
  parity-tooling notes).

- **Dependency refresh (2026-11-28):** `shard.lock` now resolves `bubbletea`
  `2.1.2+2755d8d` locally; the goldens did not change and `make test` passes.

- **Next up** (ordered; start at the top):
  1. **`periodic` Re-check vendor drift.** Repeat the bump procedure whenever
     upstream `main` moves; the last bump was `0c8f306` (2026-11-28).

- **Status by area:**
  - Core functions (`teatest.go`): 9/9 ported.
  - `TestModel` + `SafeReadWriter` methods: 10/10 ported, plus the Crystal-only
    `output_snapshot`/`wait_for_output` helpers.
  - Types and options (`TestOption`, `WaitForOption`, `FinalOpt`, structs):
    8/8 ported.
  - Test parity (6 upstream tests): 6/6 stable; `send_spec` waits for the
    painted ping frames (see
    [Deterministic `send_spec`](#deterministic-send_spec-2026-11-28)).
  - Golden fixtures: query-free, environment-pinned captures, accepted against
    `bubbletea` `2.1.0` (`a1f8c46`) and unchanged under `2.1.2` (`2755d8d`
    locally, `33f4e3b` in CI); `make test` passes with the installed `2.1.2`.
  - Determinism: Go and Crystal captures are byte-identical across five
    environments (`env -i`, `TERM=dumb`, `TERM=xterm-256color`,
    `+TERM_PROGRAM=WezTerm`, `+TERM_PROGRAM=Apple_Terminal`); Go 215 bytes,
    Crystal 179 bytes, remaining differences are renderer-only.
  - Ledger: 31 symbols in the tree-sitter vocabulary, validated against Crystal
    discovery; three `alias` types (`FinalOpt`, `TestOption`, `WaitForOption`)
    keep file refs because the vocabulary has no `alias` kind.
  - Vendored upstream: `vendor/x` at `0c8f306` (`ansi/v0.12.0`; 2 commits past
    `8aab43e`, none under `exp/teatest`). `make parity-refresh` rewrote nothing
    (31 source declarations, 28 tests). Upstream `go test ./...` in `v2` has a
    known `TestAppSendToOtherProgram` flake (see the gotcha); every other test
    passes.
  - Version: `Teatest::VERSION` matches `shard.yml` (`0.8.1`); a spec fails on
    drift.
  - Snapshot review helpers (`show_snapshot`, `test_and_review!`, `review!`):
    Crystal-only extension on `dsisnero/golden` `0.3.1`; both review helpers
    return pending `*.golden.new` paths and `test_and_review!` raises on spec
    failure. The shard's interactive review TUI/CLI needs its `bubbles`
    development dependency, which teatest does not pull, so `review!` stays a
    non-interactive lister (see [Golden shard
    capabilities](#golden-shard-capabilities-031-2026-11-28)).
  - Dependency policy: **floating** (decision below). `shard.lock` stays
    gitignored; `bubbletea` pins `branch: main`, other shards resolve their
    newest release tag. Re-accept rendering fixtures in the bump commit.
  - Documentation: `README.md` carries the Bubble Tea usage guide;
    `CHANGELOG.md` has a categorized `[Unreleased]`; `docs/` covers testing,
    development, architecture, resuming, PR flow, and porting parity.

- **Scoping notes / gotchas:**
  - The source root is `vendor/x/exp/teatest/v2`, not the parent directory:
    `vendor/x/exp/teatest/*.go` still holds the v1 files with the same names.
  - The curated ledger uses the `tree-sitter` discovery vocabulary
    (`class`/`function`/`interface`/`method`/`struct`/`type`), so the gate
    defaults to `PARITY_PARSER=tree-sitter` and needs the Chiasmus toolchain.
    Confirm `PARITY_DISCOVERY_BACKEND=chiasmus-tree-sitter` in the output.
  - Crystal `module` declarations are discovered as `interface`
    (`src/teatest.cr::interface::Program`), and class methods carry their scope
    (`src/teatest.cr::method::TestModel.send`).
  - **Bump procedure** (vendor): `find .git -name '._*' -delete` if git reports
    a non-monotonic index, `git -C vendor/x checkout <sha>`,
    `make parity-refresh`, diff `exp/teatest` between the SHAs, run
    `cd vendor/x/exp/teatest/v2 && go test -count=1 -timeout 60s ./...`, then
    update the ledger `# baseline=` line and the revision references.
    `-count=1` matters: the Go test cache can serve a stale pass.
  - Upstream `TestAppSendToOtherProgram` is racy in Go too (same race as
    [lib_issues/bubbletea.5.md](../lib_issues/bubbletea.5.md)): it types `q`
    right after the pings, so the final ping can be dropped before the renderer
    paints it, and the test can hang past its own timeouts. At `0c8f306` it
    failed 7/10 full-suite runs and 6/10 send-only runs (2026-11-28); at
    `8aab43e` it passed only 2/5 bounded send-only runs, one failure hanging to
    a 20s test timeout. The `exp/teatest` sources are identical at both SHAs,
    so the flake predates the bump. Treat only failures outside that test as
    bump regressions; the Crystal `send_spec` avoids the race with
    `wait_for_output`.
  - **Bump procedure** (shards): `make update`, review any fixture diff, and
    record the new commit in this plan. A stale `~/.cache/shards` clone can
    serve older code; a previous `lib/bubbletea` came from the
    `codex/flush-initial-frame` branch and hid a divergence, so check
    `git hash-object lib/bubbletea/src/tea.cr` against `main` when a capture
    looks wrong.
  - `Teatest.new_test_model` pins the test program's environment
    (`TERM=xterm-256color`, `TERM_PROGRAM=Apple_Terminal`) so Bubble Tea never
    emits `ESC[?2026$p ESC[?2027$p`. The pinned Go upstream
    (`bubbletea v2.0.0-rc.1`) has no such query, and emitting it made the byte
    stream scheduling-dependent. Override via `with_program_options` when a test
    needs real environment values.
  - `bubbletea.cr`/`ultraviolet` emit modify-other-keys mode (`ESC[>4;2m`) and
    render diffs (`ESC[30C`) differently from the pinned Go renderer; that is
    the documented byte-stream divergence, not a bug.
  - `send_spec` waits on the capture (`wait_for_output`) for every painted ping
    before quitting; do not reintroduce a fixed sleep.
  - `.golden.new` (pending review) and `*.golden.meta` (golden metadata) are
    artifacts, not fixtures; never commit them.
  - `Golden.settings.dir` defaults to `testdata`, but every teatest assertion
    passes `spec/testdata` explicitly. `Golden.init`'s end-of-run reporter and
    the unreferenced-snapshot policy use `settings.dir`, so they see nothing
    for this repo unless `Golden.dir` is set or the dir is passed explicitly.
  - `Golden.init` (from `spec/spec_helper.cr`) installs an advisory
    `Spec.after_suite` reporter; it never changes the exit status and is
    silenced with `GOLDEN_REPORT_PENDING=0`. Never set
    `GOLDEN_UNREFERENCED=auto` here: `auto` resolves to `delete` outside CI and
    would remove fixtures; use `warn` or `Golden.unreferenced_snapshots`.

- **Last feature commit:** `6cb5f8e` (`feat(teatest): wait for captured output
  without consuming it`); docs tail `22596d3`; before that `1bf4e6c` (vendor
  bump), `cd2227f` (tree-sitter ledger), `c719250` (CI runtime), `2ba58d7`
  (determinism).

- **Gates:** `make format` pass; `make lint` pass; `make test` 17 examples,
  0 failures across repeated runs; `make inventory` pass (31 items, backend
  `chiasmus-tree-sitter`); kind-vocabulary scan no drops; clean-room CI
  simulation pass; parity preflight `PARITY_SKILL_VERIFIED=1`; upstream
  `go test ./...` in `v2` passes outside the known `TestAppSendToOtherProgram`
  flake; GitHub `CI` green on the `v0.8.1` release push (`46196886900`,
  2m51s); this plan follow-up is docs-only.

Keep this block accurate after every feature: the next session reads it first
(see [AGENTS.md](../AGENTS.md) → **How to resume**).

## Phase 1 — Core API surface

- [x] Port `Program`, `TestModelOptions`, `TestOption`, `WithInitialTermSize`
- [x] Port `WithProgramOptions` and the option-override ordering
- [x] Port `WaitFor`, `WaitingForContext`, `WaitForOption`,
      `WithCheckInterval`, `WithDuration`
- [x] Port `FinalOpts`, `FinalOpt`, `WithTimeoutFn`, `WithFinalTimeout`
- [x] Port `TestModel` methods (`Send`, `Type`, `Quit`, `Output`, `FinalModel`,
      `FinalOutput`, `WaitFinished`, `GetProgram`)
- [x] Port `safeReadWriter` as `Teatest::SafeReadWriter`
- [x] Provide the `Teatest::TB` shim for Go's `testing.TB`

## Phase 2 — Test parity

- [x] Port `TestApp` flow and assertions (`spec/app_spec.cr`)
- [x] Port `TestAppInteractive` (`spec/app_spec.cr`)
- [x] Port `TestAppSendToOtherProgram` (`spec/send_spec.cr`)
- [x] Port `TestWaitForErrorReader`, `TestWaitForTimeout`,
      `TestWaitFinishedWithTimeoutFn` (`spec/teatest_spec.cr`)
- [x] Make `TestApp` pass without pending snapshots
- [x] Make `TestAppSendToOtherProgram` pass without pending snapshots
      (currently a deterministic `wait_for_output` on the painted pings)

## Phase 3 — Snapshot workflow

- [x] Add `show_snapshot`, `test_and_review!`, `review!` wrappers
- [x] Return pending snapshot paths from `review!` and `test_and_review!`, keep
      printing for humans, and raise when the spec command fails
      (`spec/teatest_spec.cr` pending/empty/failing cases)
- [x] Accept the reviewed `TestApp` golden and the current send fixture
- [x] Keep `spec/testdata/` in sync with the accepted behavior
- [x] Remove the orphan `TestRequireEqualOutputUpdate.golden` (a 4-byte
      initial-commit leftover referenced by no spec or upstream test)

## Phase 4 — Parity ledger hygiene

- [x] Rebase the ledger on the v2 baseline and drop duplicate v1 rows
- [x] Forward parity scripts to the installed canonical skill
- [x] Migrate `crystal_refs` to symbol refs and validate them with
      `PORT_CRYSTAL_SOURCE=src` (Crystal `alias` types keep file refs until the
      tree-sitter vocabulary is adopted)
- [x] Review the tree-sitter migration candidate (assessment below)
- [x] Migrate the ledger to tree-sitter ids: 31 symbols, native Crystal symbol
      refs (`method::Class.name`, `module` → `interface`), `PARITY_PARSER`
      default switched, CI preflight resolves the toolchain

## Phase 5 — Dependency alignment

- [x] Make `spec/send_spec.cr` independent of the capability-query flush
      boundary: keep both programs alive 50ms past a renderer tick before
      quitting ([lib_issues/bubbletea.5.md](../lib_issues/bubbletea.5.md));
      superseded by the deterministic `wait_for_output` below
- [x] Pin the test-program environment so the capability query is never emitted
      and the byte stream no longer depends on the host terminal; refresh the
      goldens against the resolved `bubbletea` `v2.0.8` tag
- [x] Verify Go/Crystal determinism under five environments (each side
      byte-identical; remaining differences are renderer-only)
- [x] Remove the settle: `TestModel#wait_for_output` polls the captured buffer
      without consuming it, so the spec quits only after every ping is painted

## Continuous integration (2026-11-25)

`.github/workflows/ci.yml` runs `make format`, `make lint`, `make test`, and the
parity preflight plus `make inventory` on push/PR. It checks out submodules,
installs Crystal 1.22.3 (the compiler that accepted the fixtures), installs
floating shards, builds `ameba` from the locked dependency (the shard exposes a
`targets:` entry, not `executables:`), builds and caches the `tree-sitter`
v0.26 runtime (the Chiasmus Linux binary needs `libtree-sitter.so.0.26`, which
Ubuntu does not ship), caches `~/.cache/chiasmus`, clones
`dsisnero/crystal_forge` for `PARITY_SKILL_DIR`, and resolves the tree-sitter
toolchain with `verify_skill_install.sh . go tree-sitter`.

The workflow also runs weekly (`schedule`, Mondays 06:00 UTC) and on
`workflow_dispatch`. Scheduled runs replace `shards install` with
`shards update`, so floating shards resolve their current HEAD/tag and the same
gates fail before a PR discovers the drift. The schedule reuses the job above
instead of duplicating the parity setup.

A clean-room clone (no lock, empty `lib/`) reproduces the gates locally with the
same commands, and GitHub run `45568077827` (`df0483a`, 2m31s) passed all of
them. The workflow does not pin `TERM`: the test-program environment is pinned
inside `new_test_model`, so captures are environment-independent.

## Upstream bump — 8aab43e (2026-11-25)

`vendor/x` moved from `bb9a970` (`powernap/v0.1.6-34-gbb9a970`) to `8aab43e`
(`ansi/v0.11.10-1-g8aab43e`), the upstream `main` that the plan had tracked as
`8aab43e` since 2026-11-24.

- The bump carries 47 upstream commits and 97 changed files, but
  `git -C vendor/x diff --stat bb9a970 8aab43e -- exp/teatest` is empty: no
  teatest v2 source or test changes, so no port work and no
  `v<NN>_delta_triage.tsv` (the skill's `vendor_drift.py` is Rust-shaped and
  unnecessary for a zero-diff path).
- Upstream `go test ./...` in `vendor/x/exp/teatest/v2` passes.
- `make parity-refresh` regenerated the source/test manifests. They were still
  keyed to the regex vocabulary from before the ledger migration, so this is
  also the first tree-sitter refresh: the source manifest now lists the same 31
  declarations as the ledger, and the test manifest adds the test-file helpers
  (models, methods, types) that tree-sitter discovers.
- Ledger baseline comment, `divergence.md`, `docs/porting-parity.md`, and
  `CLAUDE.md` now carry the new revision.
- `git` reported `non-monotonic index .../._pack-*.idx` on the submodule pack
  until `find .git -name '._*' -delete` (the documented external-volume fix).

## Upstream bump — 0c8f306 (2026-11-28)

`vendor/x` moved from `8aab43e` (`ansi/v0.11.10-1-g8aab43e`) to `0c8f306`
(`ansi/v0.12.0`), the upstream `main` fetched on 2026-11-28.

- The bump carries 2 commits and 2 files, both new ANSI program-resume protocol
  work (`ansi/programresume.go`, `ansi/programresume_test.go`; 261 insertions).
  `git -C vendor/x diff --stat 8aab43e 0c8f306 -- exp/teatest` is empty: no
  teatest v2 source or test change, so no port work and no
  `v<NN>_delta_triage.tsv` (zero-diff path).
- `make parity-refresh` rewrote nothing: the source manifest still has 31
  declarations, the test manifest 28 tests, and `make inventory` passes.
- Ledger baseline comment, `divergence.md`, `docs/porting-parity.md`,
  `docs/pr-workflow.md`, and `CLAUDE.md` carry the new revision.
- `go test -count=1 -timeout 60s ./...` is flaky at both revisions:
  `TestAppSendToOtherProgram` failed 7/10 full-suite runs at `0c8f306` and 3/5
  bounded runs at `8aab43e` (one hanging to the timeout); see the gotcha. The
  earlier "pass" was served from the Go test cache. No other test failed.

## Deterministic `send_spec` (2026-11-28)

The spec used to sleep 50ms so both programs reached a renderer tick before
quitting. It now waits on the captured buffer instead:

- `TestModel#output_snapshot` returns the bytes written so far without
  consuming them (`SafeReadWriter#snapshot` copies under the lock).
- `TestModel#wait_for_output(condition, duration, check_interval)` polls that
  snapshot and raises `WaitForOutput: condition not met after <duration>` on
  timeout, mirroring `Teatest.wait_for`.
- `spec/send_spec.cr` waits until both captures contain every ping (`from m2`
  four times on m1, `from m1` twice on m2) and then quits. The accepted golden
  needed no change; it already captured the fully painted frames.
- The fixed sleep is gone, so the spec is timing-independent and faster.

## Golden shard capabilities (0.3.1, 2026-11-28)

`dsisnero/golden` `0.3.1` (the version `shard.lock` resolves) added several
snapshot-workflow features. The port uses only the assertion path, so this
records what is available and what stays deliberately unused.

Used as-is:

- `Golden.init` now installs an advisory end-of-run reporter
  (`Spec.after_suite`) that prints pending snapshots. It never changes the exit
  status; `GOLDEN_REPORT_PENDING=0` disables it. It uses `Golden.settings.dir`,
  which is not `spec/testdata` here (see the gotcha above).
- `.golden.meta` sidecars can carry `source_file`, `expression`, `description`,
  `info`, and `input_file`, and `Golden.require_equal` accepts the same
  keywords. `Teatest.require_equal_output` still passes only the test name to
  match Go, so the generated sidecars stay minimal (`name`, `created_at`,
  `line`); they are gitignored anyway.
- Unreferenced detection (`Golden.unreferenced_snapshots`, `Golden.status`,
  `Golden.handle_unreferenced_snapshots!`, `GOLDEN_UNREFERENCED`) replaces
  ad-hoc orphan hunting. The policy defaults to `ignore`, so nothing is deleted
  implicitly; `warn` is the safe audit mode for this repo. It identified and
  retired the orphan `TestRequireEqualOutputUpdate.golden` on 2026-11-28.
- Settings are bound per fiber (insta's thread-local equivalent), so a
  `Golden.with_settings` block only affects assertions made in that fiber and
  does not leak into the program fibers a test model spawns.
- `GOLDEN_DIFF_TOOL`/`INSTA_DIFF_TOOL` can render mismatches with `delta` or
  `difftastic`; the `similar` unified diff remains the default and fallback.

Deliberately unused:

- `strip_ansi_escape_codes` and `sort_maps` normalize output. Teatest asserts
  exact renderer bytes, so enabling them would hide the Go/Crystal divergence
  the fixtures exist to catch.
- Inline snapshots, `allow_duplicates`, `snapshot_suffix`, and
  `prepend_module_to_snapshot` target source-level assertion macros, not a
  runtime test helper.
- `GOLDEN_PENDING_DIR` can keep pending files out of `spec/testdata`; the
  `.gitignore` already covers them and the review helpers report them next to
  their fixtures, so the extra mapping is not worth the indirection.
- The interactive `golden review` TUI and the `golden` CLI live in
  `lib/golden/src/golden/review.cr` and `golden_cli.cr`, which require the
  shard's `bubbles` development dependency. `require "golden"` does not load
  them, so `Teatest.review!` remains a path lister. Adopting the TUI means
  adding `bubbles` as a development dependency and delegating to
  `Golden.review!`.

## Documentation refresh (2026-11-28)

- `README.md` now documents the Bubble Tea workflow end to end: a `Counter`
  model, `spec/spec_helper.cr` with `Golden.init`, a complete spec using
  `wait_for_output`/`type`/`wait_finished`/`final_output`/`final_model`, a wait
  strategy table, options and API tables, and the golden workflow. The example
  was compiled and run against a generated fixture before being written down.
- The example waits for a newly added `press N` line on purpose: Bubble Tea
  repaints by diffing, so a one-character change never appears as a fresh
  `count: 1` substring in the capture.
- `CHANGELOG.md` `[Unreleased]` is categorized (Added/Changed/Fixed/Removed/
  Documentation) and covers everything since `0.2.0`, including the golden 0.3.1
  integration, the scheduled CI run, the vendor bumps, and the orphan removal.
  `shard.yml` jumped `0.1.0` → `0.8.0` at `af2948c`; there are no `0.3`–`0.7`
  releases, and the changelog now has an `0.8.0` section plus the categorized
  `[Unreleased]`.
- `docs/testing.md` uses `GOLDEN_UPDATE=1` (not `crystal spec --update`), shows
  the `Golden.init` requirement, prefers non-consuming waits, and documents the
  golden audit commands. `docs/development.md` fixes the upstream test command
  and the CI table (weekly schedule). `docs/architecture.md` reflects the
  current tree and API, and `docs/resuming.md` uses `git status -sb` and the
  current example count.

## Release 0.8.1 (2026-11-28)

- Patch release: `shard.yml` and `Teatest::VERSION` moved from `0.8.0` to
  `0.8.1`; tag `v0.8.1` points at the release commit. `CHANGELOG.md` moves the
  categorized `[Unreleased]` entries under `[0.8.1]` and keeps an empty
  `[Unreleased]` for the next change.
- The release ships the work since `v0.8.0`: non-consuming waits, snapshot
  review returns, deterministic fixtures, the golden 0.3.1 integration, the
  vendor bumps to `8aab43e`/`0c8f306`, the weekly drift workflow, the orphan
  fixture removal, and the README/docs refresh.
- The version spec reads `shard.yml`; both version files must move together or
  `make test` fails.
- CI run `46196886900` passed format, lint, test, and parity on the release
  commit (2m51s).

## Dependency policy decision (2026-11-24)

`/shard.lock` stays gitignored: **dependencies remain floating**.

- Rationale: the port tracks unreleased Crystal shards (`bubbletea.cr`,
  `golden`, `ultraviolet`), so floating pulls fixes without ceremony; rendering
  fixture churn after `make update` is expected and is re-accepted in the bump
  commit (as with `golden` 0.2.0 → 0.3.1).
- Consequences: `make install`/`make update` can change the byte stream, so
  never commit a fixture diff without naming the dependency change; CI has no
  lock to restore and reinstalls from scratch.
- Resolution behavior (verified 2026-11-25): `bubbletea` pins `branch: main`, so
  a lock-free install takes branch HEAD (`a1f8c46`, reported as
  `2.1.0+git.commit…`); unversioned shards such as `golden` still resolve their
  newest release tag. `make update` moves `bubbletea` to the current `main`, so
  run it before accepting rendering changes. A stale `~/.cache/shards` clone can
  serve an older commit or another branch; inspect
  `git hash-object lib/<shard>/src/...` against `main` before trusting a capture.
- Revisit if: two machines disagree on a fixture, or an upstream regression
  cannot be attributed without a bisectable lock. (The 2026-11-25 fixture drift
  had this trigger fire, but the cause was a branch-local `lib/` install and a
  stale cache rather than floating versions.)

## Tree-sitter ledger migration (assessed 2026-11-24, completed 2026-11-25)

Assessed a native candidate for `vendor/x/exp/teatest/v2` with
`PORT_PARSER=tree-sitter` (backend `chiasmus-tree-sitter`, toolchain v0.3.4):

- 31 declarations vs 27 in the regex ledger.
- Every id changes kind: `func` → `function`, `struct` → `class`,
  `type::Program` → `interface::Program`.
- Adds four internal declarations the regex extractor skips: `safe`,
  `doWaitFor`, `safeReadWriter`, `waitDone`.

Completed migration (one reviewed change):

- All ids re-based on the tree-sitter vocabulary; `safe` is recorded as
  `intentional_divergence` (the Crystal port constructs `SafeReadWriter`
  directly), and the four internals are tracked with their private Crystal
  counterparts (`Teatest.do_wait_for`, `TestModel.wait_done`).
- `crystal_refs` now use native scoped symbols
  (`src/teatest.cr::method::TestModel.send`); Crystal `module` declarations are
  discovered as `interface`, so `Teatest::Program` is
  `src/teatest.cr::interface::Program`.
- The three `alias` types still use file refs: the vocabulary has no `alias`
  kind, which the original assessment assumed would be solved by the migration.
- `PARITY_PARSER` defaults to `tree-sitter`; CI caches `~/.cache/chiasmus`,
  runs the tree-sitter preflight, and `make inventory` fails loudly instead of
  falling back to regex because the mode is explicit.
- `make inventory`: 31 items tracked, backend `chiasmus-tree-sitter`.

## Intentional divergences

- Snapshot review helpers (`show_snapshot`, `test_and_review!`, `review!`):
  Go relies on `testing.TB` failure hooks; the Crystal port layers these on
  `dsisnero/golden`, which exposes pending-snapshot review instead. The review
  helpers return pending `*.golden.new` paths, and `test_and_review!` raises on
  spec failure instead of returning an error sentinel.
- `Teatest.test_and_review!`/`Teatest.review!` deliberately differ from
  `Golden.test_and_review!`/`Golden.review!`: the shard versions launch the
  review TUI and return action tuples, while the port runs the command and
  returns pending paths so specs and automation need no TUI.
- `Teatest.new_test_model` does not take a `testing.TB` equivalent: Crystal
  `Spec` failures are global, so errors are raised as exceptions.
- `TestModel#send` accepts non-`Tea::Msg` values through `Tea.wrap`, mirroring
  Go's `interface{}` message type.
- Golden bytes follow Crystal Bubble Tea/ultraviolet output ordering rather
  than the Go byte stream (see [divergence.md](../divergence.md)).
- `Teatest.new_test_model` pins the test program's environment
  (`TERM=xterm-256color`, `TERM_PROGRAM=Apple_Terminal`) so Bubble Tea's
  terminal heuristic never emits the synchronized-output query. The pinned Go
  upstream (`bubbletea v2.0.0-rc.1`) has no such query, and emitting it made the
  byte stream depend on renderer scheduling. Override with
  `with_program_options` when a test needs real environment values.
- `spec/send_spec.cr` waits for every painted ping via
  `TestModel#wait_for_output` instead of sleeping, so the capture is
  deterministic without a fixed interval
  ([lib_issues/bubbletea.5.md](../lib_issues/bubbletea.5.md)).
