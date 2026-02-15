# Architecture

> **Status: Draft.** This document captures architectural decisions made during the requirements and test planning phases. It will be refined as implementation begins. Sections marked *(TBD)* are open questions that must be resolved before implementing the relevant feature.
>
> **Derivation basis:** [Use Cases](Use-Cases), [Requirements](Requirements), [Test Plan](Test-Plan).

---

## 1. Goals and Constraints

- **Learning-oriented** — the packet capture layer is implemented from scratch (raw sockets, no third-party capture library as the main production dependency). This is an explicit project goal.
- **Testable by design** — dependency injection via traits is used from day one so that tests do not require elevated privileges or live network traffic. See [Test Plan § 2](Test-Plan).
- **TUI-first** — the primary interface is an interactive terminal application; no web or GUI front-end is planned.
- **Linux** — initial target platform. Cross-platform support is not a current goal.

---

## 2. High-Level Component Map

```
┌─────────────────────────────────────────────────────────────────┐
│                     packet_sniffer process                       │
│                                                                  │
│  ┌──────────┐    ┌─────────────────────────────────────────┐   │
│  │  main.rs  │───▶│                  App                    │   │
│  │  (thin)   │    │                                         │   │
│  └──────────┘    │  ┌──────────────┐  ┌─────────────────┐  │   │
│                  │  │ PacketBuffer │  │   FilterState   │  │   │
│  ┌──────────┐    │  │ (ring buf)   │  │ (startup+live)  │  │   │
│  │   Args   │    │  └──────┬───────┘  └────────┬────────┘  │   │
│  │  (clap)  │    │         │                   │           │   │
│  └──────────┘    │  ┌──────▼───────────────────▼────────┐  │   │
│                  │  │              TUI Layer              │  │   │
│                  │  │  (ratatui Terminal<CrosstermBackend>)│  │   │
│                  │  │   PacketList │ DetailPane │ StatusBar│  │   │
│                  │  │             │ StatsPanel │ FilterBar │  │   │
│                  │  └─────────────────────────────────────┘  │   │
│                  └──────────┬──────────────────┬─────────────┘   │
│                             │                  │                  │
│                    ┌────────▼──────┐  ┌────────▼──────┐          │
│                    │ PacketSource  │  │ InterfaceProv │          │
│                    │    (trait)    │  │    (trait)    │          │
│                    └────────┬──────┘  └────────┬──────┘          │
│                             │                  │                  │
│                    ┌────────▼──────┐  ┌────────▼──────┐          │
│                    │RawSocketSource│  │OsInterfaceProv│          │
│                    │(custom, Linux │  │(getifaddrs /  │          │
│                    │ AF_PACKET)    │  │ /proc/net/dev)│          │
│                    └───────────────┘  └───────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Components

### 3.1 `main.rs` — Entry Point (thin wrapper)

`main.rs` is intentionally minimal. Its only responsibilities are:

1. Parse CLI arguments with `clap`.
2. Construct the real implementations of `InterfaceProvider` and `PacketSource`.
3. Hand everything to `App::new(...)` and call `.run()`.

No business logic lives in `main.rs`. This keeps the entire application testable without going through a process boundary.

```rust
fn main() -> Result<(), AppError> {
    let args = Args::parse();
    let interfaces = OsInterfaceProvider::new();
    // Interface selection / validation happens inside App::new
    let app = App::new(args, interfaces)?;
    app.run()
}
```

### 3.2 `Args` — CLI Argument Parsing

Parsed by [`clap`](https://crates.io/crates/clap) (derive API).

| Flag | Type | Required | Notes |
|---|---|---|---|
| `--interface <name>` | `Option<String>` | No | Skip selection prompt if provided |
| `--host <addr>` | `Option<String>` | No | UC-05 startup filter |
| `--port <num>` | `Option<u16>` | No | UC-05 startup filter |
| `--proto <name>` | `Option<String>` | No | UC-05 startup filter |
| `--output <path>` | `Option<PathBuf>` | No | UC-07 streaming export |
| `--format <fmt>` | `Option<String>` | No | UC-07 export format override |
| `--all` | `bool` | No | Explicit "no filter" flag (UC-05) |

### 3.3 `App` — Core Application State

The central struct. Owns all application state and drives the event loop.

```rust
pub struct App<S: PacketSource, I: InterfaceProvider> {
    mode:    AppMode,          // SelectInterface | Capturing
    source:  S,
    buffer:  PacketBuffer,     // ring buffer of parsed packets
    filter:  FilterState,      // startup + live filter
    stats:   SessionStats,     // UC-04
    tui:     Tui,              // ratatui wrapper
    // ...
}
```

**`AppMode`:**

```rust
enum AppMode {
    SelectInterface { interfaces: Vec<InterfaceName>, selected: usize },
    Capturing { interface: InterfaceName },
}
```

The mode transitions from `SelectInterface` to `Capturing` once the user picks an interface (or if `--interface` is given at launch).

### 3.4 TUI Layer — `ratatui`

**Chosen framework:** [`ratatui`](https://ratatui.rs/)

**Rationale:**
- Most actively maintained Rust TUI library as of 2025.
- `TestBackend` renders to an in-memory buffer — essential for the headless testing strategy in the test plan.
- `insta` snapshot testing integrates directly with `TestBackend::buffer()`.
- Widely documented; large ecosystem of widget examples.

**Terminal backend (production):** `CrosstermBackend` — crossterm handles raw mode, terminal resize events, and key events cross-platform.

**Terminal backend (tests):** `TestBackend` — no real terminal; buffer is inspected or snapshot-compared by tests.

**Layout (from R-TUI-01, R-TUI-05):**

```
┌─────────────────────┬────────────────────────────┐
│   Packet List       │                            │
│   (scrollable)      │      Detail Pane           │
│                     │      (full height)         │
│                     │      hidden until packet   │
├─────────────────────│      is highlighted        │
│   Stats Panel       │                            │
│   (bottom-left)     │                            │
├─────────────────────┴────────────────────────────┤
│   Status Bar  [interface] [capturing] [filter]   │
└──────────────────────────────────────────────────┘
```

The filter input bar (UC-06) overlays the bottom of the screen when active, replacing or sitting above the status bar.

### 3.5 Packet Capture Layer — Custom

**Decision:** The packet capture layer is implemented from scratch using Linux raw sockets (`AF_PACKET` / `SOCK_RAW`). No third-party capture library (`pcap`, `pnet`) is used as a production dependency. This is an explicit learning goal.

**Implementation sketch:**

```rust
pub struct RawSocketSource {
    fd:        RawFd,          // AF_PACKET SOCK_RAW socket
    iface:     InterfaceName,
    started_at: Instant,
}

impl RawSocketSource {
    pub fn open(iface: &InterfaceName) -> Result<Self, CaptureError> {
        // socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL))
        // bind to iface (setsockopt SO_BINDTODEVICE or via sockaddr_ll)
        // setsockopt PACKET_ADD_MEMBERSHIP for promiscuous mode
    }
}

impl PacketSource for RawSocketSource {
    fn next_packet(&mut self) -> Option<RawFrame> {
        // recvfrom on the raw fd, returns raw Ethernet frame bytes
    }
}
```

`CAP_NET_RAW` is required to open the socket. Failure here produces the error handled by R-01-10.

### 3.6 `PacketSource` Trait *(core testability seam)*

```rust
pub trait PacketSource {
    fn next_packet(&mut self) -> Option<RawFrame>;
}

/// A raw captured Ethernet frame.
pub struct RawFrame {
    pub data:      Vec<u8>,
    pub timestamp: Duration,  // relative to session start
}
```

**Implementations:**

| Type | Used in | Description |
|---|---|---|
| `RawSocketSource` | Production binary | Real `AF_PACKET` socket |
| `MockPacketSource` | Tests | `VecDeque<RawFrame>` of fixture bytes; no socket |

### 3.7 `InterfaceProvider` Trait *(core testability seam)*

```rust
pub trait InterfaceProvider {
    fn list_interfaces(&self) -> Result<Vec<InterfaceName>, InterfaceError>;
}
```

**Implementations:**

| Type | Used in | Description |
|---|---|---|
| `OsInterfaceProvider` | Production binary | Reads from OS (`getifaddrs` or `/proc/net/dev`) |
| `MockInterfaceProvider` | Tests | Returns a hardcoded `Vec<InterfaceName>` |

### 3.8 Packet Parser

Raw bytes from `RawFrame::data` are parsed layer by layer into a structured type:

```rust
pub struct ParsedPacket {
    pub number:    u64,
    pub timestamp: Duration,
    pub eth:       EthernetHeader,
    pub network:   Option<NetworkLayer>,   // IPv4, IPv6, ARP, ...
    pub transport: Option<TransportLayer>, // TCP, UDP, ICMP, ...
    pub payload:   Payload,                // raw bytes, possibly truncated
}
```

The parser is a pure function `fn parse(frame: &RawFrame) -> ParsedPacket` — no I/O, no side effects. This makes it trivially unit-testable with fixture bytes as input.

### 3.9 `PacketBuffer`

An in-memory ring buffer of `ParsedPacket` entries. When the buffer is full, the oldest entry is evicted (R-02-08). The cap is configurable *(configuration mechanism TBD — see § 5)*.

```rust
pub struct PacketBuffer {
    packets: VecDeque<ParsedPacket>,
    cap:     usize,
}
```

### 3.10 `FilterState`

Holds the active startup filter (from CLI args) and the active live filter (from the TUI filter bar). Exposes a single predicate:

```rust
impl FilterState {
    pub fn matches(&self, packet: &ParsedPacket) -> bool { ... }
}
```

Both filters use the shared filter grammar (R-FG-01 through R-FG-04). The grammar parser is a pure function and is independently unit-testable.

---

## 4. Concurrency Model *(TBD)*

This is the most significant open architectural decision. The application has two concurrent activities:

1. **Capture loop** — blocks on `recvfrom` waiting for the next packet from the raw socket.
2. **TUI event loop** — polls for keyboard events and redraws the terminal at a target frame rate.

These must run concurrently without blocking each other. The three main options:

| Option | Description | Notes |
|---|---|---|
| **OS threads + channel** | Capture runs on a dedicated thread; sends `RawFrame` over an `mpsc` channel to the TUI thread | Simple, no async runtime needed. The channel naturally buffers bursts. Probably the right choice for a learning project. |
| **`tokio` async** | Capture loop is an async task; TUI loop is another task; both driven by `tokio::spawn` | Adds the tokio runtime dep. Raw socket I/O requires `tokio::io::unix::AsyncFd` or blocking thread pool. Complexity may not be justified. |
| **Single-threaded with non-blocking socket** | Raw socket set to `O_NONBLOCK`; TUI loop polls it alongside terminal events each tick | Simpler dependency footprint. May drop packets if tick rate is too low; requires careful tuning. |

**Recommendation (to be confirmed):** OS threads + `std::sync::mpsc` channel. One thread per concern, no async runtime, maximum clarity.

*Resolve before starting UC-01 implementation.*

---

## 5. Open Architecture Questions

These must be resolved before implementing the relevant feature. They map to the Future Questions in [Requirements](Requirements).

| # | Question | Blocks | Source |
|---|---|---|---|
| AQ-01 | Concurrency model — threads vs async? (see § 4) | UC-01 implementation | — |
| AQ-02 | Crate structure — single crate or workspace with a separate capture sub-crate? | Project setup | — |
| AQ-03 | Configuration mechanism for buffer cap and top-N talkers — CLI flags, config file, or constants? | UC-02, UC-04 | FQ-06 |
| AQ-04 | Should the interface selection prompt include loopback (`lo`) and virtual interfaces? | UC-01 | FQ-03 |
| AQ-05 | Mid-session interface failure behaviour — exit, pause, or retry? | UC-01 | FQ-01 |
| AQ-06 | Minimum terminal dimensions (R-TUI-04 is currently TBD) | All TUI | R-TUI-04 |
| AQ-07 | Export format fallback for unrecognised file extensions | UC-07 | FQ-04 |

---

## 6. Third-Party Dependencies

### Production

| Crate | Role | Decided? |
|---|---|---|
| [`ratatui`](https://crates.io/crates/ratatui) | TUI rendering | Yes |
| [`crossterm`](https://crates.io/crates/crossterm) | Terminal backend (raw mode, events) | Yes (implied by ratatui crossterm feature) |
| [`clap`](https://crates.io/crates/clap) | CLI argument parsing | Yes |

No third-party packet capture library is used in production.

### Dev / Test only

| Crate | Role | Decided? |
|---|---|---|
| [`rstest`](https://crates.io/crates/rstest) | Parameterised unit tests | Yes |
| [`assert_cmd`](https://crates.io/crates/assert_cmd) | Process-level CLI tests | Yes |
| [`predicates`](https://crates.io/crates/predicates) | Assertions for `assert_cmd` | Yes |
| [`insta`](https://crates.io/crates/insta) | TUI snapshot tests | Yes |
| [`expectrl`](https://crates.io/crates/expectrl) | PTY interactive tests | Yes |
| [`mockall`](https://crates.io/crates/mockall) | Mock generation for traits | Yes |
