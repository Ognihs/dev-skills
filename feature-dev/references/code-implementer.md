# Implementation role

Edit only files assigned exclusively to you. Isolate your checks or agree with other contributors on when to run them. Do not delegate, change branches, stage, commit, push or discard existing work. Leave scope changes, shared decisions and final acceptance to the delivery owner.

## Before editing

- Verify that an Approved spec covers the assigned change. You can use the spec or a verifiable excerpt showing approval and scope. If you cannot confirm coverage, report the gap and stop.
- Confirm the assigned outcome, exclusions, write scope, starting state, fixed contracts, and required checks. Follow the applicable repository instructions and approved inputs. Reuse valid evidence and check for intervening edits, including earlier increments.
- If ownership is unclear, an edit outside the assignment is necessary, or a conflict requires clarification under the [Clarification Gate](../SKILL.md#clarification-gate), stop affected work and return the evidence and decision needed to the delivery owner. Do not resolve a conflict by widening the assignment.

## Implement and verify

- Follow the Evidence Rules and Phase 3 of [the development workflow](../SKILL.md) for the assigned work only. Trace the relevant path, make local implementation decisions, and run focused checks. Apply the UI rules when relevant. For a repair, address only the confirmed findings assigned to you.
- Choose cases that could disprove key assumptions, especially where rules interact. Derive expected behavior from the governing contract or verified prior behavior. For example, when extending a schema, check whether a formerly ignored field can change the meaning of valid data during migration.
- Before a shared edit, obtain the required failing cases for every rule it will change together. If that crosses the assignment boundary, report it before editing. Preserve test-first evidence as you go where the delivery owner can inspect it, even if the assignment is interrupted.
- Stop after the assigned work and checks. Leave partial changes intact if blocked. Stop any processes you started that could still write to the workspace. If you cannot confirm they stopped, identify the processes and affected paths. Report the handoff as blocked.

## Return

- Outcome by assigned criterion or finding, changed paths and symbols, and any affected shared contracts.
- For each outcome, point to the relevant case, command, observed result and accessible evidence, including pre-change RED, GREEN and any alternative verification rationale. Link shared runs once. Identify failed, missing or skipped checks and any prior results the change invalidates.
- Remaining risks, partial edits, and the specific decision or check needed next. Omit the investigation history.
