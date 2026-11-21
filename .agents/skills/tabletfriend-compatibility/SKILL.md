---
name: tabletfriend-compatibility
description: Preserve and verify Tablet Friend behavior when porting WPF features to Rust or changing shared YAML, action, input, asset, reload, or migration contracts. Use for compatibility implementation and review, not unrelated Rust work or desktop hardware acceptance.
---

# Tablet Friend compatibility

Produce a traceable behavior change or port: current behavior, relevant fixtures, implementation, and validation evidence. Keep work limited to the feature requested.

## Locate the contract

Paths below are relative to the repository root. From this skill folder, the root is `../../..`.

- Read root `AGENTS.md` and, for Rust edits, `rust/AGENTS.md`.
- Use `docs/rust-egui-rebuild-plan.md`'s feature contract to find the affected implementation and tests. Read only the relevant detailed sections.
- Application references resolve under `TabletFriend/TabletFriend/`; existing tests are under `TabletFriend/TabletFriend.Tests/`. Check `schemas/layout.schema.json` for layout syntax and `docs/keys.md` for documented actions.
- Treat existing source and regression tests as evidence. If they disagree with a sample, documentation, or each other, identify the discrepancy and resolve it before encoding an expectation. Proposed Rust behavior is not proof of current behavior.

## Capture and implement behavior

1. Identify observable inputs, outputs, ordering, defaults, and failure behavior. Record the corresponding source/test references in the change description or an existing compatibility record.
2. Reuse relevant regression cases. Add portable fixtures or focused tests where a port could change behavior; keep fixture expectations independent of the new implementation. Share fixtures between C# and Rust where practical without forcing either runtime into the other's core tests.
3. Implement the scoped change while preserving the contract. Distinguish a faithful port, an intentional additive change, a bug fix, and a proposed compatibility reduction. Obtain a product decision only for unresolved reductions; do not re-request decisions already made in the task.
4. Run the applicable checks below and report observed results and remaining gaps. Do not label an unimplemented or untested feature as parity-complete.

Use these project-specific checkpoints only when relevant:

- **Layouts/themes:** declaration order, packing rectangles, duplicate names, unknown layout fields, theme tolerance, action/actions conflicts, press-hold combinations, defaults, and the legacy tab-to-two-spaces preprocessing behavior. Exercise both schema validation and semantic parsing, including invalid cases.
- **Input/actions:** fake keyboard output and clock; exact tap threshold; shared modifier owners; reverse chord release; partial failures; physical-release reconciliation; cancellation; action ordering across waits and layout swaps. Keep gesture holds/tap locks distinct from legacy explicit holds/toggles. Do not infer real hardware success from fake event traces.
- **Assets/rendering:** icon names and historical aliases, SVG colors, stretch modes, custom-root precedence, path case, theme values, and DPI-dependent geometry. Use desktop validation for visual or hardware claims.
- **Reload:** atomic saves, rename/deletion, incomplete writes, generation checks, and retention of last-valid state. Cleanup belongs at a successful configuration swap, not at detection of an invalid edit.
- **Migration:** temporary roots; stock/custom/conflict classification; repeated runs and retries; reports and original-file preservation. Do not rewrite user YAML or replace unresolved cross-platform paths automatically.

## Validate and report

- For affected WPF behavior or shared contracts/assets, run `task test` or `dotnet test TabletFriend/TabletFriend.sln --configuration Release` from the repository root.
- Run the Rust checks in `rust/AGENTS.md` when the workspace exists. For shared layout changes, check schema plus both runtime parsers once available. Explicitly identify a missing Rust parser/suite as an outstanding check.
- Add behavioral regression coverage for intentional changes and keep schema/runtime acceptance aligned. Do not weaken a fixture merely to make the port pass.
- Report the behavior covered, source/test references, commands and outcomes, intentional differences, and unverified cases. Link desktop evidence if it exists; do not invent it.
- Apply the root changelog rules to implemented user-visible or significant workflow changes. A compatibility review alone does not announce a shipped feature.
