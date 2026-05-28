# SWE-ZERO LLM Judge Mini-Report

Rows judged: `5`
Heuristic selection counts: `{True: 3, False: 2}`
LLM selection counts: `{False: 5}`
Heuristic/LLM agreement: `2/5`

## Per-Row Judgments

- sample `0` `nuclio/nuclio`: heuristic=`False`, llm=`False`. The trajectory has significant format violations, including 8 turns missing the required THOUGHT section and at least one multi-line command block.
- sample `1` `locationtech/jts`: heuristic=`True`, llm=`False`. The agent repeatedly searches for Python files (.py) in a Java repository (locationtech/jts) despite seeing a pom.xml and never finds the source code.
- sample `2` `vmware/govmomi`: heuristic=`True`, llm=`False`. The trajectory is incomplete, makes very little progress over 15 turns, hallucinations about finding Python files despite empty results, and fails to locate or edit any relevant code.
- sample `3` `manusa/electronim`: heuristic=`False`, llm=`False`. The trajectory violates the format constraints by including multiple commands per turn (159 commands over 15 turns) and repeatedly executes the same commands, indicating it got stuck or failed to follow instructions.
- sample `7` `rust-analyzer/rust-analyzer`: heuristic=`True`, llm=`False`. The agent identifies the core crates in Turn 6 but ignores them to focus on a generic 'arena' library in Turn 7, showing poor navigation and a failure to react to information gathered.
