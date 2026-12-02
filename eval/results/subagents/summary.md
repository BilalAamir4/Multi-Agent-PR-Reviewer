# Results: `subagents`

- Date: 2026-12-02 (UTC)
- Model: `gemini-3.1-flash-lite` (evaluation mode, D4)
- Prompt version: `4eda79561a8c` (`src/reviewer/prompts/orchestrator.md`, SHA-256, first 12 hex)
- Limits: `max_model_calls` 8, `max_tool_calls` 12 (`config/review.yaml` `limits.orchestrator`)
- Items: 20 (6 clean); line tolerance 3

## Recall and precision

| Mode | Bucket | Items | Recall | Precision | tp | fp | fn | Discarded |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| strict | all | 20 | 0.43 | 0.50 | 12 | 12 | 16 | 0 |
| strict | small | 6 | 0.80 | 1.00 | 4 | 0 | 1 | 0 |
| strict | medium | 4 | 0.33 | 0.67 | 2 | 1 | 4 | 0 |
| strict | large | 10 | 0.35 | 0.35 | 6 | 11 | 11 | 0 |
| location_only | all | 20 | 0.50 | 0.58 | 14 | 10 | 14 | 0 |
| location_only | small | 6 | 0.80 | 1.00 | 4 | 0 | 1 | 0 |
| location_only | medium | 4 | 0.33 | 0.67 | 2 | 1 | 4 | 0 |
| location_only | large | 10 | 0.47 | 0.47 | 8 | 9 | 9 | 0 |

- False alarms per clean PR: strict 0.00, location-only 0.00
- Adjusted precision (D9b): not computed; no manual labels yet.

## Per item

| Item | Bucket | Status | Findings | tp | fp | fn | Loc tp | Discarded | Dropped | Model calls | Tool calls | Tokens in / out | Net s | Wait s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| item_001 | small | complete | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 20 | 17 | 132832 / 1212 | 36.5 | 43.2 |
| item_002 | small | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 15 | 12 | 53420 / 735 | 24.6 | 39.1 |
| item_003 | medium | complete | 2 | 1 | 1 | 1 | 1 | 0 | duplicate 2, not_assigned 3 | 79 | 71 | 439802 / 4555 | 532.3 | 1157.9 |
| item_004 | large | partial | 5 | 2 | 3 | 1 | 2 | 0 | duplicate 2, evidence 1, not_assigned 1 | 119 | 104 | 962077 / 5849 | 179.4 | 1040.3 |
| item_005 | large | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 87 | 76 | 602285 / 3336 | 633.9 | 912.0 |
| item_006 | large | partial | 2 | 2 | 0 | 0 | 2 | 0 | duplicate 1, not_assigned 3 | 104 | 91 | 650992 / 5238 | 258.6 | 795.0 |
| item_007 | large | partial | 4 | 0 | 4 | 3 | 1 | 0 | duplicate 2, evidence 2 | 107 | 96 | 1006826 / 5976 | 96.2 | 1607.2 |
| item_008 | large | partial | 1 | 0 | 1 | 2 | 1 | 0 | duplicate 1, not_assigned 2 | 109 | 97 | 869055 / 4936 | 741.5 | 1044.2 |
| item_009 | large | partial | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 105 | 89 | 701212 / 3896 | 934.6 | 552.4 |
| item_010 | medium | complete | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 4 | 3 | 13481 / 268 | 5.8 | 39.3 |
| item_011 | small | complete | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 29 | 25 | 141142 / 1448 | 130.0 | 86.2 |
| item_012 | small | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 27 | 24 | 129542 / 1196 | 37.1 | 84.8 |
| item_013 | large | complete | 2 | 1 | 1 | 1 | 1 | 0 | duplicate 5, not_assigned 4 | 131 | 111 | 817380 / 6304 | 105.6 | 1118.3 |
| item_014 | large | partial | 3 | 1 | 2 | 2 | 1 | 0 | duplicate 1 | 131 | 112 | 926067 / 5794 | 1434.8 | 1131.0 |
| item_015 | large | complete | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 91 | 80 | 597195 / 3396 | 627.3 | 956.0 |
| item_016 | large | partial | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 90 | 81 | 582342 / 3077 | 736.7 | 836.2 |
| item_017 | medium | partial | 1 | 1 | 0 | 1 | 1 | 0 | evidence 1 | 83 | 79 | 823076 / 3685 | 1909.2 | 207.8 |
| item_018 | medium | partial | 0 | 0 | 0 | 0 | 0 | 0 | evidence 1 | 50 | 45 | 292263 / 2379 | 883.3 | 263.5 |
| item_019 | small | complete | 1 | 1 | 0 | 1 | 1 | 0 | evidence 2 | 22 | 20 | 97048 / 1685 | 225.3 | 89.6 |
| item_020 | small | complete | 1 | 1 | 0 | 0 | 1 | 0 | duplicate 1 | 15 | 12 | 53970 / 1097 | 66.9 | 25.0 |

## Cost and time

- Median review time with rate-limit waiting removed (D7): 242.0 s; median wait beside it: 673.7 s; for the orchestrator the removed wait is the wall-clock union of all waits (wait_s_wall, decision 0009), median 367.4 s
- Mean tokens per review: 494600 input, 3303 output
- Estimated cost per review: $0.12860 at $0.25 / $1.50 per million input / output tokens (D5 estimate; the free tier was used, so nothing was billed)

## Dropped findings (post-processing, decision 0007)

| Reason | Count |
| --- | --- |
| schema | 0 |
| not_in_diff | 0 |
| evidence | 7 |
| duplicate | 15 |

## Scoring decisions (decision 0010)

- Items scored: 20; items needing a re-run: 0
- Recorded runs: 49, of which `rerun_required` (not scored, re-run): 22

| Decision | Cause | Items |
| --- | --- | --- |
| scored | complete | 11 |
| scored | partial: bug_reviewer partial | 1 |
| scored | partial: bug_reviewer partial, test_reviewer partial | 1 |
| scored | partial: test_reviewer partial | 7 |

## Reuse (decision 0012, D6)

Spawning: on. An item is reused from the saved `orchestrator` results when none of the specialists it called would spawn sub-agents; otherwise a full review ran.

- Reused from `orchestrator` (7): item_001, item_002, item_010, item_011, item_012, item_019, item_020
- Run with spawning on (13): item_003, item_004, item_005, item_006, item_007, item_008, item_009, item_013, item_014, item_015, item_016, item_017, item_018
