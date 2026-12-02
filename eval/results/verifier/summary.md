# Results: `verifier`

- Date: 2026-12-02 (UTC)
- Model: `gemini-3.1-flash-lite` (evaluation mode, D4)
- Prompt version: `4fb90e13fd02` (`src/reviewer/prompts/verifier.md`, SHA-256, first 12 hex)
- Limits: `max_model_calls` 6, `max_tool_calls` 8 (`config/review.yaml` `limits.verifier_per_finding`, per finding)
- Items: 20 (6 clean); line tolerance 3

## Recall and precision

| Mode | Bucket | Items | Recall | Precision | tp | fp | fn | Discarded |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| strict | all | 20 | 0.43 | 0.52 | 12 | 11 | 16 | 0 |
| strict | small | 6 | 0.80 | 1.00 | 4 | 0 | 1 | 0 |
| strict | medium | 4 | 0.33 | 0.67 | 2 | 1 | 4 | 0 |
| strict | large | 10 | 0.35 | 0.38 | 6 | 10 | 11 | 0 |
| location_only | all | 20 | 0.50 | 0.61 | 14 | 9 | 14 | 0 |
| location_only | small | 6 | 0.80 | 1.00 | 4 | 0 | 1 | 0 |
| location_only | medium | 4 | 0.33 | 0.67 | 2 | 1 | 4 | 0 |
| location_only | large | 10 | 0.47 | 0.50 | 8 | 8 | 9 | 0 |

- False alarms per clean PR: strict 0.00, location-only 0.00
- Adjusted precision (D9b): not computed; no manual labels yet.

## Per item

| Item | Bucket | Status | Findings | tp | fp | fn | Loc tp | Discarded | Dropped | Model calls | Tool calls | Tokens in / out | Net s | Wait s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| item_001 | small | complete | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 5 | 4 | 12591 / 275 | 171.9 | 0.0 |
| item_002 | small | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_003 | medium | partial | 2 | 1 | 1 | 1 | 1 | 0 | 0 | 12 | 12 | 23846 / 335 | 22.4 | 0.0 |
| item_004 | large | partial | 4 | 2 | 2 | 1 | 2 | 0 | verifier_rejected 1 | 29 | 28 | 90108 / 877 | 150.5 | 191.8 |
| item_005 | large | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_006 | large | complete | 2 | 2 | 0 | 0 | 2 | 0 | 0 | 8 | 6 | 21218 / 391 | 11.7 | 0.0 |
| item_007 | large | partial | 4 | 0 | 4 | 3 | 1 | 0 | 0 | 24 | 24 | 73171 / 763 | 477.4 | 106.3 |
| item_008 | large | partial | 1 | 0 | 1 | 2 | 1 | 0 | 0 | 6 | 6 | 13543 / 164 | 6.6 | 0.0 |
| item_009 | large | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_010 | medium | complete | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_011 | small | partial | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 6 | 6 | 12855 / 176 | 13.1 | 37.3 |
| item_012 | small | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_013 | large | partial | 2 | 1 | 1 | 1 | 1 | 0 | 0 | 12 | 12 | 31853 / 324 | 6.2 | 54.2 |
| item_014 | large | partial | 3 | 1 | 2 | 2 | 1 | 0 | 0 | 15 | 14 | 40159 / 501 | 4.0 | 117.6 |
| item_015 | large | complete | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_016 | large | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_017 | medium | complete | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 5 | 4 | 10537 / 240 | 22.1 | 0.0 |
| item_018 | medium | complete | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 | 0.0 | 0.0 |
| item_019 | small | complete | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 3 | 2 | 5700 / 143 | 16.5 | 15.0 |
| item_020 | small | complete | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 3 | 2 | 6002 / 188 | 11.1 | 0.0 |

## Cost and time (the judge step alone)

- Median review time with rate-limit waiting removed (D7): 6.4 s; median wait beside it: 0.0 s; for the orchestrator the removed wait is the wall-clock union of all waits (wait_s_wall, decision 0009), median 0.0 s
- Mean tokens per review: 17079 input, 219 output
- Estimated cost per review: $0.00460 at $0.25 / $1.50 per million input / output tokens (D5 estimate; the free tier was used, so nothing was billed)

## Dropped findings (by the verifier, decision 0013)

| Reason | Count |
| --- | --- |
| verifier_rejected | 1 |

## Scoring decisions (decision 0010)

- Items scored: 20; items needing a re-run: 0
- Recorded runs: 20, of which `rerun_required` (not scored, re-run): 0

| Decision | Cause | Items |
| --- | --- | --- |
| scored | complete | 13 |
| scored | partial: verifier limit_reached | 2 |
| scored | partial: verifier limit_reached, verifier limit_reached | 3 |
| scored | partial: verifier limit_reached, verifier limit_reached, verifier limit_reached, verifier limit_reached | 2 |

## Verdicts (`verifier`, decision 0013)

Only `rejected` findings are dropped; `confirmed` and `uncertain` are kept, and a check that hit a limit or failed (not for infrastructure reasons) counts as `uncertain`.

| Verdict | Findings |
| --- | --- |
| confirmed | 7 |
| uncertain | 16 |
| rejected | 1 |

## Cumulative cost: the saved `subagents` review plus this step

- Mean tokens per review: 511680 input, 3522 output
- Mean model calls per review: 77.3; mean tool calls: 68.2
- Estimated cost per review: $0.13320 (D5 estimate, free tier, nothing billed)
- Median review time with rate-limit waiting removed (D7): 442.3 s; median wall-clock wait beside it: 367.4 s
- The review and the judge step run one after the other, so each figure is the sum of the two.
