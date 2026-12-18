---
name: feature-dev
description: Implement and verify an approved technical spec. Use when the task is to deliver the approved change or a selected part of it, with or without an implementation plan.
---

# Deliver an Approved Feature

Treat the approved spec as the authority for intended behavior and fixed decisions within its scope. Respect confirmed `Agreed` architecture decisions elsewhere; use `Proposed`, `Reconstructed`, or unknown-state architecture only as context. The spec takes precedence where they conflict. Current code is evidence of implementation, not authority over either intended source.

Unless the user explicitly states, otherwise ONLY the main agent may modify files; follow all repository instructions. Keep phase status, acceptance and plan-step tracking, and review findings in the host's built-in task tracker or current context. Record each fact once; do not create repository files solely for progress tracking.

## Entry Contract

Require a complete approved spec; optionally also its implementation plan and an execution scope — the full plan or one or more complete delivery units. When no plan is supplied, the execution scope is the complete spec; deliver directly from the spec rather than requesting or generating a plan. Read the complete inputs at intake and keep them available for reference and recovery. During implementation, focus on the current increment and its necessary context while retaining the selected scope's overall constraints. Check:

1. The spec is `Approved` and has requirement IDs. The plan, when present, maps its units and steps to those IDs.
2. The selected scope must be dependency-closed, or all excluded prerequisites must be proven satisfied by current repository evidence. For a delivery unit, its scope, exclusions, acceptance criteria, and reserved work define the boundary; IDs alone do not.

The plan, when present, is an immutable execution input: read it for any purpose, never edit it for progress tracking, drift repair, or implementation decisions. Local plan artifacts are execution inputs, not implementation changes — exclude them from implementation diffs, changed-file summaries, review scope, and delivery artifacts, while preserving them on disk.

Stop on invalid inputs or unsatisfied scope prerequisites. Apply the Clarification Gate to input conflicts before implementation. Do not reopen settled design choices merely because alternatives exist.

## Clarification Gate

Apply this gate in any phase, including intake, for ambiguity, plan drift or conflicts, code/spec mismatches, or design doubts. Inspect the repository before asking anything it can answer:

1. Absorb cosmetic or local plan drift mechanically and record it. An invalidated plan assumption, dependency, or contract stops the invocation for plan regeneration. For a plan/spec contradiction, the spec wins; stop and regenerate the plan.
2. If the spec explicitly requires changing current behavior and introduces no unaddressed risk, follow it and record the expected mismatch. Otherwise, present substantive code/spec conflicts and ask whether the approved intent still holds; stop for a required spec revision under rule 4.
3. If multiple plausible interpretations or material design choices affecting approved behavior, fixed design, or `Agreed` architecture remain, explain evidence and trade-offs, ask a focused question with a recommendation when useful, and pause affected work rather than deciding silently. Decide autonomously implementation details within the selected scope and fixed contracts that propagate no unapproved constraint to unselected delivery units or out-of-scope modules — algorithms, private structure and naming, internal module interfaces owned by the selected scope, adapters, local splitting, and reuse of established patterns. User-visible navigation, container shape, action hierarchy, URL-synced state, and loading/empty/error/destructive UI behavior are observable contracts, not silent implementation details. A missing or unclear spec-level decision goes back to the spec; when executing partial plan scope, report a missing cross-unit coordination contract and pause affected work until supplied.
4. Record clarifications within approved behavior and fixed design. For any change to observable behavior, scope, acceptance criteria, or a fixed decision, pause implementation and end this invocation with a self-contained change context containing the conflict, evidence, affected approved inputs, and decisions still needed. The revised design must be resolved, written or superseded, reviewed, and approved through the project's normal routing before development resumes in a new invocation. Reconcile any plan, then reapply the Entry Contract. Conversation-only decisions never override the approved spec.

Ask only questions that materially affect faithful delivery. Group related questions when they share the same decision context.

## Delegated Work

Explore directly by default (Phase 2). Follow the independent review requirement in Phase 4. For delegated work:

- Start each delegated exploration or initial review in a fresh context when supported, without inheriting conversation history. If isolation is unavailable, report that limitation and keep the supplied context bounded. Require read-only work and no further delegation.
- Supply the dispatch contract below using artifact paths or exact source text. Keep complete authoritative inputs accessible, carry relevant fixed constraints faithfully, and provide only the context needed for the assignment. Follow-up reviews may reuse their original reviewer with the bounded repair context.
- When splitting work, start independent tasks in each permitted batch before waiting, respecting host capacity and project limits, including background restrictions. Coverage must not shrink with task count; never invent tasks to fill capacity.
- Synthesize results and verify important claims. For a failed or incomplete delegated task, default to at most one retry or reassignment in total, then cover the gap directly. If independent review is unavailable, prohibited, or incomplete, record why and label the part you cover as self-review.

```text
Task: goal, delivery boundary, and exclusions
Authority: complete approved input locations and applicable fixed constraints
Context: verified code anchors or implementation-only diff and baseline
Evidence: relevant existing verification and unresolved evidence gaps
Role and return: complete role reference, assigned questions or perspectives, required output, and unfinished scope
```

## Evidence Rules

- Retain actual commands, outcomes, and supporting evidence; never claim an unrun check passed. Reference shared results rather than duplicate them.
- Checks mandated by the spec or repository, or needed to prove acceptance, are required. Supplementary checks need a result or a reasoned disposition; a blocked required check remains incomplete.
- Reuse evidence until relevant changes invalidate it. Retry environment-blocked checks only after conditions change, and report their delivery impact.

## Phase 1: Intake & Baseline

1. Apply the Entry Contract against repository instructions, the project architecture document if present, and current state; retain the delivery boundary and fixed decisions. Identify an explicit spec/architecture difference before treating it as a blocker.
2. Record the starting commit, working-tree status and patch, plus content baselines for overlapping pre-existing changed or untracked files, so later review can isolate the implementation diff without attributing or overwriting user work.
3. Keep **spec acceptance coverage** for each in-scope criterion and other mandatory obligation (such as a migration). With a plan, track steps in the selected units separately. Do not list reserved work as pending. Record each test seam and each run's result once; link completed items to their evidence, with an `alternative verification` rationale where needed. State why blocked items remain open. Report changes and blockers, not the lists.

## Phase 2: Implementation Discovery

Start with supplied anchors and focused searches to verify entry points, affected callers, and tests in current code. Expand beyond relevant excerpts when the decision or risk requires it. For large diffs, logs, or test runs, inspect the relevant output and retain the evidence needed for review. Trace the main call chain yourself, then check any other paths affected by the change. Check key implementation or compatibility assumptions against the caller, branch, or configuration most likely to disprove them, using a runtime check only if the source evidence is inconclusive. Delegate only an unresolved question needing substantial separate investigation, such as whether a legacy consumer still requires the old format. Load [`references/code-explorer.md`](references/code-explorer.md) only for that assignment. Keep assignments disjoint.

Establish the critical flows, contracts, state changes, public test seams, and operational concerns within scope. Before changing user-facing UI, read [`references/ui-delivery.md`](references/ui-delivery.md) and apply it through review. Identify a comparable control on an adjacent screen and record the pattern to reuse. If none exists, record that and check against the project's established UI rules. Do not use neighboring UI to override the approved spec.

After exploration:

1. Reconcile code, spec, and the acceptance and plan-step tracking. Route conflicts through the Clarification Gate.
2. Confirm responsibilities, interfaces, and state flow needed across the selected scope. Resolve local implementation structure and error handling for the next increment within those contracts; defer later increments' private design until needed.
3. Choose stable public test seams that observe behavior and give repeatable, focused feedback. Prefer existing seams that survive refactoring; apply the Clarification Gate if a new seam changes a fixed design decision.
4. Use `TDD` by default for behavior that can be meaningfully tested automatically. Permit `alternative verification` only under either condition below.

   - **Behavior cannot be observed automatically within scope and fixed design:** cite repository evidence showing why no correct automated observer can be added, and select the strongest practical check.
   - **Declarative, generated, or non-executable artifact:** identify the deterministic validator, build, or dry run that verifies the criterion. Artifact type alone does not waive feasible tests of executable behavior.

Record the chosen check and any required alternative-verification rationale. Proceed once critical connections and test seams are verified for the selected scope; stop exploring when further reading is unlikely to change implementation, verification, or risk assessment. Revisit only what new evidence calls into question.

## Phase 3: Implementation

1. Before editing, make sure you know the current contents of the target files. Re-read them if your view may be stale. Preserve unrelated user changes. With a plan, follow its ordered steps within the selected units, using the current step's coverage, anchors, prerequisite contracts, and completion criterion as the working boundary; complete each step's test-and-implementation cycles before advancing. Without a plan, work in logical, verifiable increments. Include required configuration, migrations, generated artifacts, and documentation. If implementation changes a material architecture claim, reconcile the same architecture document with the code and approved spec; record any unauthorized code divergence.
2. Write tests first for one observable rule. At the same public seam, run related examples together (for a limit of 10, test 9, 10, and 11). Each case must catch a specific error. Run the new tests and record which cases fail because the target behavior is missing or incorrect (RED), not because of setup. Split the group if failures mask one another or cases test different rules. For behavior that requires TDD, do not implement the rule until you observe its intended RED. Then make the smallest change that satisfies the rule and rerun the group (GREEN). Testing the baseline after implementation cannot establish test-first RED. Refactor only if needed and rerun affected tests afterward.
3. If a new test is immediately green, check the current behavior and prove the test is sensitive to the intended rule. If the target behavior is missing, fix the test and rerun it before implementing. Use `already satisfied` only if GREEN and code evidence show the criterion was met before this delivery changed the behavior. Do not count behavior implemented in this delivery as already satisfied. Avoid unnecessary production changes; never manufacture RED or claim TDD.
4. Keep tests on observable behavior and mock only unavoidable external boundaries. Test the effects of constants, configuration, and adapters rather than source text or mock presence alone; test application contracts rather than unchanged framework mechanics. Derive expected values from an independent source of truth, such as the approved spec, a worked business example, or a known-correct result; never compute them by repeating the production algorithm or calling the code under test. For `alternative verification`, run the recorded strongest check and retain its rationale and result; never use it to bypass feasible behavioral testing.
5. Before advancing, run the current increment's targeted validation; for a plan step, satisfy its verification and completion criterion with evidence. Existing regression checks alone do not establish new behavior; for user-facing UI, automated unit or DOM checks alone do not establish rendered usability — run the rendered verification in `ui-delivery.md`, including comparison with the selected control or established UI rules in the affected states. Record what you checked or why browser inspection could not run; apply the Evidence Rules. During implementation and review repairs, run the smallest set of cases that exercises the changed behavior and its direct regression risks. Use the test runner’s case or scenario filter when available. Run the required full regression at the end of the delivery unit, or at the end of the selected scope. If the final unit’s regression also covers the full spec, reuse that result for spec completion.

When creating or materially extending a suite, make each independent scenario runnable from a known state without executing unrelated scenarios. Reuse setup and runner features where practical. Keep sequences together when their history matters and preserve full regression coverage. Bound waits and shutdown. On success, failure, or timeout, release resources the check owns and preserve the original failure. A hung run has not passed even if its assertions succeeded.

For unexpected failures, locate the first divergence between expected and actual behavior using the smallest reliable reproduction. If the same failure recurs, reassess before editing again. Use new evidence or a specific prediction that distinguishes plausible causes. Avoid identical reruns unless testing intermittency. Retry environment blockers only under the Evidence Rules. After a focused fix, verify the original failure path if the focused check omitted relevant conditions.

Before closing an increment with automated tests, mentally check relevant wrong branches, wrong arguments, and missing required state changes or side effects. Strengthen tests when a realistic in-scope error would escape them; this check does not require mutation-testing infrastructure or tests for every private method.

Distinguish patch failures from pre-existing or environment failures and fix in-scope regressions before review. Apply the Clarification Gate when implementation or test evidence invalidates a design assumption or makes faithful implementation infeasible.

Once the selected increments meet their completion criteria, required evidence is ready, and known in-scope regressions are addressed, proceed to review. Reopen completed checks only for a change, new evidence, or a concrete coverage gap.

## Phase 4: Independent Review

Read [`references/code-reviewer.md`](references/code-reviewer.md). When delegation is available and permitted, you must dispatch an independent, read-only reviewer who did not implement the change. Default to one reviewer covering all three perspectives below. Split perspectives across reviewers only when they require substantially different code or evidence and can be reviewed with little shared context. Assign each perspective to exactly one reviewer and record assignments.

- **Implementation quality:** complexity, material duplication, readability, cohesion, and responsibility boundaries; exclude correctness, coverage, and compliance.
- **Behavioral correctness and risk:** regressions, acceptance edge cases, errors, user-facing interaction and state completeness when UI is in scope, concurrency, security, performance, and compatibility; exclude subjective style, structure, documentation, and process unless they cause a concrete defect, usability regression, or critical risk.
- **Delivery compliance and integration:** approved scope and requirement coverage, repository rules, architecture and interface contracts, verification evidence, configuration, migrations, documentation, and rollout; exclude general code quality and speculative defects.

For initial review, give each reviewer its assigned perspectives, delivery boundary and acceptance criteria, the acceptance and plan-step tracking, and implementation-only diff from the recorded baselines. Dispatch is not completion. Wait for review results. A partial result counts only for the scope and perspectives actually reviewed. Self-review an uncovered scope only if delegation is unavailable or prohibited, or the attempt and any retry under Delegated Work failed to cover it. Report `Review: self-review (reason)` in the delivery language and state what was not independently reviewed. If the user, spec, or repository requires independent review, any such gap blocks completion.

Default budget: **one complete initial review, then at most two repair rounds**, regardless of reviewer count.

1. **Adjudicate.** After review results or completed, documented self-review cover every assigned scope and perspective, consolidate duplicates and apply the reference's must-fix criteria. Track findings as must-fix, resolved, deferred, or rejected with brief reasons. An unresolved or unverifiable must-fix still blocks completion; deferring it does not remove that obligation.
2. **Repair.** Before changing a confirmed batch, preserve the reviewed state sufficiently to reconstruct the repair-only diff, including relevant uncommitted or untracked content. Count a round when repair work begins. Make minimal corrections following the Phase 3 implementation workflow and Evidence Rules, then run focused checks for the correction and its direct regression risks; omit incidental cleanup.
3. **Handle failure.** Failed required post-correction checks or unresolved/reappearing must-fix findings end the current repair round. Reassess the cause before using a remaining round; no additional approval is needed solely because a round failed. Do not hide repeated repairs inside one round. Expected TDD RED is not a failed correction; supplementary checks and environment blockers follow the Evidence Rules.
4. **Verify repairs.** After validation passes, review material repairs using the reference's templates and only affected perspectives. Reuse the original owner or a replacement.
5. **Keep scope stable.** Adjudicate incidental original blockers separately without resetting the budget. Reopen resolved/deferred findings only with new evidence.
6. **Stop at the limit.** If blockers remain after two rounds, report them, non-convergence reasons, missing evidence, and the recommended next step. Obtain user direction before more rounds; new severe findings do not automatically extend the budget.

The Clarification Gate also applies to repairs and material trade-offs. Budget exhaustion is not approval.

## Phase 5: Delivery

When staging or preparing a commit, explicitly exclude local plan artifacts (`docs/plans/` or the project-defined planning location) unless the user or project policy requires committing them. When executing selected delivery units rather than the full plan, completion means the selected scope is complete and verified; requirements or units reserved for later delivery remain out of scope and must not be reported as incomplete current work or as completed spec coverage.

Summarize the coverage record by in-scope requirement ID. Map each acceptance criterion to its evidence and observed result, or mark it unverified and say why. For a tested criterion, reference its own case and result, not a sibling case's RED. Reference shared runs once. Report unmet mandatory delivery obligations separately if they have no requirement ID. Include:

- selected scope and delivered behavior;
- key files changed, validation actually run, review coverage (including self-review fallback), findings fixed or deferred, rounds used, and unresolved blockers with the recommended next step;
- deviations, limitations, rollout steps, and pre-existing failures.

Complete only when all checks below hold; otherwise report the exact remaining work:

- [ ] Every in-scope acceptance criterion and mandatory delivery obligation is satisfied with evidence.
- [ ] Required verification passed, with observed pre-implementation RED for TDD-required behavior. Supplementary checks have results or reasoned dispositions.
- [ ] Review coverage meets Phase 4, its results are synthesized, and no must-fix remains.
- [ ] Changes remain within the approved scope and fixed decisions, and unrelated user work is preserved.

## Resume After Interruption

After an interruption, resumed session, context reduction, or handoff:

1. **Recover progress and check for changes.** Use available summaries and task records to recover the current scope, confirmed decisions, progress, and next action. Compare the current commit, working tree, and diff with recorded baselines and user changes. Ask if overlapping change ownership cannot be established safely. Re-read only the portions of approved inputs, repository instructions, and files needed to resolve missing, conflicting, or potentially stale information.
2. **Preserve evidence.** Reuse evidence under the Evidence Rules. A summary alone cannot prove that an acceptance criterion was met, a test ran, or a review was completed. Preserve finding dispositions and all review and repair rounds already used. Mark missing or contradictory evidence incomplete and never reset the budget. Verify required RED from existing records that show the test case failed for the intended reason before its implementation. If the timing or failure cannot be verified, mark RED unverified. After implementation, replaying the test on an isolated pre-change baseline can confirm that the test detects the defect, but cannot establish that RED was observed before implementation.
3. **Continue unfinished work.** Recheck only decisions affected by changed inputs and apply the Clarification Gate as needed. Resolve missing discovery evidence as in Phase 2; restore missing review as in Phase 4. Repeat only affected review perspectives and missing or stale validation. Resume at the earliest incomplete phase, retaining the environment-retry condition. Do not repeat completed exploration or validation solely because work resumed or context was reduced.
