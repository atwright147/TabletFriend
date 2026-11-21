# Repository guidance

These instructions apply to the entire repository.

## Tool use

- Prefer dedicated file listing, search, and read tools when available. Use `apply_patch` for edits. Use `rg` or `rg --files` for repository searches when no dedicated search tool is available. Reserve PowerShell for builds, tests, Git, scripts, and tasks without a suitable dedicated tool.

## Project and validation

- The shipping Tablet Friend application is Windows WPF targeting .NET 10. Use the SDK selected by `global.json`. The proposed Rust/egui replacement is developed alongside it under `rust/`; follow `rust/AGENTS.md` for that subtree.
- The solution is `TabletFriend/TabletFriend.sln`; application code is in `TabletFriend/TabletFriend`, and regression tests are in `TabletFriend/TabletFriend.Tests`.
- For rebuild work, read the relevant sections of `docs/rust-egui-rebuild-plan.md`. It describes intended behavior and feasibility gates, not implemented features or verified platform support. Preserve WPF operation and release workflows until an explicit cutover task.
- Follow the surrounding code style and keep changes focused on the requested task.
- Before reading or changing personal layouts, run `pwsh -NoProfile -File scripts/Resolve-UserFolders.ps1` under the intended Windows account. Use its verified `Documents` path for `TabletFriend\layouts`. If it reports `IdentityMismatch`, the shell is using a sandbox account even if `USERPROFILE` points at the user's profile; rerun under the user's account and do not infer Documents from `USERPROFILE` or `OneDrive`.
- For WPF application changes, run `task test` or `dotnet test TabletFriend/TabletFriend.sln --configuration Release`. `task test` currently runs only .NET tests. For Rust changes, use the checks in `rust/AGENTS.md`. Run both applicable suites when changing shared contracts, schemas, assets, or compatibility fixtures once the Rust suite exists. Add or update regression tests when behavior changes warrant them.
- For every new or updated layout YAML, validate it against `schemas/layout.schema.json` and Tablet Friend's runtime layout parser. The bundled-layout checks in `TabletFriend/TabletFriend.Tests/LayoutSchemaTests.cs` run with `task test`; extend those tests when changing layout syntax or validation rules so the schema and runtime behavior stay aligned.
- Once the Rust layout parser exists, validate shared layouts against it as well. A missing parser or test is an outstanding check, not evidence of compatibility.
- Follow `docs/testing.md` for desktop acceptance testing. Report any checks that could not be run.
- Documentation-only changes do not require application tests; check the diff for accuracy and whitespace errors with `git diff --check`.

## Rebuild invariants and workflows

- Preserve toolbar nonactivation, owner-aware key transitions, cancellation/release behavior, and existing YAML semantics. Resolve ambiguities against implementation and regression tests; record intentional behavior changes explicitly. Do not silently accept a degraded platform mode as full parity.
- Automated tests use fake keyboard output, deterministic clocks where timing matters, and temporary data/configuration roots. Ordinary tests must not inject desktop input or alter personal files, autostart, or installed applications. Keep WPF and Rust preview instances from competing for live input or settings.
- Keep migration sources and working user YAML intact. Retain the verified Windows Documents procedure above; use native path resolution for other platforms.
- Separate build success, simulated adapter tests, and native desktop/hardware acceptance in reports. Record OS, architecture, and desktop session for platform evidence; untested targets remain unverified.
- Use `.agents/skills/tabletfriend-compatibility/SKILL.md` when porting or reviewing behavior across WPF and Rust, or changing shared layout/action contracts.
- Use `.agents/skills/tabletfriend-desktop-validation/SKILL.md` for native feasibility probes and desktop acceptance. Keep detailed acceptance scenarios in `docs/testing.md` and the rebuild plan rather than duplicating them in instructions.

## Changelog

- Before finishing a task, consider whether its changes need a changelog entry.
- Update `CHANGELOG.md` in the same change for user-visible features, bug fixes, behavior changes, configuration or compatibility changes, and significant build, runtime, or developer workflow changes.
- Put new entries under `## [Unreleased]`, using the existing `### Added`, `### Changed`, and `### Fixed` sections as appropriate. Add another Keep a Changelog category only when needed.
- Write concise entries describing the practical effect for users or contributors. Mention migration steps or new requirements when applicable.
- Amend an existing Unreleased entry when refining the same change instead of adding a duplicate. Check the implementation and diff rather than relying only on commit titles.
- Do not create a release version or date, or move entries out of Unreleased, unless explicitly asked to prepare a release. Preserve historical release entries unless correcting a documented error.
- Routine internal refactoring, test-only maintenance, typo fixes, and agent-instruction edits do not need entries unless they materially affect users or the development workflow. Avoid changelog entries that merely announce a changelog edit.
