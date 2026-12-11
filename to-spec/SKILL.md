---
name: to-spec
description: Persist or update an already resolved coding/development design as a self-contained technical spec, review or revalidate an existing spec, and maintain its approval status. Use directly when a complete resolved design must be captured or an existing spec needs review, including when implementation is the eventual goal, or as the documentation step of a design workflow. Do not use for product discovery, requirement refinement, unresolved design decisions, design negotiation, implementation planning, or coding.
---

# Write a Design Spec

Write the spec in the user's language unless requested otherwise. Default path is `docs/specs/<YYYY-MM-DD>-<topic>-design.md` when no location is specified.

Treat the resolved design as input. Own document structure, review, and status changes, but do not resolve design decisions or declare an unresolved design ready for approval. Report blocking ambiguity to the caller, or recommend a design workflow when invoked directly.

## Rules

- Make the spec self-contained. PRDs and requirement documents are optional inputs, not required reading for implementation.
- Assign stable spec requirement IDs (`S1`, `S2`, ...). Downstream plans and development must reference these IDs. Preserve existing IDs when updating.
- Use `Code Entry Points` to list verified existing paths and symbols that the changed behavior actually reaches. Say what triggers each entry. Add an affected caller or an existing test entry only when it helps trace the change or verify it. If no entry exists yet, say so. Do not predict future file layouts, list every affected file, or include code snippets.
- When replacing any part of a prior spec, use `Supersedes` in both forms. Link the prior spec, identify each replaced requirement and acceptance check, and map each one to its new item or explicit removal. Use the old ID when available; otherwise use the section and identifiable text. Say when no corresponding old check exists. Unlisted behavior and checks remain in force.
- Record meaningful alternatives and trade-offs; do not invent alternatives to satisfy a quota.
- Omit sections that add no decision or acceptance information. Keep applicable constraints even for a small change.
- Use `Draft` until the user explicitly approves the exact reviewed semantic content; then set `Approved`. That status-only change does not require another approval.
- Do not treat edit authorization, completed review, or approval of an earlier semantic revision as approval of changed semantic content.
- Revalidate an existing Approved spec against a trustworthy approved baseline from the current session or version history. If no baseline is available, do not assert that approval remains valid; require explicit approval of the reviewed current content before downstream handoff.
- An approved spec must contain no blocking ambiguity, placeholder, or contradiction.
- When the spec adds or changes user-facing UI, fix the observable UI contract for all applicable mechanics of the changed surface: route or shell placement, entry/completion/cancel navigation, container pattern and shared-component reuse, primary task and action hierarchy, URL versus local state ownership, realistic content bounds, and loading, first-run/filtered empty, pending-submit, error-recovery, permission, and destructive-action behavior. Scale detail to the change rather than adding boilerplate for mechanics the surface does not have.
- Current code establishes existing behavior, not intended behavior. Resolve differences explicitly in the spec.
- Read any project architecture document before writing a spec. Preserve relevant `Agreed` decisions or state the intended change explicitly. Treat `Proposed` and `Reconstructed` statements as context, not binding constraints; identify any adopted decision explicitly in the Draft for user approval. If the document has no clear state, verify its decision authority before treating it as binding. Once approved, the spec takes precedence over conflicting architecture statements within its scope.
- Any semantic change to an Approved spec returns it to `Draft` and requires final review and renewed approval. Before editing, determine from repository evidence whether implementation has started; ask the user only when available evidence cannot establish it. Before implementation starts, update the original only when the user authorized editing that document. Once implementation has started, preserve the original as a historical baseline unless the user explicitly requests modifying that document; a request to change implemented behavior is not that permission. Otherwise create a new Draft spec that supersedes it.

## Template

Default to the short form for a local change that reuses existing contracts and triggers none of the expansions below. Both forms use the three core sections below. A targeted replacement of an old rule does not by itself require the expanded form.

```markdown
# Spec: <title>

- Status: Draft | Approved
- Direct request: <what should change>
- Supersedes: <prior spec link and exact mapping of replaced requirements and acceptance checks; omit when none>

## Context & Change Boundary
<Current behavior, what changes, and what must stay unchanged.>

## Requirements & Acceptance Criteria

### S1: <Observable Requirement>
- Expected behavior: <normal behavior and applicable boundary and error outcomes>
- Acceptance: <starting state, action or trigger, and observable result>

## Code Entry Points
- `<verified path>` / `<existing symbol>`: <what triggers this entry; say if no entry exists yet>
```

Cover each consequential branch in acceptance, including failure, cancellation, or timeout when they have distinct results. Name any environment needed to observe the result. State shared test conditions once and make their scope explicit; keep outcomes under their requirement IDs.

For the expanded form, insert the relevant sections before `Code Entry Points`:

- **Design & Responsibilities:** When a change defines or alters a cross-module contract, permission boundary, or external interface, state who decides and how data or requests move.
- **States & Failure Recovery:** When handoffs, concurrent operations, lost connections, or uncertain results affect behavior, state what is allowed in each relevant state and how normal operation resumes.
- **Compatibility, Migration & Rollout:** When existing data, supported versions, or rollout order are affected, state the applicable commitments. This section does not replace `Supersedes`.
- **Trade-offs & Alternatives:** When a meaningful choice affects implementation or maintenance, state the alternative, why it was not chosen, and the accepted drawback.

Keep each binding rule in one place and refer to it by ID when needed. Do not add empty sections or copy delivery steps into the spec. The review, approval, and handoff rules do not change with document length.

## Final Review

Before returning any created, updated, reviewed, or revalidated spec, read [`references/spec-review.md`](references/spec-review.md) completely, apply its risk-based independent reading and self-review fallback, and fix material issues. Report the review result using the reference format. A status-only transition after the approval consistency check below reuses the preceding review result.

## Completion and Handoff

- On `Issues Found`, keep a Draft as `Draft` and report every blocker. For an existing Approved spec without edit authorization, leave the file unchanged, report that it failed revalidation, and block downstream handoff until the user authorizes revision or a superseding Draft is approved. Return unresolved design decisions to the calling design workflow, or recommend one when invoked directly. Do not request approval while a blocker remains.
- On `Approved Revalidated`, leave the existing Approved spec unchanged and report successful revalidation. Do not request approval again.
- On `Approval Unverified`, leave the existing Approved spec unchanged, block downstream handoff, and request explicit approval of the reviewed current content. That approval establishes the current-session baseline without requiring a status edit.
- On `Ready for User Review`, present the reviewed Draft. When invoked directly, request explicit approval and wait; when called by a design workflow, return control so that workflow can conduct the approval conversation.
- Before changing `Draft` to `Approved`, reread the file and verify that all content except the `Status` field exactly matches the reviewed revision the user approved. If any other content changed, keep it `Draft`, repeat final review, and obtain approval of the new revision.
- Report the spec path, final review status, and approval status. After a spec becomes `Approved`, run the Delivery Readiness Gate: read [`references/delivery-readiness.md`](references/delivery-readiness.md) completely, do the light repository cross-check it prescribes, and report its outcome. The gate is the only proactive routing decision between direct development and `to-plan`; never resolve a design gap it uncovers — return the spec to `Draft` for the user or a design workflow, then update, review, re-approve, and run the gate again. Do not start any downstream workflow automatically. Do not claim completion while required approval is pending.
