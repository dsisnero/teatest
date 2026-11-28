# Architecture

Crystal port of the Go `x/exp/teatest/v2` library for testing Bubble Tea
programs. This library provides test helpers for Bubble Tea applications with
golden file comparison support.

## Project Structure

```text
teatest/
├── src/teatest.cr              # Main library implementation
├── spec/                       # Crystal specs
│   ├── spec_helper.cr          # Requires teatest and calls Golden.init
│   ├── teatest_spec.cr        # Core + timeout + golden wrapper specs
│   ├── app_spec.cr            # App testing specs
│   ├── send_spec.cr           # Send functionality specs
│   └── testdata/              # Golden test files
├── docs/                      # Contributor and usage documentation
├── plans/
│   ├── parity.md              # Curated roadmap + "Where we are"
│   └── inventory/             # Ledger and generated parity manifests
├── scripts/                   # Forwarding wrappers to the parity skill
├── .github/workflows/ci.yml   # Gates on push/PR, plus a weekly drift run
├── vendor/x/exp/teatest/v2/   # Upstream Go source of truth (submodule)
│   ├── teatest.go             # Go implementation
│   ├── teatest_test.go        # Go tests
│   └── testdata/              # Go golden files
└── lib/                       # Crystal dependencies (shards)
```

## Data Flow

1. **Test Setup**: `Teatest.new_test_model` creates a test model wrapper
2. **Program Execution**: Bubble Tea program runs in test mode with mocked I/O
3. **Output Capture**: Program output is captured to a buffer
4. **Assertion**: `Teatest.wait_for`, `TestModel#wait_for_output`, or
   `Teatest.require_equal_output` validates output
5. **Inspection**: `final_output` reads the full capture; `final_model` returns
   the model produced by `program.run`
6. **Cleanup**: `tm.quit` stops the test program

## Package/Module Responsibilities

- **`Teatest`**: Main test framework module
  - `TestModel`: Wrapper for Bubble Tea models under test
  - `SafeReadWriter`: Lock-protected capture with a non-consuming `snapshot`
  - `TestModel#wait_for_output`: Poll captured output without draining it
  - `TestModel#output_snapshot`: Bytes captured so far, without consuming them
  - `Program`: Test program interface
  - `require_equal_output`: Golden file comparison
  - `show_snapshot`: Read golden snapshot content
  - `test_and_review!`: Run specs then return pending snapshots
  - `review!`: Return and print pending golden snapshots

- **`Bubbletea`**: Bubble Tea framework (external dependency via `bubbletea.cr`)
  - Provides the Model/Update/View pattern for terminal applications

- **`Golden`**: Golden file testing (external dependency, 0.3.1)
  - File comparison with diff output and pending-snapshot review
  - Update mode (`GOLDEN_UPDATE=1`) and unreferenced-snapshot auditing
  - `Golden.init` installs the reporter and reads the update settings

## Working on the port

Current state and the next feature live in [plans/parity.md](../plans/parity.md).
Start every session with [docs/resuming.md](resuming.md); the parity ledger in
`plans/inventory/` tracks per-symbol status against the pinned
`vendor/x/exp/teatest/v2` tree.

<!-- TODO: Add diagrams if helpful -->
