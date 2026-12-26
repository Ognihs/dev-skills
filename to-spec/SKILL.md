---
name: to-spec
description: Write or update a technical spec for a settled software design, or review or revalidate an existing spec. Use also to assess, after approval, whether development can start directly or needs a delivery plan. Do not use to settle open design decisions or write the plan.
---

# Write a Design Spec

Write the spec in the user's language unless requested otherwise. Default path is `docs/specs/<YYYY-MM-DD>-<topic>-design.md` when no location is specified.

If asked only for draft text, evidence or review findings, return that result and stop. This includes a read-only review of the entire spec. Use the applicable [review checks](references/spec-review.md). Do not delegate, edit the file, ask the user for decisions or approval, or start the handoff.

For a request to write, update or formally revalidate the spec, follow the workflow below. Work from settled decisions. Return unresolved design questions to the caller or recommend a design discussion when invoked directly.

## Rules

- Make the spec self-contained. PRDs and requirement documents are optional inputs, not required reading for implementation.
- Assign stable spec requirement IDs (`S1`, `S2`, ...). Downstream plans and development must reference these IDs. Preserve existing IDs when updating.
- Use `Code Entry Points` to list verified existing paths and symbols that the changed behavior actually reaches. Say what triggers each entry. Add an affected caller or an existing test entry only when it helps trace the change or verify it. If no entry exists yet, say so. Do not predict future file layouts, list every affected file, or include code snippets.
- When replacing any part of a prior spec, use `Supersedes` in both forms. Link the prior spec, identify each replaced requirement and acceptance check, and map each one to its new item or explicit removal. Use the old ID when available; otherwise use the section and identifiable text. Say when no corresponding old check exists. Unlisted behavior and checks remain in force.
- Separate lasting ownership, rules, and contracts from what this delivery includes or defers. A temporary boundary does not freeze private implementation. Name internal types or methods as constraints only when the design actually fixes them.
- Record meaningful alternatives and trade-offs; do not invent alternatives to satisfy a quota.
- Omit sections that add no decision or acceptance information. Keep applicable constraints even for a small change.
- Use `Draft` until the user explicitly approves the exact reviewed semantic content; then set `Approved`. That status-only change does not require another approval.
- Do not treat edit authorization, completed review, or approval of an earlier semantic revision as approval of changed semantic content.
- Revalidate an existing Approved spec against a trustworthy approved baseline from the current session or version history. If no baseline is available, do not assert that approval remains valid; require explicit approval of the reviewed current content before downstream handoff.
- An approved spec must contain no blocking ambiguity, placeholder, or contradiction.
- When the spec adds or changes user-facing UI, fix the observable UI contract for all applicable mechanics of the changed surface: route or shell placement, entry/completion/cancel navigation, container pattern and shared-component reuse, primary task and action hierarchy, URL versus local state ownership, realistic content bounds, and loading, first-run/filtered empty, pending-submit, error-recovery, permission, and destructive-action behavior. Scale detail to the change rather than adding boilerplate for mechanics the surface does not have.
- Current code establishes existing behavior, not intended behavior. Resolve differences explicitly in the spec.
- Read the project architecture document if present. Its confirmed decisions govern architecture. Unconfirmed proposals and reconstructed claims are context, not binding decisions; preserve individually confirmed decisions in such documents. Resolve any material uncertainty during design. If an architectural decision must change, present the exact change for explicit user agreement and update the same document before or with spec approval. Approval of the spec alone is not enough. Only when no architecture document exists does the approved spec govern architecture in its scope.
- Any semantic change to an Approved spec returns it to `Draft` and requires final review and renewed approval. Before editing, determine from repository evidence whether implementation has started; ask the user only when available evidence cannot establish it. Before implementation starts, update the original only when the user authorized editing that document. Once implementation has started, preserve the original as a historical baseline unless the user explicitly requests modifying that document; a request to change implemented behavior is not that permission. Otherwise create a new Draft spec that supersedes it.

## Template

Organize one spec for reading in layers: review the direction first, then find the binding decisions, then locate the acceptance checks and code entry points. Use the short form by default for a local change that reuses existing contracts. Use the expanded form when the spec changes a material cross-module or external contract, permission boundary, non-trivial state flow, data or release compatibility, or requires a combined acceptance scenario. Merely replacing a local rule does not require the expanded form.

```markdown
# Spec: <title>

- Status: Draft | Approved
- Direct request: <what should change>
- Supersedes: <prior spec link and exact mapping of replaced requirements and acceptance checks; omit when none>

## Context & Change Boundary
<Current behavior, the chosen direction for a local change, and what must stay unchanged.>

## Requirements & Acceptance Criteria

### S1: <observable behavior, not just a component name>
- Expected outcome: <what the user, caller, or system can observe>
- Boundary and error behavior: <important cases and outcomes; omit when none apply>
- Acceptance: <starting state, action or trigger, and observable completion condition>

## Code Entry Points
- `<verified path>` / `<existing symbol>`: <what triggers this entry; say if no entry exists yet>
```

For the expanded form, keep those three sections and insert the following in this order:

1. **Design Overview**, before requirements. Summarize the chosen approach, the main flow and responsibility boundaries, and any trade-off a reader needs to judge the direction. Use a short narrative, table, or diagram, whichever shows the design most clearly. Refer to the binding rules by ID or section; the overview must not introduce rules found nowhere else.
2. **Key design decisions**, after requirements, under headings named for the actual decisions. Check the relevant user flow, ownership and external contracts, data and access, state and recovery, compatibility and rollout, and performance or operational constraints. Expand only what constrains implementation or release and needs more than a local requirement. For a storage change, state the data rules and treatment of existing data; for a migration, also state failure, compatibility, and rollback behavior where applicable. Put risks and meaningful trade-offs beside the decisions they affect.
3. **End-to-End Acceptance**, before code entry points, only when checking individual requirements does not prove their interaction. Describe the full scenario and reference the affected requirement IDs. Do not copy the individual checks.

For both forms, cover distinct consequential branches such as failure, cancellation, and timeout. State a required verification environment once and make its scope explicit. Keep each binding rule in one place; link to it rather than restating it in the overview, other sections, or a separate test list. Record decisions and required outcomes, not implementation steps. Do not add empty sections or change the review, approval, or handoff rules.

## Final Review

Before returning any created, updated, reviewed, or revalidated spec, read [`references/spec-review.md`](references/spec-review.md) completely, apply its risk-based independent reading and self-review fallback, and fix material issues. Report the review result using the reference format. A status-only transition after the approval consistency check below reuses the preceding review result.

## Completion and Handoff

- On `Issues Found`, keep a Draft as `Draft` and report every blocker. For an existing Approved spec without edit authorization, leave the file unchanged, report that it failed revalidation, and block downstream handoff until the missing checks pass or a revised or superseding spec is approved. Return unresolved design decisions to the calling design workflow, or recommend one when invoked directly. Do not request approval while a blocker remains.
- On `Approved Revalidated`, leave the existing Approved spec unchanged and report successful revalidation. Do not request approval again.
- On `Approval Unverified`, leave the existing Approved spec unchanged, block downstream handoff, and request explicit approval of the reviewed current content. That approval establishes the current-session baseline without requiring a status edit.
- On `Ready for User Review`, present the reviewed Draft. When invoked directly, request explicit approval and wait; when called by a design workflow, return control so that workflow can conduct the approval conversation.
- Before changing `Draft` to `Approved`, reread the file and verify that all content except the `Status` field exactly matches the reviewed revision the user approved. If any other content changed, keep it `Draft`, repeat final review, and obtain approval of the new revision. For an architecture change, also verify that the exact change was explicitly confirmed and is written in the same architecture document, consistent with the final spec, before setting `Approved`. One explicit approval covering both artifacts suffices.
- Report the spec path, final review status, and approval status. After a spec becomes `Approved`, run the Delivery Readiness Gate: read [`references/delivery-readiness.md`](references/delivery-readiness.md) completely, do the light repository cross-check it prescribes, and report its outcome. The gate is the only proactive routing decision between direct development and `to-plan`; never resolve a design gap it uncovers — return the spec to `Draft` for the user or a design workflow, then update, review, re-approve, and run the gate again. Do not start any downstream workflow automatically. Do not claim completion while required approval is pending.
