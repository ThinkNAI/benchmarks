# Methodology and limitations

## Recorded fact-recall experiment

The archived v9.2 experiments taught generated entity/property associations with invented values, revised a subset, evaluated recall after reload in a fresh inference profile and measured recovery after zeroing learned state. The larger run tested 1,200 associations with 400 revisions; the smaller run tested 300 with 100 revisions.

The recorded evaluation excluded the original teaching ledger from the answer path. The supported language forms and dedicated recall task constrain the scope of the results. This does not demonstrate generalized concept learning, language comprehension, independent thinking or subjective experience.

## Provenance

Aggregates were transcribed from the project-supplied v9.2 archive, specifically its recorded synthetic fact-recall benchmark and stress-test reports. No new execution was performed to produce these public summaries. Full source, raw records and checkpoints are withheld. Results are not independently reproduced or peer reviewed.

## Reporting rules

Use explicit denominators, describe test scope and report baselines and uncertainty when available. Compare efficiency only with compatible hardware and evaluation conditions. Avoid presenting internal results as independently verified performance or as proof of general intelligence.

## Adaptive inspection and online learning

The project-supplied aggregate summary reports a simulated location task with 256 hidden-location trials and 512 trials in which direct answers were appropriate. The inspection-withheld condition achieved 64/256, reported as chance. This supports dependence on the inspection evidence within that simulator.

A separate comparison used 11,520 simulated decisions per model. The reported online learner and frozen v9 were compared on location accuracy and inspection frequency. An independent conversational test used learning from coin claims followed by profile reload and decisions about other objects. This is cross-object transfer in a narrow task, not general continual-learning evidence.

The uncertainty ablation compared full Cortex, Cortex without its uncertainty signal, and a simple rule tracking sightings and hidden moves. The rule baseline matched full Cortex. The reports do not specify multi-seed variance, confidence calibration, exact evaluation splits for these newer trials, or independent replication. Rounded percentages are preserved as supplied; exact numerators are not inferred.

## Historical experiments and engineering checks

The supplied Cortex v5.3 pipeline audit and comparison outputs report one matched CPU seed for the history-training comparison, with held-out synthetic location swaps and retrieval disabled. The supplied v6 report uses 347,728 stored parameters per variant, 900 updates, identical batches and 165,064 scored assistant tokens; validation and test use 120 deterministic held-out windows each. One seed and differing active compute limit the architectural comparison.

The weight migration check used a generated fixture matching the 100M kit dimensions, not the original trained checkpoint. Linux CPU software-test counts verify reported implementation checks, not cognitive performance. The public summaries contain no private checkpoint data or full experimental traces.
