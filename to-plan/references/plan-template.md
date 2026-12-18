# Delivery Plan Template

Repeat Units and Steps as needed and write the generated plan in the user's language. Reuse unit context rather than repeating it in every step; add missing context within existing fields only when useful. Omit optional fields with no useful content. Coverage rules, planning granularity, and review requirements are defined in `SKILL.md`.

```markdown
# <Topic> Delivery Plan

- Source spec: `<path>` (`<approved content identifier, when practical>`)
- Planned against: `<repository baseline revision>`
- Relevant local changes: <uncommitted changes affecting planning; omit when absent>

## Delivery Overview

<Briefly explain relationships between units only when the delivery structure or ordering is not obvious. Do not repeat the spec's background, architecture, or design trade-offs.>

## Requirement Coverage

- S1 — Unit 1 — full
- S2 — Unit 1: <portion A>; Unit 2: <portion B> — full
- S3 — already satisfied: <satisfied scope and supporting code and verification evidence>

## Unit 1: <Stable outcome>

Delivery boundary:
<The concrete capability or stable state established by this unit. When needed, identify behavior not yet provided and reserved for later units.>

Covers:
- S1 — full
- S2 — partial: <portion delivered by this unit>; remaining: <remaining portion and target unit>

Prerequisites / contracts:
- <verified existing capability and the specific contract this unit relies on>
- Unit <N> — <state or contract that must be established first>
- <required environment or shared verification capability and the step that provides it; omit when unnecessary>

Fixed module-level decisions:
- <responsibility allocation, reuse location, or cross-module coordination decision>
- <implementation contract later units must rely on; specify an interface when necessary>

Anchors:
- Concrete: `<existing source or test anchor>` — <where a planning decision depends on a current relationship, cite the call site, binding, or other source that shows it for this scenario>
- Logical: <contract or state an earlier unit will establish>
- New: <new artifact's responsibility; specify a path or name only when it is a useful execution constraint>

### Step 1.1: <Verifiable implementation increment>

- Covers: <requirement IDs and the specific portion covered by this step>
- Depends on: <genuine prerequisite step and what it must supply; omit when absent>
- Anchors: <reference unit anchors; add step-specific anchors when necessary>
- Intent: <bounded increment and where it connects; clarify reserved work only when needed, without private implementation design>
- Test-first: <behavior to verify first and its test seam; add a representative initial condition, input or event order, and expected result when easy to misread; for alternative verification, state the method and reason>
- Verify: <focused command or procedure for this increment and its direct risks>
- Done when: <observable result proving this step is complete>

### Step 1.2: <Verifiable implementation increment>

- Covers: <requirement IDs and specific scope>
- Depends on: <prerequisite step and required output>
- Anchors: <relevant anchors>
- Intent: <bounded increment, connection, and any necessary scope clarification>
- Test-first: <behavior and test seam, with a representative case when useful, or justified alternative verification>
- Verify: <focused command or procedure for this increment and its direct risks>
- Done when: <completion evidence>

Unit acceptance:
- <observable condition that must hold within this unit's delivery boundary>

Unit verification:
- <command or procedure> — <result proving the stable unit outcome; reference valid step evidence where sufficient>
- <required cross-module, migration, compatibility, or regression check>
- <in the final unit, add any overall delivery checks not yet covered>

Next unit entry:
- <additional state, contract, or evidence required before a later unit starts; omit when unnecessary>
```
