# Cross-Dataset Redundancy Pattern Notes

This combines the available LLM quality-judge output for SWE-ZERO with redundancy heuristics, plus a small model-level heuristic sample from Endless Terminals. The LLM redundancy judge cells are implemented but were not run locally because the Gemini key is only available in your notebook/Colab secret context.

## SWE-ZERO Patterns From LLM Output

- All 5 LLM-judged SWE-ZERO rows were rejected by the LLM quality judge.
- Average heuristic redundancy rate across those rows: `0.695`.
- Median heuristic redundancy rate: `0.800`.
- The LLM reasons cluster into: format/noncompliance, wrong ecosystem or file-type search, low-progress exploration, repeated/stuck loops, hallucinated findings, and ignored useful evidence.

Specific patterns:

- `wrong ecosystem/file-type search`: locationtech/jts and vmware/govmomi show high redundancy because the agent keeps searching for Python files or Python-like structure in non-Python repos. The heuristic sees many unused inspections; the LLM explains why semantically.
- `format/action inflation`: manusa/electronim has 159 extracted actions over 15 assistant turns because of multi-command blocks. The LLM calls this a format failure and repeated/stuck behavior; the heuristic sees 79 redundant actions.
- `ignored useful evidence`: rust-analyzer/rust-analyzer finds relevant crates, then pivots away. This is not simple exact repetition, but it turns earlier inspections into wasted actions because later actions do not use the evidence.
- `missing thought / multi-command turns`: nuclio/nuclio is mainly a format-compliance redundancy pattern; bad formatting adds actions that are not reliable harness actions.

## Endless Terminals Model-Level Heuristic Sample

- `llama-3.2-3b`: `13` trajectories, avg actions `4.38`, avg redundant actions `1.85`, avg redundancy rate `0.204`.
- `o3`: `11` trajectories, avg actions `2.73`, avg redundant actions `1.64`, avg redundancy rate `0.222`.

Interpretation: in this small sample, `o3` uses fewer actions on average, but the heuristic redundancy rate is similar to Llama because one unnecessary failed/empty/inspection command is a larger fraction of a short trajectory. Llama has more total redundant actions because it tends to take more commands.

## What Seems To Cause Redundancy

1. **Wrong search target**: searching for the wrong language, package layout, or file type creates long chains of low-value inspection commands.
2. **Not reacting to evidence**: when a command reveals useful structure but the next action ignores it, prior exploration becomes effectively wasted.
3. **Format violations**: multi-command blocks inflate action count and often indicate the agent is not respecting the environment contract.
4. **Repeated/stuck loops**: exact repeated commands are rare in the small sample except for one severe SWE-ZERO trajectory, but when present they dominate redundancy.
5. **Failed or empty commands without recovery**: these are only redundant if ignored; if they inform a correction, the LLM judge should count them as useful recovery steps.

## Recommended Quantification With LLM

Run the LLM redundancy cells rather than relying only on token heuristics. The LLM can classify each action as `outcome_relevant`, `useful_verification`, `recovering_from_error`, or `redundant/no_effect`, then aggregate by model/task/repo. This is especially important for inspection commands, because the heuristic overcounts reads whose outputs are paraphrased rather than copied later.
