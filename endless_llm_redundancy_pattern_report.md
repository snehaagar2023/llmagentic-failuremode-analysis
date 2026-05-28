# Endless Terminals LLM Redundancy Pattern Report

This report structures the LLM redundancy judgments from `screen.ipynb` into model, task, and action-pattern trends.

## Model-Level Pattern

- `llama-3.2-3b`: `5/7` judged trajectories contain redundancy.
- `o3`: `1/3` judged trajectories contain redundancy.

Interpretation: in this sample, Llama shows redundancy more often, mostly from loops after partial success, failed syntax attempts, unnecessary verification, and overwriting prior successful work. o3 has fewer redundant examples; when o3 repeats, it is usually recovery from a failed all-in-one command or repeated failure from not adapting to an error.

## Action Patterns

- `repetition/loop`: `5` occurrence(s).
- `syntax/format error`: `5` occurrence(s).
- `unnecessary/unused verification or inspection`: `4` occurrence(s).
- `ignored prior failure`: `2` occurrence(s).
- `recoverable warning/error handling`: `2` occurrence(s).
- `violates output side-effect constraint`: `1` occurrence(s).
- `overwritten successful work`: `1` occurrence(s).
- `clean/no redundancy`: `1` occurrence(s).

## Task-Level Pattern

- `task_000000_0033979a`: `2/4` redundant. Top patterns: repetition/loop (2), syntax/format error (2), ignored prior failure (2).
- `task_000000_0063591c`: `2/2` redundant. Top patterns: unnecessary/unused verification or inspection (2), syntax/format error (1), repetition/loop (1).
- `task_000000_0090c771`: `1/3` redundant. Top patterns: recoverable warning/error handling (2), syntax/format error (1), repetition/loop (1).
- `task_000000_009a1afa`: `1/1` redundant. Top patterns: repetition/loop (1), syntax/format error (1), unnecessary/unused verification or inspection (1).

## Main Takeaways

1. **Redundancy often follows an error, not a plan.** Several trajectories repeat ineffective actions after shell syntax errors, tar warnings, or missing directories.
2. **Failed setup creates cascading no-ops.** In `task_000000_0033979a`, actions after a failed directory/setup step become redundant because later chmod/config writes target paths that do not exist.
3. **Verification can become harmful when misread.** In `task_000000_009a1afa`, the agent completed the task, misread verification output, then overwrote successful work with a near-duplicate command.
4. **Some failures are efficient recoveries, not redundancy.** The o3 `task_000000_0090c771` examples show failed first attempts followed by corrected second attempts; the LLM judges those as non-redundant because the second action fixes a real issue without duplicating completed work.
5. **Llama redundancy is more often post-success or post-partial-success drift.** Examples include unnecessary file inspection after success, flawed verification loops, and overwriting completed output.

## Better Quantification

For each action, ask the LLM to label one of: `needed_for_solution`, `useful_recovery`, `useful_verification`, `redundant_failed_noop`, `redundant_repeat`, `redundant_unused_inspection`, or `redundant_overwrite`. Then compute redundancy rate by model/task and also count the cause categories.
