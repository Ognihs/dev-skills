---
name: brainstorming
description: Resolve open technical design choices for a software change and take the agreed design through spec approval. Use when important choices about how to build the change are still open, not when a settled design only needs to be documented or an approved spec implemented.
---

# Brainstorming Ideas Into Specs

If asked to contribute only part of the design, such as evaluating one option, return the requested findings, trade-offs and open questions. Stop there. Do not delegate, ask the user for decisions or start a prototype or spec.

For a full design, follow the steps below in order. Combine the findings and ask the user to decide open questions.

## Hard Gate

Do not implement the feature, scaffold it or start development during design. Even a small change needs a written, approved spec before handoff.

A user-approved `prototype` is the only exception. Use it only to resolve one material design question that prose or a static diagram cannot answer reliably. Treat its code as disposable evidence, not approved implementation, and return its finding to this workflow before continuing the spec.

## Workflow

1. **Explore project context.** Read repository instructions, the project architecture document if present, relevant docs, current code (including the UI shell, shared primitives, and adjacent screens when user-facing UI is involved), tests, and recent commits. Read any supplied PRD or requirement document as optional input. Do not ask questions the project already answers.
2. **Assess scope.** If the request spans independent subsystems, propose the split, confirm it with the user, then run the remaining workflow independently for each spec. Keep one coherent but implementation-heavy change in one spec; it may be sliced after approval when necessary.
3. **Clarify intent.** Reuse confirmed intent and decisions from supplied material; revisit them only when new evidence or a contradiction requires it, explaining why. Resolve remaining purpose, scope, constraints, compatibility, success criteria, and important edge behavior. Handle one decision context per message and ask one to three closely related questions. Prefer concrete choices and include your recommendation when useful.
4. **Compare approaches.** Present two or three materially different approaches with trade-offs and a recommendation. If only one is credible, explain why instead of inventing alternatives. Apply YAGNI.
5. **Prototype only when needed.** If a material choice must be exercised to be judged, ask the user whether to invoke the `prototype` skill. State the exact question, competing assumptions, and decision criterion. Run it only with approval. If it cannot run, report the unresolved choice and pause the affected decision. If it runs, use the result to validate the design.
6. **Validate the design.** Present it in sections sized to complexity and get confirmation after each section. Cover architecture, responsibilities, interfaces, UI flow and states, data flow, errors, migration, and testing as relevant. Walk through a representative in-scope modification as a developer reading only the relevant entry point and nearest example: what else must they remember to change, and would existing types or checks expose an omission? Prefer clear entry points, cohesive ownership, and one source of truth where they reduce a concrete omission risk; do not add abstractions or hypothetical features merely to pass this thought exercise.
7. **Write and review the spec.** Once material design decisions are resolved, use the `to-spec` skill to write a self-contained Draft spec and complete its final review. If `to-spec` is unavailable, return the settled design, constraints and open verification needs. Stop before spec approval and handoff. If review reports a blocking design decision, return to the relevant steps 3–6, resolve it, then update and review the Draft again. Proceed to approval only after the review reports `Ready for User Review`. PRDs and requirement documents are context, not downstream authority.
8. **Obtain approval.** Ask the user to review the file. Resolve any requested semantic change in this workflow, then use `to-spec` to update and review the document. Only explicit approval of the exact reviewed semantic content allows `to-spec` to change the status to `Approved`. For an architecture change, ensure the exact change is explicitly confirmed and recorded in the same architecture document, consistent with the final spec. A single confirmation may cover both; the status-only change needs no additional approval.
9. **Hand off per the delivery readiness outcome.** After approval, adopt the handoff recommendation produced by the `to-spec` workflow's Delivery Readiness Gate — direct development, or an implementation plan first — and relay it to the user with its evidence. Do not define a second readiness judgment in this workflow and do not start any downstream workflow automatically.

## User-Facing UI Decisions

When the change adds or modifies user-facing UI, read and apply [`references/ui-decisions.md`](references/ui-decisions.md) across exploration, questioning, approach comparison, and validation. Do not defer screen hierarchy, container choice, navigation, URL versus local state ownership, or non-happy UI states to implementation.

## Visual Decisions

When a specific question would be materially clearer visually, read [`references/visual-decisions.md`](references/visual-decisions.md). Use a lightweight inline visual directly when it is sufficient. Route to `prototype` only when the decision must be exercised or experienced, and only with user consent. Do not make visual tooling a session mode.

## Design Rules

- Whenever effort could affect a choice, compare options against the simplest credible approach that meets the goal. Point to the closest existing implementation if available. Explain what each option can reuse, what adds work, and what benefit that work buys. Include recurring work when it affects the choice. Use relative estimates by default. Give a time range only when the scope and comparable work support it.
- For consequential state transitions, asynchronous work, or external failures, walk through how to establish the starting state, trigger the behavior, and observe the result through stable boundaries. Resolve any design choice needed for reliable verification now. Leave test tooling and local setup to implementation.
- Before recommending an option, check assumptions that could reverse the recommendation. If one remains unresolved, explain how the recommendation depends on it.
- Treat current code as evidence of existing behavior and constraints, not as the definition of intended behavior.
- Use the project's confirmed architecture when designing the feature. If the design requires a change, present the architectural decision for explicit agreement and update the same architecture document before or with spec approval. If no architecture document exists, record the scoped decision in the spec.
- Follow established patterns when they are compatible with the approved spec; otherwise make the smallest necessary targeted change.
- Preserve existing behavior outside the scope of the approved change unless the spec explicitly requires otherwise.
- Prefer cohesive units with clear responsibilities and explicit dependencies. Introduce abstractions only when they materially improve separation of concerns, reuse, or testability.
- Do not introduce abstractions, configuration, dependencies, frameworks, or infrastructure for hypothetical future requirements.
- Keep public APIs and externally observable behavior stable unless the approved spec explicitly requires a change.
- Resolve any project constraint, missing requirement, or code conflict that makes the proposed design impossible or unsafe before approving the spec.

## Completion Checklist

- Project context and optional inputs were examined.
- Product intent and important constraints are resolved.
- Meaningful approaches and trade-offs were considered.
- For user-facing UI changes, baseline reuse, hierarchy, navigation and state ownership, and the view-state matrix are resolved.
- Any prototype finding was captured as a textual design decision.
- The written spec follows `to-spec` and passes material review.
- The user explicitly approved the final file.
- The handoff follows the delivery readiness outcome — direct development or an implementation plan first — with no unresolved behavior, design, feasibility, or verification decision hidden behind the handoff.
