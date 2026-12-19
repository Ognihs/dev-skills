---
name: feature-dev
description: Implement and verify a complete approved spec directly, or follow its implementation plan for all or selected complete delivery units.
---

# Deliver an Approved Feature

Treat the approved spec as the authority for intended behavior and fixed decisions within its scope. Respect confirmed `Agreed` architecture decisions elsewhere; use `Proposed`, `Reconstructed`, or unknown-state architecture only as context. The spec takes precedence where they conflict. Current code is evidence of implementation, not authority over either intended source.

The main agent owns delivery, shared decisions, integration, and acceptance. Follow repository instructions and user authorization. Only the main agent may delegate. Only the current implementer (main agent or assigned worker) may edit project files. Keep phase status, acceptance and plan-step tracking, and review findings in the host's built-in task tracker or current context. Record each fact once; do not create repository files solely for progress tracking.

## Entry Contract

Require a complete approved spec; optionally also its implementation plan and an execution scope — the full plan or one or more complete delivery units. When no plan is supplied, the execution scope is the complete spec; deliver directly from the spec rather than requesting or generating a plan. Read the complete inputs at intake and keep them available for reference and recovery. During implementation, focus on the current increment and its necessary context while retaining the selected scope's overall constraints. Check:

1. The spec is `Approved` and has requirement IDs. The plan, when present, maps its units and steps to those IDs.
2. At intake, verify prerequisites that determine whether the selected scope can proceed. Verify increment-specific prerequisites when entering that increment. Use current repository evidence and trace existing consumers when the current change relies on their behavior. If a selected step adds the connection, verify that wiring in that step. For a delivery unit, its scope, exclusions, acceptance criteria, and reserved work define the boundary. IDs alone do not.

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

Handle simple lookups directly. Leave detailed exploration of an increment to its implementer. Before delegating exploration, ask whether you would still need to read most of the same code to implement or verify the change. If so, investigate directly. Otherwise, prefer delegating a specific independent question when permitted and available, such as whether other consumers rely on the old behavior, where a reusable pattern exists, or what an external dependency guarantees. Load [`references/code-explorer.md`](references/code-explorer.md) only for that assignment. Keep assignments disjoint. Follow the independent review requirement in Phase 4. For all assignments:

- Start each new agent in a fresh context when supported, without inheriting conversation history. If isolation is unavailable, report that limitation and keep the supplied context bounded. Forbid further delegation. Exploration and review are read-only.
- Supply the dispatch contract below using artifact paths or exact source text. Keep complete authoritative inputs accessible, carry relevant fixed constraints faithfully, and provide only the context needed for the assignment. For related follow-up questions, reuse the original explorer when available and identify relevant changes. Follow-up reviews may reuse their original reviewer with the bounded repair context.
- For exploration and review, start independent tasks in each permitted batch before waiting, respecting host capacity and project limits, including background restrictions. Coverage must not shrink with task count; never invent tasks to fill capacity.
- Synthesize results and verify important claims with targeted checks. Reuse supported findings. Reopen an investigated path only to resolve a specific gap, conflict, or change that could invalidate the evidence. For failed or incomplete exploration or review, default to at most one retry or reassignment in total, then cover the gap directly. If independent review is unavailable, prohibited, or incomplete, record why and label the part you cover as self-review.

```text
Task: goal, delivery boundary, and exclusions
Authority: complete approved input locations and applicable fixed constraints
Context: verified code anchors or implementation-only diff and baseline
Evidence: relevant existing verification and unresolved evidence gaps
Role and return: complete role reference, assigned questions or perspectives, required output, and unfinished scope
```

**One writer at a time.** Before delegating implementation or repair, record the current state of affected files (including untracked work) and specify the write scope and required checks. While the worker owns edits, do only independent read-only work or wait. Before any handoff, confirm the previous writer has finished or stopped editing and no processes it started can still write, then reconcile partial edits and evidence against that starting state. A timeout alone does not release ownership. If uncertain, pause affected writes.

## Evidence Rules

- Retain actual commands, outcomes, and supporting evidence; never claim an unrun check passed. Reference shared results rather than duplicate them.
- Checks mandated by the spec or repository, or needed to prove acceptance, are required. Supplementary checks need a result or a reasoned disposition; a blocked required check remains incomplete.
- Reuse evidence until relevant changes invalidate it. Retry environment-blocked checks only after conditions change, and report their delivery impact.

## Phase 1: Intake & Baseline

1. Apply the Entry Contract against repository instructions, the project architecture document if present, and current state; retain the delivery boundary and fixed decisions. Identify an explicit spec/architecture difference before treating it as a blocker.
2. For a new delivery, record the starting commit, working-tree status and patch, plus content baselines for overlapping pre-existing changed or untracked files, so later review can isolate the implementation diff without attributing or overwriting user work. When continuing the same delivery, recover its original baseline and distinguish earlier delivery work from unrelated changes. Never substitute the handoff state for that baseline. Keep unsupported claims open and clarify uncertain ownership before editing overlapping work.
3. Keep **spec acceptance coverage** for each in-scope criterion and other mandatory obligation (such as a migration). With a plan, track steps in the selected units separately. Do not list reserved work as pending. Record each test seam and each run's result once; link completed items to their evidence, with an `alternative verification` rationale where needed. State why blocked items remain open. Report changes and blockers, not the lists.

## Phase 2: Delivery Coordination

Verify the shared constraints that could invalidate work across the selected scope: responsibilities, interfaces, state ownership and ordering, compatibility, operational risks, and shared verification needs. Check critical shared contracts directly without pre-tracing each increment. For shared capabilities the selected work will create, check feasibility now, verify them when established, and confirm they are available before use. A local change may need only a brief check.

In Phases 2 and 3, start from supplied anchors and focused searches. Challenge key assumptions against the caller, branch, or configuration most likely to disprove them. Use runtime probes for discovery only when source evidence is inconclusive. Inspect relevant excerpts of large diffs, logs, and test output while retaining evidence for review. Apply the Clarification Gate to conflicts.

Enter Phase 3 once shared constraints are understood and the first unfinished increment can proceed. Defer implementation paths, local edge cases, and test details of later increments unless they could invalidate a current decision. Revisit shared decisions only when new evidence warrants it.

## Phase 3: Incremental Development

Repeat discovery, implementation, and verification for one increment at a time. An increment does not add an approval, independent review, or delivery boundary.

- **With a plan:** follow the selected units and steps in order. Before entering each selected unit, check only the additional entry conditions that apply to it. Use the earliest unfinished step's coverage, anchors, prerequisite contracts, verification, and completion criterion. Respect reserved work.
- **Spec only:** choose the next verifiable outcome whose prerequisites are met from the remaining acceptance criteria and mandatory obligations. Keep coupled behavior together. One increment may cover the entire spec. Do not pre-plan every increment or reassess whether a plan is needed.
- **Work in progress:** use recorded progress and applicable evidence to locate the next gap. Once found, continue there without auditing later increments first. If only verification, review, or delivery remains, resume that work directly.

**Choose the implementer before detailed exploration.** Implement directly for local changes or when you already have the necessary context. Prefer delegation when a distinct outcome has clear acceptance criteria, involves a separate code path or test setup, and can be accepted without repeating most of the investigation. Implement directly if delegation is prohibited or the host cannot support controlled writes and accessible evidence. Give the worker [the implementation role](references/code-implementer.md), the applicable workflow rules, and the evidence return requirements below. Reuse it for closely related increments when useful, preserving step order and verification at each step.

**The chosen implementer owns exploration through local verification.** Start with the next observable behavior. Trace the relevant entry point, existing behavior, and test seam. Once you can write a meaningful failing test or perform the required alternative verification, do so.

Before expanding exploration, identify what remains unknown and how it could change the next action. Trace affected paths, state changes, and error handling as needed to implement the behavior, resolve failures, and verify affected contracts. Reconcile findings with the spec and coverage record. Resolve local design within fixed contracts.

Complete the current increment's implementation and verification before investigating later increments unless shared behavior or dependencies require earlier coordination. Identify in-scope rules a shared edit will change together. Obtain each required RED before that edit, even for rules tested separately.

Before changing user-facing UI, read [`references/ui-delivery.md`](references/ui-delivery.md) and apply it through review. Identify a comparable control on an adjacent screen and record the pattern to reuse. If none exists, record that and check against the project's established UI rules. Do not use neighboring UI to override the approved spec.

Choose stable public test seams that observe behavior and give focused, repeatable feedback across refactors. Apply the Clarification Gate if a new seam changes a fixed decision. Use TDD by default. Record the chosen check and rationale for any `alternative verification`, permitted only when:

- **Behavior cannot be observed automatically within scope and fixed design:** cite repository evidence showing why no correct automated observer can be added, and select the strongest practical check.
- **Declarative, generated, or non-executable artifact:** identify the deterministic validator, build, or dry run that verifies the criterion. Artifact type alone does not waive feasible tests of executable behavior.

1. Before editing, make sure you know the current contents of the target files. Re-read them if your view may be stale. Preserve unrelated user changes. Include required configuration, migrations, generated artifacts, and documentation. If implementation changes a material architecture claim, reconcile the same architecture document with the code and approved spec. Record any unauthorized code divergence.
2. Write tests first for one observable rule. At the same public seam, run related examples together (for a limit of 10, test 9, 10, and 11). Each case must catch a specific error. Run the new tests and record which cases fail because the target behavior is missing or incorrect (RED), not because of setup. Split the group if failures mask one another or cases test different rules. For behavior that requires TDD, do not implement the rule until you observe its intended RED. Then make the smallest change that satisfies the rule and rerun the group (GREEN). Testing the baseline after implementation cannot establish test-first RED. Refactor only if needed and rerun affected tests afterward.
3. If a new test is immediately green, check the current behavior and prove the test is sensitive to the intended rule. If the target behavior is missing, fix the test and rerun it before implementing. Use `already satisfied` only if GREEN and code evidence show the criterion was met before this delivery changed the behavior. Do not count behavior implemented in this delivery as already satisfied. Avoid unnecessary production changes; never manufacture RED or claim TDD.
4. Keep tests on observable behavior and mock only unavoidable external boundaries. Test the effects of constants, configuration, and adapters rather than source text or mock presence alone; test application contracts rather than unchanged framework mechanics. Derive expected values from an independent source of truth, such as the approved spec, a worked business example, or a known-correct result; never compute them by repeating the production algorithm or calling the code under test. For `alternative verification`, run the recorded strongest check and retain its rationale and result; never use it to bypass feasible behavioral testing.
5. Before advancing, run the current increment's targeted validation; for a plan step, satisfy its verification and completion criterion with evidence. Existing regression checks alone do not establish new behavior; for user-facing UI, automated unit or DOM checks alone do not establish rendered usability — run the rendered verification in `ui-delivery.md`, including comparison with the selected control or established UI rules in the affected states. Record what you checked or why browser inspection could not run; apply the Evidence Rules. During implementation and review repairs, run the smallest set of cases that exercises the changed behavior and its direct regression risks. Use the test runner’s case or scenario filter when available.

When creating or materially extending a suite, make each independent scenario runnable from a known state without executing unrelated scenarios. Reuse setup and runner features where practical. Keep sequences together when their history matters and preserve full regression coverage. Bound waits and shutdown. On success, failure, or timeout, release resources the check owns and preserve the original failure. A hung run has not passed even if its assertions succeeded.

For unexpected failures, locate the first divergence between expected and actual behavior using the smallest reliable reproduction. If the same failure recurs, reassess before editing again. Use new evidence or a specific prediction that distinguishes plausible causes. Avoid identical reruns unless testing intermittency. Retry environment blockers only under the Evidence Rules. After a focused fix, verify the original failure path if the focused check omitted relevant conditions.

Before closing an increment with automated tests, mentally check relevant wrong branches, wrong arguments, and missing required state changes or side effects. Strengthen tests when a realistic in-scope error would escape them; this check does not require mutation-testing infrastructure or tests for every private method.

Distinguish patch failures from pre-existing or environment failures and fix in-scope regressions before review. Apply the Clarification Gate when implementation or test evidence invalidates a design assumption or makes faithful implementation infeasible.

**Accept the increment.** The main agent checks the increment diff, critical contracts, and evidence against the assigned criteria. Require inspectable records or original output excerpts showing commands, cases, results, and the order of required RED and implementation. Resolve gaps before advancing; do not repeat supported investigation or checks.

**Check completion.** The main agent completes each selected unit’s acceptance, integration, and required regression checks before advancing. Step results alone may leave these obligations open. Reuse valid results across steps, units, and final checks.

Before Phase 4, reconcile all selected coverage, including cross-requirement scenarios, migrations, documentation, and required final regression. Close gaps in the relevant increment. Proceed to review when the selected scope is verified and known in-scope regressions are addressed. Reopen checks only for relevant changes, new evidence, or concrete gaps.

## Phase 4: Independent Review

Read [`references/code-reviewer.md`](references/code-reviewer.md). When delegation is available and permitted, you must dispatch an independent, read-only reviewer who did not implement the change. Default to one reviewer covering all three perspectives below. Split perspectives across reviewers only when they require substantially different code or evidence and can be reviewed with little shared context. Assign each perspective to exactly one reviewer and record assignments.

- **Implementation quality:** complexity, material duplication, readability, cohesion, and responsibility boundaries; exclude correctness, coverage, and compliance.
- **Behavioral correctness and risk:** regressions, acceptance edge cases, errors, user-facing interaction and state completeness when UI is in scope, concurrency, security, performance, and compatibility; exclude subjective style, structure, documentation, and process unless they cause a concrete defect, usability regression, or critical risk.
- **Delivery compliance and integration:** approved scope and requirement coverage, repository rules, architecture and interface contracts, verification evidence, configuration, migrations, documentation, and rollout; exclude general code quality and speculative defects.

For initial review, give each reviewer its assigned perspectives, delivery boundary and acceptance criteria, the acceptance and plan-step tracking, and implementation-only diff from the recorded baselines. Dispatch is not completion. Wait for review results. A partial result counts only for the scope and perspectives actually reviewed. Self-review an uncovered scope only if delegation is unavailable or prohibited, or the attempt and any retry under Delegated Work failed to cover it. Report `Review: self-review (reason)` in the delivery language and state what was not independently reviewed. If the user, spec, or repository requires independent review, any such gap blocks completion.

Default budget: **one complete initial review, then at most two repair rounds**, regardless of reviewer count.

1. **Adjudicate.** After review results or completed, documented self-review cover every assigned scope and perspective, consolidate duplicates and apply the reference's must-fix criteria. Track findings as must-fix, resolved, deferred, or rejected with brief reasons. An unresolved or unverifiable must-fix still blocks completion; deferring it does not remove that obligation.
2. **Repair.** Before changing a confirmed batch, preserve the reviewed state sufficiently to reconstruct the repair-only diff, including relevant uncommitted or untracked content. Count a round when repair work begins. The main agent assigns each repair to the original implementer when practical, otherwise to one replacement or itself. Apply the same write handoff and evidence rules. Reassignment and retries never reset or extend the repair budget. Make minimal corrections following the Phase 3 implementation workflow and Evidence Rules, then run focused checks for the correction and its direct regression risks; omit incidental cleanup.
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

1. **Recover progress and check for changes.** Confirm writer ownership before resuming edits. Use available summaries and task records to recover the current scope, confirmed decisions, progress, and next action. Compare the current commit, working tree, and diff with recorded baselines and user changes. Ask if overlapping change ownership cannot be established safely. Re-read only the portions of approved inputs, repository instructions, and files needed to resolve missing, conflicting, or potentially stale information.
2. **Preserve evidence.** Reuse evidence under the Evidence Rules. A summary alone cannot prove that an acceptance criterion was met, a test ran, or a review was completed. Preserve finding dispositions and all review and repair rounds already used. Mark missing or contradictory evidence incomplete and never reset the budget. Verify required RED from existing records that show the test case failed for the intended reason before its implementation. If the timing or failure cannot be verified, mark RED unverified. After implementation, replaying the test on an isolated pre-change baseline can confirm that the test detects the defect, but cannot establish that RED was observed before implementation.
3. **Continue unfinished work.** Recheck only decisions affected by changed inputs and apply the Clarification Gate as needed. Restore missing shared context in Phase 2 or local evidence in the affected Phase 3 increment. Resume interrupted reviews or repairs in Phase 4 with their recorded scope and budget. Repeat only affected review perspectives and missing or stale validation. Resume at the earliest incomplete phase, retaining the environment-retry condition. Do not repeat completed exploration or validation solely because work resumed or context was reduced.
