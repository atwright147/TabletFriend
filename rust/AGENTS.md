# Rust rebuild guidance

These instructions apply to `rust/`, alongside the repository-root guidance.

## Implementation status and scope

- This directory initially contains guidance only. Do not assume a Cargo workspace, toolchain pin, executable, CLI options, or Rust tests already exist. Update these instructions when the actual workflow changes.
- Follow `../docs/rust-egui-rebuild-plan.md`. Start implementation with milestone 0: a workspace, fake input core, minimal toolbar, and native capability probes. Establish the host's focus/pointer behavior before committing to an eframe-only design.
- Keep the WPF application available as the behavior reference and rollback path. Platform differences require a recorded product decision when they reduce the agreed feature contract.

## Architecture and input

- Keep the core model, packing, action parsing, key ownership, and gesture state machines independent of egui and native APIs. Put platform handles, keycodes, permissions, and desktop integration inside adapters.
- UI state belongs on the UI thread. Keep file/network work and action waits from blocking painting or pointer release; respect native main-thread requirements.
- Serialize keyboard transitions through an owner-aware service. Preserve shared modifiers, release/cancellation priority, and cleanup after partial injection failures. Use a fake backend and monotonic clock in unit tests.
- Track pointer/contact lifetimes and cancellation explicitly. An ordinary egui click response is insufficient evidence for touch/pen ownership or mouse-event deduplication.
- Preserve gesture-held/tap-locked cleanup and legacy explicit hold/toggle semantics separately, as specified by the existing implementation and tests.
- Represent unavailable, permission-required, and disconnected capabilities explicitly. Do not silently substitute actions, rewrite Ctrl to Command, or declare desktop parity from compilation alone.
- Repaint for state changes, input, animations, and deadlines; avoid continuous idle rendering. Retain the existing packing geometry and theme/icon semantics.

## Configuration and dependencies

- Preserve declaration order and schema/runtime agreement. Validate complete reload results before publication, reject stale results, and retain the last valid toolbar after failed edits.
- Implement and verify temporary data/configuration overrides before using them for preview isolation. Until then, use a disposable test account; do not assume the planned `--data-dir` and `--config-dir` flags work.
- Pin the Rust toolchain when creating the workspace, include rustfmt and Clippy, and commit the application workspace's `Cargo.lock`. Check dependency maintenance, licensing, minimum Rust version, and planned targets before adopting dependencies.
- Keep portable fixtures and fake-backend tests runnable without a desktop. Gate native modules by target and use simulated native events for ordinary adapter tests.

## Validation

Once `rust/Cargo.toml` and the toolchain pin exist, run these commands from `rust/` so toolchain discovery uses the intended pin:

```text
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo build --workspace --release --locked
```

- The workspace-creation change must establish and run these checks. Until then, report them as unavailable rather than claiming they passed. Add actual feature/backend combinations to these instructions as they are introduced; do not assume mutually exclusive backends can be tested with `--all-features`.
- `--all-targets` covers Cargo target kinds for the current platform, not every OS/architecture. Validate the six planned target triples through the build matrix in the plan, and distinguish cross-compilation from execution on native hardware.
- For shared contract or asset changes, also run the applicable WPF suite from the repository root. Use the compatibility skill to trace expected behavior and fixtures.
- Use the desktop-validation skill for real input, focus, docking, permissions, tray recovery, and hardware acceptance. Extend `../docs/testing.md` as platform procedures become executable, recording unsupported and untested cases explicitly.
- Guidance-only changes require whitespace/diff checks, not application builds.
