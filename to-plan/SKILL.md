---
name: to-plan
description: Use an approved spec and current code to write one ordered, verifiable delivery plan for the work that remains. Use when asked to plan staged delivery or coordination across modules, including after part of the work is done. Do not use to decide whether a plan is needed, reopen design decisions, or implement the work.
---

# Spec to Delivery Plan

If asked only for a contribution such as a draft unit or a review, return the requested text, evidence or findings, then stop. Do not delegate, ask the user for decisions or edit the plan file.

For a complete plan, cover all remaining work without reopening approved decisions.

## Entry Check

Require an approved spec with requirement IDs, repository instructions, and access to current code. Read the complete spec, repository instructions and applicable decisions in the project architecture document, if present. Inspect current code, tests, and configuration along the paths relevant to the following checks.

1. Verify the spec is `Approved`; a Draft spec has no plan, report it instead.
2. Inspect the repository for work already delivered; plan only what remains.
3. Stop and report when the spec conflicts with confirmed architecture, contains a spec-level ambiguity or missing fixed decision, or when completing the delivery design would require adding or changing a spec-level decision.
4. When a path or symbol the spec cites is missing, investigate first: renames, moves, and equivalent replacements are verified and used as current anchors; stop only when a substantive assumption the spec makes about the current implementation has actually failed.
5. When a change location, reuse choice, or dependency relies on existing behavior, trace the target scenario from its entry point through the code or configuration that selects that behavior. Before changing a shared component, check which other consumers the change would affect. For example, a validator can still exist after the target entry point has switched to another one.
6. If the spec requires a connection that the current flow lacks, assign the work to establish it to a step. When the spec fixes only the behavior, leave local reuse choices to the executor unless another step or module needs a specific contract.

## Plan Structure

Two levels:

- **Delivery Unit** — the only plan-level delivery boundary: one independently verifiable stable repository state. Map requirements at this level (`Unit 1: S1 full / S2 partial: <portion>; remaining: <portion>`).
- **Step** — the execution and recovery unit inside a unit. Each step produces one independently verifiable implementation increment, preferring observable behavioral increments where practical. Size it by both verification boundaries and simultaneous reasoning, not code volume. A step worth independent delivery is promoted to a unit at generation time; there is no step-level downstream entry.

Each unit states: its delivery boundary and stable state, included and reserved work, prerequisite contracts, ordered implementation increments, fixed module-level decisions, acceptance criteria, and verification. State any additional condition for entering a later unit only when it adds a real prerequisite.

Each step states: covered requirement IDs (full or partial), genuine dependencies, anchors, implementation intent, test-first order (the TDD loop itself stays with the executor), a concrete verification command or procedure, and a separate evidence-based completion criterion. No method-level design and no line-level or code-level instructions; a one-sentence execution rationale is allowed. Keep a behavior's test-and-implementation cycle inside its step rather than splitting it into individual actions.

Before drafting, read [`references/plan-template.md`](references/plan-template.md) completely and use its default structure in the user's language. Preserve source, coverage, delivery boundaries, implementation intent, and verification information; omit optional fields with no useful content instead of filling them with `N/A`. Include a delivery overview only when the structure or ordering needs explanation.

## Unit and Step Granularity

- Consider separate units when distinct lifecycles, entry points, or verification environments can yield independently deliverable states. Weigh the benefit against repeated setup, review, and integration. A shared screen or test command alone does not bind behaviors into one unit.

- Split broad work when separately verifiable increments reduce the behaviors, state lifecycles, or data paths the executor must reason about together. When an increment supplies a later one, state the contract the latter can rely on. Sharing a file or verification command does not establish a single step.
- Keep coupled mechanisms together when splitting would make every step reconstruct the same invariants or leave no verifiable intermediate result. Do not introduce production scaffolding solely to manufacture step boundaries.
- For user-facing UI, keep a view's primary flow coupled with its approved state ownership and applicable loading, empty, pending, error, and confirmation states unless a later step or unit explicitly reserves a separable slice; never leave approved UI states unowned or deferred to an unspecified polish pass.
- Scrutinize steps such as "configuration through all paths" or "complete asynchronous lifecycle": identify distinct verifiable flows where possible, while retaining their shared contracts.
- Reuse unit context in existing step fields. Add only missing execution context or reserved work that prevents a concrete misunderstanding; do not repeat the spec, prescribe private methods or structures, or turn the plan into an implementation recipe.

## Anchors

- **Concrete**: modules, classes, public interfaces, or test entry points verified to exist now.
- **Logical**: a contract or stable state an earlier unit will produce; never predict its concrete class names.
- **New artifacts of this unit**: name a file or signature concretely only when the name itself is a valuable execution constraint; otherwise describe the responsibility and logical contract. Do not predict file names or private structure for the sake of detail.

## Provenance Header

Record `Source spec: <path> + <approved content identifier, when practical>` and `Planned against: <repository baseline revision>`. This identifies provenance only. Staleness is judged by whether the spec content changed and whether the repository still satisfies the plan's key assumptions, anchors, dependencies, and contracts, following the shared conflict classification.

## Rules

- Follow the approved spec for feature scope and behavior, and the confirmed architecture for structure. If no architecture document exists, use the approved spec's scoped architecture decisions. A contradiction found while reviewing this plan is fixed or rewritten within this invocation until the plan is faithful to the spec; stop and return to the spec when resolving the contradiction requires a design decision or changing confirmed architecture.
- Maintain one complete requirement coverage index, including the scope and repository evidence of already satisfied work. Unit and step mappings define local execution boundaries; keep already satisfied evidence in the index rather than repeating it in a separate section.
- Provide a safe sequential order. State binding order constraints and real dependencies within and across units, naming what each supplies. Position alone creates no dependency. Leave parallelism and staffing to execution. Fixed module-level decisions record necessary coordination, not repeated spec requirements or new spec-level decisions.
- Cite every existing path and symbol from verified repository state, never memory.
- A step may reference its unit's shared anchors. Use test-first automation when meaningful; otherwise identify the strongest practical verification and explain why. Verification commands must use known repository facilities when practical; mark a new verification entry point and the step that will establish it. Completion criteria describe observable results, not actions performed.
- When later increments depend on a new verification capability, name the step that establishes it, the setup or observation it supplies, and which behaviors need focused runs. Preserve sequences whose history is part of the check. Leave the runner and private test design to the executor unless a shared contract requires otherwise.
- Where approved behavior is easy to misread, add a small representative case to the existing test-first or completion information: initial conditions, event order or input, and observable result. Examples clarify approved behavior; they neither add decisions nor replace complete acceptance coverage. Do not require examples for straightforward steps or enumerate every edge case.
- Unit verification proves the delivered behavior and critical connections, including required migration, compatibility, regression, and — when user-facing UI is delivered — automated behavioral checks plus a supplementary rendered walkthrough of applicable navigation, state persistence, and non-happy UI states when live browser rendering is available (unless the spec or repository makes browser E2E mandatory). Assign remaining overall delivery checks to the final unit. Expand approved migration, rollout, and recovery requirements into dependencies, steps, and acceptance checks; stop if a necessary spec-level strategy is missing.
- The plan requires no user approval; offer a quick review without blocking on it. Design discussion history and alternatives stay out of the plan.
- Spec revision or material repository drift that invalidates plan assumptions, anchors, dependencies, or contracts requires complete regeneration; cosmetic or local drift follows downstream drift rules.
- For downstream consumers the plan is an immutable execution input: readable for any purpose, never edited for progress tracking, drift repair, or implementation decisions.

## Final Review

Review the complete draft before handoff. Use independent review when required by the user, spec or repository, or when the plan relies on a material cross-module contract, non-trivial state recovery, migration, cutover or compatibility behavior. Otherwise self-review.
For independent review, reuse or assign a read-only reviewer who did not draft the plan. For the first reading, exclude the author’s reasoning. Give the reviewer the approved spec, applicable confirmed architecture, repository rules and current baseline including local changes. Have them trace acceptance scenarios before reading the draft. Ask for material issues with the scenario, source evidence, consequence and affected step. Forbid further delegation. Verify findings and reuse valid independent checks when rechecking affected work.

Try to complete missing independent checks with a qualified reviewer. If that is unavailable or prohibited, self-review the gaps and disclose the scope, reason and evidence limits. Never assume unverified facts. If the user, spec or repository mandates independent review, report missing coverage and stop before handoff. No separate plan approval is needed.

Before completion check and repair:

- [ ] Every approved requirement is fully covered by the ordered units or explicitly verified as already satisfied; partial mappings distinguish delivered, already satisfied, and remaining portions.
- [ ] Every unit defines its delivery boundary, reserved work, acceptance criteria, and verification; every step has requirement coverage, usable anchors, verification, and a verifiable completion criterion.
- [ ] Step boundaries reduce simultaneous reasoning where practical, with clear prerequisite contracts; coupled invariants remain intact. A fresh executor can locate and verify the increment without rediscovering its coordination, while still owning local implementation design.
- [ ] Re-derive consequential paths from the approved acceptance scenarios and current repository, not just the draft's anchors. Check the caller, branch, configuration, or existing consumer most likely to invalidate each material assumption, including work marked already satisfied. For each missing connection the spec requires, identify the step that establishes it before use and the check that would fail if it were absent. Mark new artifacts and verification entry points. Repair the draft and recheck affected steps and their dependents before handoff.
- [ ] Verification proves critical connections and the selected stable states, with remaining overall delivery checks assigned to the final unit.
- [ ] The plan contradicts neither the spec nor confirmed architecture, adds no spec-level decisions, and repeats no design rationale; a fresh executor can use it without discussion history.

## Output

Write the complete plan to `docs/plans/<YYYY-MM-DD>-<topic>-plan.md` (or the project-defined planning location) in the user's language. The plan is a local execution artifact: written to disk for development, resume, and multi-unit execution. Do not stage or commit the generated plan unless explicitly required by project policy or the user. Report the plan path and the covered requirement IDs, then hand off the spec plus this plan to development without starting it.
