# SWE-ZERO-12M Trajectory Sample Report

Dataset: `AlienKevin/SWE-ZERO-12M-trajectories`  
Sample: `120` streaming rows, shuffled with seed `21`.

## What Was Tested

Because this dataset is execution-free and unverified, these are trajectory-quality tests rather than ground-truth correctness tests. The checks look for mini-swe-agent format compliance, repo exploration/editing behavior, forbidden repo-specific test/build commands, repeated-command loops, error observations, and submission signals.

## Results

- Exit statuses: `{'incomplete': 118, 'Submitted': 2}`
- Selected by quality tests: `{True: 62, False: 58}`
- Rows with malformed bash-block format: `11`
- Rows with multi-line command blocks despite the one-command instruction: `56`
- Rows missing a visible THOUGHT section in at least one assistant turn: `37`
- Rows using forbidden repo-specific test/build commands: `0`
- Rows with exploration commands: `120`
- Rows with edit/write commands: `80`
- Rows with submit signal: `13`
- Rows with error observations: `89`

## Findings

1. Submission is rare in this sample: only `2` of `120` rows had `Submitted`; most were `incomplete`.
2. Incomplete does not mean useless. `62` rows passed the lightweight quality filter because they still contained coherent exploration or edit behavior without severe format/repetition issues.
3. Format compliance is a major filter axis. `56` rows had at least one assistant turn with multiple command lines inside a bash block, despite the mini-swe-agent instruction requiring exactly one command.
4. The SWE-ZERO no-test constraint looked respected in this sample: the forbidden test/build-command detector found `0` rows.
5. Errors are common and useful for judge calibration: `89` rows contained error-like observations, so a judge should distinguish productive recovery from repeated blind retries.
