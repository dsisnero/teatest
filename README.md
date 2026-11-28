<p align="center">
  <strong>teatest</strong><br>
  Test helpers for Bubble Tea programs in Crystal, including golden files
</p>

<p align="center">
  <a href="https://github.com/dsisnero/teatest/actions/workflows/ci.yml"><img src="https://github.com/dsisnero/teatest/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

<p align="center">
  <a href="docs/resuming.md">Resuming</a> &middot;
  <a href="docs/architecture.md">Architecture</a> &middot;
  <a href="docs/development.md">Development</a> &middot;
  <a href="docs/coding-guidelines.md">Guidelines</a> &middot;
  <a href="docs/testing.md">Testing</a> &middot;
  <a href="docs/pr-workflow.md">PR Workflow</a> &middot;
  <a href="docs/porting-parity.md">Porting Parity</a>
</p>

---

`teatest` is a Crystal port of Go's
[`x/exp/teatest/v2`](https://github.com/charmbracelet/x/tree/main/exp/teatest/v2).
It runs a Bubble Tea model inside a spec with captured input and output, so you
can type keys, send messages, wait for rendered frames, and assert on the final
model or output without a real terminal.

The port tracks upstream behavior; current state lives in
[plans/parity.md](plans/parity.md).

## Installation

Add `teatest` to your `shard.yml`:

```yaml
dependencies:
  teatest:
    github: dsisnero/teatest
```

Then run `shards install`.

`teatest` depends on
[`bubbletea.cr`](https://github.com/dsisnero/bubbletea.cr) and its `shard.yml`
pulls it in. If your app already declares `bubbletea`, keep that entry and let
`shards` resolve the shared dependency. Requires Crystal `>= 1.19.1`.

## Using with Bubble Tea

A Bubble Tea program is a model with `init`, `update`, and `view` methods (the
[`Bubbletea::Model`](https://github.com/dsisnero/bubbletea.cr) module). The model
below counts `+` key presses and quits on `q`.

### The model

```crystal
struct Counter
  include Bubbletea::Model

  getter count : Int32

  def initialize(@count : Int32 = 0)
  end

  def init : Bubbletea::Cmd?
    nil
  end

  def update(msg : Tea::Msg)
    case msg
    when Tea::Key
      case msg.string
      when "+"
        @count += 1
      when "q"
        return {self, Tea.quit}
      end
    end
    {self, nil}
  end

  def view : Bubbletea::View
    lines = ["count: #{@count}"]
    @count.times { |i| lines << "press #{i + 1}" }
    Bubbletea::View.new(lines.join("\n") + "\n")
  end
end
```

### The spec helper

`Golden.init` wires `GOLDEN_UPDATE=1`, pending-snapshot reporting, and the
unreferenced-snapshot policy into the spec process:

```crystal
# spec/spec_helper.cr
require "spec"
require "teatest"

Golden.init
```

### The spec

```crystal
require "./spec_helper"

describe Counter do
  it "counts keystrokes and quits" do
    tm = Teatest.new_test_model(Counter.new, [
      Teatest.with_initial_term_size(40, 10),
    ])

    begin
      # Wait for the first painted frame.
      tm.wait_for_output(->(b : Bytes) { String.new(b).includes?("count: 0") })

      tm.type("+")
      tm.wait_for_output(->(b : Bytes) { String.new(b).includes?("press 1") })

      tm.type("q")
      tm.wait_finished([Teatest.with_final_timeout(1.second)])

      output = IO::Memory.new
      IO.copy(tm.final_output, output)
      Teatest.require_equal_output("Counter/counts_keystrokes", output.to_slice)

      tm.final_model.as(Counter).count.should eq 1
    ensure
      tm.quit
    end
  end
end
```

What happens:

1. `Teatest.new_test_model` starts the program with mocked input/output, an
   initial `80x24` window (overridden here), and signals disabled. The model is
   the one you pass in.
2. `tm.type` sends one key message per character; `tm.send` delivers any
   message, wrapping non-`Tea::Msg` values the way Go's `interface{}` does.
3. `tm.wait_for_output` polls the captured output **without consuming it**, so
   the same bytes are still available to `final_output`.
4. `tm.type("q")` makes the model return `Tea.quit`; `wait_finished` waits for
   the program to stop (with a timeout in this example).
5. `final_output` returns the full capture; `final_model` returns the model
   returned by the program.
6. `Teatest.require_equal_output` compares the capture with
   `spec/testdata/Counter/counts_keystrokes.golden`.
7. The `ensure` block always stops the program, even when an assertion fails.

Bubble Tea repaints by diffing: when only one character changes, the capture
contains cursor movement plus the changed character, not a fresh `count: 1`
substring. That is why the example waits for the new `press 1` line instead.
Wait for text the renderer emits in full, or assert on `final_model`.

The first run fails because the golden file does not exist yet. Create it with:

```bash
GOLDEN_UPDATE=1 crystal spec
```

Review the new `spec/testdata/Counter/counts_keystrokes.golden`, then commit it
(or your own fixture). See [Golden files](#golden-files) for the review flow.

### Choosing what to assert

| Goal | Use |
|------|-----|
| Wait for a frame, then compare the whole capture | `tm.wait_for_output(condition)` |
| Wait for a frame and consume the stream as you go | `Teatest.wait_for(tm.output, condition)` |
| Inspect the capture so far without consuming it | `tm.output_snapshot` |
| Check the model after the program exits | `tm.final_model` |
| Check the complete rendered output | `tm.final_output` |
| Compare with a reviewed fixture | `Teatest.require_equal_output` |

`wait_for` is the Go-compatible streaming helper: it reads through the output,
so bytes it consumes are gone for a later `final_output`. Prefer
`wait_for_output` when you also need the final capture.

### Sending messages between programs

`Teatest::Program` is the small interface a test model exposes (`send`), which
makes it easy to connect two models in one spec:

```crystal
struct Peer
  include Bubbletea::Model

  property peers : Array(Teatest::Program)

  def initialize
    @peers = [] of Teatest::Program
  end

  # ... on a message:
  # @peers.each(&.send(Ping.new("hello")))
end

tm1 = Teatest.new_test_model(Peer.new)
tm2 = Teatest.new_test_model(Peer.new)
```

See [`spec/send_spec.cr`](spec/send_spec.cr) for the full, deterministic
version (it waits for both captures to paint every ping before quitting).

## API

### Starting a test model

```crystal
Teatest.new_test_model(model : Bubbletea::Model, options : Array(Teatest::TestOption) = [] of Teatest::TestOption)
```

Always pass a `Bubbletea::Model`. The default initial size is `80x24`.

### TestModel

| Method | Description |
|--------|-------------|
| `send(msg)` | Send a message to the program |
| `type(text)` | Send one key message per character |
| `output` | Current output reader |
| `output_snapshot` | Bytes captured so far, without consuming them |
| `wait_for_output(condition, duration = 1.second, check_interval = 10.milliseconds)` | Poll the capture without consuming it |
| `wait_finished(opts = [] of Teatest::FinalOpt)` | Wait for the program to exit |
| `final_output(opts = [] of Teatest::FinalOpt)` | Full output reader after exit |
| `final_model(opts = [] of Teatest::FinalOpt)` | Final model after exit |
| `quit` | Ask the program to quit |
| `get_program` | The underlying `Bubbletea::Program` |

### Options

| Option | Effect |
|--------|--------|
| `with_initial_term_size(width, height)` | Initial window size (default `80x24`) |
| `with_program_options(*program_options)` | Apply Bubble Tea program options before teatest's own |
| `with_duration(span)` | `wait_for` timeout (default `1.second`) |
| `with_check_interval(span)` | `wait_for` poll interval (default `50.milliseconds`) |
| `with_final_timeout(span)` | Timeout for `wait_finished`/`final_*` |
| `with_timeout_fn(->(tb : Teatest::TB) { ... })` | Callback when the final timeout fires |

## Golden files

`Teatest.require_equal_output(name, bytes)` compares the capture with
`spec/testdata/<name>.golden` and shows a diff on mismatch.

```bash
# Accept all pending/mismatched captures (review the diff before committing)
GOLDEN_UPDATE=1 crystal spec
```

Pending captures are written as `*.golden.new` next to the fixture. They are
review artifacts: gitignored, never committed. Helpers:

| Helper | Description |
|--------|-------------|
| `Teatest.show_snapshot(path)` | Read a golden file, or `nil` |
| `Teatest.review!(dir = nil, io = STDERR)` | Return pending paths and print them |
| `Teatest.test_and_review!(spec_cmd, snapshot_dir = nil)` | Run specs, raise on failure, return pending paths |

The interactive `golden review` TUI is part of the `golden` shard, not teatest
(its CLI needs golden's `bubbles` development dependency). These helpers keep
the workflow scriptable in specs and CI.

## Determinism and environment

- The test program's environment is pinned to `TERM=xterm-256color` and
  `TERM_PROGRAM=Apple_Terminal`, so Bubble Tea does not emit synchronized-output
  capability queries and captures do not depend on your terminal. Override with
  `with_program_options` when a test needs real values.
- Signals are disabled and the initial window size is always sent, matching Go
  v2.
- Crystal Bubble Tea/ultraviolet render some control sequences differently from
  the pinned Go renderer; those documented differences are in
  [divergence.md](divergence.md).
- Waiting with `wait_for_output` or `output_snapshot` never drains the stream,
  so output assertions cannot race a reader.

## Features

- **Golden file testing** with pending-snapshot review
- **Snapshot helpers** for scripts and CI
- **Async testing** with streaming or non-consuming waits
- **Bubble Tea integration** with real program lifecycle and message passing
- **Go parity** with upstream `x/exp/teatest/v2`
- **ANSI-aware** byte captures

## Development

```bash
make install     # shards install
make test        # crystal spec
make format      # format check
make lint        # ameba
make inventory   # parity ledger drift check
```

See the [Development Guide](docs/development.md) for setup and the
[Resuming Work](docs/resuming.md) checklist before starting a new session.

## Documentation

| Document | Purpose |
|----------|---------|
| [Resuming Work](docs/resuming.md) | First steps in a new session |
| [Architecture](docs/architecture.md) | System design and data flow |
| [Development](docs/development.md) | Setup and daily workflow |
| [Coding Guidelines](docs/coding-guidelines.md) | Code style and conventions |
| [Testing](docs/testing.md) | Test commands and patterns |
| [PR Workflow](docs/pr-workflow.md) | Commits, PRs, and review process |
| [Porting Parity](docs/porting-parity.md) | Upstream source mapping and behavior parity |
| [Divergence](divergence.md) | Intentional differences from Go |

## Contributing

1. Create an issue: `/forge-create-issue`
2. Implement: `/forge-implement-issue <number>`
3. Self-review: `/forge-reflect-pr`
4. Address feedback: `/forge-address-pr-feedback`
5. Update changelog: `/forge-update-changelog`
