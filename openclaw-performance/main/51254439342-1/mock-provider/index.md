# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `352b66386237161ad9fc27faa8b690b46f8f0a96` · harness: `352b66386237161ad9fc27faa8b690b46f8f0a96`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 10889.3 | 11005.1 | 11005.1 | 1618.8 / 1630.9 | 1343.4 | 295.3 | 2038.9 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 3536.9 | 3610.1 | 3610.1 | 449.7 / 462.7 | 444.6 | 135.8 | 999.1 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 2710.6 | 2802.5 | 2802.5 | 329.1 / 380.1 | 302.2 | 139.9 | 755.5 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 2587.0 | 2593.8 | 2593.8 | 363.5 / 375.3 | 341.2 | 147.9 | 477.0 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 10782.3 | 11127.5 | 11127.5 | 1561.7 / 1572.1 | 1286.9 | 351.2 | 2114.7 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1392.8 | 1491.1 | 1491.1 | 1886.3 / 2007.8 | 1476.4 | 247.2 | 431.5 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 6820.0 | 6831.0 | 6831.0 | 1051.7 / 1060.3 | 840.3 | 275.8 | 1222.2 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 6811.1 | 6854.8 | 6854.8 | 1050.9 / 1067.5 | 838.9 | 216.0 | 1185.0 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 4104.9 | 4123.7 | 4123.7 | 636.3 / 638.7 | 521.4 | 203.9 | 739.9 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1710092288 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 690.487295 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1401024512 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 684.195839 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 575.143935 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 653.787135 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1636659200 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 739.246079 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1344757760 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 1945276416 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1548091392 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1682477056 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 668.991487 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1392799744 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 749.731839 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 627.572735 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 651.165695 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1648418816 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 764.936191 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1349435392 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 2105311232 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1547276288 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1697423360 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 659.554303 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1408688128 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 736.624639 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 557.842431 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 649.592831 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1637523456 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 737.148927 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1344835584 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1977978880 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1545822208 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17630512715](https://github.com/openclaw/openclaw/actions/runs/51254439342/artifacts/17630512715).
