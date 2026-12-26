---
name: feature-dev
description: Implement and verify an approved spec, with or without a plan. Use the full workflow for delivery, including integration and acceptance. For a partial assignment, follow only the relevant instructions.
---

# Deliver an Approved Feature

The approved spec governs feature scope and intended behavior. Confirmed decisions in the architecture document govern architecture. Only when that document is absent does the approved spec govern architecture in its scope. Unconfirmed proposals and reconstructed claims are context; preserve individually confirmed decisions. Code shows what is implemented.

Follow repository instructions and user authorization. Keep progress, evidence and findings in task tools or context. Do not create progress files.
- **Delivery.** Use the full workflow when the task includes integration and final acceptance of a feature or selected units. Coordinate shared decisions within that scope. This also applies when working alone.
- **Limited task.** If asked only for an investigation, implementation, review or check, stay within that task even if it covers a whole unit. Read the applicable approved spec and confirmed architecture decisions, if present; report conflicts and obey the Clarification Gate for affected implementation rather than resolving them locally. Follow any applicable [exploration](references/code-explorer.md), [implementation](references/code-implementer.md) or [review](references/code-reviewer.md) instructions and the rules they cite. For a check such as an integration test, run the requested check. Return results and open questions, then stop. Do not delegate or start the full delivery workflow.

## Entry Contract

For delivery, read the complete approved spec and any supplied plan. Without a plan, implement the whole spec directly. Do not request or generate a plan. With a plan, implement all units or only the complete units in the authorized scope. Check the following.

1. The spec is `Approved` and has requirement IDs. The plan, when present, maps its units and steps to those IDs.
2. At intake, verify prerequisites that determine whether the selected scope can proceed. Verify increment-specific prerequisites when entering that increment. Use current repository evidence and trace existing consumers when the current change relies on their behavior. If a selected step adds the connection, verify that wiring in that step. For a delivery unit, its scope, exclusions, acceptance criteria, and reserved work define the boundary. IDs alone do not.

The plan, when present, is an immutable execution input: read it for any purpose, never edit it for progress tracking, drift repair, or implementation decisions. Local plan artifacts are execution inputs, not implementation changes — exclude them from implementation diffs, changed-file summaries, review scope, and delivery artifacts, while preserving them on disk.

Stop on invalid inputs or unsatisfied scope prerequisites. Apply the Clarification Gate to input conflicts before implementation. Do not reopen settled design choices merely because alternatives exist.

## Clarification Gate

Apply this gate in any phase, including intake, for ambiguity, plan drift or conflicts, code/spec mismatches, or design doubts. Inspect the repository before asking anything it can answer:

1. Absorb cosmetic or local plan drift mechanically and record it. An invalidated plan assumption, dependency, or contract stops the invocation for plan regeneration. For a plan/spec contradiction, the spec wins; stop and regenerate the plan.
2. If the spec explicitly requires changing current behavior and introduces no unaddressed risk, follow it and record the expected mismatch. Otherwise, present substantive code/spec conflicts and ask whether the approved intent still holds; stop for a required spec revision under rule 4.
3. If multiple plausible interpretations or material design choices affecting approved behavior, fixed design, or confirmed architecture remain, explain evidence and trade-offs, ask a focused question with a recommendation when useful, and pause affected work rather than deciding silently. Decide autonomously implementation details within the selected scope and fixed contracts that propagate no unapproved constraint to unselected delivery units or out-of-scope modules — algorithms, private structure and naming, internal module interfaces owned by the selected scope, adapters, local splitting, and reuse of established patterns. User-visible navigation, container shape, action hierarchy, URL-synced state, and loading/empty/error/destructive UI behavior are observable contracts, not silent implementation details. A missing or unclear spec-level decision goes back to the spec; when executing partial plan scope, report a missing cross-unit coordination contract and pause affected work until supplied.
4. Record clarifications within approved behavior and fixed design. For any change to observable behavior, scope, acceptance criteria, or a fixed decision, pause implementation and end this invocation with a self-contained change context containing the conflict, evidence, affected approved inputs, and decisions still needed. The revised design must be resolved, written or superseded, reviewed, and approved through the project's normal routing before development resumes in a new invocation. Reconcile any plan, then reapply the Entry Contract. Conversation-only decisions never override the approved spec.

Ask only questions that materially affect faithful delivery. Group related questions when they share the same decision context.

## Coordination

Continue existing assignments that still match the task. Do not duplicate work already in progress. Delegate only when permitted, a contributor is available and you can verify the result without repeating the investigation. Otherwise work directly. Apply Phase 4 in either case.

For large deliveries with independently verifiable units, prefer a fresh implementation context per unit when available. Keep the delivery owner responsible for the full scope, shared decisions, integration, review and acceptance. Reuse the same implementer for related steps and repairs when practical. If isolation is unavailable, carry forward the same decisions and evidence in the current context. Context changes do not alter plan order, ownership or delivery boundaries.
- Make each assignment self-contained. State the goal, boundaries, dependencies, permitted edits and checks. Forbid further delegation.
- Give contributors the applicable [exploration](references/code-explorer.md), [implementation](references/code-implementer.md) or [review](references/code-reviewer.md) instructions or a direct link they can read.
- Supply the baseline, fixed decisions, applicable confirmed architecture and relevant approved inputs. Point to existing evidence and open risks. Include necessary excerpts if the sources are inaccessible. Ask for results, changed paths, affected contracts, evidence and open questions.

Handle user questions and coordinate shared decisions. Contributors may settle local details directly or through you. Reuse valid results.

- Record the starting contents of affected files, including untracked files. Give each file one writer at a time. You can assign a whole module to one writer. Follow branch, commit and push permissions even in isolated copies.
- Integrate changes from separate working copies before combined checks. For review, verification and acceptance, use a stable snapshot or wait for writes affecting the check to finish. Confirm that results still apply after integration.
- On pause or handoff, stop writes in the affected scope. Before delivery or early exit, confirm that you, any contributors and all processes started for this task have stopped writing. Compare changes with the baseline and reconcile the evidence.
- If you cannot confirm that writes have stopped, report the writers, files and resources involved. Do not reassign those files or declare completion. A timeout does not transfer ownership.

## Evidence Rules

- Retain actual commands, outcomes, and supporting evidence; never claim an unrun check passed. Reference shared results rather than duplicate them.
- Checks mandated by the spec or repository, or needed to prove acceptance, are required. Supplementary checks need a result or a reasoned disposition; a blocked required check remains incomplete.
- After integration or repairs, check which results still apply to the final state. When checks must share a build, version or environment, verify that the entire set meets that condition. Reuse valid results and rerun invalidated checks or report the gaps. Retry environment-blocked checks only after conditions change, and report their delivery impact.

## Phase 1: Intake & Baseline

1. Apply the Entry Contract against repository instructions, the project architecture document if present, and current state; retain the delivery boundary and fixed decisions. If the approved spec conflicts with confirmed architecture, pause affected work at the Clarification Gate; do not choose a winner during implementation.
2. For a new delivery, record the starting commit, working-tree status and patch, plus content baselines for overlapping pre-existing changed or untracked files, so later review can isolate the implementation diff without attributing or overwriting user work. When continuing the same delivery, recover its original baseline and distinguish earlier delivery work from unrelated changes. Never substitute the handoff state for that baseline. Keep unsupported claims open and clarify uncertain ownership before editing overlapping work.
3. Keep **spec acceptance coverage** for each in-scope criterion and other mandatory obligation (such as a migration). With a plan, track steps in the selected units separately. Do not list reserved work as pending. Record each test seam and each run's result once; link completed items to their evidence, with an `alternative verification` rationale where needed. State why blocked items remain open. Report changes and blockers, not the lists.

## Phase 2: Delivery Coordination

Verify the shared constraints that could invalidate work across the selected scope: responsibilities, interfaces, state ownership and ordering, compatibility, operational risks, and shared verification needs. Require direct evidence for critical shared contracts without pre-tracing each increment. For shared capabilities the selected work will create, check feasibility now, verify them when established, and confirm they are available before use. A local change may need only a brief check.

In Phases 2 and 3, start from supplied anchors and focused searches. Challenge key assumptions against the caller, branch, or configuration most likely to disprove them. Use runtime probes for discovery only when source evidence is inconclusive. Inspect relevant excerpts of large diffs, logs, and test output while retaining evidence for review. Apply the Clarification Gate to conflicts.

Use plan order as the sequential default. Honor unit prerequisites, reserved work and explicit instructions about order, pauses and delivery. A requested commit sequence does not by itself authorize commits. For each step use its coverage, anchors, dependencies, verification and completion criterion. Without a plan, choose ready, verifiable outcomes from remaining obligations and keep coupled behavior together. An increment can cover the whole spec and adds no approval or delivery boundary.

Run independent steps, outcomes or selected units in parallel only when all these conditions hold.
- Parallel work is permitted and all prerequisites are met.
- Each file has one writer at a time.
- Builds and checks use separate resources or take turns using shared outputs, ports and test data.
- You can track evidence per step and identify the changes, review results and acceptance checks for each unit.

Run conflicting operations in sequence. Defer detailed exploration of blocked work.

## Phase 3: Incremental Development

Choose the implementer before detailed exploration. Reuse context across related steps and verify each separately. The implementer traces the next observable behavior from entry point to test seam, then owns implementation through local verification.

Before expanding exploration, identify what remains unknown and how it could change the next action. Trace affected paths, state changes, and error handling as needed to implement the behavior, resolve failures, and verify affected contracts. Reconcile findings with the spec and coverage record. Resolve local design within fixed contracts. If a second module must interpret the same rule, state, protocol, or lifecycle, trace the actual caller to its owner before adding another decision point. Verify the affected behavior through that entry, including order changes that can alter the result.

Before a shared edit, obtain every required RED for the rules it changes together. Coordinate with other implementers if those rules span assignments.

Before changing user-facing UI, read [`references/ui-delivery.md`](references/ui-delivery.md) and apply it through review. Identify a comparable control on an adjacent screen and record the pattern to reuse. If none exists, record that and check against the project's established UI rules. Do not use neighboring UI to override the approved spec.

Choose stable public test seams that observe behavior and give focused, repeatable feedback across refactors. Apply the Clarification Gate if a new seam changes a fixed decision. Use TDD by default. Record the chosen check and rationale for any `alternative verification`, permitted only when:

- **Behavior cannot be observed automatically within scope and fixed design:** cite repository evidence showing why no correct automated observer can be added, and select the strongest practical check.
- **Declarative, generated, or non-executable artifact:** identify the deterministic validator, build, or dry run that verifies the criterion. Artifact type alone does not waive feasible tests of executable behavior.

1. Before editing, make sure you know the current contents of the target files. Re-read them if your view may be stale. Preserve unrelated user changes. Include required configuration, migrations, generated artifacts, and documentation. Update changed implementation facts in the same architecture document. Record drift without treating it as an agreed change.
2. Write tests first for one observable rule. At the same public seam, run related examples together (for a limit of 10, test 9, 10, and 11). Each case must catch a specific error. Run the new tests and record which cases fail because the target behavior is missing or incorrect (RED), not because of setup. Split the group if failures mask one another or cases test different rules. For behavior that requires TDD, do not implement the rule until you observe its intended RED. Then make the smallest change that satisfies the rule and rerun the group (GREEN). Testing the baseline after implementation cannot establish test-first RED. Refactor only if needed and rerun affected tests afterward.
3. If a new test is immediately green, check the current behavior and prove the test is sensitive to the intended rule. If the target behavior is missing, fix the test and rerun it before implementing. Use `already satisfied` only if GREEN and code evidence show the criterion was met before this delivery changed the behavior. Do not count behavior implemented in this delivery as already satisfied. Avoid unnecessary production changes; never manufacture RED or claim TDD.
4. Keep tests on observable behavior and mock only unavoidable external boundaries. Test the effects of constants, configuration, and adapters rather than source text or mock presence alone; test application contracts rather than unchanged framework mechanics. Derive expected values from an independent source of truth, such as the approved spec, a worked business example, or a known-correct result; never compute them by repeating the production algorithm or calling the code under test. For `alternative verification`, run the recorded strongest check and retain its rationale and result; never use it to bypass feasible behavioral testing.
5. Before advancing, run the current increment's targeted validation; for a plan step, satisfy its verification and completion criterion with evidence. Existing regression checks alone do not establish new behavior; for user-facing UI, automated unit or DOM checks alone do not establish rendered usability — run the rendered verification in `ui-delivery.md`, including comparison with the selected control or established UI rules in the affected states. Record what you checked or why browser inspection could not run; apply the Evidence Rules. During implementation and review repairs, run the smallest set of cases that exercises the changed behavior and its direct regression risks. Use the test runner’s case or scenario filter when available.

When creating or materially extending a suite, make each independent scenario runnable from a known state without executing unrelated scenarios. Reuse setup and runner features where practical. Keep sequences together when their history matters and preserve full regression coverage. Bound waits and shutdown. On success, failure, or timeout, release resources the check owns and preserve the original failure. A hung run has not passed even if its assertions succeeded.

For unexpected failures, locate the first divergence between expected and actual behavior using the smallest reliable reproduction. If the same failure recurs, reassess before editing again. Use new evidence or a specific prediction that distinguishes plausible causes. Avoid identical reruns unless testing intermittency. Retry environment blockers only under the Evidence Rules. After a focused fix, verify the original failure path if the focused check omitted relevant conditions.

Before closing an increment with automated tests, mentally check relevant wrong branches, wrong arguments, and missing required state changes or side effects. Strengthen tests when a realistic in-scope error would escape them; this check does not require mutation-testing infrastructure or tests for every private method.

Distinguish patch failures from pre-existing or environment failures and fix in-scope regressions before accepting the affected work. Apply the Clarification Gate when implementation or test evidence invalidates a design assumption or makes faithful implementation infeasible.

**Accept each increment.** Check each assigned criterion against the diff, cases, commands, results and RED timing. For delegated work, independently check consequential assumptions against the governing contract or prior behavior. A passing suite can share the implementation’s mistaken assumption. Reuse verified evidence and resolve gaps or contradictions before relying on the result.

**Integrate and verify.** Confirm each selected unit's acceptance, integration and required regression results. Verify the combined state across the selected scope, including interactions, migrations, documentation and final regression. Close integration gaps and recheck affected evidence before completing the final review.

## Phase 4: Independent Review

Use [the review instructions](references/code-reviewer.md). When permitted and available, use an independent read-only reviewer, reusing valid independent results first. Reviewers must not have implemented the changes they review. Prefer fresh context. Default to one reviewer, splitting by scope or perspective only when it reduces duplicated work. Track coverage of all three perspectives for each scope:

- **Implementation quality:** complexity, material duplication, readability, cohesion, and responsibility boundaries; exclude correctness, coverage, and compliance.
- **Behavioral correctness and risk:** regressions, acceptance edge cases, errors, user-facing interaction and state completeness when UI is in scope, concurrency, security, performance, and compatibility; exclude subjective style, structure, documentation, and process unless they cause a concrete defect, usability regression, or critical risk.
- **Delivery compliance and integration:** approved scope and requirement coverage, repository rules, architecture and interface contracts, verification evidence, configuration, migrations, documentation, and rollout; exclude general code quality and speculative defects.

Review verified portions early when useful. Identify the review task (unit, integrated delivery or repair), perspectives and implementation-only diff against its baseline. Use the existing coverage record to point reviewers from each assigned criterion to the relevant changes, cases, observed results and open risks. Await results and count only actual coverage.
After integration, reconcile unit reviews against the full selected scope. Assign each gap or invalidated check once, either to a unit reviewer or as an explicit part of the integrated review. Preserve any required separate reviews, sequencing and full re-reviews.
For gaps or stale results, resume independent review with the original reviewer or a qualified replacement when feasible. Self-review only the portions that cannot receive independent review and report the scope and reason as `Review: self-review (reason)`. Missing independent coverage blocks delivery when required by the user, spec or repository.

1. Consolidate findings using the review criteria. Record each decision and its reason. Unresolved or unverified blockers prevent delivery even if deferred. Reject unsupported claims and keep optional improvements separate.
2. Fix only confirmed blockers, preferably with the original implementer. Preserve the reviewed state including untracked content for a repair-only diff. Apply Phase 3 and focused regression checks.
3. Recheck material repairs with the follow-up template and affected perspectives, preferably with the same reviewer. Adjudicate incidental original blockers separately. Reopen closed findings only with new evidence.
4. Continue while evidence supports a concrete next action. If a blocker recurs, fixes undo each other or progress stalls, diagnose the cause and test a new prediction before editing again. If no safe next action remains, stop and report the risk, missing evidence and needed decision or access. Apply the Clarification Gate throughout.

## Phase 5: Delivery

When staging or preparing a commit, explicitly exclude local plan artifacts (`docs/plans/` or the project-defined planning location) unless the user or project policy requires committing them. When executing selected delivery units rather than the full plan, completion means the selected scope is complete and verified; requirements or units reserved for later delivery remain out of scope and must not be reported as incomplete current work or as completed spec coverage.

Summarize the coverage record by in-scope requirement ID. Map each acceptance criterion to its evidence and observed result, or mark it unverified and say why. For a tested criterion, reference its own case and result, not a sibling case's RED. Reference shared runs once. Report unmet mandatory delivery obligations separately if they have no requirement ID. Include:

- selected scope and delivered behavior;
- key files changed, validation actually run, review coverage (including self-review fallback), findings fixed or deferred, and unresolved blockers with the recommended next step;
- deviations, limitations, rollout steps, and pre-existing failures.

Complete only when all checks below hold; otherwise report the exact remaining work:

- [ ] Every in-scope acceptance criterion and mandatory delivery obligation is satisfied with evidence.
- [ ] Required verification passed, with observed pre-implementation RED for TDD-required behavior. Supplementary checks have results or reasoned dispositions.
- [ ] Review coverage meets Phase 4, its results are synthesized, and no must-fix remains.
- [ ] Changes remain within the approved scope and fixed decisions, and unrelated user work is preserved.

## Resume After Interruption

Recover assignments, ownership, decisions, open findings and progress from the current work and available records. Compare the commit, working tree and diff with the original baselines. Resolve uncertain ownership before writing. Refresh only missing, conflicting or stale inputs.
Resume unfinished work per scope, including interrupted reviews and repairs. Preserve valid results and finding dispositions. A summary alone cannot prove a check or review ran. Mark missing or contradictory evidence incomplete. Replaying a test on a pre-change baseline can confirm sensitivity but cannot prove RED preceded implementation.
