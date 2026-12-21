---
name: discover-initiative
description: Explore a broad initiative when it is still unclear which questions need answers or which decisions depend on others. Map the questions and narrow the scope before writing requirements. Do not use for a bounded change or to refine an already substantial requirements draft.
---

# Discover an Initiative

Turn uncertainty into requirement-ready knowledge. Maintain the current state in `docs/discovery/<YYYY-MM-DD>-<topic>-discovery.md`; keep it as a compact map, not a research report or session log.

If asked to investigate only part of an initiative, return the evidence, uncertainties and dependencies for that part, then stop. Do not delegate, edit the discovery document, ask the user for decisions or start the handoff.

## Core Rules

- Facts are the agent's responsibility; product decisions are the user's. Investigate available code, docs, history, data, and tools before asking the user.
- When effort could change a product choice, check the capability that drives the difference before asking. Point to the relevant code or other direct evidence. Explain what each outcome would require beyond current behavior in plain terms. If a decisive fact cannot be checked yet, say how the answer would change the comparison and keep that fact open after the user chooses.
- Put a concern in Fog until it can be stated as a precise question. A question may be open even when its answer is unknown.
- Discuss one product decision with the user at a time. Investigate multiple questions when useful, without expanding the agreed scope.
- If plausible readings of the goal or scope would lead to different investigations, check available evidence first. If a product decision is still needed, briefly restate the intended outcome in your own words and ask one question that distinguishes the readings. Do not make the restatement a separate approval step. Revisit settled intent only if a material change or conflict warrants it.
- Record only findings that affect requirements, scope, risk, dependencies, or the next question. Link evidence instead of copying raw output.
- Do not design the solution, plan implementation, write production code, or treat current behavior as intended behavior.

## Workflow

1. **Initialize or resume.** If a discovery document exists, read it completely and continue without relying on prior conversation. Otherwise define an outcome-oriented Destination, scan the problem breadth-first, create precise questions for what is visible, leave the rest in Fog, write the document, and proceed to step 2.
2. **Choose the frontier.** Treat every `Ready` question as the frontier. Prefer the question that unlocks the most dependencies, could most change scope or Destination, or carries the greatest irreversible risk. If no question is ready but Fog remains, investigate the highest-impact fog enough to sharpen it. If a question needs a user decision or unavailable input, advance other questions whose findings will still be useful regardless of the answer. Address the prerequisite before investigating any question whose scope or direction depends on its answer.
3. **Resolve ready questions.** When permitted and useful, distribute independent investigations with their scope, evidence sources and constraints. Otherwise proceed individually. The owner reconciles results and maintains the map. For each question, inspect evidence, ask one to three focused questions about the same decision where user intent is required, or run a bounded disposable experiment. Classify the outcome as resolved, waiting, split into sharper questions, superseded, or out of scope.
4. **Rewrite the map.** Move a resolved question to one compact result, update dependencies, promote newly precise Fog, remove stale questions, and keep each conclusion in exactly one section.
5. **Check readiness.** Mark the document `Ready` only when the Destination and scope are stable, initiative-shaping product, compatibility, feasibility, and migration unknowns are resolved or explicitly accepted, bounded changes and their dependencies are clear, and remaining questions are non-blocking and owned by a bounded change. If `Ready`, move to Completion and Handoff. Otherwise, repeat steps 2–5 while there is useful investigation to do. If no useful investigation remains and a user decision or missing input still blocks progress, mark the document `Waiting` and record what is needed and why. When it arrives, update the map and return to step 2.

## Compactness

- Keep each resolved item to at most two sentences with concise source pointers.
- Remove chronology, transcripts, raw command output, long code excerpts, and narration about the research process.
- Consolidate overlapping findings and delete obsolete detail unless it prevents a material decision from being reopened.
- Before ending every invocation, ensure a fresh agent can read the entire document quickly; compress it before continuing if not.

## Document Template

```markdown
# Discovery: <title>

- Status: Mapping | Exploring | Waiting | Ready | Complete
- Final requirement: `<path or TBD>`

## Destination

<The outcome this discovery must make possible, without prescribing a solution.>

## Open Questions

| ID | State | Question | Depends on | Next action |
|---|---|---|---|---|
| Q1 | Ready | <precise question> | None | <investigation, decision, experiment, or external input> |

## Fog

- <In-scope area that cannot yet be stated as a precise question>

## Resolved

- R1 `[Fact | Decision | Accepted risk]` <concise outcome> — <evidence pointer>

## Out of Scope

- <item> — <reason>
```

## Completion and Handoff

When the document is `Ready`, use `clarify-requirements` with the discovery document as its primary input to produce one requirement file. If that skill is unavailable, return the document path and pending handoff. Keep the status `Ready` and stop. Carry forward resolved intent, relevant evidence, compatibility constraints, and accepted unknowns without reopening settled questions unless the document is insufficient or contradictory. After the user confirms the resulting requirement file, set the discovery document to `Complete`, record its path, and stop.
