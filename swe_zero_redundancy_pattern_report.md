# SWE-ZERO Redundancy Pattern Analysis

This report joins the LLM quality-judge outputs with heuristic redundancy metrics for the five SWE-ZERO rows that were judged. The LLM redundancy judge has not been run yet, so these patterns use the LLM quality reasons as semantic labels and the heuristic redundancy detector as the quantifier.

## Aggregate Results

- Rows analyzed: `5`
- Average actions per trajectory: `44.6`
- Average heuristic redundant actions: `25.2`
- Average heuristic redundancy rate: `0.695`
- Median heuristic redundancy rate: `0.8`
- LLM selected counts: `{False: 5}`

## Pattern Summary

- `format/noncompliance`: 3 row(s), avg redundancy rate `0.625`, avg redundant actions `34.0`. Main heuristic contributors: unused inspection `8.0`, repeated exact `24.67`, failed/error `2.0`, overwritten write `0.67`.
- `low-progress exploration`: 2 row(s), avg redundancy rate `0.8`, avg redundant actions `12.0`. Main heuristic contributors: unused inspection `10.0`, repeated exact `0.0`, failed/error `2.5`, overwritten write `1.5`.
- `wrong ecosystem/file-type search`: 2 row(s), avg redundancy rate `0.8`, avg redundant actions `12.0`. Main heuristic contributors: unused inspection `10.0`, repeated exact `0.0`, failed/error `2.5`, overwritten write `1.5`.
- `repeated/stuck loop`: 2 row(s), avg redundancy rate `0.649`, avg redundant actions `45.5`. Main heuristic contributors: unused inspection `7.0`, repeated exact `37.0`, failed/error `1.5`, overwritten write `1.5`.
- `hallucinated findings`: 1 row(s), avg redundancy rate `0.8`, avg redundant actions `12.0`. Main heuristic contributors: unused inspection `12.0`, repeated exact `0.0`, failed/error `3.0`, overwritten write `0.0`.
- `ignored useful evidence`: 1 row(s), avg redundancy rate `0.8`, avg redundant actions `12.0`. Main heuristic contributors: unused inspection `10.0`, repeated exact `0.0`, failed/error `0.0`, overwritten write `2.0`.

## Per-Row Findings

- sample `1` `locationtech/jts`: redundancy `0.8` (12/15 actions). LLM pattern(s): `repeated/stuck loop, wrong ecosystem/file-type search, low-progress exploration`. Reason: The agent repeatedly searches for Python files (.py) in a Java repository (locationtech/jts) despite seeing a pom.xml and never finds the source code.
- sample `2` `vmware/govmomi`: redundancy `0.8` (12/15 actions). LLM pattern(s): `wrong ecosystem/file-type search, low-progress exploration, hallucinated findings`. Reason: The trajectory is incomplete, makes very little progress over 15 turns, hallucinations about finding Python files despite empty results, and fails to locate or edit any relevant code.
- sample `7` `rust-analyzer/rust-analyzer`: redundancy `0.8` (12/15 actions). LLM pattern(s): `format/noncompliance, ignored useful evidence`. Reason: The agent identifies the core crates in Turn 6 but ignores them to focus on a generic 'arena' library in Turn 7, showing poor navigation and a failure to react to information gathered.
- sample `0` `nuclio/nuclio`: redundancy `0.579` (11/19 actions). LLM pattern(s): `format/noncompliance`. Reason: The trajectory has significant format violations, including 8 turns missing the required THOUGHT section and at least one multi-line command block.
- sample `3` `manusa/electronim`: redundancy `0.497` (79/159 actions). LLM pattern(s): `format/noncompliance, repeated/stuck loop`. Reason: The trajectory violates the format constraints by including multiple commands per turn (159 commands over 15 turns) and repeatedly executes the same commands, indicating it got stuck or failed to follow instructions.

## Takeaways

1. The strongest redundancy signal in this small sample is not literal repeated commands except for `manusa/electronim`; it is unused or unproductive inspection. Several trajectories spend many turns listing/searching files but fail to convert observations into a relevant edit path.
2. Wrong ecosystem assumptions create redundant exploration. The `locationtech/jts` row searches for Python files in a Java/Maven repo after seeing `pom.xml`, so later searches are semantically redundant even if commands are not exact duplicates.
3. Format violations create action inflation. `manusa/electronim` has 159 extracted commands over 15 assistant turns because of multi-command blocks; the LLM marks this as stuck/noncompliant, and the heuristic sees many repeated commands.
4. Ignoring useful evidence is a redundancy pattern. `rust-analyzer/rust-analyzer` finds relevant crates, then pivots away; earlier useful inspection becomes wasted because the next actions do not use it.
5. To quantify this more faithfully, run the LLM redundancy judge cells. They can classify action-by-action redundancy where token-based heuristics overcount useful reads whose outputs are paraphrased rather than copied later.
