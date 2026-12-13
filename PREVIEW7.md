# Cortex v10 Preview 7 — evaluation, December 13, 2026

Source: supplied NAI-All-Benchmarks-v10-Preview7.zip, collection/v10-preview7/BENCHMARKS-7a250a73c0c8.md. Recorded internal results, not independently reproduced here.

## Should one verified mistake redirect attention?

Two objects are hidden; two speakers report locations. The pilot has one inspection. Both answers must be correct. Before scoring, it commits to a guess for the unchecked location. Speaker reliability either stays high (0.9) or falls (0.1); the other speaker stays at 0.65.

| Policy after verified mistake | Choices changed vs default | Stable source | Changed source | Median inspection |
| --- | ---: | ---: | ---: | ---: |
| Default legacy | — | 76/96 | 30/96 | 2.330 ms |
| Preview 6 appraisal input | 0/96 | 76/96 | 30/96 | 2.365 ms |
| Selection bias disconnected | 33/96 | 81/96 | 14/96 | 2.296 ms |
| Experimental orient policy | 29/96 | 70/96 | 46/96 | 2.294 ms |

A confirmed mistake increased mean surprise from 0 to 0.891, but the default decisions were identical to Preview 6 in all 384 cases. The experimental orient policy changed 29 decisions (all at equal familiarity), none in the accurate, unchecked or imagined controls. It gained 16 correct outcomes if reliability dropped and lost six if reliability stayed high. This is a trade-off, not a blanket improvement. The imagined branch left original state untouched.

Eight seeds, two item draws, two speaker assignments and three familiarity settings produce 96 paired cases; four conditions and four modes produce 1,536 decisions and 3,072 paired outcomes. Shared draws and histories mean these are not independent samples. Timing covers selection and source read only; Linux, one PyTorch CPU thread, peak RSS 253.6 MiB. No GPU, Windows or energy measurements.

## Preview 6 — adapting when reliability reverses

| Feedback condition | Preview 5 | Preview 6 |
| --- | ---: | ---: |
| Four prior seeds, supplied feedback | 149/264 | 203/264 |
| Eight additional seeds, supplied feedback | 313/528 | 400/528 |
| Eight additional seeds, selective feedback | 157/384 | 263/384 |

In the selective condition only inspected reports supplied feedback. The adaptive arm selected the less reliable speaker 292/384 times vs 152/384, and both-object success improved in seven seeds and tied in one. No isolated-error sequence triggered adjustment (0/64). On stationary streams it activated in 272/40,960 forecasts (0.66%); Brier error worsened slightly, 0.16965 to 0.17078. The first run's grading bug was corrected; the source reports only corrected scores.

## Preview 3–5 — earlier controls

| Experiment | Full system | Intervention | Simple comparator |
| --- | ---: | ---: | ---: |
| P3 explicit priorities, correct decisions | 128/128 | 112/128 (goal signal disconnected) | 128/128 rule |
| P4 corrected relationships | 80/80 | 16/80 (fixed original target) | 80/80 rule |
| P5 stable reports, both locations correct | 59/64 | 42/64 (source signal disconnected) | 59/64 discounted counts |
| P5 silent reversal | 5/64 | 2/64 | 5/64 discounted counts |
| P5 reversal + 32 verified reports | 59/64 | 35/64 | 59/64 discounted counts |
| P5 no claims | 14/64 | 14/64 | 14/64 discounted counts |

P7 suite: 652 passed in 94.42 seconds; six prior v10 benchmarks reproduced 1,952 decision records excluding timings. These are software checks and bounded tasks, not evidence of general intelligence. Archive contains 971 distinct artifacts (including code, fixtures and logs), not 971 independent benchmarks.
