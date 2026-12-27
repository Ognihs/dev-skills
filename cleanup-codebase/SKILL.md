---
name: cleanup-codebase
description: Audit or clean redundant code, files, tests, dependencies and generated artifacts. Use for dedicated maintenance requests, including consolidating scattered tests or retiring obsolete outputs. Preserve behavior and established architecture.
---

# Clean up a codebase

Use the requested repository, area or change range and kind of cleanup. Audit read-only unless the user requests changes. Follow project retention rules and preserve unrelated work. Keep changes to product behavior, public contracts or confirmed ownership out of scope.

## Assess the requested material

- **Code and files.** Trace behavior across files and callers, including indirect entry points such as configuration, discovery and external consumers. Compare keeping, merging, simplifying and removing. Similar names or a missing direct reference alone cannot establish redundancy.
- **Unused code.** For a suspected unused binding, check its consumers and the effects of evaluating its initializer separately. Preserve required checks and sequencing. Establish a baseline with available compiler or static analysis diagnostics. Compare scoped findings after changes and account for remaining signals. When tooling is unavailable, inspect references and callers directly and state the limits.
- **Tests.** Compare whole test entry points as well as assertions. Identify which failures each can detect and where unique checks would survive consolidation. Weigh isolation, prerequisites, independent execution, cost and diagnostic precision. Shared setup can be useful even when separate runners still earn their place.
- **Generated material.** Check active consumers, retention obligations, unresolved failures, reproducibility and recovery value. A newer success alone does not supersede a failure record. Distinguish disposable outputs from user files, inputs, comparison baselines and expensive caches. Keep items whose purpose or ownership remains unclear.

## Act and verify

Before removing anything, identify what would be lost and validate the replacement or evidence of disuse. Work in coherent batches. Reconcile references and verify affected behavior through actual entry points. For merged tests, confirm the surviving checks run and still detect the relevant failures. For artifact cleanup, verify that retained references resolve and required records remain usable.

Report scope and evidence limits, what to change or what changed, important distinctions preserved, verification results and remaining uncertainty. Distinguish proposals from completed work.
