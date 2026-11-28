---
upstream_repo: "https://github.com/charmbracelet/x"
pinned_revision: "0c8f306be07e121e5d95968dadc8c36fbe62ee9b"
import_mode: "submodule"
upstream_submodule_path: "vendor/x/exp/teatest/v2"
---

# Porting Parity

## Upstream Source of Truth

- Repository: `https://github.com/charmbracelet/x`
- Pinned revision: `0c8f306` (see `git submodule status vendor/x`)
- Import mode: `submodule` (`.gitmodules` → `vendor/x`)
- Upstream path: `vendor/x/exp/teatest/v2`
- Module: `github.com/charmbracelet/x/exp/teatest/v2`

The parent directory `vendor/x/exp/teatest/` still contains the v1 files. They
are **not** the source of truth; only `v2/` is.

## Parity Scope

| Upstream Module/Path | Crystal Target | Status | Notes |
|----------------------|----------------|--------|-------|
| `v2/teatest.go` | `src/teatest.cr` | Ported | Core API + golden wrappers |
| `v2/teatest_test.go` | `spec/teatest_spec.cr` | Ported | WaitFor and timeout specs |
| `v2/app_test.go` | `spec/app_spec.cr` | Ported | Golden accepted (`TestApp.golden`) |
| `v2/send_test.go` | `spec/send_spec.cr` | Ported | Golden accepted (`TestAppSendToOtherProgram.golden`) |
| `v2/testdata/` | `spec/testdata/` | Regenerated | Query-free, environment-pinned captures in Crystal ordering |

Per-feature status and the current focus live in
[plans/parity.md](../plans/parity.md). Per-symbol status lives in
[plans/inventory/go_port_inventory.tsv](../plans/inventory/go_port_inventory.tsv).

## Behavior Checklist

- [x] Public API surface mapped
- [x] Constants and types ported
- [x] Error semantics matched
- [x] Edge cases mirrored
- [x] Fixtures/goldens verified (accepted, query-free, environment-pinned)

## Test Parity

| Upstream Test/Fixture | Crystal Spec | Status | Notes |
|------------------------|--------------|--------|-------|
| `TestApp` | `spec/app_spec.cr` | Ported | Golden accepted (Crystal rendering) |
| `TestAppInteractive` | `spec/app_spec.cr` | Ported | Output inspection, no golden |
| `TestAppSendToOtherProgram` | `spec/send_spec.cr` | Ported | Golden accepted; waits for painted pings via `wait_for_output` |
| `TestWaitForErrorReader` | `spec/teatest_spec.cr` | Ported | Error message parity |
| `TestWaitForTimeout` | `spec/teatest_spec.cr` | Ported | Timeout message parity |
| `TestWaitFinishedWithTimeoutFn` | `spec/teatest_spec.cr` | Ported | `Teatest::TB` shim |

`Teatest.require_equal_output` is not a standalone upstream test: Go calls
`teatest.RequireEqualOutput` from inside `TestApp` and
`TestAppSendToOtherProgram`, and both Crystal specs do the same.

## Known Deviations

See [divergence.md](../divergence.md) for the full audit. Summary:

- Crystal Bubble Tea can emit terminal capability queries (`ESC[?2026$p`,
  `ESC[?2027$p`); `Teatest.new_test_model` pins the test program's environment
  so captures stay query-free, matching the pinned Go upstream. Remaining byte
  differences are renderer behavior (`ESC[>4;2m`, cursor-forward tail updates).
- Go `testing.TB` is replaced by the `Teatest::TB` shim and raised exceptions.
- Crystal-only snapshot review helpers (`show_snapshot`, `test_and_review!`,
  `review!`) sit on top of `dsisnero/golden`; the review helpers return pending
  `*.golden.new` paths and `test_and_review!` raises when the specs fail.

## Verification Commands

```bash
# Verify upstream Go tests (v2 is a separate module). -count=1 avoids a stale
# cached pass; TestAppSendToOtherProgram is flaky upstream and can hang (see
# the parity plan's gotcha), so rerun it before treating a failure as a
# regression.
cd vendor/x/exp/teatest/v2 && go test -count=1 -timeout 60s ./...

# Crystal quality gates
make format
make lint
make test

# Parity ledger drift check (forwards to the installed parity skill)
make inventory
```

The ledger uses the `tree-sitter` discovery vocabulary
(`PARITY_PARSER ?= tree-sitter` in the `Makefile`). `make inventory` prints
`PARITY_DISCOVERY_BACKEND=chiasmus-tree-sitter` when the Chiasmus toolchain is
available; a `regex` backend means the run is not validating the ledger as
written. See [plans/parity.md](../plans/parity.md) for the migration record.
