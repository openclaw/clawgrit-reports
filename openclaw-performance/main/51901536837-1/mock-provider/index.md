# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `64df1d10ee0473e8c816c57a07c6049feb2d5196` · harness: `64df1d10ee0473e8c816c57a07c6049feb2d5196`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 12200.5 | 12241.4 | 12241.4 | 1597.4 / 1601.1 | 1341.0 | 251.7 | 3074.3 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 4377.6 | 4405.6 | 4405.6 | 437.4 / 446.7 | 446.7 | 123.5 | 1757.5 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 2855.4 | 2885.2 | 2885.2 | 374.0 / 384.5 | 301.8 | 131.8 | 875.3 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 3043.5 | 3251.8 | 3251.8 | 397.5 / 402.0 | 334.8 | 140.0 | 834.7 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 11701.8 | 12107.0 | 12107.0 | 1641.8 / 1664.3 | 1420.6 | 324.3 | 3052.8 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1331.9 | 1397.0 | 1397.0 | 1892.3 / 1922.9 | 1435.3 | 377.6 | 564.6 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 8171.4 | 8329.2 | 8329.2 | 985.8 / 1060.6 | 847.1 | 219.8 | 2124.1 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 8392.8 | 8541.8 | 8541.8 | 985.0 / 1062.8 | 848.3 | 246.2 | 2042.0 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 5047.7 | 5165.7 | 5165.7 | 653.1 / 654.6 | 524.1 | 231.8 | 1321.8 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1678872576 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 862.453759 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1406160896 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 958.922751 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 562.561023 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 819.462143 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1721602048 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 901.775359 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1465565184 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/cpuPercentMax 377.5870180781904 exceeds 360
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 2016342016 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1505001472 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1675038720 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 789.053439 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1402769408 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 993.001471 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 532.414463 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 935.854079 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1623891968 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 892.862463 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1351581696 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1984253952 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1484656640 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1673478144 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 795.344895 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1401016320 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 959.971327 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 534.773759 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 858.259455 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1745100800 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 883.425279 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1489633280 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1967599616 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1465884672 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17894607163](https://github.com/openclaw/openclaw/actions/runs/51901536837/artifacts/17894607163).
