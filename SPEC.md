# Terminal Lifecycle and Presence Protocol (`OSC 5377`) — Draft v1

**Identifier:** `OSC 5377` — KESS on a phone keypad, after the open Kessel terminal crates.  
**Status:** Draft v1. No number block is reserved.  
**Licence:** MIT OR Apache-2.0, at your option (this specification text, the reference implementation and the conformance vectors).  
**Reference implementation:** the [`osc-5377`](https://crates.io/crates/osc-5377) Rust crate, in this repository.  
**Conformance vectors:** [`vectors/`](https://github.com/AlakazamLabs/osc-5377/tree/main/vectors), JSON, with a README on running them from any language.  
**Feedback:** [issues](https://github.com/AlakazamLabs/osc-5377/issues) on this repository.

The key words **MUST**, **MUST NOT**, **SHOULD** and **MAY** are to be read as described in RFC 2119.

## 1. Motivation & Scope
Headless terminal servers, remote terminal sessions, and persistent PTY hosts keep terminal programs running across server restarts, in-place upgrades, zero-viewer periods, and multi-viewer handoffs. Existing terminal mechanisms leave three narrow gaps:
1. **Survival re-attach (`attached`):** When a terminal host restarts or upgrades beneath a still-running program at identical `(cols, rows)`, `SIGWINCH` does not fire, and mechanisms that announce a relaunched process do not apply because the process never exited.
2. **Viewer presence (`presence`):** When zero clients are viewing a headless terminal, a program has no way to pause cosmetic animations while continuing real work; single-window focus events (`CSI ? 1004 h`) cannot represent `0`, `1`, or `N` attached viewers.
3. **Same-size repaint (`repaint`):** When a second viewer takes over at identical `(cols, rows)`, `TIOCSWINSZ` emits no `SIGWINCH`, leaving hosts with no clean way to request a redraw without fake resize hacks.

`OSC 5377` defines one compact, extensible, host-to-program lifecycle protocol with independently negotiated features (`attached`, `presence`, `repaint`). Using one code with named subcommands minimizes parser dispatch entries and multiplexer passthrough rules without reserving a multi-number block.

## 2. Framing & Grammar (ABNF)
Sequences follow standard 7-bit OSC framing with **no literal spaces**:

```abnf
frame       = ESC "]" osc-num ";" verb *( ":" key "=" value ) terminator
ESC         = %x1B
osc-num     = "5377"                               ; KESS on a phone keypad
terminator  = ( %x1B %x5C ) / %x07                 ; ST (ESC \) or BEL
verb        = 1*24( lcalpha / DIGIT / "-" / "_" )
key         = 1*32( lcalpha / DIGIT / "-" / "_" )
value       = 1*64( ALPHA / DIGIT / "." / "_" / "," / "/" / "-" )
lcalpha     = %x61-7A                              ; a-z
```

- **Terminators:** Host → program frames **MUST** use 7-bit `ST` (`\x1b\\`). Program → host frames **MUST** be accepted with either `ST` (`\x1b\\`) or `BEL` (`\x07`).
- **Pre-allocation size bound:** Total frame length **including framing (`ESC ] 5377 ; ... ST`) MUST NOT exceed 1,024 bytes**. Parsers **MUST** enforce this cap before heap allocation and abort overlong frames cleanly until the next terminator or abort control (`CAN`/`SUB`/`ESC`).
- **Atomic validation:** Malformed syntax, duplicate keys within a frame, unknown verbs, overlong frames, or unsupported protocol versions **MUST** be rejected atomically (entire frame discarded with no partial state change).
- **Forward compatibility:** On valid, known verbs, receivers **MUST** ignore unknown optional `key=value` fields and unknown tokens inside comma-separated feature lists.

## 3. Directional Verbs & Semantics

Verbs are **strictly directional** to prevent reflection and echo loops:

| Direction | Verb | Purpose |
|---|---|---|
| **Program → Host** | `query` | Ask host for supported protocol version and features (does not subscribe). |
| **Program → Host** | `subscribe` | Replace active subscription set with requested features. |
| **Program → Host** | `unsubscribe` | Clear all active subscriptions immediately. |
| **Host → Program** | `capabilities` | Reply to `query` listing chosen version and supported features. |
| **Host → Program** | `subscribed` | Reply to `subscribe`/`unsubscribe` listing active granted intersection. |
| **Host → Program** | `attached` | Best-effort notice that the PTY survived a host restart/upgrade/reconnect. |
| **Host → Program** | `presence` | Current attached viewer count and active-focus bit. |
| **Host → Program** | `repaint` | Explicit soft-resync nudge requesting one full screen redraw. |

- **Hosts MUST NEVER answer** host→program verbs (`capabilities`, `subscribed`, `attached`, `presence`, `repaint`) if they appear on PTY stdout.
- **Programs MUST ignore** unsolicited, stale, unsubscribed, or program→host verbs appearing on PTY stdin (including pasted lookalikes) and **MUST NEVER** echo them back to stdout.

## 4. Negotiation, Versioning & Lifecycle Rules

1. **Capability query (Program → Host / Host → Program):**
   ```text
   Program → Host:  \x1b]5377;query:v=1[:nonce=<id>]\x1b\\
   Host → Program:  \x1b]5377;capabilities:v=1:features=attached,presence,repaint[:nonce=<id>]\x1b\\
   ```
   - `v` defaults to `1` if omitted. If the host does not support the requested version, it **MUST** stay silent (no reply).
   - `nonce` (optional, 1–32 chars in `[A-Za-z0-9._-]`) is echoed verbatim in the matching `capabilities` / `subscribed` reply so a program can correlate replies (a nonce correlates replies only; it does **not** authenticate stdout).
   - **Silent timeout fallback:** If no `capabilities` reply arrives within the program's startup probe window (recommended 200 ms), the program **MUST** assume `OSC 5377` is unavailable or disabled and proceed silently without retrying in a tight loop.
2. **Subscription (replacement semantics & idempotency):**
   ```text
   Program → Host:  \x1b]5377;subscribe:v=1:features=attached,presence[:nonce=<id>]\x1b\\
   Host → Program:  \x1b]5377;subscribed:v=1:features=attached,presence[:nonce=<id>]\x1b\\
   ```
   - `subscribe` **replaces** the entire active subscription set (not additive). Re-sending an identical `subscribe` is idempotent.
   - `features` in `subscribed` is the **intersection** of requested and host-supported features. If the intersection is empty (or `features=none` / `unsubscribe`), the host holds **no active subscription** and replies `subscribed:v=1:features=none` (only when reader consent is active).
   - When `presence` is in the granted intersection, the host **SHOULD** emit one current `presence` frame immediately after `subscribed` (subject to host privacy policy).
   - `unsubscribe` (`\x1b]5377;unsubscribe[:nonce=<id>]\x1b\\`) clears all subscriptions immediately.

## 5. Host → Program Event Specifications

### 5.1 `attached` (Terminal Survival & Re-Attach)
```text
\x1b]5377;attached:event=<adopt|upgrade|reconnect>:gen=<u64>:loss=<none|gap>:cols=<u16>:rows=<u16>\x1b\\
```
- `event`: `adopt` (new server adopted surviving PTY), `upgrade` (PTY host upgraded in place), or `reconnect` (transport re-established after drop).
- `gen`: durable, monotonically increasing per-PTY generation counter owned by the PTY host (starts at 1; persisted across upgrades/restarts). Programs deduplicate by rejecting `gen <= last_seen_gen`.
- `loss`: `none` only when the host verified unbroken output continuity; `gap` whenever bytes were dropped, overwritten by ring wrap, replayed from zero without a matching screen snapshot, or lost during upgrade.
- `cols`, `rows`: current PTY grid size (`u16`).
- **Delivery:** Best-effort; emitted only after adoption, registration, replay completion, and **reader revalidation** succeed.
- **Program behavior:** Re-emit transient state the host may have lost (for example the `OSC 2` title, the `OSC 7` working directory, and any status the program reported through other sequences); when `loss=gap`, re-assert terminal modes and perform a full repaint (preferring DEC 2026 `?2026h`/`?2026l`).

### 5.2 `presence` (Viewer Count & Focus)
```text
\x1b]5377;presence:viewers=<u32>:active=<0|1>:pseq=<u64>[:reason=<attach|detach|switch|reconnect>]\x1b\\
```
- `viewers`: aggregate count of attached viewers (`0` = headless, `>= 1` = attached).
- `active`: `1` if at least one viewer currently holds active focus/control; `0` if headless or passive-only.
- `pseq`: independent monotonic per-PTY presence counter (`u64`, starts at 1, scoped to the PTY lifetime; wraps never in practice; programs reject `pseq <= last_seen_pseq`). After `attached`, the host **SHOULD** emit a fresh `presence` frame with an incremented `pseq`.
- **Privacy & withholding:** Because viewer counts can reveal observation timing patterns, hosts **MAY** withhold `presence` (omitting it from `capabilities`, or capping reported values per policy). Payloads **MUST NOT** carry usernames, IPs, hostnames, or client identities.
- **Program behavior:** Retain latest `presence` state **independently** of `repaint` across arbitrary `read()` boundaries. Programs **MAY** throttle cosmetic animations when `viewers=0`, **MUST NOT** pause real work on `viewers=0`, and **MUST NOT** infer human attention, presence of a specific person, or authorization from `viewers`/`active`.

### 5.3 `repaint` (Explicit Soft-Resync Nudge)
```text
\x1b]5377;repaint:rseq=<u64>[:reason=<switch|resync|adopt>]\x1b\\
```
- `rseq`: independent monotonic per-PTY repaint counter (`u64`, starts at 1; programs reject `rseq <= last_seen_rseq`).
- **Program behavior:** Track pending repaint **independently** of `presence` across arbitrary `read()` boundaries; coalesce multiple `repaint` frames in a read batch into a single full-frame redraw (preferring DEC 2026 `?2026h`/`?2026l`).

## 6. Security, Reader Consent & Multiplexer Rules

1. **Output cannot establish reader consent (core rule):**
   - Untrusted program output (`cat`, `curl`, `git log`) writes to PTY stdout and can emit any byte sequence — including `query` or `subscribe`. Terminal flags such as `!ICANON` / `!ECHO` do **not** prove consent (interactive line editors such as zsh ZLE disable both `ICANON` and `ECHO`), prompt markers (`OSC 133 A`) can be printed or absent, and foreground process groups identify neither the writer nor the next reader.
   - Therefore, a host **MUST NOT** inject **any** `OSC 5377` bytes onto PTY stdin (including `capabilities` or `subscribed` replies) unless **independent host-side reader consent** is active for that PTY (for example: an explicitly configured/launched consumer, a host policy opt-in for a known TUI session, or a dedicated out-of-band channel). Where reader consent is unavailable or becomes uncertain (e.g. after child exec, shell handoff, or missed unsubscribe during downtime), the host **MUST stay silent** and invalidate any active subscription.
   - Where a host supports an out-of-band sideband for explicitly launched consumers, it **SHOULD** prefer that sideband over mixing lifecycle frames with user keystrokes on PTY stdin.
2. **Replay safety:** Buffered scrollback/ring replay **MUST NEVER** emit replies AND **MUST NEVER** create, modify, or renew subscriptions. Only frames that both **begin and end while live** (not replaying, not shutting down) may affect state. Partial frames across stream gaps **MUST** be discarded.
3. **Amplification & backpressure bounds:** Hosts **MUST** bound total outbound `OSC 5377` responses (`capabilities`/`subscribed` ≤ 4/sec), debounce `presence` (≥ 150 ms), rate-limit `repaint` (≤ 1/sec), and cap total queued unread notice bytes per PTY — coalescing or dropping stale pending `presence`/`repaint` notices before user keystrokes back up.
4. **Multiplexer nesting:** Each multiplexer **MUST** terminate `OSC 5377` negotiation per inner pane (never forwarding raw inner `subscribe` directly to an outer host), translate `gen`/`pseq`/`rseq` per inner pane, respect each inner pane's subscriptions, and compute inner `viewers`/`active` as the **union across all outer clients viewing that pane** (one hidden client **MUST NOT** override another visible client to `viewers=0`).

## 7. Status & Freezing Criteria
- **Status:** Draft. The draft may still change; implementations name the draft version they follow.
- **Note on number checks & compatibility:** Checking public docs (`xterm ctlseqs`, `control-codes.page`, `iTerm2`, `WezTerm`, `Mintty`, `Ghostty`, `Kitty`, `Contour`, `Foot`, `VTE`, `Superlogical`) shows **no known conflicting entry** for `5377` (and confirms Windows Terminal `9001` is CSI Win32 input mode, not OSC). Absence of a conflict is not a formal reservation; likewise, ECMA-48 §5.6 leaves OSC interpretation to participants (silent ignore of unknown numeric OSCs is prevailing modern emulator convention, not an ECMA-48 guarantee).
- **Freeze gate for `v=1`:** Keep status `Draft` until at least **two independent implementations** pass conformance vectors covering: echo/reflection rejection, shell handoff / reader invalidation, unsubscribe during downtime, split `ESC \` terminators, replay-boundary split queries, query/presence floods, failed in-place upgrade, quiet viewer count changes (`0↔1↔2`), and nested multi-client panes.
