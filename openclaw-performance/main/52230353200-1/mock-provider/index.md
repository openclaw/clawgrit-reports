# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `985ae28da6290304e93aea19ba7c237532967b7c` · harness: `985ae28da6290304e93aea19ba7c237532967b7c`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 9895.0 | 10039.5 | 10039.5 | 1663.9 / 1680.8 | 1421.2 | 267.4 | 1479.0 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 3301.3 | 3363.9 | 3363.9 | 439.7 / 462.0 | 439.7 | 136.0 | 743.8 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 2399.7 | 2426.4 | 2426.4 | 330.3 / 341.1 | 304.0 | 135.5 | 494.4 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 2585.2 | 2587.7 | 2587.7 | 372.7 / 377.9 | 343.9 | 140.0 | 472.5 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 9415.6 | 9906.9 | 9906.9 | 1542.2 / 1699.7 | 1439.6 | 338.9 | 1471.6 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1313.2 | 1326.6 | 1326.6 | 1916.7 / 1998.0 | 1497.1 | 289.4 | 328.7 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 6617.4 | 6632.9 | 6632.9 | 995.2 / 1047.9 | 850.2 | 217.9 | 859.6 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 6657.5 | 6694.3 | 6694.3 | 985.8 / 990.5 | 842.9 | 255.7 | 982.7 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 4034.8 | 4035.4 | 4035.4 | 653.8 / 656.0 | 536.0 | 211.7 | 601.4 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1744687104 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 655.359999 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1449410560 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 740.294655 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 660.602879 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1617141760 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 731.906047 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1344970752 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 1989828608 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1566785536 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1682051072 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 647.495679 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1409384448 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 695.205887 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 676.331519 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1613189120 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 722.468863 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1341091840 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 2009776128 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1569873920 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1762471936 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 638.582783 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1490268160 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 773.849087 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 694.157311 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1782276096 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 743.964671 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1509527552 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 2095095808 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1525805056 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18023538809](https://github.com/openclaw/openclaw/actions/runs/52230353200/artifacts/18023538809).
