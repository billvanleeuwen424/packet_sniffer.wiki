# Architecture

> **Status:** Design complete for UC-01 (v0.1). Sections for later use cases will be added as each release is planned.
>
> **Audience:** AI agents, junior Rust engineers, and reviewers.
>
> **Derivation basis:** [Use Cases](Use-Cases), [Requirements](Requirements), [Test Plan](Test-Plan).

---

## 1. Goals and Constraints

- **Learning-oriented** — the packet capture layer is implemented from scratch using Linux raw sockets. No third-party capture library is used as a production dependency. This is an explicit project goal.
- **Testable by design** — trait-based dependency injection is used from day one so that tests do not require elevated privileges or live network traffic. See [Test Plan](Test-Plan) § 2.
- **TUI-first** — the primary interface is an interactive terminal application. No web or GUI front-end is planned.
- **Linux only** — initial target platform. Cross-platform support is not a current goal.

---

## 2. Architectural Decisions

These decisions are fixed for the current scope. Each one records the reasoning so that future contributors understand the trade-offs and know when revisiting is appropriate.

### AD-01: Concurrency model — OS threads + `mpsc` channel

**Decision:** The capture loop and TUI event loop run on separate OS threads. A `std::sync::mpsc` channel carries `RawFrame` values from the capture thread to the main (TUI) thread.

**Rationale:** `tokio` (Rust's standard async runtime) is the right tool when multiplexing *many* concurrent I/O operations — a web server, a database connection pool, parallel HTTP requests. This application has exactly two concurrent concerns. The additional complexity `tokio` brings is not justified here, especially because `AF_PACKET` raw sockets have no native async support: integrating them with `tokio` would require non-trivial `AsyncFd` wrapping or a hidden blocking thread anyway. Two plain OS threads with a channel is the simpler, more transparent solution.

**Upgrade path:** If the tool gains features that benefit from async I/O (e.g., a remote export endpoint, async DNS lookups for address annotation), migrating to `tokio` is straightforward. This decision does not foreclose that option.

### AD-02: Crate layout — single crate

**Decision:** All code lives in one Cargo crate (`packet_sniffer/`). No Cargo workspace.

**Rationale:** A workspace adds configuration and build overhead without benefit at this scope. The capture code is not shared with any other binary.

**Upgrade path:** If the capture library is later wanted as a standalone dependency (e.g., for a separate analysis tool), extract it into a workspace sub-crate at that point.

### AD-03: Interface selection — include all interfaces

**Decision:** The interface selection prompt lists every interface reported by the OS, including loopback (`lo`) and virtual interfaces (e.g., `docker0`, `virbr0`).

**Rationale:** Filtering by a name-prefix heuristic risks hiding interfaces the user actually wants to capture on. A complete list is easier to explain and debug. Resolves FQ-03 from [Requirements](Requirements).

### AD-04: Mid-session interface failure — exit with error

**Decision:** If the capture interface becomes unavailable while the session is running (e.g., cable unplugged, Wi-Fi disconnects), the tool displays an error in the TUI status bar and exits with a non-zero code.

**Rationale:** Simplest safe behaviour for v0.1. Pause and retry logic are more user-friendly but significantly more complex to implement.

**Upgrade path:** FQ-01 in [Requirements](Requirements) tracks this as a future question. Implement pause-and-display-error before retry if this becomes a requested feature.

---

## 3. System Overview

The application is a single binary with two runtime threads and four logical layers.

```
┌─────────────────────────────────────────────────────────────────┐
│                     packet_sniffer binary                       │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ main thread (TUI)                                         │  │
│  │                                                           │  │
│  │   Args (clap) ──▶ App ──▶ TUI (ratatui / crossterm)     │  │
│  │                    ▲                                      │  │
│  │                    │ RawFrame  (mpsc::Receiver)           │  │
│  └────────────────────┼──────────────────────────────────────┘  │
│                       │                                         │
│  ┌────────────────────┼───────────────────────────────────────┐ │
│  │ capture thread     │                                       │ │
│  │                    │                                       │ │
│  │   RawSocketSource ─┘  (mpsc::Sender)                       │ │
│  │   (AF_PACKET socket, blocking recvfrom loop)               │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

**What each part does:**

| Part | Responsibility |
|---|---|
| **Args** | Parses CLI flags using `clap`. Runs first, before anything else. |
| **App** | Owns all application state. Drives the event loop on the main thread. |
| **TUI** | Renders the terminal UI (ratatui) and reads keyboard events (crossterm). Lives on the main thread. |
| **RawSocketSource** | Opens an `AF_PACKET` raw socket. Calls `recvfrom` in a blocking loop on the capture thread. Sends each frame down the channel. |

**Why the TUI owns the main thread:** Terminal state (raw mode, alternate screen) is tied to the process's standard I/O. Keeping the TUI on the main thread avoids cross-thread terminal ownership issues and matches the standard `ratatui` usage pattern.

---

## 4. Data Flow — UC-01

This is the sequence of events from binary launch through to the packet list populating. Later use cases extend this flow but do not replace it.

```
1.  main() parses Args via clap
2.  OsInterfaceProvider enumerates available network interfaces from the OS
3a. IF --interface <name> was given:
        validate the named interface exists in the list
        if not found → print error to stderr, exit non-zero (R-01-09)
3b. IF --interface was NOT given:
        App enters SelectInterface mode
        TUI renders numbered interface list
        user types a number and presses Enter
        App transitions to Capturing mode
4.  RawSocketSource::open(iface):
        open AF_PACKET SOCK_RAW socket
        bind to the selected interface
        enable promiscuous mode        ← deliberate: captures all frames on the segment,
                                         not only frames addressed to this host
        if permission denied → print error to stderr, exit non-zero (R-01-10)
5.  Capture thread spawned:
        loop: recvfrom() → RawFrame { bytes, timestamp } → sender.send(frame)
6.  Main thread enters TUI event loop (tick rate: ~16 ms / 60 fps):
        loop:
          a. drain receiver.try_recv() → push any arrived frames into in-memory storage
          b. crossterm::event::poll(Duration::from_millis(16))
               → blocks up to 16 ms waiting for a keyboard or resize event
               → if an event arrived → handle_event(event)
          c. terminal.draw()     → render current App state to screen
          d. if app.should_quit() → break
7.  On quit (q pressed or error):
        drop the channel sender (signals capture thread to stop)
        restore terminal to normal mode
        exit with appropriate code
```

> **Note for junior engineers:** Steps 6a, 6b, and 6c run on every tick of the *same loop*. Step 6b's `poll()` call is the loop's natural sleep — it yields the CPU for up to 16 ms while waiting for input. During that time the capture thread runs freely. Any burst of frames that arrives between ticks is buffered by the channel and drained in bulk on the next 6a pass.

---

## 5. Module Structure

For UC-01, only the modules listed below need to exist. Modules for later use cases are listed separately and should not be created early.

```
packet_sniffer/
├── Cargo.toml
└── src/
    ├── main.rs           -- entry point; constructs real implementations; calls App::run()
    ├── args.rs           -- clap CLI argument struct (Args)
    ├── error.rs          -- AppError, CaptureError, InterfaceError
    ├── app.rs            -- App struct, AppMode enum, event loop
    ├── capture/
    │   ├── mod.rs        -- PacketSource trait, RawFrame type
    │   ├── socket.rs     -- RawSocketSource (AF_PACKET raw socket implementation)
    │   └── interface.rs  -- InterfaceProvider trait, OsInterfaceProvider
    └── tui/
        ├── mod.rs        -- Tui struct (terminal setup and teardown)
        └── ui.rs         -- render() function; packet list widget and status bar
```

**Test support files:**

```
tests/
├── cli.rs              -- Tier 2: assert_cmd process-level tests (R-01-09, R-01-10)
└── fixtures/           -- Rust const byte-array literals (not binary files)
    ├── eth_ipv4_tcp_syn.rs
    ├── eth_ipv4_udp.rs
    └── eth_arp.rs
```

**Modules added in later releases (do not create for UC-01):**

| Module | Added in | Purpose |
|---|---|---|
| `src/parser.rs` | UC-02/03 | Parse `RawFrame` bytes into structured protocol fields |
| `src/buffer.rs` | UC-02 | `PacketBuffer` ring buffer with configurable cap |
| `src/stats.rs` | UC-04 | `SessionStats` (throughput, protocol mix, top talkers) |
| `src/filter.rs` | UC-05/06 | `FilterState` and filter grammar parser |
| `src/tui/detail.rs` | UC-03 | Detail pane widget |
| `src/tui/stats.rs` | UC-04 | Stats panel widget |
| `src/export.rs` | UC-07 | Session log export |

---

## 6. Key Abstractions

These are the most important types and traits. Understanding them is enough to navigate and contribute to the codebase.

### `PacketSource` — testability seam #1

A trait with one method: give me the next captured frame.

```
PacketSource
  next_packet() → Option<RawFrame>

Implementations:
  ChannelSource     — production: wraps mpsc::Receiver<RawFrame>; lives on the main thread;
                      called by App on each tick to drain newly-arrived frames
  MockPacketSource  — tests:      returns pre-built byte arrays from fixtures
```

**How this connects to `RawSocketSource`:** `RawSocketSource` is **not** a `PacketSource`. It is an internal detail of the capture thread: it opens the `AF_PACKET` socket, runs the blocking `recvfrom()` loop, and writes each `RawFrame` into the `mpsc::Sender` end of the channel. The main thread holds the `Receiver` end, wrapped in a `ChannelSource`, which is what `App<S: PacketSource, I>` actually holds.

This separation means tests never touch the channel. A test constructs `App` with a `MockPacketSource` directly — no threads, no sockets, no channel required.

### `InterfaceProvider` — testability seam #2

A trait with one method: list the available network interfaces.

```
InterfaceProvider
  list_interfaces() → Result<Vec<InterfaceName>, InterfaceError>

Implementations:
  OsInterfaceProvider   — production: reads from the OS
  MockInterfaceProvider — tests:      returns a hardcoded list
```

### `App<S, I>` — central state

`App` is generic over its `PacketSource` (`S`) and `InterfaceProvider` (`I`). In production, `main.rs` supplies the real OS implementations. In tests, mocks are supplied instead. This pattern is called *dependency injection via generics* — it is idiomatic Rust and requires no special framework.

### `AppMode` — startup state machine

The app has two modes:

```
AppMode::SelectInterface  →  user is choosing an interface from a numbered list
AppMode::Capturing        →  a capture session is active; TUI is live
```

If `--interface` is given on the command line, the app starts directly in `Capturing`. Otherwise it starts in `SelectInterface` and transitions when the user makes a selection.

**Forward-looking note:** As modes grow (navigation state in UC-02, live filter input in UC-06), model mode-specific state as enum associated data — e.g., `AppMode::Capturing { selected_row: usize }` — rather than scattering fields across `App`. This keeps each mode's state self-contained and makes illegal states unrepresentable.

### `RawFrame`

The unit of data that crosses the channel from the capture thread to the main thread. It contains the raw Ethernet frame bytes and a timestamp (a `Duration` measured from session start).

### Conventions for `unsafe` code

All `unsafe` blocks are confined to `capture/socket.rs`. No other module contains `unsafe`.

Within `socket.rs`, follow these rules:

- Every `unsafe` block must have a `// SAFETY:` comment explaining which invariant the caller upholds.
- The raw socket file descriptor (`c_int`) is wrapped in a newtype with a `Drop` implementation that calls `libc::close`. This ensures the fd is always released, even on early return or panic.
- No `unsafe` pointer arithmetic or transmutes are used outside of the `libc` call sites.

This keeps the `unsafe` surface small, auditable, and — as a learning project — educational about where and why Rust's safety guarantees are being intentionally stepped around.

---

## 7. Error Handling

All errors that occur *before* the TUI launches are written to `stderr` and cause a non-zero exit. The TUI must never start if setup fails.

| Situation | Behaviour | Requirement |
|---|---|---|
| `--interface` names an interface that does not exist | Print error to stderr, exit non-zero | R-01-09 |
| Process lacks `CAP_NET_RAW` (raw socket permission) | Print error mentioning `sudo` or `CAP_NET_RAW`, exit non-zero | R-01-10 |
| No network interfaces found on the system | Print error, exit non-zero | R-01-11 |
| Interface disappears mid-session | Display error in TUI status bar, exit non-zero | AD-04 |

All error variants are defined in `error.rs` as an `AppError` enum. `main.rs` matches on the error and writes the user-facing message to stderr before exiting.

---

## 8. TUI Layout — UC-01 Scope

For v0.1, only the packet list and status bar are rendered. The detail pane and stats panel are part of the full layout (defined in R-TUI-01 through R-TUI-06) and are scaffolded but empty until UC-02 onward.

```
┌──────────────────────────────────────────────────────────────────┐
│  Packet List                                                     │
│  (rows appear as frames arrive; column layout defined in UC-02)  │
│                                                                  │
│                                                                  │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│  Status Bar:  interface: eth0   ● capturing                      │
└──────────────────────────────────────────────────────────────────┘
```

The full layout with the vertical split (packet list left, detail pane right, stats panel bottom-left) is introduced in UC-02.

---

## 9. Dependencies

### Production

| Crate | Role |
|---|---|
| [`ratatui`](https://crates.io/crates/ratatui) | TUI rendering framework |
| [`crossterm`](https://crates.io/crates/crossterm) | Terminal backend: raw mode, keyboard events, terminal resize (pulled in by ratatui's crossterm feature) |
| [`clap`](https://crates.io/crates/clap) | CLI argument parsing (derive API) |
| [`libc`](https://crates.io/crates/libc) | Raw POSIX system call bindings used by the capture layer (`socket`, `recvfrom`, `setsockopt`, etc.) |

No third-party packet capture library (`pcap`, `pnet`) is used in production.

### Dev / Test only

| Crate | Role |
|---|---|
| [`rstest`](https://crates.io/crates/rstest) | Parameterised unit tests (multiple input cases per test function) |
| [`assert_cmd`](https://crates.io/crates/assert_cmd) | Spawn the compiled binary as a subprocess; assert on exit code, stdout, and stderr |
| [`predicates`](https://crates.io/crates/predicates) | Fluent string and process assertions, used with `assert_cmd` |
| [`insta`](https://crates.io/crates/insta) | TUI snapshot tests: render a frame, approve once, detect regressions automatically |
| [`expectrl`](https://crates.io/crates/expectrl) | PTY-based interactive tests: spawn a real terminal process, send keystrokes, match output |
| [`mockall`](https://crates.io/crates/mockall) | Auto-generate mock implementations of `PacketSource` and `InterfaceProvider` |

---

## 10. Remaining Open Questions

AQ-03, AQ-06, and AQ-07 are not blocking for UC-01 but must be resolved before implementing the relevant feature. AQ-08 through AQ-11 are design questions to resolve before or during UC-01 implementation.

| # | Question | Blocks | Source |
|---|---|---|---|
| AQ-03 | Configuration mechanism for buffer cap and top-N talkers — CLI flags, config file, or compile-time constants? What are the defaults? | UC-02, UC-04 | FQ-06 in Requirements |
| AQ-06 | Minimum terminal dimensions — R-TUI-04 placeholder must be filled in before any TUI layout is finalised | All TUI (UC-02+) | R-TUI-04 |
| AQ-07 | Export format fallback when `--output` path has an unrecognised file extension | UC-07 | FQ-04 in Requirements |
| AQ-08 | `next_packet()` error propagation — the current `Option<RawFrame>` return conflates "no data" with "error/stream ended". Should this be `Result<Option<RawFrame>, CaptureError>` to properly surface mid-session failures per AD-04? | Writing `App` / `capture/mod.rs` | Architecture review |
| AQ-09 | `RawFrame` timestamp ownership — who records the session start time? The capture thread (start time passed in on spawn) or the main thread (computes delta when the frame is received)? | Writing `RawFrame` / capture thread | Architecture review |
| AQ-10 | UC-01 frame storage — `PacketBuffer` (`src/buffer.rs`) is deferred to UC-02, but the event loop must store frames somewhere. UC-01 placeholder: a plain `Vec<RawFrame>` field on `App`? | Writing `App` event loop | Architecture review |
| AQ-11 | Interface selection rendering — does `render()` in `tui/ui.rs` dispatch on `AppMode`, or is there a separate render path for `SelectInterface` mode? Sketch the layout before implementation. | Writing `tui/ui.rs` | UC-01 implementation |
