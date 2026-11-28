# Testing

## Running Tests

```bash
# Run all tests
make test
# or
crystal spec

# Run specific test file
crystal spec spec/teatest_spec.cr

# Regenerate golden files (requires Golden.init in the spec helper)
GOLDEN_UPDATE=1 crystal spec
```

## Test Conventions

- **Test files**: Located in `spec/` directory, named `*_spec.cr`
- **Golden files**: Located in `spec/testdata/` with `.golden` extension
- **Test structure**: Use `Spec` framework with `describe`/`it` blocks
- **Porting tests**: Translate Go tests from `vendor/x/exp/teatest/v2/*_test.go`
- **Environment**: `Teatest.new_test_model` pins the test program's environment
  (`TERM=xterm-256color`, `TERM_PROGRAM=Apple_Terminal`) so Bubble Tea never
  emits its synchronized-output query; captures are therefore identical on any
  host terminal and under `env -i`. Tests that need the real environment can
  override it with `Teatest.with_program_options`.

## Writing Tests

Every spec file starts from a helper that calls `Golden.init`; without it,
`GOLDEN_UPDATE=1` and the pending-snapshot reporter are inert:

```crystal
# spec/spec_helper.cr
require "spec"
require "teatest"

Golden.init
```

1. **Golden file tests**: Use `Teatest.require_equal_output` for output comparison
2. **Async tests**: Prefer `tm.wait_for_output` when you also need the final
   capture; use `Teatest.wait_for` when consuming the stream is fine
3. **Test models**: Create simple Bubble Tea models in spec files or use fixtures

Example test pattern:

```crystal
require "./spec_helper"

describe "Teatest" do
  it "compares output with golden file" do
    tm = Teatest.new_test_model(TestApp.new)
    begin
      tm.wait_for_output(->(b : Bytes) { String.new(b).includes?("expected") })
      tm.quit

      output = IO::Memory.new
      IO.copy(tm.final_output, output)
      Teatest.require_equal_output("TestApp", output.to_slice)
    ensure
      tm.quit
    end
  end
end
```

## Snapshot Management

```crystal
# Show a golden snapshot
Teatest.show_snapshot("spec/testdata/TestApp.golden")

# Run tests then review pending snapshots (raises if the specs fail)
pending = Teatest.test_and_review!("crystal spec")

# List pending snapshots (returns the paths and prints them to STDERR)
pending = Teatest.review!
```

### Available Methods

| Method | Description |
|--------|-------------|
| `show_snapshot(path)` | Read and return a golden file's content |
| `test_and_review!(spec_cmd, snapshot_dir)` | Run specs, then return pending snapshot paths; raises when the specs fail |
| `review!(dir, io = STDERR)` | Return pending golden snapshot paths and print them to `io` |

Both review helpers return the pending `*.golden.new` paths so callers can
accept or reject them programmatically instead of parsing log output. They rely
on `Golden.init` in the spec helper. The interactive `golden review` TUI and
CLI belong to the `golden` shard (its CLI needs that shard's `bubbles`
development dependency), so teatest's helpers stay non-interactive.

## Updating Golden Files

Set `GOLDEN_UPDATE=1` to regenerate golden files:

```bash
GOLDEN_UPDATE=1 crystal spec
```

`Golden.init` must run (the spec helper does this); the shard reads the variable
when it initializes. On a mismatch the golden library writes a pending
`*.golden.new` file next to the fixture and fails the example. Pending files are
review artifacts: they are gitignored and must be accepted or rejected (see the
snapshot workflow in [resuming.md](resuming.md)) rather than committed. Use
`Golden.accept_all!`, `Golden.reject_all!`, or `Teatest.review!` to manage them.

To audit fixtures instead of accepting blindly:

```crystal
Golden.status("spec/testdata")              # snapshots, pending, metadata, orphans
Golden.unreferenced_snapshots("spec/testdata")
```

Pass `spec/testdata` explicitly: `Golden.settings.dir` defaults to `testdata`,
while teatest assertions use `spec/testdata`. Never enable
`GOLDEN_UNREFERENCED=auto` here — `auto` deletes unreferenced fixtures outside
CI. Use `warn` when you want the exit hook to report them.

## Waiting Without Consuming Output

`Teatest.wait_for(io, condition)` reads through the stream, so the bytes it
consumes are gone for a later `final_output`. When a spec needs to wait and then
compare the whole capture, poll the model instead:

```crystal
tm.wait_for_output(->(b : Bytes) { String.new(b).includes?("done") }, 2.seconds)
tm.output_snapshot # Bytes captured so far, without consuming them
```

`wait_for_output` raises with `WaitForOutput: condition not met after <duration>`
on timeout, mirroring `wait_for`. Both are Crystal-only extensions (Go only
exposes the reader), and `spec/send_spec.cr` uses them instead of sleeping a
fixed interval before quitting.

## Parity Checks

`make inventory` validates the parity ledger against the pinned vendor tree.
The gate forwards to the installed cross-language parity skill; see
[porting-parity.md](porting-parity.md).

## Coverage

- **Coverage command**: not configured. Crystal can emit per-file coverage data
  with `crystal spec --coverage`, but this repo has no summarizer wired up, and
  the golden specs exercise the renderer through byte comparisons rather than
  per-line coverage.
- **Golden file verification**: all golden files must match upstream Go behavior
  (modulo the documented renderer divergence)

<!-- TODO: Add coverage configuration when available -->
