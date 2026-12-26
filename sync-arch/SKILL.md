---
name: sync-arch
description: Create or update the project's one concise architecture document against existing code and approved design decisions. Use to document an existing codebase, reconcile implementation changes, or restore clarity and coherence after edits. Do not design a new system, write a feature spec, or propose refactors.
---

# Sync Project Architecture

Maintain the same architecture document used for project-level design. Default to `docs/architecture.md`; honor an existing architecture document or user-specified path. Describe both the governing architecture and what the checked-out code implements without treating accidental code drift as a new decision.

## Input and Workflow

Accept a repository, an optional architecture document, and an optional changed area. Create the document if missing. Use the changed area to focus investigation and state the sampled scope when inspection is partial. Review the whole document for clarity even when no facts have changed.

1. Read repository instructions, working-tree status, the architecture document, relevant approved specs, and related decision records. Preserve unrelated user edits.
2. Inspect the entry points, dependency wiring, core modules, UI shell and shared interaction conventions when user-facing surfaces exist, data stores, external integrations, deployment configuration, and tests needed for the requested scope. Trace one or two representative flows to a side effect; a file tree alone is insufficient.
3. Map responsibilities, data ownership, dependencies, runtime boundaries, shared UI baseline rules when applicable, and other important rules to concrete repository paths and symbols or configuration keys; record cross-screen component or interaction drift under `Implementation and Gaps` rather than normalizing it as architecture. Separate observed facts, inference, and unknowns. Tests demonstrate asserted behavior, not every runtime guarantee.
4. The architecture document governs confirmed architectural decisions. Only if it is absent do approved specs govern scoped architecture. Approved specs govern feature scope and behavior. Report unresolved conflicts; do not choose between conflicting specs without a clear supersession. If code diverges from confirmed architecture, preserve the decision and record the discrepancy under `Implementation and Gaps`.
5. Record an architectural change in the same document only with explicit user agreement on that decision. For feature-driven changes, update it before or with spec approval; mark pending work as planned. Ground new or revised implementation claims in verified evidence. A changed file alone does not invalidate a decision. Do not edit an approved spec as part of documentation sync.
6. Integrate findings into the document and review the complete result using the criteria below.

## Editorial Scope

Choose the extent of rewriting independently of the size of the implementation change. Keep a local edit when it reads naturally in context. Reorganize sections or rewrite the whole document when needed, preserving user intent, confirmed decisions, rationale, constraints, and unresolved questions.

- Organize around the system's boundaries, responsibilities, ownership, and flows. Give each rule a clear home so readers can understand it without piecing together successive feature updates.
- Reconcile related passages wherever they appear. For example, once a migration is verified complete, describe the resulting responsibilities in place and retire obsolete plans. Keep any remaining gaps explicit.
- Match detail to architectural significance. Retain feature mechanics, verification steps, or historical context only where they explain a lasting decision, constraint, or current gap.

## Document Shape

Read the [shared project architecture template](../design-arch/references/architecture-template.md) before creating or updating the document. If this skill is installed alone and that reference is unavailable, retain an existing architecture document's useful structure. For a missing document, use a title and the fields `Architecture state`, `Scope`, and `Code checked`, followed by System Boundary, Building Blocks, Key Flows, Boundaries and Rules, Decisions and Trade-offs, and Implementation and Gaps in that order. Keep it concise; prefer a responsibility-to-path table and short flows.

For a codebase without a prior architecture document, set `Architecture state: Reconstructed`, support material claims with repository-relative paths, and label unavailable decision rationale as unknown. Carry forward architectural decisions previously governed by approved specs, citing each approved source and recording conflicting decisions as unresolved. Mark the carried decisions with verified approval and no unresolved supersession as confirmed individually; do not mark inferred decisions as confirmed. If an existing document lacks `Architecture state`, check approval evidence and add `Agreed` only when all material decisions were confirmed; otherwise leave the state unconfirmed, identify the missing authority, and request confirmation before relying on those decisions. To change `Reconstructed` to `Agreed`, present the exact reviewed architectural decisions and unresolved inferences, then obtain the user's confirmation of all material decisions; documentation review alone is insufficient. Preserve `Agreed` for a confirmed architecture unless its decisions change through the required authority. Do not infer an intended architectural change from code or feature approval alone.

## Completion

Read the final document from start to finish as a newcomer who knows none of the delivery history. Would a maintainer writing from scratch with today's evidence and confirmed decisions choose this structure and level of detail? Resolve repetition, contradictions in the prose, stale status labels, and abrupt shifts in detail. Keep genuine conflicts visible.

Check the diff for lost meaning or unsupported changes. Verify material claims, paths, links, and diagrams. Correct issues and recheck the affected content before delivery.

Return the document path, inspected evidence, material changes, unresolved code/design mismatches, and uncertainties. Keep one concise document; do not create a separate current-state architecture file or an architecture spec.
