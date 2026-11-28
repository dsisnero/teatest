# Testing

## Running Tests

```bash
# Run all tests
make test
# or
crystal spec

# Run specific test file
crystal spec spec/teatest_spec.cr

# Run with update flag (regenerate golden files)
crystal spec --update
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

1. **Golden file tests**: Use `Teatest.require_equal_output` for output comparison
2. **Async tests**: Use `Teatest.wait_for` for waiting on specific output
3. **Test models**: Create simple Bubble Tea models in spec files or use fixtures

Example test pattern:
```crystal
describe "Teatest" do
  it "compares output with golden file" do
    tm = Teatest.new_test_model(TestApp.new)
    Teatest.wait_for(tm.output, ->(b : Bytes) { String.new(b).includes?("expected") })
    tm.quit

    output = IO::Memory.new
    IO.copy(tm.final_output, output)
    Teatest.require_equal_output("TestApp", output.to_slice)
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
accept or reject them programmatically instead of parsing log output.

## Updating Golden Files

Set `GOLDEN_UPDATE=1` to regenerate golden files:
```bash
GOLDEN_UPDATE=1 crystal spec
```

On a mismatch the golden library writes a pending `*.golden.new` file next to
the fixture and fails the example. Pending files are review artifacts: they are
gitignored and must be accepted or rejected (see the snapshot workflow in
[resuming.md](resuming.md)) rather than committed. Use `Golden.accept_all!` or
`Golden.reject_all!` to manage pending snapshots.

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