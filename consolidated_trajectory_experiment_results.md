# Consolidated Trajectory Experiment Results

This document consolidates the experiment artifacts in this workspace across the SWE-ZERO trajectory sample and the Endless Terminals redundancy runs. It reports what was run, which datasets were used, how many trajectories/tasks were analyzed, and the recurring redundancy or trajectory-quality patterns observed.

## Source Artifacts

- `swe_zero_sample_results.csv` and `swe_zero_sample_summary.json`: 120-row SWE-ZERO sample quality scan.
- `swe_zero_redundancy_results.csv`: heuristic redundancy metrics for 5 selected SWE-ZERO trajectories.
- `swe_zero_llm_judge_results.csv` and `swe_zero_redundancy_llm_joined.csv`: LLM quality judgments joined to SWE-ZERO heuristic redundancy metrics for the same 5 trajectories.
- `swe_zero_redundancy_pattern_summary.csv`: pattern-level summary for the 5 SWE-ZERO judged trajectories.
- `endless_terminals_redundancy_model_summary.csv`: heuristic redundancy metrics for 24 Endless Terminals trajectories.
- `endless_llm_redundancy_judgments.csv`: LLM redundancy judgments for 10 Endless Terminals trajectories.

## Experiment Inventory

| Experiment | Dataset | Scope | Main Output |
| --- | --- | ---: | --- |
| SWE-ZERO trajectory quality scan | `AlienKevin/SWE-ZERO-12M-trajectories` | 120 sampled rows, seed 21 | Format compliance, exploration/edit behavior, submit/error signals, lightweight selection |
| SWE-ZERO heuristic redundancy scan | Same SWE-ZERO sample | 5 trajectories | Action counts, heuristic redundant-action counts, repeated/failed/unused/overwritten action categories |
| SWE-ZERO LLM quality judge join | Same 5 SWE-ZERO trajectories | 5 trajectories | LLM quality decision and semantic reasons joined with heuristic redundancy |
| Endless Terminals heuristic redundancy scan | Endless Terminals trajectory sample | 24 trajectories across 5 tasks and 2 models | Model/task-level action and redundancy rates |
| Endless Terminals LLM redundancy judge | Endless Terminals trajectory sample | 10 trajectories across 4 tasks and 2 models | LLM binary redundancy judgment and pattern labels |

## Dataset And Task Coverage

### SWE-ZERO

- Dataset: `AlienKevin/SWE-ZERO-12M-trajectories`.
- Sample size: 120 streaming rows, shuffled with seed `21`.
- Repository coverage: 44 unique repositories.
- Top sampled repositories: `conan-io/conan` 6, `zhiburt/tabled` 6, `goplus/gop` 5, `deepjavalibrary/djl` 5, `salesforce/policy_sentry` 5.
- Exit status distribution: 118 incomplete, 2 submitted.
- Lightweight quality selection: 62 selected, 58 rejected.
- Deep redundancy/LLM subset: 5 trajectories from `nuclio/nuclio`, `locationtech/jts`, `vmware/govmomi`, `manusa/electronim`, and `rust-analyzer/rust-analyzer`.

### Endless Terminals

- Heuristic summary scope: 24 trajectories.
- LLM redundancy judgment scope: 10 trajectories.
- Tasks in heuristic summary: 5 task IDs.
- Tasks in LLM judgments: 4 task IDs.
- Models in both summaries: `llama-3.2-3b` and `o3`.
- Heuristic trajectories by model: 13 for `llama-3.2-3b`, 11 for `o3`.
- LLM-judged trajectories by model: 7 for `llama-3.2-3b`, 3 for `o3`.

## SWE-ZERO Quality Scan Results

The 120-row SWE-ZERO sample was evaluated as a trajectory-quality dataset rather than a correctness dataset, because the sampled trajectories are execution-free and unverified.

| Metric | Count | Share |
| --- | ---: | ---: |
| Sampled trajectories | 120 | 100.0% |
| Incomplete exit status | 118 | 98.3% |
| Submitted exit status | 2 | 1.7% |
| Selected by lightweight quality tests | 62 | 51.7% |
| Rejected by lightweight quality tests | 58 | 48.3% |
| Bad bash-block format | 11 | 9.2% |
| Multi-command bash blocks | 56 | 46.7% |
| Missing visible `THOUGHT` in at least one assistant turn | 37 | 30.8% |
| Forbidden repo-specific test/build commands | 0 | 0.0% |
| Exploration commands present | 120 | 100.0% |
| Edit/write commands present | 80 | 66.7% |
| Submit signal present | 13 | 10.8% |
| Error observation present | 89 | 74.2% |

Key SWE-ZERO quality observation: the sample contains broad exploration, frequent errors, and substantial format drift. The no-test/no-build constraint appeared respected in this sample, but nearly half the rows had multi-command blocks despite the one-command trajectory instruction.

## SWE-ZERO Redundancy And LLM Judge Results

The deeper SWE-ZERO redundancy subset contains 5 incomplete trajectories.

| Metric | Value |
| --- | ---: |
| Trajectories analyzed | 5 |
| Total extracted actions | 223 |
| Average actions per trajectory | 44.6 |
| Total heuristic redundant actions | 126 |
| Average heuristic redundant actions | 25.2 |
| Average heuristic redundancy rate | 0.695 |
| Minimum / maximum redundancy rate | 0.497 / 0.800 |
| Heuristic-selected rows | 3 / 5 |
| LLM-selected rows | 0 / 5 |
| Heuristic and LLM agreement | 2 / 5 |

Per-trajectory SWE-ZERO redundancy:

| Sample | Repository | Actions | Heuristic Redundant | Rate | Main LLM Pattern |
| ---: | --- | ---: | ---: | ---: | --- |
| 0 | `nuclio/nuclio` | 19 | 11 | 0.579 | format/noncompliance |
| 1 | `locationtech/jts` | 15 | 12 | 0.800 | wrong ecosystem/file-type search; low-progress exploration |
| 2 | `vmware/govmomi` | 15 | 12 | 0.800 | wrong ecosystem/file-type search; hallucinated findings |
| 3 | `manusa/electronim` | 159 | 79 | 0.497 | format/noncompliance; repeated/stuck loop |
| 7 | `rust-analyzer/rust-analyzer` | 15 | 12 | 0.800 | ignored useful evidence; format/noncompliance |

SWE-ZERO semantic pattern counts from the LLM-joined analysis:

| Pattern | Rows | Avg Redundancy Rate | Avg Redundant Actions | Main Heuristic Contributors |
| --- | ---: | ---: | ---: | --- |
| format/noncompliance | 3 | 0.625 | 34.0 | repeated exact commands and unused inspection |
| repeated/stuck loop | 2 | 0.649 | 45.5 | repeated exact commands |
| wrong ecosystem/file-type search | 2 | 0.800 | 12.0 | unused inspection and failed/error actions |
| low-progress exploration | 2 | 0.800 | 12.0 | unused inspection and failed/error actions |
| hallucinated findings | 1 | 0.800 | 12.0 | unused inspection and failed/error actions |
| ignored useful evidence | 1 | 0.800 | 12.0 | unused inspection and overwritten writes |

## Endless Terminals Heuristic Results

The Endless Terminals heuristic summary covers 24 trajectories, 5 tasks, and 2 models.

| Metric | Value |
| --- | ---: |
| Trajectories analyzed | 24 |
| Tasks analyzed | 5 |
| Successful trajectories | 8 |
| Failed trajectories | 16 |
| Total actions | 87 |
| Average actions per trajectory | 3.625 |
| Total heuristic redundant actions | 42 |
| Average heuristic redundant actions | 1.75 |
| Average heuristic redundancy rate | 0.212 |

Model-level heuristic summary:

| Model | Trajectories | Successes | Avg Actions | Avg Redundant Actions | Avg Redundancy Rate | Total Redundant |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `llama-3.2-3b` | 13 | 3 | 4.385 | 1.846 | 0.204 | 24 |
| `o3` | 11 | 5 | 2.727 | 1.636 | 0.222 | 18 |

Task-level heuristic summary:

| Task ID | Trajectories | Successes | Avg Redundancy Rate |
| --- | ---: | ---: | ---: |
| `task_000000_0033979a` | 5 | 2 | 0.439 |
| `task_000000_003d339f` | 4 | 1 | 0.125 |
| `task_000000_0063591c` | 4 | 2 | 0.083 |
| `task_000000_0090c771` | 5 | 1 | 0.311 |
| `task_000000_009a1afa` | 6 | 2 | 0.083 |

## Endless Terminals LLM Redundancy Results

The LLM redundancy judgment subset covers 10 trajectories across 4 tasks.

| Metric | Value |
| --- | ---: |
| LLM-judged trajectories | 10 |
| Judged redundant | 6 |
| Judged non-redundant | 4 |
| `llama-3.2-3b` judged trajectories | 7 |
| `llama-3.2-3b` redundant | 5 / 7 |
| `o3` judged trajectories | 3 |
| `o3` redundant | 1 / 3 |

LLM pattern counts:

| Pattern | Occurrences |
| --- | ---: |
| repetition/loop | 5 |
| syntax/format error | 5 |
| unnecessary/unused verification or inspection | 4 |
| ignored prior failure | 2 |
| recoverable warning/error handling | 2 |
| violates output side-effect constraint | 1 |
| overwritten successful work | 1 |
| clean/no redundancy | 1 |

Task-level LLM redundancy summary:

| Task ID | Redundant / Judged | Top Patterns |
| --- | ---: | --- |
| `task_000000_0033979a` | 2 / 4 | repetition/loop; syntax/format error; ignored prior failure |
| `task_000000_0063591c` | 2 / 2 | unnecessary/unused verification or inspection; syntax/format error; repetition/loop |
| `task_000000_0090c771` | 1 / 3 | recoverable warning/error handling; syntax/format error; repetition/loop |
| `task_000000_009a1afa` | 1 / 1 | repetition/loop; syntax/format error; unnecessary/unused verification or inspection |

## Cross-Dataset Patterns

1. **Redundancy is often semantic, not literal.** Exact repeated commands are only one failure mode. The stronger pattern in SWE-ZERO is unproductive inspection: commands gather information, but the later trajectory does not use it to make progress.

2. **Wrong assumptions create long low-value searches.** SWE-ZERO examples include Python-oriented searches in Java or Go repositories after evidence of another ecosystem was already visible.

3. **Error handling separates useful recovery from redundancy.** Endless Terminals shows both cases: some failures are followed by efficient correction, while others trigger repeated no-op attempts or side-effect mistakes.

4. **Format noncompliance inflates actions.** Multi-command blocks and missing required reasoning sections make trajectories harder to evaluate and can create many extracted actions from a small number of assistant turns.

5. **Verification can drift into redundancy.** Several trajectories inspect or verify after the task is already complete, misread a result, or overwrite prior successful work.

6. **Model differences depend on trajectory length.** In Endless Terminals, `o3` used fewer actions on average than `llama-3.2-3b`, but its average heuristic redundancy rate was similar because one redundant action is a larger fraction of a short trajectory.

## Recommended Next Measurements

- Run action-level LLM redundancy labels for all available trajectories, not just the 5 SWE-ZERO and 10 Endless judged examples.
- Use labels such as `needed_for_solution`, `useful_recovery`, `useful_verification`, `redundant_failed_noop`, `redundant_repeat`, `redundant_unused_inspection`, and `redundant_overwrite`.
- Report redundancy by model, task, repository, success status, and trajectory length bucket.
- Separate format failures from task-solving redundancy so multi-command extraction artifacts do not dominate the signal.
- For SWE-ZERO, sample more submitted trajectories or stratify by exit status; the current 120-row sample is overwhelmingly incomplete.
