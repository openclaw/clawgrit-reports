# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `e0b8aee7c1ac58baea0bc88a43dc8fc41bb14191` · harness: `e0b8aee7c1ac58baea0bc88a43dc8fc41bb14191`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 13629.5 | 13792.5 | 13792.5 | 1664.2 / 1676.0 | 1416.0 | 307.7 | 2720.2 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 5067.3 | 5095.7 | 5095.7 | 450.4 / 465.2 | 446.7 | 134.6 | 1608.5 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 3334.1 | 3336.8 | 3336.8 | 343.0 / 343.6 | 303.8 | 139.8 | 963.9 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 3481.4 | 3542.4 | 3542.4 | 373.7 / 400.2 | 337.5 | 154.5 | 725.3 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 13299.2 | 13408.4 | 13408.4 | 1672.3 / 1707.6 | 1447.2 | 303.7 | 2743.9 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1215.6 | 1424.5 | 1424.5 | 1872.5 / 1880.8 | 1464.6 | 341.6 | 407.2 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 9181.1 | 9315.9 | 9315.9 | 1056.3 / 1072.1 | 857.7 | 243.8 | 1718.4 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 9128.1 | 9149.0 | 9149.0 | 1074.3 / 1079.7 | 857.7 | 239.5 | 1706.9 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 5512.6 | 5556.9 | 5556.9 | 651.2 / 652.9 | 532.0 | 223.3 | 1090.6 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1745051648 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 910.163967 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1472249856 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 1054.867455 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 659.030015 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 899.678207 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1629274112 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 991.952895 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1356328960 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 1908371456 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1519378432 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1731846144 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 856.162303 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1460019200 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 1180.696575 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 704.118783 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 906.493951 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1753497600 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 990.380031 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1480712192 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1972150272 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1535762432 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1757462528 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 851.443711 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1484750848 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 1209.008127 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 743.964671 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 892.862463 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1790586880 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 980.942847 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1517461504 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1963446272 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1532112896 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18447679193](https://github.com/openclaw/openclaw/actions/runs/53252828194/artifacts/18447679193).
