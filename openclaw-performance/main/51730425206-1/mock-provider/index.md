# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `2578d6dcb41598566186339ebacddea13245c78e` · harness: `2578d6dcb41598566186339ebacddea13245c78e`

Profile: diagnostic · lane: mock-provider · repeats: 3

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| gateway-performance:many-bundled-plugins | 2 | gateway-process | pass | confirmed |
| gateway-performance:many-bundled-plugins | 3 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 2 | local-cli | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 3 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 13336.8 | 13499.5 | 13499.5 | 1629.8 / 1630.4 | 1370.8 | 266.9 | 2646.0 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 4816.7 | 4848.7 | 4848.7 | 439.8 / 454.1 | 439.8 | 135.4 | 1497.9 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 3134.0 | 3289.6 | 3289.6 | 346.0 / 382.5 | 303.8 | 137.3 | 862.7 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 3324.5 | 3333.6 | 3333.6 | 387.6 / 410.9 | 343.3 | 147.9 | 730.2 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 13089.5 | 13286.0 | 13286.0 | 1700.5 / 1710.3 | 1450.3 | 343.3 | 2719.6 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1191.4 | 1217.4 | 1217.4 | 1862.0 / 1880.3 | 1467.7 | 199.9 | 402.2 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 8988.0 | 8990.6 | 8990.6 | 1031.9 / 1037.5 | 840.6 | 271.9 | 1732.3 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 9008.0 | 9032.6 | 9032.6 | 987.5 / 1050.6 | 845.2 | 240.0 | 1726.1 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 5385.9 | 5416.3 | 5416.3 | 644.6 / 652.1 | 520.8 | 236.0 | 1053.1 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1709637632 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 857.735167 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1437351936 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 1124.073471 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 590.348287 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 839.909375 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1763319808 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 978.321407 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1490350080 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 1924689920 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1499160576 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1674518528 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 846.200831 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1401995264 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 1032.847359 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 614.465535 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 826.802175 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1783132160 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 957.349887 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1510731776 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1971585024 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1539031040 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1708998656 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 836.239359 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1436475392 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 1092.616191 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 681.050111 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 895.483903 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1793368064 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 989.331455 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1520734208 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1952493568 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1524551680 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17827319667](https://github.com/openclaw/openclaw/actions/runs/51730425206/artifacts/17827319667).
