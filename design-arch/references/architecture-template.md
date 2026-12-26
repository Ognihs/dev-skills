# Project Architecture Document

Use this format for both new-project design and code-grounded documentation. Keep one document, normally `docs/architecture.md`. Preserve the heading order; use `N/A` briefly when a section does not apply. A typical document should fit roughly 60–120 lines, but useful accuracy takes precedence. Add a diagram only when it clarifies a boundary or flow.

```markdown
# Project Architecture: <name>

- Architecture state: Proposed | Agreed | Reconstructed
- Scope: <system and exclusions>
- Code checked: Not implemented | <revision or working-tree state>

## System Boundary

<Users, external systems, and major inputs and outputs.>

## Building Blocks

| Part | Responsibility and owned data | Dependencies | Implementation |
| --- | --- | --- | --- |

## Key Flows

<One or two flows, labeled planned or implemented.>

## Boundaries and Rules

<Data ownership, dependency direction, and important system constraints. When the system has a user interface, also state the shared UI baseline: navigation shell and route structure, single component and token source of truth, URL versus client state rule, and shared interaction patterns for forms, async feedback, overlays versus pages, and destructive actions.>

## Decisions and Trade-offs

<Chosen structure, drivers, credible alternatives, and accepted costs.>

## Implementation and Gaps

<Implementation evidence or "not started"; known deviations, uncertainties, and deferred detail.>
```

`Proposed` means the design awaits confirmation. `Agreed` means the architecture decisions were confirmed and govern architectural choices in subsequent work; code evidence may still show planned or partial implementation. `Reconstructed` means the document was inferred from existing code without a prior confirmed architecture. Neither `Proposed` nor `Reconstructed` independently makes its statements binding. Individually confirmed decisions retain their authority; cite the evidence, such as an approved spec whose scoped architectural decisions governed before this document existed. Confirm material unconfirmed decisions before relying on them. Use exact existing paths in the implementation column and `Planned` for unimplemented parts. Do not invent decision rationale when reconstructing.
