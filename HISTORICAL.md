# Historical benchmark comparisons

Selected measurements from the December 12, 2026 archive. Comparisons are within each experiment only. Historical runs used different budgets and hardware, and are not a single leaderboard.

## Cortex v9.1: online adaptation

16 seeds, 720 trials per seed per policy (11,520 total); common inspection budget. Accuracy / inspection frequency (%), rounded to two decimals from the recorded means.

| Policy | Matched evidence | On-policy evidence | Outcomes protocol |
| --- | --- | --- | --- |
| Frozen v9 | 80.96 / 75.00 | 80.96 / 75.00 | 80.96 / 75.00 |
| Episodic only | 80.96 / 75.00 | 80.96 / 75.00 | 80.96 / 75.00 |
| Cumulative | 94.96 / 71.35 | 93.79 / 71.41 | 94.91 / 71.35 |
| Discounted | 94.05 / 70.62 | 93.40 / 72.33 | 94.01 / 70.58 |
| Neural, no replay | 96.97 / 62.05 | 94.68 / 62.65 | 96.96 / 62.11 |
| Neural, recent replay | 97.80 / 60.43 | 94.94 / 60.58 | 97.81 / 60.33 |
| Neural, mixed replay | 97.69 / 60.82 | 94.51 / 59.78 | 97.73 / 60.71 |
| Neural, priority replay | 97.55 / 61.79 | 94.89 / 60.95 | 97.58 / 61.55 |
| Oracle | 99.53 / 54.30 | 99.53 / 54.30 | 99.53 / 54.30 |

Matched reveals a sighting after each decision; on-policy only paid sightings; outcomes also permits conclusive rewards for guesses matching the hint. The previous public 97.7% / 60.7% corresponds to neural mixed in outcomes, not on-policy.

## Earlier Cortex experiments

- v9: 768/768 simulator goals; always-inspect reward 0.800 versus learned 0.933 and matched handwritten policy 0.933. Fixed sensory prior matched learned prior on 2,048 short and 2,048 long trials.
- v8: held-out paired location swaps, 320 CPU updates each: v7 0/80, generic copy 1/80, v8 31/80; v8 marker removed 0/80. Single prompts 99/160.
- v5: isolated versus history training 0/16 versus 16/16 paired swaps; one seed.
- v6: matched 347,728-parameter test loss: v5 3.9171, contextual only 3.9246, shared only 3.9103, combined 3.9120. No demonstrated general fluency improvement.

## Legacy simulation (not the Cortex language backbone)

Historical v0.3 vs actual v0.2 benchmark workload: 30.40 vs 18.31 steps/s; compatibility arm 30.61 steps/s. These are legacy simulation throughput numbers, not current model inference or Transformer comparisons.

Source artifacts: benchmark-100e9c135cd2.json; CORTEX_V8-75a19f4b8837.md; CORTEX_V9-bf991ba73d27.md; CORTEX_PIPELINE_AUDIT-15cd9a82a0b8.md; CORTEX_V6_RESULTS-cdbbe88f5576.md; benchmarks-003a940b9130.md.
