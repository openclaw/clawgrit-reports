# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `7f5bba4ba4906492998f3e04a11414ba80768631` · harness: `7f5bba4ba4906492998f3e04a11414ba80768631`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 14699.0 | 14932.7 | 14932.7 | 1690.4 / 1713.4 | 1458.5 | 326.1 | 3219.6 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 4928.3 | 5086.7 | 5086.7 | 449.8 / 451.9 | 438.2 | 143.6 | 1708.9 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 3787.4 | 3790.3 | 3790.3 | 357.6 / 375.1 | 297.7 | 147.9 | 1080.6 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 3823.4 | 3864.1 | 3864.1 | 405.3 / 406.4 | 346.5 | 159.9 | 935.7 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 14533.9 | 14778.1 | 14778.1 | 1696.4 / 1701.3 | 1446.7 | 331.7 | 3342.0 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1239.0 | 1242.0 | 1242.0 | 1803.9 / 1830.2 | 1449.4 | 279.3 | 421.3 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 9504.9 | 9514.5 | 9514.5 | 1015.4 / 1041.6 | 837.8 | 243.6 | 1890.8 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 9489.3 | 9547.2 | 9547.2 | 1013.4 / 1030.5 | 835.3 | 219.9 | 1937.2 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 5610.7 | 5632.2 | 5632.2 | 638.2 / 657.1 | 518.5 | 233.8 | 1205.4 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1772478464 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 927.989759 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1504985088 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 933.232639 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 654.311423 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 983.039999 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1778786304 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 1061.683199 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1510825984 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 1882853376 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1507893248 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1796669440 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 909.639679 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1529339904 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 972.029951 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 585.105407 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 1025.507327 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1783939072 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 1042.808831 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1516945408 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1919115264 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1519775744 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1766129664 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 882.900991 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1498603520 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 1074.790399 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 707.788799 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 961.544191 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1723981824 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 1010.827263 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1456324608 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1891577856 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1477767168 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17410174652](https://github.com/openclaw/openclaw/actions/runs/50733990642/artifacts/17410174652).
