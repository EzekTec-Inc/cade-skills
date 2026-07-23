# Reference: Cross-Platform Rust Traits & Token-Conservation Gotchas

This reference guide provides concrete technical patterns, cross-platform quirks, and token-saving rules for developing inside the CADE codebase.

---

## 1. Designing Deep Rust Traits

In a modular, agent-friendly architecture, traits must be **deep**: they should have a simple public-facing signature but encapsulate massive, platform-specific complexity.

### The Anti-Pattern: Shallow Interface
Avoid exposing platform-specific types or conditional blocks in the public signature.
```rust
// BAD: Leakage of platform-specific types and manual target selection in caller
pub struct SystemLock {
    #[cfg(target_os = "windows")]
    handle: winapi::um::winnt::HANDLE,
    #[cfg(not(target_os = "windows"))]
    fd: std::os::unix::io::RawFd,
}
```

### The Pattern: Deep Interface with Seams
Extract the behavior into a polymorphic trait, return a platform-agnostic `Result`, and use conditional compilation to choose the correct implementation at compile time.
```rust
// GOOD: Deep interface, caller sees a simple, clean trait with no OS details
#[async_trait]
pub trait FileLock {
    async fn acquire_exclusive(&self) -> Result<(), LockError>;
    async fn release(&self) -> Result<(), LockError>;
}
```

---

## 2. Cross-Platform Gotchas & Solutions

Rust code that compiles perfectly on Linux often breaks on Windows or fails to compile in WASM. Ensure these platform rules are strictly adhered to:

### A. Path Handling (Windows vs. Unix)
*   **Quirk:** Windows uses backslashes (`\`) for file paths, whereas Unix uses forward slashes (`/`). Direct string slicing or manual splitting on `/` will crash on Windows.
*   **Solution:** Never use manual string formatting or concatenations for paths. Always use Rust's `std::path::PathBuf` or standard methods like `.components()`, `.join()`, and `.is_absolute()`.
```rust
// BAD
let path = format!("{}/src/main.rs", project_dir);

// GOOD
let mut path = PathBuf::from(project_dir);
path.push("src");
path.push("main.rs");
```

### B. Blocking I/O vs. Mobile/WASM Async Constraints
*   **Quirk:** WASM (target `wasm32-unknown-unknown`) running in mobile apps or browsers is strictly single-threaded and lacks access to standard blocking I/O (like `std::fs` or `std::thread::sleep`). Attempting to use synchronous operations will cause a panic or block the browser's main UI thread.
*   **Solution:** Use asynchronous, non-blocking libraries (e.g., `gloo-timers` or standard `Future` timers) and compile them conditionally using target attributes:
```rust
// Declaring platform-specific implementations
#[cfg(target_arch = "wasm32")]
pub async fn sleep_ms(ms: u32) {
    gloo_timers::future::TimeoutFuture::new(ms).await;
}

#[cfg(not(target_arch = "wasm32"))]
pub async fn sleep_ms(ms: u32) {
    tokio::time::sleep(std::time::Duration::from_millis(ms as u64)).await;
}
```

### C. OS-Native Clipboard Fallbacks
*   **Quirk:** Heavy third-party clipboard crates (like `arboard`) can fail or be blocked by security sandbox policies on specific Linux systems (e.g., Wayland vs. X11) or inside headless server environments.
*   **Solution:** Use CADE's clipboard fallback pipeline pattern (`crates/cade-tui/src/app/clipboard.rs`). If the primary clipboard library is blocked, execute platform-native CLI clipboard utilities using `std::process::Command` as a robust fallback:
    *   **macOS:** `pbcopy` / `pbpaste`
    *   **Linux (Wayland):** `wl-copy` / `wl-paste`
    *   **Linux (X11):** `xclip` or `xsel`
    *   **Windows:** `clip.exe`
    *   **Fail-safe:** Save to a local temporary file (e.g., `~/.cade/clipboard.txt`).

---

## 3. Elite Token-Conservation Checklist

Token waste is the fastest way to degrade an agent's reasoning capacity and hit context limits. Implement these patterns to conserve tokens:

### A. Hide OS Implementations from Agent Lookups
*   By keeping the main loop code completely separated from the platform-specific adapters (e.g., putting windows/macOS adapters in subfiles and only referencing the common trait in `mod.rs`), agents searching the codebase do not need to read the redundant OS implementations. This reduces the number of file reads and token consumption by up to 80% during agent explorations.

### B. Use Caching for Layouts and Render Buffers
*   In UI loops (such as CADE's TUI), do not recalculate visual layouts, text wrapping, and line heights on every single tick.
*   **Solution:** Use a localized rendering cache like CADE's `PreparedCache`. Pre-calculate wrapped text-span layouts once, store them in the cache, and retrieve them instantly during draws or scrolls. This saves CPU cycles and avoids bloated rendering buffers.

### C. Trigger Server-Driven Compaction
*   Do not allow massive command-line outputs, build errors, or tool logs to accumulate in the active context window.
*   **Solution:** Leverage the server's Consolidation/Compaction service. Let the background worker summarize historical conversation turns, extracting durable facts to memory blocks while dropping the raw bytes, keeping the active context window focused and within the **smart zone** (~120k tokens).
