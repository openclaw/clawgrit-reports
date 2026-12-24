# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `705e1137e158f61c4f6d71420572fed61faff0ec` · harness: `705e1137e158f61c4f6d71420572fed61faff0ec`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 11867.8 | 12359.6 | 12359.6 | 1610.0 / 1704.7 | 1427.7 | 327.9 | 2871.5 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 4157.0 | 4171.5 | 4171.5 | 457.5 / 460.4 | 447.3 | 131.9 | 1517.8 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 2952.8 | 2984.3 | 2984.3 | 360.4 / 374.2 | 302.3 | 136.0 | 864.7 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 3118.4 | 3172.7 | 3172.7 | 384.2 / 405.4 | 348.8 | 143.9 | 832.4 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 12114.5 | 12333.7 | 12333.7 | 1679.2 / 1726.3 | 1446.6 | 384.9 | 3104.1 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1176.6 | 1284.8 | 1284.8 | 1907.7 / 1923.5 | 1449.8 | 292.0 | 464.9 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 7875.5 | 7893.2 | 7893.2 | 1054.4 / 1063.4 | 843.5 | 257.5 | 1783.7 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 7922.7 | 7942.4 | 7942.4 | 1039.8 / 1054.6 | 841.8 | 251.6 | 1794.3 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 4894.7 | 4933.0 | 4933.0 | 630.8 / 658.2 | 521.3 | 206.0 | 1088.9 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1787510784 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 758.644735 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1497001984 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 963.641343 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 502.792191 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 823.656447 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/cpuPercentMax 384.9117055800586 exceeds 360
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1646936064 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 864.550911 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1355169792 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 2000396288 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1507459072 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1685770240 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 769.654783 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1395990528 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 901.251071 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 553.123839 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 752.353279 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/cpuPercentMax 375.9159752612098 exceeds 360
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1810141184 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 883.949567 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1516818432 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 2016952320 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1520275456 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1688174592 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 764.411903 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1400152064 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 833.093631 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 592.445439 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 827.850751 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1760768000 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 871.366655 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1467154432 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1876955136 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1510498304 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17740109183](https://github.com/openclaw/openclaw/actions/runs/51516070340/artifacts/17740109183).
