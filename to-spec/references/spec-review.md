# Spec Review

Review the written spec after drafting and after every requested semantic revision. A status-only transition from the exact reviewed Draft to `Approved` does not require another review. Fix document structure, wording, and internal consistency issues that do not require a new design decision before asking for approval. Report any unresolved design decision as a blocking issue to the caller, or recommend a design workflow when invoked directly; do not invent or silently choose the missing decision in this review.

Review an existing Approved spec without editing it unless document editing is explicitly authorized. A wording-only edit that preserves semantics may retain `Approved`; any semantic edit must follow the parent skill's transition back to `Draft`, final review, and renewed approval rules.

Before revalidating an Approved spec, identify its approved semantic baseline from current-session approval evidence or version history and compare the current document against it. If the baseline is unavailable, report `Approval Unverified`; if the semantic content differs, report `Issues Found`. Never infer continued approval from the current `Status` field alone.

## Review Method

Use independent review when required by the user, spec or repository, or when the spec fixes material cross-module contracts, non-trivial state transitions, migration, cutover or compatibility behavior. Otherwise self-review. For independent review, reuse or assign a read-only reviewer who did not draft the spec or shape the decisions under review. Start the first reading without the author’s discussion. Reuse a qualified reviewer for follow-up checks.

Supply the complete current spec, repository instructions, applicable confirmed architecture and approved contracts, necessary verified code anchors, and the review question below. Keep authoritative inputs accessible. Exclude the author's conversation history, preferred answers, and conclusions about what should pass. Require read-only work and no further delegation.

```text
Read the spec and necessary repository evidence as a developer who cannot consult its author. Report missing or contradictory decisions that force a consequential guess, or a specified design that causes a concrete failure, violates a confirmed boundary, or creates a material maintenance or verification risk. Trace the affected path and explain the consequence. Where evidence supports a simpler existing owner or contract, identify it. For each item, cite the section or source, state the question, and explain its implementation impact. Skip wording preferences and private code-level choices the spec leaves to the developer; for user-facing UI, missing navigation, container/action hierarchy, state ownership, shared-pattern alignment, or non-happy UI states are consequential spec gaps, not developer-local details. If no important gap remains, say so; report any unexamined scope or unavailable evidence.
```

Reconcile findings against the document and repository evidence, then apply the blocking checks below. Repair document issues within the resolved design; return missing design decisions to the caller rather than settling them in review. On a semantic revision, repeat the applicable checks and independent reading for affected decisions and dependencies, reusing still-valid findings from unchanged areas. Preserve the existing approval and reapproval rules.

If independent checks are incomplete, seek coverage from a qualified reviewer where permitted. Self-review only the remaining gaps and disclose the scope, reason and evidence limits. If the user, spec or repository mandates independent review, report missing coverage as a blocking issue and pause approval, revalidation and handoff until covered.

## Blocking Checks

- **Completeness:** No placeholder, `TODO`, `TBD`, missing required behavior, or unaddressed dependency blocks implementation.
- **Consistency:** Requirements, architecture, interfaces, data flow, and tests do not contradict one another.
- **Clarity:** A developer cannot reasonably implement a materially different behavior from the same wording.
- **Scope:** Independent subsystems are not hidden in one spec. A coherent large change may remain one spec and receive an implementation plan later.
- **Semantic ambiguity:** The same wording does not allow two reasonable implementers to reach different spec-level semantics or fixed design — covering observable behavior, stable contracts, data semantics, responsibility boundaries, and migration/compatibility policy.
- **User-facing UI contract:** When user-facing UI is in scope, every UX mechanic applicable to the changed surface — route/shell integration, entry/exit/cancel navigation, container and shared-component alignment with existing screens or agreed UI baseline, primary action and option hierarchy, URL versus local state ownership, realistic content bounds, and loading/empty/pending/error/permission/destructive states — is fixed concretely enough that implementation will not improvise user experience, without demanding boilerplate for absent mechanics.
- **Dependency completeness:** Behavior that depends on a migration, a compatibility condition, another requirement, or a specific state carries that relationship written in the spec, not only in a prior conversation.
- **Reading layers:** For a new or reformatted expanded spec, check that the overview appears before the requirements and lets a reader confirm the chosen direction without reconstructing it from the details. Trace overview claims to binding decisions; a diagram must agree with the rules and cannot be their only source.
- **Design coverage:** Look for material decisions at the actual boundaries of the change: user flow, ownership and interfaces, data and access, state and recovery, compatibility and rollout, and performance and operations. For a material boundary or lifecycle change, trace one representative change or failure from a real entry point. Check whether callers must duplicate a rule, inspect another module's private state, depend in the wrong direction, or act on stale state after a wait. Identify concrete maintenance, behavior or verification consequences, such as a second edit that can silently be missed. Prefer a simpler existing owner or contract when supported by evidence; do not require an alternative or prescribe private structure.
- **Verification clarity:** Use observable behavior in requirement titles. Every important requirement names an observable check. For each consequential branch, check the starting state, trigger, and expected result. Failure, cancellation, and timeout with different outcomes need distinct checks. Confirm that any required verification environment covers all relevant cases. When checks of single requirements cannot prove their interaction, check for an end-to-end scenario mapped to those requirement IDs. Check that consequential scenarios can be set up, triggered, and observed reliably. Escalate a feasibility gap here only when it requires a design decision or conflicts with a fixed constraint. Concrete test files are not required.
- **Code entry points:** Check named paths and symbols against the current repository and trace the path the changed behavior actually uses. When runtime behavior changes, an incidental reference or a test alone is not the runtime entry. If no entry exists yet, check that the spec says so rather than naming a future file.
- **Supersession:** For every affected prior requirement and acceptance check, verify the exact old item and its replacement or explicit removal. Check that unrelated behavior and acceptance remain in force.
- **Feasibility:** Decisions agree with verified repository constraints and relevant external interfaces.
- **YAGNI:** The spec contains no unrequested features or speculative framework.
- **Authority:** The spec states the feature's binding behavior, scope, and fixed contracts. Cite the applicable confirmed architecture; an optional PRD or conversation cannot silently supply a missing decision.
- **Architecture status:** Distinguish confirmed decisions from proposals and code reconstruction. A Draft requiring an architecture change may request explicit confirmation of both together; identify the exact change to the same architecture document. An Approved spec must not conflict with confirmed architecture. This is a blocker even for read-only revalidation; approval history does not resolve the conflict.

## Calibration

Block approval only for issues that could cause incorrect implementation, unreliable verification, or a necessary design decision during development. Keep wording and stylistic suggestions advisory. Check the core sections and any needed expansions for new specs and requested reformats. When revalidating an existing Approved spec, do not block on legacy organization alone if the required substance is present.

## Review Result

Report:

```markdown
Status: Ready for User Review | Approved Revalidated | Approval Unverified | Issues Found
Review: Independent reading | Self-review — <scope and any delegation, isolation, or evidence limitation>

Blocking issues:
- <section, issue, and implementation impact>

Advisory improvements:
- <optional non-blocking suggestion>
```

Use `Ready for User Review` for a Draft with no blockers, `Approved Revalidated` for an Approved spec that matches a trustworthy baseline and has no blockers, `Approval Unverified` when the spec has no review blocker but its approved baseline is unavailable, and `Issues Found` otherwise.
