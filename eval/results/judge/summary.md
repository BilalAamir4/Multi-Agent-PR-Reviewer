# Results: `judge`

- Date: 2026-12-02 (UTC)
- Model: `gemini-3.1-flash-lite` (evaluation mode, D4)
- Prompt version: `ec54742e1b4c` (`src/reviewer/prompts/orchestrator.md`, SHA-256, first 12 hex)
- Limits: `max_model_calls` 8, `max_tool_calls` 12 (`config/review.yaml` `limits.judge`)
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
| item_001 | small | complete | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 4 | 3 | 11808 / 155 | 9.1 | 0.0 |
| item_002 | small | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_003 | medium | complete | 2 | 1 | 1 | 1 | 1 | 0 | 0 | 2 | 1 | 4982 / 145 | 2.2 | 0.0 |
| item_004 | large | complete | 5 | 2 | 3 | 1 | 2 | 0 | 0 | 2 | 1 | 9192 / 341 | 6.6 | 0.0 |
| item_005 | large | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_006 | large | complete | 2 | 2 | 0 | 0 | 2 | 0 | 0 | 3 | 2 | 9789 / 229 | 4.0 | 0.0 |
| item_007 | large | complete | 4 | 0 | 4 | 3 | 1 | 0 | 0 | 6 | 5 | 30242 / 430 | 12.3 | 33.9 |
| item_008 | large | complete | 1 | 0 | 1 | 2 | 1 | 0 | 0 | 4 | 3 | 12282 / 192 | 8.7 | 0.0 |
| item_009 | large | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_010 | medium | complete | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_011 | small | complete | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 1 | 4943 / 116 | 2.9 | 0.0 |
| item_012 | small | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_013 | large | complete | 2 | 1 | 1 | 1 | 1 | 0 | 0 | 4 | 3 | 11917 / 180 | 7.4 | 31.0 |
| item_014 | large | complete | 3 | 1 | 2 | 2 | 1 | 0 | 0 | 3 | 2 | 11308 / 205 | 7.1 | 47.7 |
| item_015 | large | complete | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_016 | large | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_017 | medium | complete | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 5 | 4 | 13555 / 219 | 187.0 | 0.0 |
| item_018 | medium | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_019 | small | complete | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 2 | 1 | 4859 / 109 | 2.9 | 0.0 |
| item_020 | small | complete | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 1 | 5212 / 113 | 10.3 | 0.0 |

## Cost and time (the judge step alone)

- Median review time with rate-limit waiting removed (D7): 2.9 s; median wait beside it: 0.0 s; for the orchestrator the removed wait is the wall-clock union of all waits (wait_s_wall, decision 0009), median 0.0 s
- Mean tokens per review: 6504 input, 122 output
- Estimated cost per review: $0.00181 at $0.25 / $1.50 per million input / output tokens (D5 estimate; the free tier was used, so nothing was billed)

## Dropped findings (by the orchestrator as judge, decision 0013)

| Reason | Count |
| --- | --- |
| judge_rejected | 0 |

## Scoring decisions (decision 0010)

- Items scored: 20; items needing a re-run: 0
- Recorded runs: 20, of which `rerun_required` (not scored, re-run): 0

| Decision | Cause | Items |
| --- | --- | --- |
| scored | complete | 20 |

## Verdicts (`judge`, decision 0013)

Only `rejected` findings are dropped; `confirmed` and `uncertain` are kept, and a check that hit a limit or failed (not for infrastructure reasons) counts as `uncertain`.

| Verdict | Findings |
| --- | --- |
| confirmed | 24 |
| uncertain | 0 |
| rejected | 0 |

## Cumulative cost: the saved `subagents` review plus this step

- Mean tokens per review: 501105 input, 3425 output
- Mean model calls per review: 72.8; mean tool calls: 63.6
- Estimated cost per review: $0.13041 (D5 estimate, free tier, nothing billed)
- Median review time with rate-limit waiting removed (D7): 245.4 s; median wall-clock wait beside it: 367.4 s
- The review and the judge step run one after the other, so each figure is the sum of the two.
