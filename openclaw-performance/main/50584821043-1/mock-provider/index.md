# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `c367357bbc14fb2fa3a8936026aa60114062de19` · harness: `c367357bbc14fb2fa3a8936026aa60114062de19`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 10119.1 | 10852.1 | 10852.1 | 1765.9 / 1773.9 | 1510.9 | 279.3 | 2862.6 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 3251.9 | 3504.7 | 3504.7 | 456.2 / 456.5 | 438.9 | 143.5 | 1148.1 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 2495.0 | 2713.3 | 2713.3 | 355.0 / 379.2 | 298.5 | 131.8 | 755.3 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 2548.5 | 2652.4 | 2652.4 | 411.6 / 411.7 | 345.9 | 135.9 | 720.7 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 9693.0 | 9876.9 | 9876.9 | 1695.9 / 1696.8 | 1439.2 | 313.4 | 2503.4 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1127.7 | 1173.2 | 1173.2 | 1968.3 / 1975.4 | 1486.5 | 286.0 | 360.8 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 6340.8 | 6347.6 | 6347.6 | 1036.2 / 1041.6 | 839.4 | 246.8 | 1505.8 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 6439.4 | 6549.1 | 6549.1 | 961.3 / 1024.6 | 838.2 | 227.6 | 1515.2 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 3872.4 | 3877.1 | 3877.1 | 641.5 / 652.0 | 521.6 | 223.6 | 951.4 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1821065216 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 558.891007 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1494519808 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 585.105407 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 613.416959 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1778233344 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 604.504063 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1509097472 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 2063888384 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1542414336 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1851699200 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 510.132223 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1525526528 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 646.971391 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 581.959679 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1779273728 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 621.805567 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1501601792 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 2071359488 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1516285952 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1860022272 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 570.425343 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1584328704 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 619.184127 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 646.447103 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1738371072 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 607.649791 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1470271488 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 2035150848 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1558671360 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17350025972](https://github.com/openclaw/openclaw/actions/runs/50584821043/artifacts/17350025972).
