# af_tui

A small terminal UI library for AFlat — the TUI layer for the
lowandslow.sh store, but usable by any AFlat program that talks to a
terminal. No C shim, no libncurses: raw mode is done by hand with an
ioctl-by-declaration against glibc, and rendering is a cell-grid diff
that writes one buffer per frame. The core is synchronous; input
waiting also comes in async twins (`pollEventAsync` /
`readEventAsync`) that suspend the calling task instead of blocking
the scheduler thread.

## What's in it

- **Termios / raw mode** — a 60-byte termios buffer (glibc layout:
  4×u32 flags, `c_line`, `c_cc[32]`, 2×u32 speeds) and the raw-mode
  transform as a pure function over that buffer: clears
  `ICANON|ECHO|ISIG|IEXTEN`, `IXON|ICRNL|BRKINT|INPCK|ISTRIP`, `OPOST`;
  sets `CS8`; `VMIN=1`, `VTIME=0`. Ioctls: `TCGETS 0x5401`,
  `TCSETS 0x5402`, `TIOCGWINSZ 0x5413`.
- **`Terminal`** — the guard class. `start()` saves the termios, enters
  raw mode + the alternate screen (`ESC[?1049h`) and hides the cursor;
  it returns `false` and changes nothing when stdin is not a tty.
  `restore()` (also `del`) puts everything back and is idempotent.
  `size()` returns a `WinSize`; `checkResize(screen)` polls the size
  and resizes the screen when it changed — resize is polled, there is
  deliberately no SIGWINCH handling in v1. `pollEvent(ms)` /
  `readEvent()` read stdin through the parser, occupying the calling
  thread in `sys_poll` while they wait. Their async twins
  `pollEventAsync(ms)` / `readEventAsync()` have identical semantics
  (queued event first, dangling ESC resolved on timeout, `None` on a
  bare timeout, `-1` waits indefinitely with the kernel timeout capped
  at 2147483647 ms) but suspend the calling task on the runtime's
  async poll operation — the stdlib `Socket.af` `waitReadyAsync`
  pattern (`pause af_io_poll_begin(...)`) — so other tasks on the
  scheduler keep running while a key is awaited.
- **`Screen`** — a cell grid (char + `Style`: fg/bg 0–15 or -1 for
  default, bold, underline) with front/back buffers. `drawText()` /
  `setCell()` draw into the back buffer (clipped at the edges);
  `render()` returns the diff frame as a `uni_string` — only changed
  cells, with cursor moves and SGR — and `flush(fd)` writes that frame
  to the fd in a single write. Because `render()` is pure, the diff is
  unit-testable without a tty.
- **`InputParser`** — a stateful byte-stream parser; escape sequences
  may split across reads. `feed(byte)` / `feedStr(text)`, then drain
  `nextEvent()` until `KeyKind.None`. Events: `Char` (code = byte),
  `Enter`, `Tab`, `Backspace` (0x7f and 0x08), `Escape`,
  `Ctrl` (code = the letter), `Up/Down/Right/Left` (CSI `ESC[A`..`D`
  and SS3 `ESC OA`..`OD`), `Home`/`End` (`ESC[H`/`[F`, `ESC[1~`/`[7~`,
  `ESC[4~`/`[8~`), `Delete` (`ESC[3~`), `PageUp`/`PageDown`
  (`ESC[5~`/`[6~`), `Unknown` for anything else. `flushPending()`
  resolves a dangling ESC as `Escape` (a truncated sequence as
  `Unknown`); `Terminal.pollEvent` calls it when a timed poll expires.
  UTF-8 input is passed through byte-wise in v1.

## Use

The package is `src/mod.af`. Consumed the way `aflat install` lays a
package down (the module under your `src/` tree):

```aflat
import Terminal from "af_tui/mod";
import Screen from "af_tui/mod";
import Style from "af_tui/mod";
import KeyKind from "af_tui/mod";

Terminal term = new Terminal();
if term.start() {
    Screen screen = new Screen(80, 24);
    screen.drawText(0, 0, "hello", new Style(2, -1, true, false));
    screen.flush(1);
    // ... term.readEvent() loop; term.checkResize(screen) per pass ...
    term.restore();
};
```

Free functions (`termiosMakeRaw`, `queryWinSize`, `packStyle`,
`copyBytes`) import with a namespace: `import {termiosMakeRaw} from
"af_tui/mod" under tui;` and are called as `tui.termiosMakeRaw(...)`.

## Demo and tests

- Demo: `examples/menu/` — an arrow-key menu (Up/Down, Enter, q).
  Build with `aflat build` inside that directory and run `bin/a.out`
  in a real terminal. Its `src/af_tui/mod.af` is a symlink to the
  library, standing in for the installed layout.
- Async probe: `examples/async_probe/` — points a `Terminal` at a
  pipe and proves, with a 10 ms ticker task, that `pollEventAsync`
  suspends rather than blocking the scheduler (ticker advanced 24
  ticks during a 250 ms wait). Build with `aflat build` inside that
  directory and run `bin/a.out`; exit code 0 means every check passed.
- Tests: `aflat test` in the package root (22 ATest cases: parser,
  termios transform, grid/diff, resize, non-tty Terminal, and the
  `pollEventAsync` pipe/ticker tests). Also passes under
  `MALLOC_PERTURB_=165`.

## Compiler friction found while building this (0.11.7)

All verified against the func-ir build of current main; the library
works around each, but they are compiler bugs, not library design:

1. **Quoted `.needs` cannot reach a package's own head file.**
   `PreProcessor::Include` prepends `/` to a quoted path before joining
   it onto the source root, and `path::operator/` discards the root
   when the right side is absolute — `.needs "head/term"` resolves to
   `/head/term.gs` regardless of where the package lives. So the ioctl
   prototype is declared in-source (the stdlib `files.af` `strerror`
   precedent); the canonical head file is kept at `src/head/term.gs`.
2. **A fixed-array field breaks imported-module compilation.** A class
   with a `u8[60]` field compiles as an entry file, but any file that
   imports it fails module compilation with `std::bad_alloc`. Hence
   `Termios`' heap buffer. Array *locals* are fine.
3. **`~(...)` in a function body silently unregisters the file's
   classes** for importers (they report "Identifier X not found to
   import"; the file still compiles standalone). `termiosMakeRaw`
   therefore uses written-out keep-masks instead of `~(flags)`.
4. **`mod.af` symbol prefixes differ between entry and import
   compiles** (the entry build derives the prefix from the object
   file's parent directory — `.cache` — the import build from the
   source's — `src`), so a lib named `mod.af` cannot have its free
   functions imported by its own `aflat test` target: the link fails
   with undefined `src.<fn>` references. Class/enum symbols agree, so
   the tests exercise the transform through the `Termios` class; the
   free functions themselves work fine for consumers (verified with a
   separate consumer project).
5. Smaller, worked around inline: `arr[i] as i32` converts the
   dereference *address*, not the byte (read through an `adr` cursor);
   narrowing casts like `(x) as char` produce `result<char>` (use
   `strings.ascii`); `{...}` imports from another project file require
   `under <ns>`; mutable out-parameters don't write back (hence the
   `WinSize` return value).

This project was generated with the AFlat toolchain. Use the commands below to build, run, test, and explore the codebase.

## Build & Run
- `aflat build` - compile sources defined in `aflat.cfg`.
- `aflat run` - build and execute the resulting binary.
- `aflat test` - build and run the configured test target.
- `aflat test --coverage` - report executable production lines covered by tests.

Coverage excludes the test tree and dependencies added with `aflat install`; unreached lines are flagged as possibly dead or untested.

## Inspecting Code
- `aflat docs src/main.af` lists classes, unions, transforms, and functions in this project.
- `aflat docs String` explores a standard library module.
- `aflat docs Async` lists the native timer, task-control, wakeup, and asynchronous I/O runtime surface.
- The complete async/await guide is available at https://github.com/DeForestt/aflat/blob/main/Async.md.

### Creating modules
Use `aflat module <module name>` to scaffold `src/<module name>/mod.af` and automatically register it under [dependencies]. For single files, run `aflat file <name>`.

### Standard library overview
AFlat ships a batteries-included standard library under `libraries/std`. The modules below are the most commonly used building blocks:

#### Runtime & strings
- `std` - Arena allocator, `af_malloc`/`af_free`, `af_memcpy`, `panic`, `sleep`, and other intrinsics (libraries/std/src/std.af).
- `Async` - Native `task<T>` scheduler support for `async fn`, `await`, `spawn`, `run`, `yield`, `pause`, cancellation, detachment, timers, and async file I/O (libraries/std/head/Async.gs).
- `std-cmp` - Compatibility shim that swaps in libc memory helpers plus panic/assert when the arena can't be used (libraries/std/src/std-cmp.af).
- `Memory` - RefCounted base class alongside the generic `Box`/`wrap` helpers for owning values (libraries/std/src/Memory.af).
- `String` - Assembly-backed string primitive covering allocation, slicing, iteration, comparisons, casing, and conversions (libraries/std/src/String.af).
- `strings` - Standalone utilities such as `len`, concat, ASCII helpers, and int/float parsing/formatting (libraries/std/src/strings.af).
- `System` - Thin syscall wrappers for `execve`, `exec`, shell execution, and environment-variable helpers (libraries/std/src/System.af).

#### Numerics & IO
- `math` - Numeric helpers including `Random`, integer/float exponentiation, square roots, conversions, and absolute values (libraries/std/src/math.af).
- `io` - Terminal IO functions for reading strings, printing chars/ints/hex, and emitting ANSI-colored output (libraries/std/src/io.af).
- `files` - File descriptor wrapper with `FileError`/`ReadError`, buffered reads, iterators, synchronous write helpers, and native async read/write tasks (libraries/std/src/files.af).
- `DateTime` - Epoch-based `DateTime` struct with parsing, getters, formatting, and day-of-week math (libraries/std/src/DateTime.af).

#### Collections
- `Collections/raw_buffer` - Raw storage for collection implementers. Direct application use is a code smell; it does not enforce element ownership or track live slots (libraries/std/docs/raw_buffer.MD).
- `Collections/Vector` - Type-parametric `vector` supporting copy/move semantics, iterators, sorting, and optional accessors (libraries/std/src/Collections/Vector.af).
- `Collections/unordered_map` - Hash-tree-backed associative container with `set`/`get`/`keys` and Option-aware lookups (libraries/std/src/Collections/unordered_map.af).
- `Collections/Tuple` - Value-type tuples with ownership-safe destruction and `make_tuple` helper (libraries/std/src/Collections/Tuple.af).

#### Data modeling & serialization
- `JSON` - Tagged union covering JSON primitives, casting helpers, mutation, and pretty printing (libraries/std/src/JSON.af).
- `JSON/Parse` - Wrapper that routes to `JSON.parse` for turning strings into JSON values (libraries/std/src/JSON/Parse.af).
- `JSON/Property` - Reserved module for future JSON/property bindings (libraries/std/src/JSON/Property.af).

- `JSON/Property/Fields` - JSON property field decorators (libraries/std/src/JSON/Property/Fields.af).

#### HTTP & networking
- `HTTP` - HTTP errors, verb enum, request parser, `HTTPMessage`/`HTTPResponse`, and `listen` helper (libraries/std/src/HTTP.af).
- `HTTP/Endpoint` - Endpoint wrapper/registry plus pluggable NotFound handler (libraries/std/src/HTTP/Endpoint.af).
- `HTTP/Endpoints` - Sugar classes for registering GET/POST/PUT/DELETE/etc. handlers (libraries/std/src/HTTP/Endpoints.af).
- `HTTP/AsyncEndpoints` - Async sugar classes with the same verb names and decorator shape, signing AsyncEndpoint for listenAsync() servers (libraries/std/src/HTTP/AsyncEndpoints.af).
- `HTTP/Server` - Middleware-aware server that dispatches endpoints, supports wildcards, and formats error responses (libraries/std/src/HTTP/Server.af).
- `HTTP/Middleware` - Before/after middleware registration helper applied per request (libraries/std/src/HTTP/Middleware.af).
- `request.c` - C shim exposing `request`, `_aflat_server_spinUp`, and `serve` socket utilities (libraries/std/src/request.c).

#### Utility types & error handling
- `Utils/Option` - Ref-counted Option class with `resolve`, `match`, and defaulting helpers (libraries/std/src/Utils/Option.af).
- `Utils/option` - Lightweight union mirroring Rust's Option with `Some`/`None` constructors (libraries/std/src/Utils/option.af).
- `Utils/Result` - Class-based result value for bridging APIs that expect dynamic success/error payloads (libraries/std/src/Utils/Result.af).
- `Utils/result` - Rust-style `result<T>` union with ergonomic constructors and unwrap helpers (libraries/std/src/Utils/result.af).
- `Utils/Error` - Base `Error` class with type metadata, render hooks, and pattern matching (libraries/std/src/Utils/Error.af).
- `Utils/Error/Render` - Decorator that lets errors plug in a render callback (libraries/std/src/Utils/Error/Render.af).

#### Utility infrastructure & patterns
- `Utils/Functions` - Capturing function wrapper that invokes stored callbacks with optional captures (libraries/std/src/Utils/Functions.af).
- `Utils/Defer` - RAII helper that runs a `Function` when the object leaves scope unless dismissed (libraries/std/src/Utils/Defer.af).
- `Utils/Map` - Tree-backed map with hashing, normalization, and Option-returning lookups (libraries/std/src/Utils/Map.af).
- `Utils/Object` - Dynamic object base with type tagging, validation hooks, and match support (libraries/std/src/Utils/Object.af).
- `Utils/Properties` - Property decorators (`computed`, `readonly`, `lazy`, `observable`, `clamped`, `with`) plus supporting classes (libraries/std/src/Utils/Properties.af).
- `Utils/Observable` - Observer list that notifies subscribers when events fire (libraries/std/src/Utils/Observable.af).

#### Tooling & frameworks
- `ATest` - BDD-style testing DSL with fixtures, describe contexts, hooks, and reporting helpers (libraries/std/src/ATest.af).
- `concurrency` - Legacy/process-oriented concurrency abstractions (`Process`, `MProcess`), message pipes, and `AsyncResult` handles; native `async fn` uses the separate task runtime (libraries/std/src/concurrency.af).
- `CLArgs` - Command-line parser with long/short flags, typed values, validation, and help text (libraries/std/src/CLArgs.af).
- `Web/Content` - File-backed templating utility that applies bindings before rendering (libraries/std/src/Web/Content.af).
- `Web/Content/Bind` - Binding helper that registers template placeholders and preprocessors (libraries/std/src/Web/Content/Bind.af).

## Refreshing This README
Run `aflat readme [path] [name]` to regenerate these instructions for any folder.

