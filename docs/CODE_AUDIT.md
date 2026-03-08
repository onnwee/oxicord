# Oxicord Code Audit & Improvement Findings

An audit of the oxicord codebase identifying bugs, improvement opportunities, and architectural observations.

---

## Table of Contents

1. [Bug Fixes (Implemented)](#1-bug-fixes-implemented)
2. [Architecture Improvements](#2-architecture-improvements)
3. [Error Handling](#3-error-handling)
4. [Performance](#4-performance)
5. [Dead Code & Cleanup](#5-dead-code--cleanup)
6. [Missing Configurability](#6-missing-configurability)

---

## 1. Bug Fixes (Implemented)

These issues were fixed in the accompanying commit.

### Image Height Mismatch Causing Text Overlap

**File:** `src/presentation/widgets/image_state.rs:128-141`

The `height()` method always prioritized the metadata-based `* 0.5` estimate over the protocol's actual `size_for()` calculation. The `* 0.5` factor assumes halfblocks (2 vertical pixels per cell), but for Sixel/Kitty protocols the correct ratio depends on the terminal's cell pixel dimensions. When the layout allocator used the estimate but the renderer used the protocol's real dimensions, images would overflow their allocated space and overlap with subsequent messages.

**Fix:** Reordered the priority so `protocol.size_for()` is checked first when available, falling back to the metadata estimate only during the loading phase before the protocol has been generated.

### Zellij Incorrectly Forced to Halfblocks

**File:** `src/presentation/widgets/image_state.rs:186-198`

The `is_inside_multiplexer()` check treated tmux and Zellij identically, forcing both to halfblocks. However, Zellij has had native Sixel support since v0.31.0 — it renders Sixel images itself rather than passing escape sequences through. tmux, by contrast, intercepts and corrupts graphics escape sequences.

**Fix:** Renamed to `is_inside_tmux()` and removed the Zellij environment variable checks. Zellij now uses its detected Sixel capability. Added a new `image_protocol` config option (`auto`, `sixel`, `kitty`, `halfblocks`) so users can override the protocol selection if needed.

---

## 2. Architecture Improvements

### HIGH: App Struct Complexity (65+ fields)

**File:** `src/presentation/ui/app.rs:86-147`

The `App` struct contains 65+ fields spanning gateway state, UI state, config values, notification channels, and pending data. The file itself is ~2285 lines with 60+ methods.

**Suggestion:** Extract into focused sub-components:

```rust
pub struct App {
    state: AppState,
    config: AppConfig,       // Single reference instead of copied fields
    gateway: GatewayState,   // gateway_client, gateway_rx, gateway_ready, connection_status
    ui: UiState,             // screen, focus, should_render, current_user_id
    pending: PendingData,    // pending_chat_state, pending_read_states, pending_channels, etc.
    services: AppServices,   // image_loader, clipboard_service, notification_*, markdown_service
}
```

### HIGH: Duplicate Config Fields

**File:** `src/presentation/ui/app.rs:66-82` vs `src/presentation/ui/app.rs:119-147`

The presentation `AppConfig` struct is copied field-by-field into `App`, creating 13 duplicate fields (`disable_user_colors`, `group_guilds`, `use_display_name`, `image_preview`, `timestamp_format`, `show_typing`, `internal_notifications`, `enable_animations`, `editor`, `theme`, `hide_blocked_completely`, `quick_switcher_order`). Every new config field must be added in both places plus the constructor.

**Suggestion:** Store `AppConfig` directly as a field in `App` rather than destructuring it. Access via `self.config.image_preview` instead of `self.image_preview`.

### MEDIUM: Verbose State Save Tuple Type

**File:** `src/presentation/ui/app.rs:132-139, 176-196`

The state persistence channel uses a complex inline tuple type that's defined twice:

```rust
mpsc::UnboundedSender<(
    Option<GuildId>,
    Option<ChannelId>,
    Vec<crate::domain::search::RecentItem>,
    Vec<crate::domain::search::RecentItem>,
    QuickSwitcherSortMode,
)>
```

**Suggestion:** Create a named struct:

```rust
struct StateSnapshot {
    guild_id: Option<GuildId>,
    channel_id: Option<ChannelId>,
    recents: Vec<RecentItem>,
    favorites: Vec<RecentItem>,
    sort_mode: QuickSwitcherSortMode,
}
```

---

## 3. Error Handling

### HIGH: Lock Poisoning Panics

**File:** `src/infrastructure/discord/identity.rs:164, 173`

```rust
self.properties.read().unwrap().clone()
self.header_cache.read().unwrap().clone()
```

`RwLock::read().unwrap()` will panic if the lock has been poisoned (i.e., a thread panicked while holding a write lock). In a long-running TUI app where the gateway runs on separate threads, a transient panic could cascade into a full crash.

**Suggestion:** Use `.read().expect("lock poisoned")` with context, or better, handle the error gracefully with `.map_err()`.

### HIGH: Silent ID Parse Failures

**File:** `src/domain/entities/message.rs:33`

```rust
Self(value.parse().unwrap_or(0))
```

Parsing a message ID that fails silently returns `0`, which is a valid Discord snowflake that could cause data corruption (e.g., selecting the wrong message, incorrect cache lookups).

**Suggestion:** Return `Result<Self, ParseError>` or at minimum log a warning.

### MEDIUM: Lock Held During Serialization

**File:** `src/infrastructure/discord/identity.rs:136-148`

`update_build_number()` holds a write lock while performing `serde_json::to_string()` and Base64 encoding. If serialization is slow or fails, other threads are blocked.

**Suggestion:** Serialize before acquiring the write lock:

```rust
let json = serde_json::to_string(&*props)?;
let header = general_purpose::STANDARD.encode(json);
let mut cache = self.header_cache.write()?;
*cache = header;
```

### MEDIUM: Silent Codec Parse Failures

**File:** `src/infrastructure/discord/gateway/codec.rs:202-273`

Multiple `.ok()?` calls silently discard malformed gateway data without logging. When Discord changes their payload format, debugging becomes nearly impossible.

**Suggestion:** Add `tracing::warn!` before returning `None` on parse failures.

---

## 4. Performance

### String Allocation in Identify Payload

**File:** `src/infrastructure/discord/gateway/payloads.rs:29-55`

25 `.clone()` calls on `String` fields when constructing the identify payload. Since this runs once per gateway connection (not a hot path), the impact is minimal, but the code could use borrowed references for clarity.

### Clone-then-Unwrap Pattern

**File:** `src/infrastructure/discord/gateway/codec.rs:209, 223, 253`

```rust
let name = channel_payload.name.clone().unwrap_or_default();
```

This clones the entire `Option<String>` before unwrapping. Better:

```rust
let name = channel_payload.name.unwrap_or_default();
// or if you need to keep the original:
let name = channel_payload.name.as_deref().unwrap_or("").to_string();
```

### Default Impl Panics

**File:** `src/infrastructure/discord/client.rs:1139`

```rust
Self::new().expect("failed to create default Discord client")
```

The `Default` impl can panic on network/system errors. This is an anti-pattern for `Default` which should be infallible.

**Suggestion:** Remove `Default` impl and require explicit `new()` with error handling.

---

## 5. Dead Code & Cleanup

### No-op ImageManager Methods

**File:** `src/presentation/widgets/image_state.rs:218-223`

```rust
pub const fn set_width(&mut self, _width: u16) {}

pub const fn width(&self) -> u16 {
    0
}
```

These methods do nothing but are called from `chat_screen.rs:2244`. They appear to be stubs that were never completed.

**Suggestion:** Either implement them or remove them along with their call sites.

### Unused Import

**File:** `src/presentation/ui/utils.rs:3`

```rust
use ratatui::layout::{Constraint, Direction, Layout, Rect};
```

`Direction` is imported but not used in the file.

---

## 6. Missing Configurability

### Hardcoded Timing Constants

**File:** `src/presentation/ui/app.rs:45-48`

```rust
const TYPING_CLEANUP_INTERVAL: Duration = Duration::from_secs(2);
const TYPING_THROTTLE_DURATION: Duration = Duration::from_secs(8);
const ANIMATION_TICK_RATE: Duration = Duration::from_millis(33);
const IMAGE_CHECK_INTERVAL: Duration = Duration::from_millis(100);
```

Power users may want to adjust animation speed or image check frequency, especially on slower hardware.

### Hardcoded Layout Constants

**File:** `src/presentation/widgets/message_pane.rs:34-43`

`SCROLL_AMOUNT`, `SCROLLBAR_MARGIN`, `THREAD_CARD_HEIGHT`, `MAX_IMAGE_HEIGHT`, and `GROUPING_WINDOW_SECONDS` are all hardcoded. These affect the visual density of the chat and could be user preferences.

### Hardcoded Buffer Sizes

**File:** `src/infrastructure/discord/gateway/codec.rs:21-22`

```rust
const INITIAL_BUFFER_SIZE: usize = 32 * 1024;
const MAX_BUFFER_SIZE: usize = 16 * 1024 * 1024;
```

Users on memory-constrained systems might benefit from configurable buffer limits.

---

## Metrics

| Metric | Count |
|---|---|
| `unwrap()` / `expect()` in production code | ~90 |
| Total `.clone()` calls | ~337 |
| Largest file | `chat_screen.rs` (3182 lines) |
| Largest struct | `App` (65+ fields) |
| Test coverage | 266 unit tests |
