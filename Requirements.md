# Requirements

This document contains the software requirements for `packet_sniffer`, derived from the [Use Cases](Use-Cases). Each requirement is concise, human-readable, and testable. Requirements are grouped by the use case that drove them.

**Note: These requirements are subject to change through the development process when required**
> **Derivation basis:** Use Cases UC-01 through UC-07, reviewed 2026-02-15.

---

## TUI Structure

These requirements establish the fundamental layout and apply across multiple use cases.

**R-TUI-01** — The TUI shall use a vertical split layout: the packet list shall occupy the left panel and the detail pane shall occupy the right panel.

**R-TUI-02** — The detail pane shall be hidden when no packet is highlighted. It shall become visible and populate when the user navigates to any packet in the list.

**R-TUI-03** — The statistics panel shall be visible by default when the TUI launches.

**R-TUI-04** *(TBD)* — The TUI shall remain fully functional at a minimum terminal width of **[N] columns** and **[M] rows**; below this threshold the tool shall display a warning and may degrade gracefully.

**R-TUI-05** — The statistics panel shall be positioned in the lower portion of the left column, below the packet list. The detail pane shall occupy the full height of the right column.

**R-TUI-06** — The TUI shall maintain a two-pane keyboard focus model: the packet list and the detail pane. Focus begins on the packet list at launch. Pressing `Tab` shall move focus to the detail pane when it is visible; arrow keys and `j`/`k` shall then scroll the detail pane rather than the packet list. Pressing `Esc` shall return focus to the packet list. When the detail pane is hidden (no packet highlighted), `Tab` shall have no effect.

---

## UC-01: Launch and Start Capture

### CLI

**R-01-01** — The tool shall accept an optional `--interface <name>` flag.

**R-01-02** — When `--interface <name>` is provided and the interface is valid, the tool shall start capture on that interface without showing a selection prompt.

### Interface Selection

**R-01-03** — When `--interface` is not provided, the tool shall enumerate all available network interfaces and present a numbered selection prompt before launching the TUI.

**R-01-04** — The selection prompt shall list each interface by name with a unique sequential number.

### Capture Session

**R-01-05** — After an interface is determined, the tool shall open a raw packet capture session on that interface, capturing all frames (using promiscuous mode where required by the interface type).

### TUI Launch

**R-01-06** — The TUI shall launch after the capture session is opened and the packet list shall begin populating with incoming packets in real time.

**R-01-07** — The status bar shall display the active interface name and a "capturing" indicator for the duration of the session.

**R-01-08** — Pressing `q` while the TUI is running shall stop the capture session and exit the tool with exit code 0.

### Error Handling

**R-01-09** — If `--interface <name>` names an interface that does not exist, the tool shall print an error to stderr and exit with a non-zero exit code; the TUI shall not launch.

**R-01-10** — If the process lacks the privileges required to open a raw socket (e.g., `CAP_NET_RAW`), the tool shall print an error message that recommends `sudo` or capability configuration, then exit before launching the TUI.

**R-01-11** — If no network interfaces are available on the system, the tool shall print an error message and exit without launching the TUI.

---

## UC-02: Browse Live Packet List

**R-02-01** — The packet list shall auto-scroll to show the most recently captured packet by default.

**R-02-02** — Each row shall display: packet number, timestamp (relative to capture start), source address, destination address, protocol, length in bytes, and a brief info field (e.g., ports, flags, ICMP type). Source and destination addresses shall be displayed as MAC addresses when only L2 is parsed; when L3 is available, IP addresses shall be shown instead.

**R-02-03** — New packets shall be appended to the bottom of the list as they arrive.

**R-02-04** — Pressing the up/down arrow keys or `j`/`k` shall scroll the packet list.

**R-02-05** — When the user scrolls away from the newest entry, auto-scroll shall pause.

**R-02-06** — Pressing `End` or `G` shall resume auto-scroll to the latest packet.

**R-02-07** — When the terminal is resized, the packet list shall reflow to fill the available space.

**R-02-08** — The in-memory packet buffer shall be capped at a configurable maximum; when the buffer is full, the oldest packets shall be evicted.

**R-02-09** — Column widths shall adapt to terminal width; columns may be truncated on narrow terminals.

**R-02-10** — The packet list shall remain scrollable at high capture rates.

---

## UC-03: Inspect Packet Detail

**R-03-01** — The detail pane shall update automatically to reflect the currently highlighted packet as the user navigates the packet list; no explicit selection key is required.

**R-03-02** — The detail pane shall display an Ethernet (L2) section with source MAC, destination MAC, and EtherType.

**R-03-03** — The detail pane shall display an IP (L3) section with IP version, source IP, destination IP, TTL, protocol, header length, total length, and fragmentation flags.

**R-03-04** — The detail pane shall display an L4 section: for TCP, ports, flags, sequence number, and acknowledgment number; for UDP, ports; for ICMP, type and code.

**R-03-05** — The detail pane shall display an application (L7) section with payload size, a port-heuristic protocol label, and a hex/ASCII dump of the payload.

**R-03-06** — The L7 protocol label shall be derived solely from well-known port numbers; deep packet inspection shall not be performed.

**R-03-07** — Payloads exceeding the display limit shall be truncated with an indicator of the total payload size.

**R-03-08** — For packets that cannot be fully parsed, the detail pane shall display all successfully parsed fields and include a note indicating where parsing stopped.

**R-03-09** — The user shall be able to scroll within the detail pane when its content exceeds the pane height.

**R-03-10** — Pressing `Esc` while keyboard focus is in the detail pane shall return focus to the packet list.

**R-03-11** — Auto-scroll shall not move the keyboard-controlled highlight; the detail pane shall continue to reflect the user-selected packet while new packets arrive.

---

## UC-04: View Traffic Statistics

**R-04-01** — The statistics panel shall refresh automatically at an interval of at most 1 second.

**R-04-02** — The statistics panel shall display throughput as packets/sec and bytes/sec computed over a rolling 1-second window.

**R-04-03** — The statistics panel shall display the total packets captured and total bytes captured since session start.

**R-04-04** — The statistics panel shall display a protocol breakdown showing each observed protocol as a percentage of total traffic, with an "Other" bucket for unclassified frames.

**R-04-05** — The statistics panel shall display the top N source IP addresses by packet count, where N is configurable with a default of 5.

**R-04-06** — Non-IP frames shall not appear in the top-talker list and shall be counted under "Other" in the protocol breakdown.

**R-04-07** — Pressing `s` shall toggle the statistics panel off when visible and on when hidden, without affecting capture or other panels.

**R-04-08** — All statistics shall be session-scoped and shall initialize to zero at launch.

---

## Filter Grammar

This grammar is shared by UC-05 (startup filter flags) and UC-06 (live TUI filter bar).

**R-FG-01** — A filter expression consists of zero or more space-separated clauses. All clauses are implicitly ANDed; no boolean operators (`and`, `or`, `not`) are supported.

**R-FG-02** — Valid clause types are:
- `host <addr>` — matches packets whose source or destination IP equals `<addr>` (IPv4 dotted-decimal notation)
- `port <num>` — matches packets involving TCP or UDP port `<num>` (integer in range 1–65535)
- `proto <name>` — matches packets of the specified protocol; valid values are `tcp`, `udp`, `icmp`, `arp`

**R-FG-03** — An empty expression (no clauses) matches all packets and is equivalent to no filter being active.

**R-FG-04** — An expression containing any unrecognized keyword, malformed value, or out-of-range port number shall be rejected as invalid; the tool shall not accept it at startup (see R-05-08) or in the live filter bar (see R-06-09).

---

## UC-05: Apply Startup Filters

**R-05-01** — The tool shall accept `--host <addr>` to restrict capture to packets whose source or destination IP matches `<addr>`.

**R-05-02** — The tool shall accept `--port <num>` to restrict capture to packets involving TCP or UDP port `<num>`.

**R-05-03** — The tool shall accept `--proto <name>` to restrict capture to the specified protocol; valid values are `tcp`, `udp`, `icmp`, and `arp`.

**R-05-04** — When multiple startup filter flags are provided, they shall be ANDed; only packets matching all active flags shall be captured.

**R-05-05** — The status bar shall display the active startup filter expression for the duration of the session.

**R-05-06** — Statistics shall reflect only traffic that passes the startup filters when startup filters are active.

**R-05-07** — Startup filters shall be immutable after the session starts; changing them requires restarting the tool.

**R-05-08** — Invalid filter values (e.g., `--port abc`, `--proto unknown`) shall cause the tool to print a validation error and exit before launching the TUI.

**R-05-09** — Running with no filter flags (or with `--all`) shall capture all traffic without restriction.

**R-05-10** — The startup filter flags implement the grammar defined in the [Filter Grammar](#filter-grammar) section; `--host <addr>` is equivalent to the clause `host <addr>`, `--port <num>` to `port <num>`, and `--proto <name>` to `proto <name>`.

---

## UC-06: Apply Live TUI Filter

**R-06-01** — Pressing `/` shall open a filter input bar at the bottom of the TUI.

**R-06-02** — The filter input bar shall display a `Filter:` prompt and accept filter expressions conforming to the grammar defined in the [Filter Grammar](#filter-grammar) section.

**R-06-03** — As the user types, the packet list shall update in real time to show only packets matching the current expression.

**R-06-04** — The live filter shall be evaluated against the entire in-memory buffer, including packets captured before the filter was opened.

**R-06-05** — Pressing `Enter` shall confirm the filter, close the input bar, and keep the filter active.

**R-06-06** — The status bar shall show the active live filter expression when one is set.

**R-06-07** — Pressing `Esc` in the filter bar shall discard the in-progress input and restore the previously active filter (or no filter) unchanged.

**R-06-08** — Submitting an empty expression shall clear the active live filter and restore the full buffered packet list.

**R-06-09** — Submitting an invalid expression shall display an inline error in the filter bar and leave the previous filter unchanged.

**R-06-10** — The live filter shall not affect statistics; statistics shall always reflect all captured traffic.

**R-06-11** — When both a startup filter and a live filter are active, a packet shall be displayed only if it satisfies both.

**R-06-12** — Live filter re-evaluation on each keystroke shall be debounced or rate-limited to prevent perceptible lag on large buffers.

---

## UC-07: Export Session Log

**R-07-01** — The tool shall accept `--output <path>` at startup to enable streaming export; packets shall be written to the file continuously as they are captured.

**R-07-02** — Pressing `e` while the TUI is running shall open an export prompt asking for an output file path.

**R-07-03** — The export prompt shall default the path to `packet_sniffer_<timestamp>.log` in the current working directory.

**R-07-04** — Export shall support two formats: human-readable text (`.log`) and JSON (`.json`), selected by file extension or an explicit `--format` flag.

**R-07-05** — Each exported packet record shall contain the same fields as the detail pane (UC-03): all parsed layer fields.

**R-07-06** — The export file shall include session metadata: interface name, session start time, total packets captured, and active startup filters.

**R-07-07** — After a TUI-triggered export, the status bar or overlay shall display a confirmation message showing the packet count and output path.

**R-07-08** — Export shall not interrupt or pause the active capture session.

**R-07-09** — Exported records shall include all packets in the in-memory buffer regardless of any active live filter. Packets evicted from the buffer due to the cap (R-02-08) are permanently lost and will not appear in the export.

**R-07-10** — When `--output` is combined with startup filters, only packets that pass the startup filters shall appear in the export file.

**R-07-11** — If the output path already exists, the tool shall automatically append a numeric or timestamp suffix to the filename to avoid overwriting the existing file.

**R-07-12** — For streaming export, the output file shall be flushed periodically so data is recoverable if the tool is terminated unexpectedly.

**R-07-13** — If the tool lacks write permission to the output path, it shall display an error in the TUI status bar and shall not create the file.

---

## Future Questions

These items were deferred because they require implementation experience or are not blocking for the current architecture phase. They should be resolved before implementing the relevant feature.

**FQ-01 — Mid-session interface failure (UC-01):** If the capture interface becomes unavailable mid-session (e.g., cable unplugged, Wi-Fi disconnects), should the tool exit with a non-zero code, display an error in the status bar and pause capture, or attempt to reopen the interface?

**FQ-02 — Additional scroll keys in packet list (UC-02):** Should `Page Up`, `Page Down`, and `Home` be supported in the packet list in addition to arrow keys and `j`/`k` (see R-02-04)?

**FQ-03 — Loopback and virtual interface inclusion (UC-01):** Should the interface selection prompt (R-01-03) include loopback (`lo`) and virtual interfaces, or should they be filtered out?

**FQ-04 — Export format fallback (UC-07):** When `--output` specifies a path with an unrecognized extension (neither `.log` nor `.json`), what format should be used — default to text, emit an error and exit, or require an explicit `--format` flag (see R-07-04)?

**FQ-05 — Packet row coloring (UC-02):** Should rows in the packet list be colored by protocol (e.g., TCP blue, UDP green)? If so, is this in scope for any of the current releases (v0.1–v0.7)?

**FQ-06 — Configuration mechanism for buffer cap and top-N (UC-02, UC-04):** R-02-08 (buffer cap) and R-04-05 (top-N talkers) are described as configurable. Should they be CLI flags (e.g., `--buffer-size`, `--top-n`), a config file, or compile-time constants? What are the default values?
