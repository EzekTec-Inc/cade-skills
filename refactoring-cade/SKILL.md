---
name: refactoring-cade
description: Refactor CADE components to ensure cross-platform stability (Windows, macOS, Linux, Mobile), deep modularity, and elite token-conservation. Use when designing, restructuring, or implementing new seams/adapters.
---

# CADE Cross-Platform Refactoring and Token-Conservation Skill

This skill outlines the strict architectural and execution workflow for refactoring CADE subsystems. It ensures that CADE remains highly performant, rock-solid across Windows, macOS, Linux, and mobile/WASM targets, and outstanding at preserving critical context-window token limits.

---

## 1. Survey the Codebase for Shallow Platform-Leaks

Before writing any code, identify where platform-specific logic is leaking into generic crates, or where modules are "shallow" (exposing extensive, messy implementation details to calling layers, which balloons token consumption).

*   **Locate OS-Conditional Bloat:** Search files for scattered `#[cfg(target_os = ...)]` or `#[cfg(target_arch = ...)]` compilation blocks.
*   **Identify Direct System Bindings:** Find direct, synchronous system commands or shell execution pipelines that assume a Unix-like layout (e.g., assuming `/bin/sh` or hardcoded `/tmp` paths).
*   **Audit Public APIs:** List public functions that expose raw database connections, internal buffers, or low-level byte arrays. These must be hidden behind simple, high-level abstractions.

---

## 2. Design Deep Modules & Seams

Apply CADE's "deep-module" philosophy: **a lot of behavior hidden behind a small, simple interface.** This is the primary mechanism for conserving token limits—agents only need to read a compact trait definition, not a massive file filled with platform-native code.

*   **Define Polymorphic Rust Traits:** Extract low-level operational details into clean, asynchronous traits (e.g., `ClipboardProvider`, `FileLockManager`, or `TokenCounter`).
*   **Minimize the Public Surface:** Ensure the trait exposes only the absolute minimum required methods. Keep the method signatures free of platform-specific types.
*   **Isolate Platform Adapters:** Place platform-specific implementations into dedicated files (e.g., `clipboard/windows.rs`, `clipboard/macos.rs`, `clipboard/linux.rs`).
*   **Implement Target-Conditional Module Loading:** Use Rust's conditional compilation at the module-declaration level, keeping the main loop completely clean:

```rust
// In clipboards.rs (the clean public seam)
pub trait Clipboard {
    fn copy(&self, text: &str) -> Result<(), ClipboardError>;
}

#[cfg(target_os = "windows")]
#[path = "clipboard/windows.rs"]
mod adapter;

#[cfg(any(target_os = "macos", target_os = "linux"))]
#[path = "clipboard/unix.rs"]
mod adapter;
```

---

## 3. Stress-Test the Architecture via Grilling & Modeling

Do not write implementation code until the design has been validated against all target runtime constraints and domain vocabulary.

*   **Stress-Test Path Handling:** Verify that the file-system operations handle both Unix forward slashes (`/`) and Windows backslashes (`\`) safely. Use Rust's `std::path::PathBuf` instead of manual string concatenation.
*   **Validate against Mobile/WASM Constraints:** Ensure that networking seams (such as HTTP or EventSource streaming) compile and execute cleanly on `wasm32-unknown-unknown` targets using asynchronous web-sys primitives, without pulling in blocking native crates.
*   **Adhere to CONTEXT.md Vocabulary:** Ensure that all new traits, structures, and methods align perfectly with CADE's ubiquitous glossary. This prevents "conceptual drift" that causes bloated prompts.
*   **Document the Decisions:** Codify the finalized design as a structured Architecture Decision Record (ADR) under `docs/adr/`.

---

## 4. Prototype Risky Platform Features via Isolated Session Handoffs

To prevent trial-and-error compile loops and massive compiler warnings from filling up the primary conversation history (which degrades reasoning capacity):

*   **Fork the Main Session:** Use CADE's `/handoff` feature to checkpoint the conversation and spin up an isolated, temporary workspace.
*   **Create a Throwaway Prototype:** Build a minimal, standalone binary to test the specific library (e.g., an OS-native desktop notification crate or a WASM executor).
*   **Verify Platform Behavior:** Compile and run the prototype on the target platform (e.g., verifying that a Windows-native fallback clipboard command works correctly).
*   **Merge the Lessons Back:** Copy the working code and verified parameters back to the main thread via a `/handoff` file, and completely delete the throwaway prototype folder.

---

## 5. Decompose into Tracer-Bullet Tickets with Strict Context Hygiene

Large, monolithic edits introduce high risk and blow out context windows. Break the refactoring down into tiny, independent, verifiable steps.

*   **Write the Specification (`/to-spec`):** Outline the exact goal and the interfaces to be built.
*   **Generate Block-Linked Tickets (`/to-tickets`):** Break the spec into individual, atomic issues with explicit "blocking edges" (e.g., "Ticket B: Implement macOS Clipboard Adapter" is blocked by "Ticket A: Create Clipboard Trait").
*   **Enforce Context Hygiene:** Clear the agent's context window between implementing each ticket. Do not let old debugging logs or previous implementation trials carry over into the next ticket. Stay in the **smart zone** (~120k tokens) at all times.

---

## 6. Implement Test-First (TDD)

Cross-platform stability requires absolute behavioral consistency. Ensure the abstract trait behaves identically on all platforms by writing behavior tests *before* writing the platform adapters.

*   **Write Behavioral Integration Tests:** Use a mock adapter to verify that the core orchestrator/caller handles success, timeout, and failure states identically.
*   **Execute the Red-Green-Refactor Loop:** Run tests on the target platform, watch them fail (Red), implement the platform adapter (Green), and refactor the code for performance (Refactor).
*   **Test for Resource Leaks & Deadlocks:** Ensure that files are closed, mutex locks are released, and async channels are drained properly across all OS-specific execution paths.

---

## 7. Verify via Parallel Code Reviews

Run a complete, two-axis review of the diff before committing.

*   **Spec Axis:** Confirm that all platform requirements, conditional compilation blocks, and target-specific behaviors are completely implemented.
*   **Standards Axis (Token Footprint & Modularity):**
    *   Verify that no platform-specific imports leak into common crates.
    *   Verify that the refactored code leverages CADE's token-conservation helpers (e.g., avoiding redrawing loops in TUI via `PreparedCache`, using the `PromptComposer` priority-packing math, or utilizing background compression/compaction).
    *   Ensure all tests compile warning-free and pass with 100% green status on the workspace.
