# dev-skills

A small, composable set of host-independent `SKILL.md` skills for disciplined software development. Each stage separates product intent, technical design, implementation, diagnosis, and review with a clear input, output, and completion gate.

## Install

```bash
npx skills@latest add Ognihs/dev-skills
```

Select the skills you need, or copy individual skill directories into your agent's skills directory. `brainstorming` needs `to-spec` for spec approval. `discover-initiative` needs `clarify-requirements` for its final handoff. `design-arch` carries the shared architecture document template; install it alongside `sync-arch` for the canonical format (`sync-arch` includes a compact fallback when installed alone).

## Core Workflow

```text
Optional preparation: study-change and/or requirement intake
  -> new project needing system-level design: design-arch -> docs/architecture.md
  -> unresolved design: brainstorming -> to-spec
  -> resolved design: to-spec
  -> approved spec, then the Delivery Readiness Gate inside to-spec
  -> to-plan when delivery needs staged units or non-local coordination, producing one local delivery plan
  -> feature-dev, using the spec alone or with the plan and a selected delivery scope
  -> sync-arch, when docs/architecture.md needs creation or reconciliation with code
```

All planned feature work requires an approved spec before `feature-dev`. `design-arch` records project-wide architecture in `docs/architecture.md`; detailed changes use `brainstorming` and `to-spec`, or `to-spec` directly when the design is resolved. After approval, the Delivery Readiness Gate inside `to-spec` — the only proactive routing decision — judges from a fresh implementation agent's view whether the spec can be developed directly or benefits from a delivery plan; invoking `feature-dev` with an approved spec delivers directly without re-gating plan necessity. `sync-arch` creates or reconciles `docs/architecture.md` against implementation. Change study, requirement intake, architecture design, and delivery planning are optional.

| Situation | Skill | Result |
| --- | --- | --- |
| Proposed change needs code-grounded study before requirements or design | `study-change` | A read-only current-behavior, impact, and requirement-readiness report |
| Large initiative with dependent unknowns | `discover-initiative` | A compact discovery map followed by requirement clarification |
| Product idea or existing draft that needs requirement clarification | `clarify-requirements` | A confirmed requirement document, with current-code evidence where needed |
| New project needing system-level structure before detailed design | `design-arch` | One concise project architecture document |
| Feature, component, behavior change, or non-trivial refactor with unresolved design decisions | `brainstorming` | A resolved design orchestrated into an approved, code-grounded spec |
| Resolved design that must be persisted | `to-spec` | A reviewed Draft that becomes authoritative after approval |
| Approved spec needing staged delivery units, high-rework path alignment, or unbounded cross-step coordination | `to-plan` | One complete local plan with ordered units, intent-level steps, and source evidence for the current behavior those steps rely on |
| Approved spec in full, or approved spec plus plan for all or selected complete units | `feature-dev` | Tested, reviewed implementation with requirement evidence |

## Supporting Skills

| Situation | Skill |
| --- | --- |
| Hard bug or performance regression | `diagnose` |
| Stress-test a plan against repository evidence and capture decisions, conflicts, and open questions | `grill-me-with-doc` |
| Answer a bounded design question with a disposable logic or UI prototype; production integration is separate | `prototype` |
| Audit architectural friction and rank evidence-backed improvement candidates | `improve-codebase-architecture` |
| Audit or clean redundant code, tests, files and generated artifacts while preserving behavior and unique coverage | `cleanup-codebase` |
| Create or reconcile the project's architecture document against implemented code | `sync-arch` |
| Create, update, or audit a current, evidence-backed repository map for humans and AI agents, with verified first-use and task-navigation paths | `maintain-readme` |
| Explicitly requested durable HTML report, architecture explainer, showcase, static information dashboard, or slide deck | `create-html-artifact` (manual invocation only; deliberate visual direction and normally frozen diagrams) |

## Working Principles

- The approved spec governs the feature; confirmed decisions in the project architecture document govern architecture. Without an architecture document, use the approved spec for scoped architecture decisions. Unconfirmed proposals and code observations are context, not confirmed decisions.
- Check available evidence before asking the user. When effort could affect a choice, explain what adds work and check assumptions that could change the recommendation. Product and material design decisions remain with the user.
- Design and architecture reviews walk through representative changes from the obvious entry point and nearest example to expose easily missed edits, without adding speculative abstractions.
- A local change can use a short spec with the change, its boundary, and numbered, verifiable requirements. The same approval rules apply. Straightforward specs use self-review; high-risk specs receive an independent reading.
- The delivery owner coordinates integration and acceptance. Work alone or reuse an authorized team. Run independent work concurrently only when permitted, with one writer per file, safe use of shared resources and separate evidence. Test first by default. Use independent review when permitted and available. Disclose self-review. Missing mandatory independent review blocks delivery.
- User-facing UI work fixes shared shell and component alignment, primary action hierarchy, URL versus local state ownership, and applicable loading/empty/error/destructive states in the spec rather than improvising UX during coding, and pairs automated behavioral tests with supplementary rendered browser checks when available (or an explicit disposition when unavailable, while spec- or repository-mandated browser tests remain required).
- After approval, `to-spec` assesses delivery readiness once. Deliver the spec directly or use a local plan with verifiable outcomes, real dependencies and a safe sequential order. Respect explicit sequencing. Keep implementation details with the executor and exclude plans from implementation diffs and commits by default.
- Alternative verification must be explicit and evidence-backed when meaningful test-first automation is not possible.
- Preserve unrelated user changes and never claim completion without fresh verification evidence.

## Recommended Project Policy

When adopting the complete workflow, add equivalent rules to the project's agent instructions:

```markdown
### Documentation and Git

- Ask for approval before creating a Git branch. Do not commit, push, or overwrite existing user changes without explicit permission.
- Store requirement documents in `docs/requirements/`, implementation design specs in `docs/specs/`, and the single project architecture document in `docs/architecture.md`.
- The approved spec governs the feature's scope and intended behavior. Confirmed decisions in the architecture document govern architecture. Only when no architecture document exists does the approved spec govern architecture within its scope.
- If a feature needs an architecture change, explain the conflict during design, obtain explicit user agreement on the change, and update the same architecture document before or together with spec approval. Approval of the feature alone does not change the architecture.
- Any semantic modification to an approved implementation spec returns it to Draft and requires final review and renewed approval. Before implementation starts, update the original only when the user authorized editing that spec. Once implementation has started, preserve the original as a historical baseline unless the user explicitly requests modifying that spec; a request to change implemented behavior is not that permission. Otherwise capture the change in a new Draft spec that supersedes it.
- Commit `docs/specs/`, `docs/requirements/` and `docs/architecture.md` with the code. Ignore other content under `docs/` unless project instructions say otherwise.
- Do not make a design document reference or depend on files ignored by Git.
- Use current code and configuration to verify implementation. Record drift from agreed decisions; neither code nor a document's date establishes a change of intent.
- After completing changes, update `README.md` only if it already exists and verified project facts or navigation paths (such as commands, configuration, architecture boundaries, or primary entry points) have materially changed. Update only the directly affected statements, do not create a new `README.md` if one does not exist, and do not rewrite unrelated content.

### Architecture

- Unless the governing architecture states otherwise, organize application code by business capability. Add technical layers only when they separate real responsibilities; avoid ceremonial structure.
- Keep rules, data, and tests that protect the same business rules and change for the same reason in one module. Expose a narrow public contract so callers do not have to repeat internal decisions or coordinate internal steps. Keep internals private and do not directly access data owned by another module. After moving a responsibility, verify the affected behavior from an actual caller. If event order changes the result, cover the relevant orders.
- Keep module dependencies acyclic and directed toward stable business policy. Keep business code independent of UI, transport, persistence, frameworks, and vendor SDKs.
- Express important business rules explicitly in named code, types, constraints, and tests. Validate external data and isolate side effects at system boundaries.
- Treat large hand-written source and test files as a review signal, not a line limit. Look for unrelated responsibilities that are hard to find, change, or test. Split by ownership or reason to change, not to reduce line count. Preserve meaningful test coverage. Review generated files through their source or generator.
- Avoid ownerless shared modules and pass-through layers that leave decisions or coordination to callers. Share code only when current consumers have stable common semantics.
- When the project has a user interface, maintain one shared navigation shell, component and token source of truth, URL-synced state rule for reloadable filters/tabs/pagination, and consistent form, loading/empty/error, and destructive-action patterns across screens.
- Enforce important architectural boundaries with types, dependency checks, architecture tests, or CI, with actionable failure messages.

### Development

- Add appropriate docstrings and comments to generated code. Keep comments useful for long-term maintenance; do not include requirement IDs or similar delivery metadata.
- Unless the user or project says otherwise, size capacity for a few hundred users. Defer a minor risk only when the cost of addressing it is clearly disproportionate. Small scale does not excuse permission bypass, data leaks or corruption, or losing or duplicating accepted work.
- Prefer the clearest, simplest solution that correctly satisfies the current requirement. Reuse existing code and language or framework capabilities before adding abstractions, dependencies, files, or configuration.
- Avoid speculative design and unrelated refactors. When the change would split a rule or state updates across modules, prefer its existing owner. A local refactor needed to preserve agreed boundaries is in scope; changing a confirmed boundary requires explicit user agreement.
- Verify factual assumptions that could change the work. Use current code, configuration, or reproducible checks. State what you could not verify instead of treating it as fact.
- After a task, remove only its unneeded temporary files and resources. Keep acceptance evidence through delivery and review, including expected failures before a fix. During requested cleanup, remove historical evidence only when its purpose is complete and no retention requirement, unresolved issue, comparison or other active use remains. Preserve user files, needed builds and useful caches.
```

See [AGENTS.md](AGENTS.md) for the repository's workflow-maintenance rules.

## License

[MIT](LICENSE)
