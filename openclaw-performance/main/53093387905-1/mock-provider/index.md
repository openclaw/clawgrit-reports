# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `956f60bc86bce3cc7dd1e753c5732be2167934b4` · harness: `956f60bc86bce3cc7dd1e753c5732be2167934b4`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 14833.6 | 15055.3 | 15055.3 | 1678.3 / 1714.3 | 1454.1 | 366.4 | 2882.2 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 5386.3 | 5547.0 | 5547.0 | 467.7 / 474.4 | 451.7 | 131.9 | 1656.6 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 3546.3 | 3604.9 | 3604.9 | 352.5 / 383.2 | 303.7 | 139.5 | 919.9 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 3621.0 | 3697.5 | 3697.5 | 380.1 / 396.6 | 337.1 | 147.5 | 735.4 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 14677.8 | 14937.1 | 14937.1 | 1694.5 / 1713.0 | 1449.2 | 356.8 | 2978.3 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1191.7 | 1220.9 | 1220.9 | 1856.2 / 1883.8 | 1454.1 | 321.1 | 386.3 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 9936.7 | 10061.4 | 10061.4 | 1050.8 / 1052.7 | 856.1 | 228.2 | 1720.0 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 10037.9 | 10065.9 | 10065.9 | 992.9 / 1053.2 | 852.5 | 227.2 | 1788.7 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 6075.5 | 6119.2 | 6119.2 | 660.1 / 660.2 | 528.7 | 227.6 | 1082.0 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/cpuPercentMax 366.42353456157866 exceeds 360
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1797525504 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 964.689919 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1524723712 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 1201.668095 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 735.051775 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 1004.011519 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1796169728 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 1087.373311 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1519628288 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 1946411008 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1524740096 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1759776768 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 941.621247 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1487429632 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 1268.776959 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 715.128831 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 958.922751 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1770033152 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 1107.296255 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1496735744 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1975300096 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1516429312 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1749098496 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 949.485567 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1477189632 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 1272.971263 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 715.128831 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 1104.150527 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1776861184 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 1081.081855 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1503371264 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1927782400 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1518731264 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18384265848](https://github.com/openclaw/openclaw/actions/runs/53093387905/artifacts/18384265848).
