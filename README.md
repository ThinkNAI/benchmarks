# ThinkNAI — Benchmarks

<img src="assets/logo.png" width="100" alt="ThinkNAI emblem">

Selected internal research results from NAI Cortex. These experiments are preliminary, task-specific and not independently reproduced. They do not establish general intelligence or superiority over conventional algorithms.

## Adaptive inspection and online learning

| Experiment | Recorded result |
| --- | --- |
| Choosing when to inspect | 768/768 correct; inspected all 256 hidden-location cases and answered directly in all 512 other cases |
| Hidden location, inspection evidence withheld | 64/256 (25%; chance) |
| Short English location conversations | 72/72, versus 8/72 in the v8 pilot |
| Unfamiliar place names | Internal location tracking 120/120; exact written answer 96/120 |
| Transfer after profile reload | 32/32 appropriate decisions about other objects after learning from coin claims |

### Online learner versus frozen v9

11,520 simulated decisions per model.

| Metric | Online learner | Frozen v9 |
| --- | ---: | ---: |
| Correct location | 97.7% | 81.0% |
| Inspection frequency | 60.7% | 75.0% |

Accuracy increased by 16.7 percentage points while inspection frequency decreased by 14.3 points. Inspection frequency is not a measurement of compute cost.

### Uncertainty-signal ablation

| Condition | Correct object selected |
| --- | ---: |
| Full Cortex | 96/96 |
| Uncertainty signal removed | 30/96 |
| Simple rule tracking sightings and hidden moves | 96/96 |

The ablation supports a functional role for the uncertainty signal on this task; the rule baseline matches full Cortex.

## Synthetic fact recall — Cortex v9.2

| Taught facts | Correct after reload | Corrections | Recovered after learned-state ablation |
| ---: | ---: | ---: | ---: |
| 300 | 300/300 | 100/100 | 0/300 |
| 1,200 | 1,200/1,200 | 400/400 | 0/1,200 |

Separate archived runs, not independent replications. The latest reported fact-recall result also records 300/300 including 100 corrections.

## Earlier experiments

A matched Cortex v5 experiment scored 0/16 paired location swaps with isolated question-answer training and 16/16 with up to three preceding exchanges. One seed, synthetic tasks, retrieval disabled.

| Cortex core (347,728 parameters each) | Validation loss | Test loss |
| --- | ---: | ---: |
| v5 | 3.9427 | 3.9171 |
| Contextual addresses only | 3.9445 | 3.9246 |
| Shared path only | 3.9158 | 3.9103 |
| v6 combined | 3.9224 | 3.9120 |

One CPU seed, 900 optimizer updates, identical batches. Shared-path-only had the lowest loss; all variants produced garbled prose and failed the reported two-sided fox-and-bell location swap. Equal stored parameter count does not mean equal compute.

## Engineering verification

- All 241 original weight entries survived migration exactly in a locally generated checkpoint matching the kit's 100M dimensions; the actual trained checkpoint was not verified.
- Linux CPU test counts reported across updates: 565, 569 and most recently 598 passed. These are software checks, not reasoning scores.

## Data and limitations

- [Adaptive-learning and earlier experiment aggregates](results/adaptive-learning.json)
- [Archived fact recall CSV](results/fact-recall-v9.2.csv) · [JSON](results/fact-recall-v9.2.json)
- [Methodology and limitations](METHODOLOGY.md) · [Evaluation plan](EVALUATION_PLAN.md)

The latest aggregates are supplied by the project owner. No new experiments were run for this publication; full traces, implementation and checkpoints are not distributed.
