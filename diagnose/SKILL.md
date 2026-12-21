---
name: diagnose
description: Diagnose a failure, incorrect result, intermittent bug or performance regression. Establish the cause before proposing a fix. The diagnosis owner must obtain explicit user approval for the repair scope before changes begin.
---

# Diagnose and Repair

For a full diagnosis, combine the evidence, identify the cause and state how confident you are. If you skip a diagnostic step, explain why and what remains unverified before drawing conclusions.

For a limited assignment, do not delegate or seek approval. Return open questions with your results.

- **Investigation only.** Follow the Entry Contract. Keep experiments isolated and non-persistent. Report predictions, observations and limitations, then stop before making changes.
- **Assigned repair only.** Check that the user approved this repair scope under the Change Gate. If approval is unclear, report the gap and stop without editing. Follow Repair and Verify within the approved assignment. Stop and report any need to expand it. Return changes and check results, then stop.

## Entry Contract

- Accept a problem report plus any codebase, environment, logs, traces, dumps, screenshots, or reproduction steps available.
- Read repository instructions, relevant approved specifications and decisions, tests, configuration, dependencies, and recent history before deciding what should happen.
- Remain read-only until the change gate. Read-only commands and isolated, non-persistent experiments are allowed; persistent project edits, external-state changes, and production instrumentation are not.
- Record the starting working-tree state and preserve unrelated user changes. Run history bisection or invasive experiments in an isolated workspace when they could disturb the current checkout.
- For an active incident or possible data corruption, preserve evidence and propose containment before root-causing. Do not mutate a live system without explicit authority.

## Workflow

### 1. Define the symptom

Capture expected versus actual behavior, impact, affected and unaffected cases, first known bad and last known good state, reproducibility, and relevant code, configuration, data, dependency, environment, and timing differences. Distinguish an approved behavior change from a defect.

### 2. Build a trusted observation signal

Prefer the fastest signal that detects the exact reported failure: an existing test, isolated temporary test or harness, API or CLI invocation, captured-request replay, browser automation, trace/log/dump/metric query, property or stress loop, history bisection, or good-versus-bad differential run.

- Reproduction is preferred, not mandatory. When only production artifacts are available, continue with observational evidence and qualify confidence.
- For intermittent failures, measure the baseline failure rate and make the trigger more frequent without silently changing it into a different failure.
- Make the signal specific, repeatable, and as fast as practical. Preserve the original unminimised scenario for final verification.
- If no trustworthy signal can be obtained, list what was tried and request the smallest missing artifact, access, or permission. Do not present an untested hypothesis as root cause.

### 3. Minimise and localise

Trace one representative execution path across its meaningful boundaries. Compare inputs, outputs, state, and timing at each boundary to find the first divergence from a known-good case. Remove irrelevant inputs or components while retaining the same symptom.

For performance regressions, establish a comparable baseline before using profiles, traces, resource measurements, query plans, or bisection. For distributed or asynchronous flows, correlate evidence across boundaries with request, trace, job, or equivalent identifiers.

### 4. Test hypotheses

Use one evidence ledger. Before each probe, state what you expect to observe if the hypothesis is correct. When permitted and useful, assign independent probes with the same baseline, observation signal and explicit limits. Otherwise run them yourself. Isolate experiments or run them in sequence if one could affect another.

```text
Hypothesis | Prediction | Probe | Result | Status
```

Rank credible hypotheses by likelihood, discriminatory power, test cost, and risk. Every probe must test a prediction and should change one variable at a time when an active experiment is required. Prefer existing observability, debugger inspection, or narrowly targeted instrumentation over broad logging. Tag temporary instrumentation uniquely, avoid secrets and personal data, and define its removal or rollback before adding it.

Record disconfirming evidence as carefully as confirming evidence. Add, remove, or rerank hypotheses as results arrive instead of preserving an arbitrary count.

### 5. Conclude the diagnosis

Call a root cause confirmed only when evidence connects the mechanism to the symptom and, when practical, inducing or neutralising the cause changes the observation signal as predicted. Separate the root cause, trigger, and contributing conditions. Label conclusions as `confirmed`, `strongly supported`, or `unresolved`; configuration or code inspection alone is not runtime proof.

## Change Gate

Only the diagnosis owner seeks approval. Before persistent changes, present:

- the diagnosis and confidence;
- the proposed minimal corrective change and expected behavior impact;
- the files or system state expected to change;
- the regression seam or strongest alternative verification;
- material risks, limitations, and unresolved evidence.

Ask whether to begin modification and wait for explicit approval after presenting this diagnosis and repair scope. Do not treat an earlier general request to fix the bug as approval of a repair whose concrete scope and risks were not yet known.

## Repair and Verify

Work directly by default. Delegate repairs only when permitted and useful. When multiple people or agents are working on the repair, confirm one writer per file before any edits, including tests. If ownership is unclear, pause edits to that file. Isolate conflicting checks or run them in sequence.
1. Convert the minimised reproduction into a failing regression test at the highest stable public seam that captures the real failure pattern. If no meaningful automated observer is practical, document why and use the strongest deterministic alternative; do not automatically classify this as an architecture defect.
2. Edit only files within your approved assignment. Apply the smallest change that addresses the confirmed cause. Leave unrelated cleanup and refactoring out.
3. Use a stable snapshot or wait for changes affecting verification to finish. Run the focused regression check, the original unminimised observation signal, and broader relevant checks supported by the repository.
4. If new evidence changes the scope or risk, stop affected work. For an assigned repair, report the change. For a full diagnosis, return to the Change Gate.
5. If a safe fix requires broader changes to responsibilities, dependency direction, module boundaries, or public-contract design beyond the expected corrective behavior, stop and report the architecture evidence instead of refactoring here.

Before returning, stop any processes you started that could still write to the workspace. If you cannot confirm they stopped, report the affected files and block handoff.

## Cleanup and Report

- Remove only temporary instrumentation and artifacts created by this diagnosis; verify unique tags are gone and preserve user-owned files.
- Report the symptom, observation method, root cause and confidence, evidence ledger summary, fix or no-fix status, validation actually run, remaining risks, and environment limitations.
- When architectural friction materially contributed, include a self-contained observation with the failure scenario, affected boundary or ownership, evidence, whether a local fix is sufficient, relevant contracts and tests, and known constraints. Leave refactor work to a separate architecture task.
- Do not assume a commit, pull request, deployment, or production change is authorised.

## Completion Checklist

- [ ] The observation signal matches the reported symptom.
- [ ] The root-cause confidence and unresolved alternatives are explicit.
- [ ] The change gate was satisfied before persistent modification.
- [ ] The original signal and regression check pass after an authorised fix, or the strongest available evidence and limitation are reported.
- [ ] Temporary diagnostic changes are removed and unrelated user changes remain intact.
