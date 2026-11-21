---
name: tabletfriend-desktop-validation
description: Run or prepare Tablet Friend native feasibility probes and desktop acceptance for focus, touch/pen input, key cleanup, docking, permissions, visuals, and lifecycle. Use when desktop evidence is needed for WPF or the Rust rebuild; distinguish automated tests from real device observations.
---

# Tablet Friend desktop validation

Produce reproducible desktop evidence for the requested capability or change. Use existing scripts and available desktop tooling; this skill does not supply hardware or remote access.

## Choose the relevant checks

Paths below are relative to the repository root. From this skill folder, the root is `../../..`.

- Read `AGENTS.md` and `docs/testing.md` for current WPF setup and acceptance procedures.
- For Rust feasibility or platform work, read the relevant capability gates and acceptance scenarios in `docs/rust-egui-rebuild-plan.md`, plus `rust/AGENTS.md`. Planned commands, flags, and platform routes must be verified against the actual build.
- Select scenarios affected by the change. Full release acceptance follows the plan's complete matrix; an ordinary focused fix need not rerun unrelated scenarios.

## Establish an isolated test environment

1. Record the commit/build, WPF or Rust implementation, OS/version, native architecture, session/window manager or compositor, renderer, display scaling, and relevant input hardware. Identify emulation or remote sessions explicitly.
2. Use a disposable account for current WPF acceptance, following `docs/testing.md`. For Rust previews, verify data/configuration overrides exist and take effect before relying on temporary roots. Otherwise use a disposable account. Do not launch an unisolated preview against personal settings.
3. On Windows, run `pwsh -NoProfile -File scripts/Resolve-UserFolders.ps1` under the intended test account before accessing its Documents layouts. If it reports `IdentityMismatch`, resolve the account mismatch before continuing. Do not guess redirected Documents paths.
4. Disable unrelated autostart, installation, and update side effects through settings the build actually supports. Avoid competing WPF/Rust input injection. Use a disposable canvas or neutral editor without unsaved work.
5. Confirm how to release held keys and quit/reveal the toolbar, including when no tray host is present. Use the tool-specific computer-use instructions if operating the UI through such tools.

If the required OS, account, touch/pen device, compositor, or native build is unavailable, continue useful build/fixture checks and prepare exact remaining manual steps. Mark desktop scenarios as not run; do not substitute a mouse or simulated event and claim hardware acceptance.

## Execute and capture evidence

- Follow the relevant scenarios in `docs/testing.md` and the plan. Extend `docs/testing.md` when a new platform procedure has been verified; avoid maintaining a second copy of its scenario list here.
- For nonactivation, observe the target application's focus and actual response while interacting with the toolbar. A no-focus configuration flag or injection log alone does not demonstrate the requirement.
- For touch/pen, observe real contact lifetimes, shared modifier ownership, quick-tap locks, outside release/capture loss, and duplicate mouse suppression as applicable. Include the finger-held modifier plus pen-drawing scenario for input changes.
- Exercise relevant interruption paths while holding keys, then confirm recovery and release in the neutral target. If a key becomes stuck or input goes to an unexpected target, stop that scenario, release/reset input, and record the failure before continuing. Forced termination is not proof of graceful cleanup.
- For capability probes, separate availability, permission requirements, denial/revocation, disconnection, and recovery. Record macOS reserved-space behavior and each Linux session independently. Floating-only or manual-switching behavior does not establish the plan's full parity.
- For visuals, compare the running WPF reference and Rust output at recorded DPI, layout, theme, and state. Capture geometry, clipping, icons, toggle highlights, expanded/collapsed and docking states relevant to the change. Keep font-rasterization differences distinct from geometry errors.
- For performance, record the device, workload, measurement method, and baseline. Do not infer battery impact or latency from a single idle screenshot.

## Report and clean up

Use the task's existing evidence destination; otherwise put requested durable reports under `docs/validation/`. Create reports only for work actually performed or explicitly requested test plans. Keep screenshots/logs free of unrelated personal content.

A compact evidence record should contain:

| Field | Content |
| --- | --- |
| Build and environment | Commit/build, implementation, OS/session/architecture, hardware and DPI |
| Scenario | Setup, action, and expected behavior |
| Observation | Actual result and screenshot/log/test reference where available |
| Status | Pass, fail, blocked, or not run; distinguish simulation, cross-build, and native execution |
| Follow-up | Reproduction steps, capability gap, or remaining manual check |

Release any test-owned keys, quit test instances, and restore only settings/integration changed by the test. Preserve failure evidence and pre-existing user data. Report cleanup failures explicitly. Claim only the platforms and scenarios directly supported by the evidence.
