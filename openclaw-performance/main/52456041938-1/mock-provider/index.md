# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `c21db19c0c9e695f5d3846760aee3dfd69a9f5b6` · harness: `c21db19c0c9e695f5d3846760aee3dfd69a9f5b6`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 14723.4 | 14877.7 | 14877.7 | 1654.2 / 1672.3 | 1412.7 | 360.0 | 2808.9 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 5044.3 | 5107.5 | 5107.5 | 443.4 / 464.0 | 448.4 | 135.7 | 1580.2 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 3516.0 | 3566.8 | 3566.8 | 347.9 / 358.8 | 302.3 | 135.8 | 953.9 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 3585.4 | 3635.3 | 3635.3 | 386.7 / 397.6 | 339.2 | 139.7 | 779.5 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 14334.8 | 14533.1 | 14533.1 | 1646.6 / 1662.7 | 1403.1 | 351.8 | 2820.0 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1273.5 | 1326.5 | 1326.5 | 1826.7 / 1831.4 | 1432.9 | 271.7 | 405.7 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 9817.3 | 9828.5 | 9828.5 | 1072.2 / 1073.0 | 851.2 | 239.8 | 1854.9 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 9860.1 | 9860.8 | 9860.8 | 1070.5 / 1071.5 | 850.0 | 247.5 | 1885.8 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 5902.3 | 5933.3 | 5933.3 | 668.4 / 669.2 | 523.3 | 247.7 | 1123.0 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1753489408 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 958.398463 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1481310208 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 1263.534079 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 675.282943 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 1009.778687 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1726586880 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 1125.122047 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1453416448 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 1915396096 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1487527936 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1709015040 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 972.554239 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1437081600 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 1174.405119 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 727.711743 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 1007.157247 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1660076032 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 1095.761919 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1386852352 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1920385024 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1502490624 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1734561792 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 960.495615 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1462427648 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 1123.024895 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 743.440383 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 1024.458751 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1743495168 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 1095.761919 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1471279104 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1898979328 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1481203712 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18117657847](https://github.com/openclaw/openclaw/actions/runs/52456041938/artifacts/18117657847).
