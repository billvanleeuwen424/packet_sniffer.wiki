# Test Plan

> **Scope (current):** UC-01 — Launch and Start Capture; R-01-01 through R-01-11.
> **Extended to cover additional use cases as they are released.**
>
> **Derivation basis:** [Use Cases](Use-Cases), [Requirements](Requirements).

---

## 1. Philosophy

- Code is written to be **testable by design** — trait-based injection is used from the start so that packet capture and interface enumeration can be replaced with deterministic fakes in tests. Strict test-first TDD is not required, but no module should be written in a way that makes it untestable.
- **CI runs unprivileged.** All tests that require `CAP_NET_RAW` or root are tagged `#[ignore]` and run locally by the developer. The CI suite must pass entirely without elevated privileges.
- Tests are **deterministic.** No test depends on real network traffic or real wall-clock timing.

---

## 2. Architecture for Testability

Before writing any tests, two traits must be defined. They are the seams that let every other test work without root and without a real network.

### 2.1 `PacketSource` trait

```rust
/// Yields raw Ethernet frames one at a time.
/// Real implementation: raw AF_PACKET socket.
/// Test implementation: iterator over canned byte vectors.
pub trait PacketSource {
    /// Returns the next captured frame, or None if the source is exhausted/closed.
    fn next_packet(&mut self) -> Option<RawFrame>;
}
```

`RawFrame` is a newtype wrapping `Vec<u8>` and a capture timestamp (`Duration` since session start).

In `main.rs`, the binary constructs a `RawSocketSource` and passes it to the app. In tests, a `MockPacketSource` (a `VecDeque<RawFrame>`) is passed instead — no socket opened, no privilege required.

### 2.2 `InterfaceProvider` trait

```rust
/// Enumerates available network interfaces.
/// Real implementation: reads from the OS (e.g., getifaddrs / /proc/net/dev).
/// Test implementation: returns a hardcoded list.
pub trait InterfaceProvider {
    fn list_interfaces(&self) -> Result<Vec<InterfaceName>, InterfaceError>;
}
```

This decouples R-01-03, R-01-04, and R-01-11 from the real OS.

### 2.3 Dependency injection in the application

The top-level `App` struct accepts these via generic parameters or boxed trait objects:

```rust
pub struct App<S: PacketSource, I: InterfaceProvider> {
    source: S,
    interfaces: I,
    // ...
}
```

`main.rs` is a thin wrapper:

```rust
fn main() {
    let args = Args::parse();
    let interfaces = OsInterfaceProvider::new();
    let source = RawSocketSource::open(&selected_interface).expect("...");
    App::new(args, source, interfaces).run();
}
```

**This single design decision makes ~90% of requirements testable without root.**

---

## 3. Framework Stack

| Crate | Version | Role |
|---|---|---|
| `#[test]` (built-in) | — | Unit tests |
| [`rstest`](https://crates.io/crates/rstest) | latest | Parameterised unit tests (multiple input cases per test function) |
| [`assert_cmd`](https://crates.io/crates/assert_cmd) | latest | Spawn the compiled binary as a subprocess, assert on exit code / stdout / stderr |
| [`predicates`](https://crates.io/crates/predicates) | latest | Fluent assertions used with `assert_cmd` |
| [`ratatui` `TestBackend`](https://docs.rs/ratatui/latest/ratatui/backend/struct.TestBackend.html) | (same as main dep) | Render TUI frames to an in-memory buffer without a real terminal |
| [`insta`](https://crates.io/crates/insta) | latest | Snapshot testing: capture rendered buffer as a string, approve once, detect regressions |
| [`expectrl`](https://crates.io/crates/expectrl) | latest | PTY-based testing: spawn an interactive process in a pseudo-terminal, send input, match output |
| [`mockall`](https://crates.io/crates/mockall) | latest | Auto-generate `Mock*` implementations of `PacketSource` and `InterfaceProvider` |

Add to `Cargo.toml`:

```toml
[dev-dependencies]
rstest     = "..."
assert_cmd = "..."
predicates = "..."
insta      = "..."
expectrl   = "..."
mockall    = "..."
```

---

## 4. Packet Fixtures

All unit and TUI-level tests use **pre-built raw byte arrays** as packet fixtures. These are committed to the repository under `tests/fixtures/`. They are built once (manually using `pnet` or a Python Scapy script) and treated as static test data — never generated at test runtime.

### 4.1 Required fixture set (for UC-01 / R-01)

| Fixture | Description | Used by |
|---|---|---|
| `ETH_IPV4_TCP_SYN` | 54-byte Ethernet + IPv4 + TCP SYN, src `192.168.1.1:1234` → dst `10.0.0.1:80` | R-01-06 (packet list populates) |
| `ETH_IPV4_UDP` | Ethernet + IPv4 + UDP, src `192.168.1.2:5353` → dst `224.0.0.251:5353` | R-01-06 |
| `ETH_ARP` | 42-byte ARP request | R-01-06 |

These three cover the protocol variety needed to confirm the packet list is receiving frames without depending on live traffic. Additional fixtures will be added for UC-02 (R-02) onwards.

### 4.2 `MockPacketSource` helper

```rust
pub struct MockPacketSource {
    frames: VecDeque<RawFrame>,
}

impl MockPacketSource {
    pub fn from_fixtures(frames: &[&[u8]]) -> Self { ... }
}

impl PacketSource for MockPacketSource {
    fn next_packet(&mut self) -> Option<RawFrame> {
        self.frames.pop_front()
    }
}
```

A `MockPacketSource::empty()` convenience constructor is used for tests where no packets are needed (error paths, TUI launch state before any packet arrives).

---

## 5. Test Tiers and CI Model

```
Tier 1 — Unit
  No subprocess. No terminal. No privilege.
  Tests logic: arg parsing, App state machine, packet parser, error types.
  Run by: cargo test
  CI: ✅ always runs

Tier 2 — CLI / Process
  Spawns the compiled binary via assert_cmd.
  Tests pre-TUI behaviour: argument validation, error exit codes, stderr messages.
  No raw socket opened — only error paths that exit before capture starts.
  Run by: cargo test (in tests/ directory)
  CI: ✅ always runs

Tier 3 — TUI (headless)
  Constructs App with MockPacketSource and TestBackend.
  Tests TUI rendering, key events, status bar content, packet list population.
  No subprocess, no terminal, no privilege.
  Run by: cargo test
  CI: ✅ always runs

Tier 4 — Privileged / Live (local only)
  Opens a real raw socket on loopback (lo).
  Injects crafted frames and verifies end-to-end capture.
  Tagged #[ignore]; run manually: sudo cargo test -- --ignored
  CI: ❌ skipped
```

---

## 6. Test Cases — UC-01 / R-01

### 6.0 — Implemented Test Index

Tests currently written and passing. Each test carries a `// Satisfies:` comment in source referencing its requirement ID.

| Requirement | Description | Tier | Test Function | File |
|---|---|---|---|---|
| R-01-01 | `--interface` flag present in CLI | 2 — CLI | `cli_help_flag` | `tests/cli.rs` |
| R-01-09 | `InterfaceNotFound` error message format | 1 — Unit | `test_interface_not_found_display` | `src/error.rs` |
| R-01-10 | `PermissionDenied` message mentions sudo / CAP_NET_RAW | 1 — Unit | `test_permission_denied` | `src/error.rs` |
| R-01-11 | `NoInterfaces` error message format | 1 — Unit | `test_no_interfaces` | `src/error.rs` |
| — | Unknown flags rejected (CLI robustness) | 2 — CLI | `cli_unknown_flag` | `tests/cli.rs` |
| — | Version output (bonus) | 2 — CLI | `cli_version_flag` | `tests/cli.rs` |

To find all tests covering a given requirement:
```bash
grep -r "Satisfies: R-01-09" packet_sniffer/src packet_sniffer/tests
```

---

### R-01-01 — `--interface` flag accepted by the CLI

**Tier:** 1 — Unit (arg parsing)

| # | Input | Expected | Notes |
|---|---|---|---|
| 01-01-a | `--interface eth0` | `Args { interface: Some("eth0") }` | Happy path |
| 01-01-b | (no flags) | `Args { interface: None }` | Missing flag → None, not error |

Framework: `#[test]`, parse `Args` directly with `clap`'s `try_parse_from`.

---

### R-01-02 — Valid `--interface` skips selection prompt

**Tier:** 1 — Unit (App state machine)

| # | Setup | Expected |
|---|---|---|
| 01-02-a | `Args { interface: Some("eth0") }`, `InterfaceProvider` mock returns `["eth0", "lo"]` | `App::initial_mode()` returns `AppMode::Capturing`, not `AppMode::SelectInterface` |
| 01-02-b | `Args { interface: Some("eth0") }`, mock confirms eth0 exists | No prompt widget rendered in first `TestBackend` frame |

Framework: `mockall` for `InterfaceProvider`, `TestBackend` for rendering assertion.

---

### R-01-03 — No `--interface` flag shows a numbered selection prompt

**Tier:** 1 — Unit; 3 — TUI

| # | Setup | Expected |
|---|---|---|
| 01-03-a | `Args { interface: None }`, mock returns 2 interfaces | `App::initial_mode()` returns `AppMode::SelectInterface` |
| 01-03-b | Render App in `SelectInterface` mode | `TestBackend` buffer contains a prompt widget |

---

### R-01-04 — Selection prompt lists interfaces with sequential numbers

**Tier:** 3 — TUI snapshot

| # | Setup | Expected |
|---|---|---|
| 01-04-a | Mock returns `["eth0", "wlan0", "lo"]` | Snapshot contains `"1. eth0"`, `"2. wlan0"`, `"3. lo"` in order |
| 01-04-b | Mock returns single interface `["eth0"]` | Snapshot contains only `"1. eth0"` |

Framework: `insta::assert_snapshot!` on `TestBackend::buffer().content()`.

**Snapshot review:** run `cargo insta review` after any TUI layout change to approve updated snapshots. Snapshots are committed to the repository alongside test code.

---

### R-01-05 — Raw capture session opened with promiscuous mode

**Tier 1 — Unit (constructor call verification):**

| # | Setup | Expected |
|---|---|---|
| 01-05-a | `RawSocketSource::open("eth0")` called via mock `SocketFactory` | Mock verifies that `set_promiscuous(true)` was called before returning the source |

Framework: `mockall` on a `SocketFactory` trait that `RawSocketSource` uses internally.

**Tier 4 — Privileged integration (`#[ignore]`):**

| # | Setup | Expected |
|---|---|---|
| 01-05-b | Open `RawSocketSource` on `lo`, inject a frame via a second raw socket | Source yields the injected frame within 500 ms |

Run: `sudo cargo test test_raw_socket_loopback -- --ignored`

---

### R-01-06 — TUI launches and packet list populates

**Tier:** 3 — TUI

| # | Setup | Expected |
|---|---|---|
| 01-06-a | `MockPacketSource` with 3 fixture frames, tick app 3 times | `app.packet_buffer().len() == 3` |
| 01-06-b | Same setup, render to `TestBackend` | Buffer contains 3 packet rows |
| 01-06-c | `MockPacketSource::empty()`, render immediately | Packet list widget rendered (but empty); no panic |

---

### R-01-07 — Status bar shows interface name and "capturing"

**Tier:** 3 — TUI snapshot

| # | Setup | Expected |
|---|---|---|
| 01-07-a | App launched on interface `"eth0"` | Snapshot contains `"eth0"` and `"capturing"` (case-insensitive) in the status bar region |
| 01-07-b | App launched on interface `"wlan0"` | Snapshot contains `"wlan0"` |

Framework: `insta`, render one frame, assert on specific terminal rows known to be the status bar.

---

### R-01-08 — `q` exits with code 0

**Tier 1 — Unit (key handler):**

| # | Input | Expected |
|---|---|---|
| 01-08-a | Send `KeyEvent { code: KeyCode::Char('q'), .. }` to App | `app.should_quit()` returns `true` |

**Tier 4 — Privileged process (`#[ignore]`):**

| # | Setup | Expected |
|---|---|---|
| 01-08-b | Spawn binary with `--interface lo`, wait for TUI, send `q` via `expectrl` PTY | Process exits with code 0 |

---

### R-01-09 — Non-existent interface → stderr error, non-zero exit, no TUI

**Tier:** 2 — CLI / Process

| # | Command | Expected |
|---|---|---|
| 01-09-a | `packet_sniffer --interface zzz_no_such_iface` | Exit code ≠ 0; stderr contains `"zzz_no_such_iface"` or `"not found"` / `"does not exist"`; no TUI escape sequences on stdout |
| 01-09-b | Error message language | stderr message is human-readable and references the interface name |

Framework: `assert_cmd` + `predicates::str::contains`.

```rust
Command::cargo_bin("packet_sniffer")?
    .arg("--interface")
    .arg("zzz_no_such_iface")
    .assert()
    .failure()
    .stderr(predicate::str::contains("zzz_no_such_iface"));
```

**No privilege required** — the interface lookup fails before any raw socket is opened.

---

### R-01-10 — Privilege error → helpful message mentioning `sudo`, exit before TUI

**Tier:** 2 — CLI / Process

| # | Setup | Expected |
|---|---|---|
| 01-10-a | Run binary as unprivileged user with `--interface lo` (lo always exists) | Exit code ≠ 0; stderr contains `"sudo"` or `"CAP_NET_RAW"` or `"permission"`; no TUI escape sequences on stdout |

**Precondition:** test runner must be unprivileged (no `CAP_NET_RAW`). In CI this is always true. Locally, do not run this test with `sudo`.

Framework: `assert_cmd`. The test should assert the process fails; if the test runner accidentally has `CAP_NET_RAW`, the process would succeed and the assertion would fail — this serves as a signal to the developer.

---

### R-01-11 — No interfaces available → error, exit without TUI

**Tier:** 1 — Unit (via mock)

| # | Setup | Expected |
|---|---|---|
| 01-11-a | `InterfaceProvider` mock returns `Ok(vec![])` (empty list) | App returns an error before entering TUI; error type is `NoInterfacesAvailable` |
| 01-11-b | Same, but check error message string | Message contains `"no"` and `"interface"` (case-insensitive) |

**Why not Tier 2?** Getting a real system to return zero interfaces is impractical. The unit test with a mock is sufficient — the branch is a single `if interfaces.is_empty()` guard, fully exercised by the mock.

---

## 7. Running Tests

### Local (unprivileged) — CI equivalent

```bash
cargo test
```

Runs Tiers 1, 2, and 3. This is what CI runs.

### Local (privileged) — full suite

```bash
# Build first so sudo uses the same binary
cargo build

# Grant the test binary cap_net_raw instead of running everything as root
sudo setcap cap_net_raw+ep target/debug/deps/packet_sniffer_*

# Run only the ignored (privileged) tests
cargo test -- --ignored
```

Alternatively, if `setcap` is impractical on your setup:

```bash
sudo -E cargo test -- --ignored
```

(`-E` preserves `CARGO_HOME`, `RUSTUP_HOME`, etc.)

### Snapshot review (after TUI layout changes)

```bash
cargo insta review
```

Approve or reject changed snapshots. Approved snapshots are committed with the code change.

---

## 8. CI Configuration (GitHub Actions)

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - name: Run tests (unprivileged)
        run: cargo test
        # Tier 4 (#[ignore]) tests are deliberately excluded.
        # Run them locally with: sudo cargo test -- --ignored
```

---

## 9. Future Coverage

This document will be extended as each use case is released:

| Release | UC | Requirements | Test Plan Status |
|---|---|---|---|
| v0.1 | UC-01 | R-01-01 – R-01-11 | ✅ This document |
| v0.2 | UC-02 | R-02-01 – R-02-10 | Pending |
| v0.3 | UC-03 | R-03-01 – R-03-11 | Pending |
| v0.4 | UC-04 | R-04-01 – R-04-08 | Pending |
| v0.5 | UC-05 | R-05-01 – R-05-10 | Pending |
| v0.6 | UC-06 | R-06-01 – R-06-12 | Pending |
| v0.7 | UC-07 | R-07-01 – R-07-13 | Pending |

Filter grammar (R-FG-01 – R-FG-04) will be tested as part of UC-05 / UC-06.
