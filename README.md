# ThinkNAI — Benchmarks

<img src="assets/logo.png" width="100" alt="ThinkNAI emblem">

Selected aggregate results from internal research experiments. The results are preliminary, task-specific and not independently reproduced. No general-intelligence or efficiency-superiority claim is made.

## NAI Cortex v9.2 — synthetic fact learning

| Taught facts | Correct after reload | Corrected values | Answers recovered after learned-state ablation |
| ---: | ---: | ---: | ---: |
| 300 | 300/300 | 100/100 | 0/300 |
| 1,200 | 1,200/1,200 | 400/400 | 0/1,200 |

Each row is a separate archived run, not an independent replication. Evaluation uses invented facts and supported question forms. Ablation measures dependence on the learned state; it is not a test of broad reasoning.

- [Methodology and limitations](METHODOLOGY.md)
- [Results CSV](results/fact-recall-v9.2.csv) · [JSON](results/fact-recall-v9.2.json)
- [Future evaluation plan](EVALUATION_PLAN.md)

The underlying architecture, checkpoints, detailed traces and internal experiments are not distributed. The supplied aggregate files are not sufficient to reproduce the underlying experiment.
