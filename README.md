# ThinkNAI — Benchmarks

<img src="assets/logo.png" width="100" alt="ThinkNAI emblem">

Selected internal research results from NAI Cortex. These experiments are preliminary, task-specific and not independently reproduced. They do not establish general intelligence or superiority over conventional algorithms.

## Latest release — Cortex v12 (14 December 2026)

**743 software tests passed.** Structured learning experiments test retention, correction and resistance to misleading lessons. Fresh guarded batch: 192/192 before, during and after interference. Fresh sequential stream: 190/192 initially, 180/192 during wrong lessons and 192/192 after corrections. Residual interference remains.

- [v12 evaluation and limitations](V12.md) · [JSON data](results/v12-release.json)
- [v11 semantics and v10 final release](V11.md)

## Archived release — NAI v10 Preview 7 (December 13, 2026)

**652 Linux CPU software tests passed.** Six previous v10 benchmarks reproduced 1,952 decision records, excluding timing fields.

| Experiment | Comparison | Result |
| --- | --- | --- |
| P7 one verified mistake, source stays reliable | Default vs experimental orient | 76/96 vs 70/96 |
| P7 one verified mistake, source becomes unreliable | Default vs experimental orient | 30/96 vs 46/96 |
| P6 reliability reversal, only selected report verified | P5 vs P6 | 157/384 vs 263/384 |
| P5 stable speakers | Neural vs disconnected | 59/64 vs 42/64 |
| P4 corrected relationships | Live vs fixed target | 80/80 vs 16/80 |
| P3 priority-aware attention | Connected vs disconnected | 128/128 vs 112/128 |

Preview 7's experimental policy trades stable-source accuracy for better changed-source accuracy. Default choices matched Preview 6; surprise alone did not change its decisions. Simple comparators match several earlier tasks. See the full [Preview 7 report](PREVIEW7.md) and [machine-readable aggregates](results/v10-preview7.json).

## Archived release — NAI v10 Preview 2 (December 12, 2026)

The supplied evaluation archive records a connected-memory intervention using 24 generated scenes, four seeds and nine paired probes per scene. Both arms received identical profiles, prompts and public evidence. The frozen pilot has 421,887 parameters.

| Outcome | Connected | Disconnected |
| --- | ---: | ---: |
| Conflicting source | 24/24 | 24/24 |
| Corrected link | 24/24 | 0/24 |
| Corrected link after restart | 24/24 | 0/24 |
| Corrected location after restart | 24/24 | 0/24 |
| Hidden after restart | 24/24 | 24/24 |
| Isolated hypothesis | 24/24 | 0/24 |
| Learned phrase after restart | 24/24 | 0/24 |
| Linked sighting | 24/24 | 0/24 |
| Missing link | 24/24 | 0/24 |
| **Total** | **216/216 (100%)** | **48/216 (22.22%)** |

Expected provenance: 216/216. Median CPU query latency including profile read: 13.54 ms connected versus 7.19 ms disconnected (one Torch thread). Missing baseline answers cost less to produce. The packaged Linux CPU suite passed **602 tests** in 92.51 s. Earlier 96 attention rows and 300 fact rows matched Preview 1.

### Preview 1 controls and regressions

| Measure | Recorded outcome |
| --- | --- |
| Correct object selected | 96/96 full router, 30/96 signal removed, 24/96 first-candidate bypass |
| Direct uncertainty ranking / deterministic rule | Both 96/96 |
| In-memory focus latency | 2.08 ms median; direct ranking 0.18 ms median |
| Phrase transfer after two confirmations | 24/24 learned; 0/24 untaught; 24/24 reversed queries abstained |
| Persistence workload | 131 committed revisions in 1.67 s; 130 ticks |
| Peak process RSS (including PyTorch) | 255.6 MiB |
| Fact regression | 300/300, including 100/100 revisions; 300/300 abstained after zeroing learned weights |
| Location-language regression | 120/120 belief predictions; 96/120 exact outputs; 0/120 with belief evidence removed |
| Preview 1 software checks | 598 passed |

The 216 probes are paired interventions within 24 episodes, not independent training runs. The task uses familiar templates, random bindings and a constrained grammar. Arbitration and abstention are engineered. This tests software integration and limited compositional transfer, not open-ended intelligence.

[Preview 2 aggregate data](results/v10-preview2.json) · [Historical comparisons](HISTORICAL.md)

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
- Linux CPU test counts reported across updates: 565, 569, 598 in Preview 1, 602 in Preview 2, and 652 in Preview 7. These are software checks, not reasoning scores.

## Data and limitations

- [Adaptive-learning and earlier experiment aggregates](results/adaptive-learning.json)
- [Archived fact recall CSV](results/fact-recall-v9.2.csv) · [JSON](results/fact-recall-v9.2.json)
- [Methodology and limitations](METHODOLOGY.md) · [Evaluation plan](EVALUATION_PLAN.md)

The latest aggregates are supplied by the project owner. No new experiments were run for this publication; full traces, implementation and checkpoints are not distributed.
