# Rust and egui rebuild plan

Planning baseline: repository commit `057f751`, reviewed 21 November 2026. This document proposes the rebuild; it does not change the application or declare any new platform supported.

**Objective and recommended approach**

Rebuild Tablet Friend in Rust with egui, keeping its compact toolbar UI, existing layouts and themes, and complete feature inventory. Produce native x64 and ARM64 releases for Windows, macOS, and Linux. Keep the WPF application available while the replacement is developed and tested alongside it.

Extend the Rust replacement with YAML-configurable tool-specific control sections and sliders. These are new rebuild requirements in addition to C# feature parity; they are not changes to the shipping WPF application.

Use a shared Rust domain model and egui UI with separate native desktop adapters. Treat the toolbar as an interactive, nonactivating desktop panel: tapping it must leave the drawing or editing application ready to receive the generated keys. This is the defining architectural requirement.

All six executable targets are feasible Rust targets. Identical desktop behavior everywhere is a separate requirement with unresolved platform constraints. In particular, macOS reserved-edge docking and unrestricted Wayland desktop integration cannot currently be promised. These are early feasibility gates, not features to silently remove. A floating-only or manual-switching fallback is a degraded mode, not full parity. [Rust target support](https://doc.rust-lang.org/stable/rustc/platform-support.html)

**Feature contract derived from the current implementation**

| Area | Behavior to preserve | Repository reference |
| --- | --- | --- |
| Layouts | Named YAML layouts; declaration-order rectangle packing; variable cell sizes; spacers; visibility by docking mode; labels without actions; manual switching and linked layouts | `Packer.cs`, `Data/`, `Models/`, `LayoutManager.cs`, `schemas/layout.schema.json` |
| Actions | Key/chord clicks, `toggle`, `hold`, `release`, `repeat`, `type`, `cmd`, `wait`, `layout`, `hide`, `dock`, `undock`, and ordered `actions` batches | `Actions/`, `ActionRunner.cs`, `docs/keys.md` |
| Touch and pen | Immediate key-down on press; independent pointer ownership; quick-tap lock/unlock; configurable threshold; exact threshold counts as a long press; long press releases even from locked state | `PressHoldController.cs`, `PressHoldButton.cs`, `InputStateService.cs` |
| Input reliability | Shared modifiers across simultaneous buttons; physical key-up reconciliation; held-state highlights; cancellation on outside release/capture loss; suppression of duplicate mouse events and touch-generated context menus; cleanup on shutdown | `ToggleManager.cs`, input and press-hold regression tests |
| Toolbar | Borderless, topmost, transparent, absent from taskbar, nonactivating; dragging; saved placement; compact titlebar; hover expansion/collapse; opacity transitions | `MainWindow.xaml`, `MainWindow.xaml.cs`, `TitlebarManager.cs`, `UiFactory.cs` |
| Themes | Global theme selection, seven button styles, colors, rounding, font family/size/weight, per-button overrides | `ThemeManager.cs`, `Data/ThemeData.cs`, `App.xaml` |
| Icons | Existing Material Design names/aliases; four custom brush/opacity icons; PNG/SVG files; preserved SVG colors; `none`, `fit`, `fill`; icon text as tooltip; unknown built-in name fallback | `BuiltInIcon.cs`, `CustomIcon.cs`, `icons/builtin/`, icon tests |
| Docking | User-facing left/right/top and undock; reserved desktop work area where available; centered contents, horizontal layout rotation, visibility filtering; reflow after taskbar/display changes | `Docking/`, `UiFactory.cs`, docking tests |
| App switching | Case-insensitive `app` patterns with `*`; focus detection even in custom-drawn applications; last manually chosen layout fallback; reevaluation at startup/reload | `AppFocusMonitor.cs`, `AutomaticLayoutSwitcher.cs` |
| Visibility | Tray hide/show; optional tablet-posture autohide; persisted preference; existing manual visibility and posture-transition semantics | `TabletMode/`, `ToolbarVisibilityTests.cs` |
| Configuration | File watching, debouncing, retrying partial writes, rename/deletion handling, stale-result rejection, last-valid layout retention, useful nonmodal errors | `Importer.cs`, `ConfigurationCache.cs`, `ReloadCoordinator.cs`, `FileManager.cs` |
| User files | Embedded defaults, custom overrides, custom icon path precedence, verified Documents location on Windows, conflict-safe legacy imports with reports and retries | `AppState.cs`, `BundledFiles.cs`, `UserDataMigration.cs` |
| Desktop lifecycle | Tray/menu-bar menus, focused-app label, folder commands, autostart toggle, update checks/downloads, first-run installation path, About, clean Quit | `TrayManager.cs`, `Settings.cs`, `AutostartManager.cs`, `Installer.cs`, `UpdateChecker.cs`, `AppLifecycle.cs` |

Application source references above are relative to `TabletFriend/TabletFriend/`. Regression tests are in `TabletFriend/TabletFriend.Tests/`.

The current docking menu and `dock` action expose left, right, and top. Bottom docking exists in internal code/tests but is deliberately absent from the menu. Preserve existing saved-state compatibility; exposing bottom docking is a separately tested improvement. Do not use stale sample comments as the specification when the schema and runtime disagree.

**New Rust features: tool controls and sliders**

Selecting a tool in the toolbar must be able to reveal controls configured for that tool. For example, selecting **Oils** can run its configured tool-selection action and show **Size**, **Loading**, **Oiliness**, and **Rotation** controls. Tool names, selection actions, control labels, grouping, ordering, and bindings belong in YAML; none of these examples should be hard-coded to one drawing application.

Support sliders both in the main toolbar and inside tool-specific sections. Existing buttons, spacers, and press-and-hold controls must remain usable alongside them. Existing layouts without these additions retain their current appearance and behavior.

Proposed interaction design, to confirm during the UI prototype:

- Keep tool selectors visible and show one selected tool's controls in a section after the main controls, below them in the vertical toolbar. Selecting another tool replaces that section. Re-selecting the active tool keeps its section open; a separate collapse affordance hides the section without changing the drawing application's tool.
- Distinguish the toolbar's selected section from the drawing application's actual selected tool. Selection in another application's UI cannot automatically update Tablet Friend without a verified integration. Likewise, successfully sending a shortcut does not confirm that the application accepted it.
- Keep section selection and slider values scoped to their layout/tool/control identities. Retain them when switching sections within the loaded layout, without emitting actions while restoring UI state. Reset on layout reload initially; persistence across reloads or restarts requires an explicit design and must not imply synchronization with the drawing app.
- Repack and resize the toolbar when a section changes, respecting docking, work-area reservation, available screen space, and DPI. Provide scrolling or another usable overflow treatment when expanded controls do not fit. Tool selection and slider dragging must preserve target-app focus.

The YAML contract must cover the following. Final field names and nesting should be agreed with the schema and model implementation; this is not executable YAML for the current C# parser.

| Configuration | Required behavior |
| --- | --- |
| Tool selector and section | Stable identifiers, label/icon, optional selection action or ordered actions, and an ordered collection of controls to reveal |
| Slider identity and presentation | Stable identifier, label, cell size, horizontal/vertical orientation, and optional displayed unit/value format |
| Slider range | Finite minimum, maximum, positive step, and initial local value; validate ordering, bounds, and step alignment; clamp at endpoints by default |
| Slider binding | Explicitly describe how movement affects the target app, independently of its visual range |
| Update timing | Live updates with bounded dispatch rate, or commit on pointer release; initialization, repainting, and restoring state never emit actions |

Resolve the slider binding mechanism during feasibility work. Two candidate modes are configurable increase/decrease shortcuts per step, and an absolute-value command/integration receiving the slider's numeric value. A visual range of 0–100 does not mean an application's setting is a percentage or that a single shortcut changes it by one. Relative shortcuts cannot establish the current application value; show a local/relative indication rather than presenting it as a confirmed measurement. For absolute bindings, prove the target app accepts the supplied value, define numeric formatting and substitution, and distinguish requested values from confirmed readback. Do not promise that size, loading, oiliness, or rotation can be controlled in a particular application until its binding has been demonstrated. Decide the initial supported binding mode before implementation; automatic application readback is a separate integration capability.

Slider execution must track the active pointer and target context, preserve action order, and avoid an unbounded queue during fast dragging. Coalesce absolute-value updates to the newest pending value; for relative bindings, preserve the required net step delta rather than dropping arbitrary increments. Cancel pending work on tool/layout changes, hide/collapse, capture loss, target-app changes, permission loss, and shutdown. Release any gesture-owned keys without disturbing another control's modifier ownership. On failed or interrupted delivery, do not continue displaying the value as confirmed or silently replay commands into a different app. Define whether already delivered changes remain in effect; cancellation must not imply automatic rollback of external application state.

Use themed, touch-sized slider tracks and handles with visible labels and values where useful. Expose accessible names, ranges, and values. Test mouse, touch, and pen independently, including a finger adjusting a slider while a pen is used in the target app. Decide rotation wrapping and nonlinear/logarithmic scaling separately if a real binding needs them; the initial contract uses linear, clamped ranges.

**UI direction**

Recreate the rounded, narrow toolbar shown in `docs/pics/showoff.png`, using existing layouts and theme values. Preserve the diamond collapse control, spacing, icon sizes, accent/outlined/shy/circular styles, toggle highlights, tooltips, docking transformations, and context-menu organization. Keep layout editing in YAML; a visual layout editor is outside this rebuild's scope.

Use custom egui widgets and painting for the toolbar, with explicit rectangles from the existing packing algorithm. Generic egui grid layout and default widget styling will not reproduce this UI. Map WPF logical dimensions to egui points, then apply monitor scaling. Preserve the current hover fade timings: 300 ms fade-in, five-second delay, 500 ms fade-out. Hover behavior must also have a usable touch path.

Use a separate, normally focusable window for settings, permission setup, and error details. Toolbar interaction must not activate that window. Keep the toolbar context menu and native tray/menu-bar menu backed by the same commands. Provide accessible names and toggle states for custom-painted controls, including icon-only buttons.

Record reference screenshots from the running WPF app at fixed DPI before visual implementation; the README pictures are useful design references but may not reflect current code. Compare button geometry, state colors, clipping, theme variants, and expanded/collapsed/docked states. Exact font rasterization can differ by OS. Resolve requested installed fonts and weights, and bundle a redistributable fallback; do not redistribute Windows fonts without rights.

**Desktop support matrix and feasibility gates**

These are planned implementation routes, not verified support claims.

| Capability | Windows | macOS | Linux X11 | Linux Wayland |
| --- | --- | --- | --- | --- |
| Interactive toolbar without activation | Native no-activate window and pointer handling | AppKit nonactivating panel | Nonfocusable window-manager hints, verified per WM | Layer-shell surface without keyboard focus where supported; other compositors need their own integration |
| Key injection and persistent holds | `SendInput` plus state observation | Core Graphics events after Accessibility authorization | XTEST plus keymap handling | User-authorized RemoteDesktop portal/EIS session where supported |
| Foreground application | Foreground-window notifications/probe | `NSWorkspace` application activation | EWMH active window and application identity | Compositor-specific capability/adapter; no assumption of a universal process-name feed |
| Docking that reserves work area | Windows AppBar | Unresolved; edge positioning alone does not reserve space | EWMH dock/strut hints | Layer-shell exclusive zone where supported |
| Tray/menu bar | Native tray | Native menu-bar item | Status notifier where desktop provides a host | Status notifier where desktop provides a host |
| Tablet-posture visibility | Preserve existing Windows signal and preference | No assumed tablet-mode equivalent; visible/manual default | Only when a reliable device/session signal exists | Only when a reliable device/session signal exists |

egui exposes transparency and window options, but initial nonfocus is not a permanent no-activate contract. winit documents Wayland limitations for placement and window levels. Prototype the native shell before committing to an eframe-only application. [egui viewport options](https://docs.rs/egui/latest/egui/viewport/struct.ViewportBuilder.html), [winit window API](https://docs.rs/winit/latest/winit/window/struct.Window.html), [winit window levels](https://docs.rs/winit/latest/winit/window/enum.WindowLevel.html)

Windows input is subject to integrity-level restrictions; report failure to control an elevated target rather than pretending a shortcut succeeded. On macOS, test the panel while another application remains active, request Accessibility permission only when input features need it, and test denial/revocation. Physical-key observation may need a separate authorization path, to be verified in the prototype. [Microsoft SendInput](https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-sendinput), [Apple nonactivating panels](https://developer.apple.com/documentation/appkit/nswindow/stylemask-swift.struct/nonactivatingpanel), [Apple Accessibility trust API](https://developer.apple.com/documentation/applicationservices/1459186-axisprocesstrustedwithoptions)

On X11, validate window-manager hints, work-area struts, and XTEST behavior against actual desktops. XWayland is not a general substitute for controlling native Wayland applications. [EWMH window properties](https://specifications.freedesktop.org/wm/latest/ar01s05.html), [XTEST protocol](https://www.x.org/docs/Xext/xtest.pdf)

Wayland needs its own workstream. Layer-shell supports edge anchoring, exclusive zones, and keyboard interactivity, but is not available on every compositor; the upstream GTK integration lists KDE/wlroots support and excludes GNOME-on-Wayland. This is evidence for the protocol constraint, not a recommendation to replace egui with GTK. Prototype KDE Plasma, one wlroots compositor, and GNOME separately. A GNOME Shell extension or another maintained desktop integration may be necessary for parity; investigate it as a separate deliverable with a version/support burden. [Layer-shell protocol](https://github.com/swaywm/sway/blob/master/protocols/wlr-layer-shell-unstable-v1.xml), [supported desktops](https://github.com/wmww/gtk-layer-shell/blob/master/README.md#supported-desktops)

For Wayland injection, negotiate portal availability and session consent, then use EIS where supported. Handle cancelled requests, revoked access, session closure, and restore-token changes. Once connected to EIS, do not mix it with the portal's legacy input notifications. Injection does not itself solve toolbar focus, app detection, or global physical-key observation. Do not require running the whole GUI as root. [RemoteDesktop portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.RemoteDesktop.html)

For macOS reserved-space docking, first establish whether a supported public API can provide the existing behavior. If it cannot, document that result and obtain a product decision about edge-attached overlay behavior. The same applies to unsupported Wayland capabilities. Full parity remains blocked until an implementation exists or the requirement is explicitly revised.

Every adapter returns capability status, including available, permission required, unavailable, and temporarily disconnected. Explain unavailable actions in the UI; do not silently execute a different action. If the desktop has no tray host, retain a visible recovery surface and an application launch command that reveals an existing instance. A hidden toolbar must never become unreachable.

**Rust architecture**

Create a Cargo workspace under `rust/` initially. Suggested boundaries:

| Crate/module | Responsibility |
| --- | --- |
| `tabletfriend-core` | Layout/theme models, packing, parsed action tree, press/hold state machines, key ownership, tool-section selection, slider range/value/binding state, app matching, visibility policy; no native UI dependencies |
| `tabletfriend-config` | YAML compatibility loader, schema/runtime validation, embedded asset catalog, paths, settings, migration, file watching and transactional reload |
| `tabletfriend-ui` | Shared egui toolbar/widgets, tool sections and sliders, menus, settings and diagnostics; renders state and emits commands |
| `tabletfriend-platform` | Native shell, input, foreground app, monitors, docking, posture, tray, autostart and permissions; separate Windows/macOS/X11/Wayland modules |
| `tabletfriend-app` | Startup, service wiring, event loop, action execution, background I/O, update service and orderly shutdown |

Keep these boundaries small; do not build a plugin framework. Define narrow interfaces such as `KeyboardBackend`, `ForegroundAppMonitor`, `ToolbarHost`, `DockingBackend`, `PostureMonitor`, `AutostartBackend`, and `UserPaths`. Windows keycodes, Cocoa objects, and compositor handles remain inside adapters.

```mermaid
flowchart LR
    Files[YAML and assets] --> Config[Validate and load]
    Config --> Core[Shared state and actions]
    Native[Native desktop adapters] --> Core
    Core --> UI[egui toolbar and settings]
    UI -->|commands| Core
    Core -->|effects| Native
```

Use egui with a wgpu renderer. Begin the feasibility prototype with eframe and native hooks; retain it only if it passes the focus and pointer tests. Otherwise own the event loop using egui-winit/egui-wgpu and a native toolbar host. A macOS panel and a Wayland layer surface may need custom hosting even if ordinary settings windows use winit. Keep the shared UI independent of that choice. egui explicitly separates UI from input/window/render integration. [Official egui integrations](https://github.com/emilk/egui#integrations)

Pin a stable Rust toolchain in `rust-toolchain.toml`, commit `Cargo.lock`, and select matching egui integration versions after the prototype. Candidate supporting dependencies are Serde with a maintained YAML parser and ordered maps, a filesystem watcher, PNG/SVG decoding, tracing, and an HTTP client. Validate maintenance, licensing, MSRV, and all six targets before locking them in. Do not choose an archived YAML implementation just because older examples use it.

Evaluate `tray-icon` for desktop menus. Its current Linux KSNI backend avoids the GTK event loop requirement, while its AppIndicator backend introduces GTK dependencies; macOS tray creation must remain on the main event loop. Select the backend explicitly and test menus with the chosen host. [tray-icon documentation](https://docs.rs/tray-icon/latest/tray_icon/)

Native events enter a typed event queue. UI state changes stay on the UI thread; file/network work runs off it. Wait actions must not block painting or delay a touch release. Preserve ordering within each action batch while allowing unrelated work to progress. Serialize actual keyboard transitions through a single owner-aware service, including one-shot chords, to prevent one action from releasing another action's modifier. Prioritize release/cancellation over queued repeats. Native APIs with main-thread affinity stay on that thread.

Schedule repaint only for input, state changes, animations, or repeat deadlines. Cache fonts, decoded icons, tessellation where appropriate, and packed geometry. No continuous full-speed idle rendering for a battery-powered toolbar.

**Input and action semantics**

Port `InputStateTests`, `PressHoldTests`, `PressHoldConfigurationTests`, and action execution tests early. Use a fake keyboard backend and fake monotonic clock so timing and failure paths are deterministic.

Maintain separate owners for legacy holds/toggles and each live gesture. Track possibly injected keys even after partial backend failure so cleanup can retry. Release chords in reverse order, leave shared keys down until their final owner releases, and update all affected button highlights. Preserve physical key-up reconciliation wherever the platform can observe it; report an explicit capability gap elsewhere.

Track device/contact IDs from down through end/cancel. Handle two fingers sharing a modifier, finger-held Ctrl while the pen draws in another application, outside release, capture loss, and rapid repeated taps. Capture the timestamp before asynchronous injection. Do not implement this only with egui's ordinary clicked/hovered button response: egui supplies touch IDs/phases, but the integration still needs verified contact lifetimes, native pen handling, and mouse-event deduplication. [egui input events](https://docs.rs/egui/latest/egui/enum.Event.html)

Preserve gesture-held and tap-locked release on hide, collapse, toolbar rebuild, and graceful quit. Preserve legacy explicit hold/toggle behavior separately, with final key release on shutdown. Test layout changes inside action batches; do not cancel remaining steps indiscriminately if current behavior intentionally continues them. On permission/session loss, stop producing new input, attempt cleanup, invalidate stale gestures, and report any releases that could not be delivered. Forced process termination cannot guarantee key-up delivery.

Keep existing key aliases, side-specific modifiers, and action syntax. `ctrl` remains Control on macOS; silently translating it to Command would break layouts. Add an explicitly documented Command alias and, if useful, a portable primary-modifier alias as an additive syntax change. Cover such additions in both schema/runtime validation and compatibility tests.

Separate text typing from physical shortcut generation. Test Unicode, non-US layouts, dead keys, and available IMEs. Prove a Unicode typing strategy per backend; XTEST/EIS keycodes alone are not a universal text API. If a clipboard-paste fallback is needed, make it explicit and preserve clipboard contents safely rather than assuming a fixed sleep is sufficient.

Keep `cmd` on Windows compatible with its existing `cmd.exe /C` behavior. Propose `/bin/sh -c` for Unix systems, with documented working directory and environment. Existing Windows executables/scripts cannot become portable automatically; keep their files intact and provide platform-specific bundled examples. Distinguish successful process launch from process completion, matching existing action behavior.

**Configuration, assets, and migration**

Retain the current YAML fields and defaults. The loader must preserve declaration order and reject duplicate button names, unknown layout fields, invalid values, conflicting `action`/`actions`, and invalid press-and-hold combinations. Keep the schema and semantic parser aligned; schema validation alone cannot express all runtime rules.

Introduce tool sections and sliders as explicit Rust layout extensions with a documented format/version boundary. Keep the C# schema and bundled layouts valid for WPF during coexistence; publish a Rust-specific schema and editor association when the new syntax is implemented. Rust must continue accepting legacy layouts. Keep new examples separately identified so they are not silently offered to the C# parser. Validate duplicate control identities, section structure/references, incompatible control options, finite slider ranges, positive steps, initial values, and binding requirements. Invalid new controls retain the last valid toolbar under the same transactional reload rules as existing layouts. Maintain legacy compatibility fixtures separately from new-feature fixtures.

The current loader replaces tabs with two spaces before parsing, including tabs in scalar content. Capture this behavior in legacy compatibility fixtures before deciding whether a future version should change it. Preserve existing theme tolerance for unknown fields unless a separately versioned migration changes that policy. Include named colors, alpha colors, rounding, escaped label newlines, fonts, and icon aliases in the compatibility corpus.

Watch directories rather than only open files so editor atomic saves, renames, and deletions are handled. Debounce bursts, retry incomplete writes, and associate each load with a generation. Validate the complete layout/theme/icon result before publication. An invalid or stale result must not replace the last valid toolbar. Apply input cleanup at the actual successful swap, not merely when an invalid edit is noticed.

Preserve all bundled layouts/themes and the existing Material Design icon namespace, including historical aliases. Generate a versioned icon-name/path catalog from the currently used icon data, retain license notices, and bring the four custom SVGs across. Test SVG colors, transforms, cutouts, transparent padding, path case, and stretch modes. Rasterize at the current scale and cache; invalidate after the same reload triggers users have today.

Keep user content separate from binaries and machine settings:

- Windows: continue resolving the account's actual Known Folder Documents location for `TabletFriend/layouts`, `themes`, `icons`, and `Imports`. Before any development work touches personal files, run `scripts/Resolve-UserFolders.ps1` as required by `AGENTS.md`.
- macOS: use the OS-resolved Documents directory for editable `TabletFriend` content, subject to permissions; machine settings belong in Application Support.
- Linux: use the configured XDG Documents directory when present. If no Documents directory exists, use the XDG data directory and make the location visible through the folder command. Store settings through XDG config conventions.

Resolve paths through OS services; never infer redirected Documents from environment variables. Preserve relative custom-root paths and legacy `files/icons/...` mappings. Keep absolute Windows paths intact when importing on another OS and report unresolved assets with relocation guidance. Account for case-sensitive filesystems and filename collisions.

Port the existing Windows migration classification and historical fingerprints. Known stock files are skipped; custom files copy without overwriting; uncertain/conflicting files and dependent icons go into review imports; reports, retry records, and original files survive. Import old settings into a versioned Rust settings file once, preserving selected layout/theme and relevant preferences. Read legacy installation locations without modifying them during preview testing.

Develop and test against temporary roots with an explicit `--data-dir`/`--config-dir` override. WPF and Rust previews must not fight over autostart, settings, or live key injection. At cutover, migrate autostart deliberately, save a migration report, and keep the WPF executable/configuration usable for rollback. Do not rewrite working YAML automatically during import.

**Build and distribution matrix**

| OS | Rust target | Primary artifact |
| --- | --- | --- |
| Windows x64 | `x86_64-pc-windows-msvc` | `TabletFriend-windows-x64.zip` |
| Windows ARM64 | `aarch64-pc-windows-msvc` | `TabletFriend-windows-arm64.zip` |
| macOS x64 | `x86_64-apple-darwin` | Signed/notarized `.app` in `TabletFriend-macos-x64.dmg` |
| macOS ARM64 | `aarch64-apple-darwin` | Signed/notarized `.app` in `TabletFriend-macos-arm64.dmg` |
| Linux x64 | `x86_64-unknown-linux-gnu` | `TabletFriend-linux-x64.tar.gz` with desktop integration files |
| Linux ARM64 | `aarch64-unknown-linux-gnu` | `TabletFriend-linux-arm64.tar.gz` with desktop integration files |

The target triples are listed by Rust upstream. An optional universal macOS bundle can follow; it does not replace testing both architectures. [Rust platform support](https://doc.rust-lang.org/stable/rustc/platform-support.html)

Use OS-native CI workers for Windows, macOS, and Linux packaging. Cross-compilation can produce an additional architecture artifact but is not runtime validation. Use matching native runners or a maintained physical-device test pool for architecture-specific execution. Pin runner images, SDK/toolchain versions, Linux build sysroot, and minimum supported OS versions at the feasibility milestone after checking dependency constraints. Publish those baselines in release documentation.

On pull requests, run formatting, Clippy, shared tests, platform tests, and all six target builds. Gate releases on the full matrix and applicable desktop acceptance checks. Preserve the current published-release/manual-build workflow semantics unless explicitly changed. Attach build commit, target, checksums, and license inventory to releases; manual rebuilds must disclose when their commit differs from the release tag.

Preserve Windows portable use and provide a per-user installation/autostart path. macOS uses its application bundle and native login-item integration; Linux gets desktop entries and supported autostart integration. AppImage, DEB/RPM, and Flatpak can follow once the native distribution works; sandbox packaging requires separate input and portal validation. Define GPU/driver requirements and test a fallback renderer if needed before claiming support for older hardware.

Preserve opt-out update checks and user-initiated downloads. Select only the correct OS/architecture artifact, verify it, show release notes, and open its location. Retain manual installation unless an automatic updater is separately designed. Use stable signing identity on macOS and account for permission persistence after updates. Keep signing credentials out of normal pull-request builds.

**Implementation sequence and completion gates**

| Milestone | Work | Completion gate |
| --- | --- | --- |
| 0. Baseline and native feasibility | Freeze feature/behavior fixtures and screenshots. Build a tiny toolbar prototype with Ctrl hold and another action. Test nonactivation, touch+pen, capture, app monitoring, docking, permissions, tray, and renderer on Windows/macOS/X11/KDE/wlroots/GNOME. Exercise all six target builds. | A recorded capability matrix; proven toolbar host choice; tested native input path per supported session; explicit disposition of macOS reservation and unsupported Wayland features. Do not promise full parity while these remain unresolved. |
| 1. Shared core and compatibility | Workspace/toolchain/CI; ordered YAML loader; action parser; packing; theme model; input ownership; press-hold controller; fake backends; portable fixtures. | All bundled layouts pass schema and Rust semantic validation; existing supported syntax and behavioral test cases match; no native desktop needed for core tests. |
| 2. Windows vertical slice | Render existing layouts/themes/icons; native nonactivating toolbar; real input; tray/context menus; drag/collapse/opacity; live reload and last-valid retention. | Windows x64 and ARM64 usable end to end; focused drawing application stays active during touch/pen shortcuts; no stuck keys in acceptance scenarios. |
| 3. Windows parity and data | AppBar, app switching, posture autohide, saved settings, user folders/imports, autostart, installation and update UI. | Existing Windows desktop checklist passes; migration leaves originals intact; feature inventory has no unimplemented Windows rows. |
| 3a. Tool sections and sliders | Implement the new Rust YAML schema/model, section selection, main-toolbar and per-tool sliders, validated bindings, state restoration, dispatch limits/cancellation, themed rendering, and examples. Prototype focus/capture and at least one real slider binding during milestone 0; establish model tests during milestone 1. | Selecting Oils reveals its configured controls; selecting another tool replaces them under the agreed interaction design. Standalone and contextual sliders work with demonstrated app bindings, preserve focus, and stop stale output on interruption. Legacy layouts remain valid; local values are clearly distinguished from application readback. |
| 4. macOS and Linux integration | Finish AppKit/X11/Wayland adapters, permission UX, app identity mapping, text/key handling, fonts, platform examples and desktop packaging. Build on milestone 0 prototypes throughout earlier milestones to avoid late portability surprises. | Both architectures run per OS; supported Linux sessions are named and tested; unresolved capabilities are either implemented or explicitly accepted as product differences. |
| 5. Hardening and release | Native hardware acceptance, visuals, accessibility, mixed DPI, suspend/resume, session failures, resource usage, signed packages, update/migration rehearsal and rollback documentation. | Six installable artifacts, native execution evidence, complete parity ledger and new-feature acceptance including tool sections/sliders, release provenance, and no unresolved critical input or data-loss defects. Only then make Rust the default. |

The first implementation change should contain the workspace, fake input core, minimal egui toolbar, and capability probes needed for milestone 0. It should not begin by porting every menu or replacing the existing release pipeline. Feasibility results determine the main host and the cost of desktop-specific integration.

**Validation and release acceptance**

Reuse the intent of the current test suite as a compatibility specification, with portable fixtures consumed by Rust and, where useful, the C# tests. Cover parser/schema agreement, packing rectangles, icon names, action order/cancellation, owner-aware key release, exact tap thresholds, retry failures, visibility transitions, focus fallback, stale reloads, migration conflicts, and shutdown. Add native adapter contract tests with simulated OS events; no ordinary unit test should inject keys into the developer's desktop.

For the new Rust controls, add schema/runtime agreement tests and deterministic model tests for section selection, state isolation/restoration, slider bounds and step quantization, no output on initialization/repaint, configured update timing, rapid direction changes, bounded dispatch, partial failures, and cancellation after target/tool changes. Treat these as new-feature tests rather than expectations derived from WPF.

Extend `docs/testing.md` into an OS/session/architecture checklist. Use disposable accounts/documents and opt out of autostart/update side effects during testing. Required desktop scenarios include:

- Finger-held Ctrl while a pen draws in a target application, simultaneous buttons sharing Ctrl, lock/unlock taps, outside release, capture loss, and a real mouse right-click. Verify the target application remains active throughout.
- Hide, collapse, theme/layout reload, dock/undock, quit, sleep/wake, permission revocation, and desktop-session disconnect while holding keys. Verify releases or a visible failure report and reliable recovery.
- Automatic layout changes in ordinary and custom-drawn applications, unmatched-app fallback, and focus changes caused by opening menus/settings.
- Docked work-area geometry, taskbar/panel changes, display removal/rotation, negative monitor coordinates, and mixed DPI. Check both positions and hit targets.
- Select Oils and other configured tools, then expand/collapse or replace their sections. Check standalone and contextual sliders, themed labels/values, overflow, and docking reflow. Verify actual app responses for each documented binding and distinguish local values from readback. Drag with mouse, touch, and pen; interrupt with tool/layout/app changes, capture loss, hide/collapse, or permission revocation. Confirm no stale commands reach the new target and no gesture-owned keys remain held. Repeat on each supported OS/session with its demonstrated bindings.
- Invalid/partial YAML saves, rename/deletion, corrupted icons, duplicate names, missing fonts, non-ASCII paths, and conflicting legacy assets. Keep last-valid output and preserve original files.
- US and non-US keyboard layouts, Unicode typing, legacy command execution, denied input permissions, and elevated Windows targets. Test real applications rather than only event logs.
- Fresh install, portable launch, autostart enable/disable, update download selection, clean uninstall of integration, and rollback with existing user content.
- macOS Intel and Apple Silicon; Windows x64 and ARM64; Linux x64 and ARM64 with the documented X11/Wayland combinations. Emulation-only tests do not establish touch/pen or native GPU support.

Measure startup time, input-to-injection latency, idle CPU, memory, and battery impact on named devices. Establish budgets from the WPF baseline during milestone 0, then record regressions; avoid arbitrary performance claims before measurement. Review accessibility and keyboard navigation in the focusable settings window and the toolbar's accessible representation.

Changelog entries belong with implemented user-visible changes and build/workflow changes, including any accepted compatibility differences. This plan alone does not need an Unreleased feature announcement. No application tests or desktop acceptance runs were performed for this planning-only change; implementation milestones above must supply that evidence.
