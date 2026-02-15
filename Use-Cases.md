# Use Cases

This document describes the use cases for `packet_sniffer`. Use cases are written before requirements and serve as the basis for deriving them. Each use case represents a shippable increment of functionality.

## Tool Overview

`packet_sniffer` is a live-capture-only TUI packet sniffer targeting network layers L2–L7. It provides an interactive terminal interface with a packet list, detail pane, and statistics panel.

---

## UC-01: Launch and Start Capture

**Release:** v0.1

**Actor:** Network operator / developer

**Preconditions:**
- The `packet_sniffer` binary is installed and accessible on `$PATH`.
- The user has sufficient privileges to open a raw socket on the target interface (e.g., `root` or `CAP_NET_RAW`).
- At least one network interface is available on the system.

**Main Flow:**
1. User invokes `packet_sniffer` from the terminal, optionally specifying an interface with `--interface <name>` (e.g., `--interface eth0`).
2. If no interface is specified, the tool lists all available network interfaces with a numbered prompt and the user selects one.
3. If `--interface` was specified, the tool validates that the named interface exists and is accessible; no selection prompt is shown.
4. The tool opens a raw capture session on the selected interface.
5. The TUI launches and the packet list begins populating with live traffic.
6. A status bar displays the active interface name and a "capturing" indicator.

**Postconditions:**
- A live capture session is active on the selected interface.
- The TUI is visible and responsive.
- Packets are being received and displayed in real time.

**Notes / Edge Cases:**
- If the specified interface does not exist, the tool prints an error and exits with a non-zero code before launching the TUI.
- If the user lacks privileges, the tool prints a clear error message suggesting `sudo` or capability configuration and exits.
- If no interfaces are found at all, the tool exits with an appropriate error.
- The tool captures all traffic on the interface (promiscuous mode may be required for full visibility depending on interface type).
- The user may press `q` at any time while the TUI is running to stop capture and exit cleanly. `q` is the global quit keybind and is reserved for this purpose throughout all TUI states.

---

## UC-02: Browse Live Packet List

**Release:** v0.2

**Actor:** Network operator / developer

**Preconditions:**
- UC-01 is complete; a live capture session is active and the TUI is running.

**Main Flow:**
1. The TUI displays a scrollable packet list panel that auto-scrolls to show the latest captured packet.
2. Each row in the list shows a per-packet summary line, including:
   - Packet number (sequential, session-scoped)
   - Timestamp (relative to capture start)
   - Source address (MAC or IP depending on highest parsed layer)
   - Destination address
   - Protocol (e.g., TCP, UDP, ARP, ICMP)
   - Packet length in bytes
   - Brief info field (e.g., port numbers, flags, ICMP type)
3. New packets are appended to the bottom of the list as they arrive.
4. User presses arrow keys (or `j`/`k`) to scroll through the list; auto-scroll pauses when the user moves focus away from the newest entry.
5. User presses `End` (or `G`) to resume auto-scroll to the latest packet.
6. User can resize the terminal window; the packet list reflows to fill the available space.

**Postconditions:**
- The user can see all packets captured so far and observe new packets arriving in real time.
- Scroll position is preserved when auto-scroll is paused.

**Notes / Edge Cases:**
- On high-traffic interfaces, the list may grow very large; the tool should cap the in-memory packet buffer (e.g., last N packets) to avoid unbounded memory growth. The cap is configurable or has a sensible default.
- Column widths should adapt to terminal width; narrow terminals may truncate some columns.
- The list remains usable (scrolling continues to work) even when capture rate is very high.

---

## UC-03: Inspect Packet Detail

**Release:** v0.3

**Actor:** Network operator / developer

**Preconditions:**
- UC-02 is complete; the packet list is visible and contains at least one packet.

**Main Flow:**
1. The detail pane updates automatically to show the protocol breakdown of the currently highlighted packet as the user navigates the list with arrow keys (or `j`/`k`). No explicit selection key is required.
2. The detail pane (below or beside the list) shows a full protocol breakdown of the highlighted packet.
3. The breakdown is structured by layer:
   - **L2 – Ethernet**: source MAC, destination MAC, EtherType
   - **L3 – IP**: version, source IP, destination IP, TTL, protocol, header length, total length, fragmentation flags
   - **L4 – TCP/UDP/ICMP**: ports (TCP/UDP), flags (TCP), sequence/ack numbers (TCP), ICMP type/code
   - **L7 – Application (port heuristic)**: payload size; best-effort protocol hint based on well-known port numbers (e.g., "HTTP" if dst/src port 80); raw hex/ASCII dump of payload
4. User can scroll within the detail pane if the content exceeds the pane height.
5. User presses `Esc` to return keyboard focus to the packet list.

**Postconditions:**
- The detail pane shows the complete parsed protocol breakdown for the selected packet.
- Focus returns cleanly to the packet list after dismissal.

**Notes / Edge Cases:**
- Packets that cannot be fully parsed (malformed frames, unknown protocols) display as much information as possible, with a note indicating the parsing limit.
- The detail pane always reflects the currently highlighted packet in the list. Auto-scroll does not move the keyboard-controlled highlight; the user retains control of which packet is shown while new packets continue to arrive.
- The L7 protocol hint is port-based, not derived from deep packet inspection. A packet to port 80 carrying WebSocket or gRPC traffic will still be labeled "HTTP."
- Very large payloads are truncated in the display with an indicator of the total payload size.

---

## UC-04: View Traffic Statistics

**Release:** v0.4

**Actor:** Network operator / developer

**Preconditions:**
- UC-01 is complete; a live capture session is active.

**Main Flow:**
1. The TUI includes a statistics panel (sidebar or bottom bar) that updates in real time.
2. The statistics panel displays:
   - **Throughput**: packets/sec and bytes/sec (rolling 1-second window)
   - **Total counts**: total packets captured, total bytes captured since session start
   - **Protocol mix**: percentage breakdown by protocol (e.g., TCP 62%, UDP 30%, ARP 5%, Other 3%)
   - **Top talkers**: top N source IP addresses by packet count or byte volume (N configurable, default 5)
3. Statistics refresh automatically (e.g., every 1 second) without user interaction.
4. User can press a keybind (e.g., `s`) to toggle the statistics panel on/off to reclaim screen space.

**Postconditions:**
- The user has a real-time quantitative view of network activity.
- The statistics panel can be shown or hidden without affecting capture.

**Notes / Edge Cases:**
- On startup, counts begin at zero and grow monotonically for the session.
- Top-talker tracking may be skipped for non-IP frames (e.g., raw ARP or unknown EtherTypes), which are counted under "Other."
- Statistics are session-scoped and reset if the tool is restarted.

---

## UC-05: Apply Startup Filters

**Release:** v0.5

**Actor:** Network operator / developer

**Preconditions:**
- `packet_sniffer` binary is available.
- The user knows the filter criteria they want to apply before starting capture.

**Main Flow:**
1. User invokes `packet_sniffer` with one or more filter flags:
   - `--host <addr>` — show only packets where source or destination IP matches `<addr>`
   - `--port <num>` — show only packets involving TCP or UDP port `<num>`
   - `--proto <name>` — show only packets of the specified protocol (e.g., `tcp`, `udp`, `icmp`, `arp`)
2. Multiple flags may be combined; combined flags are ANDed together (e.g., `--host 10.0.0.1 --port 443` shows only HTTPS traffic to/from that host).
3. The tool launches with the filters active; the status bar displays the active filter expression.
4. Only packets matching all active startup filters are captured and shown in the packet list.
5. Statistics (UC-04) reflect only the filtered traffic.

**Postconditions:**
- The capture session and display are limited to packets matching the startup filter(s).
- The active filter is visible to the user in the status bar throughout the session.

**Notes / Edge Cases:**
- Invalid filter values (e.g., `--port abc`, `--proto unknown`) cause the tool to print a validation error and exit before launching the TUI.
- Startup filters cannot be changed once the session is running; the user must restart to apply different startup filters (live filtering is handled by UC-06).
- An explicit `--all` flag or running with no filter flags captures all traffic.
- The startup filter flags (`--host`, `--port`, `--proto`) use the same underlying filter grammar as the live TUI filter in UC-06; `--host <addr>` is equivalent in meaning to entering `host <addr>` in the live filter bar.

---

## UC-06: Apply Live TUI Filter

**Release:** v0.6

**Actor:** Network operator / developer

**Preconditions:**
- UC-01 is complete; the TUI is running with an active capture session.
- Packets are visible in the packet list.

**Main Flow:**
1. User presses `/` (or a designated keybind) to open the filter input bar at the bottom of the TUI.
2. The input bar displays a prompt (e.g., `Filter: `) and the user types a filter expression (e.g., `tcp`, `host 192.168.1.1`, `port 443`).
3. As the user types, the packet list updates in real time to show only packets matching the current expression (live filtering).
4. User presses `Enter` to confirm the filter; the input bar closes and the filter remains active.
5. The status bar displays the active live filter expression.
6. User presses `Esc` in the input bar to cancel without changing the current filter.
7. User opens the filter bar again and clears the expression (empty input + `Enter`) to remove the live filter and show all packets.

**Postconditions:**
- The packet list shows only packets matching the live filter (or all packets if the filter is cleared).
- The active filter expression is shown in the status bar.
- Capture continues uninterrupted regardless of filter changes.

**Notes / Edge Cases:**
- The live filter applies to the in-memory packet buffer (all packets captured so far in the session), not just newly arriving ones — so filtering reveals historical packets as well.
- Invalid or unrecognized filter expressions show an inline error message and leave the previous filter unchanged.
- Live filters do not affect statistics (statistics always reflect all captured traffic) unless a future requirement explicitly scopes them.
- If both a startup filter (UC-05) and a live filter (UC-06) are active, both must match for a packet to be displayed.
- Live filter re-evaluation runs across the entire in-memory buffer on each keystroke; on high-traffic interfaces with large buffers this may introduce perceptible latency, and the implementation should debounce or rate-limit re-evaluation accordingly.

---

## UC-07: Export Session Log

**Release:** v0.7

**Actor:** Network operator / developer

**Preconditions:**
- UC-01 is complete; a capture session has been running and at least one packet has been captured.
- The user has write permission to the target output path.

**Main Flow:**
1. User presses a keybind (e.g., `e`) or passes `--output <path>` at startup to trigger export.
2. If triggered from the TUI, a prompt asks for the output file path (defaulting to `packet_sniffer_<timestamp>.log` or `.json` in the current directory).
3. User confirms the path (or accepts the default) and presses `Enter`.
4. The tool writes a log file containing:
   - Session metadata: interface name, start time, total packets captured, active filters
   - A record for each captured packet with the same fields shown in the detail pane (UC-03)
   - Format is either human-readable text or JSON, selected by file extension or a `--format` flag
5. The TUI displays a brief confirmation message (e.g., `Exported 1024 packets to capture.json`) and capture continues.
6. If `--output <path>` was specified at startup, packets are written to the file continuously as they are captured (streaming export).

**Postconditions:**
- A log file exists at the specified path containing the full session packet data.
- The capture session remains active after export (export does not stop capture).

**Notes / Edge Cases:**
- If the output path already exists, the tool prompts for confirmation before overwriting (or auto-appends a suffix to avoid collision).
- If write permission is denied, an error message is shown in the TUI status bar and the file is not created.
- For streaming export (`--output` at startup), the file is flushed periodically so that partial captures are recoverable if the tool is terminated unexpectedly.
- Exported records reflect all buffered packets regardless of any active live filter (UC-06) — the export is not narrowed by the current TUI display filter. Note: if the in-memory buffer is capped (see UC-02), only buffered packets are exported, not the complete captured history.
- When `--output` is combined with startup filters (UC-05), only packets matching the startup filters are captured and therefore written to the output file; the export reflects the filtered capture and is unaffected by any live filter (UC-06).
