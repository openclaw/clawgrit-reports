# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `05a9cf4f2fd3f613692eb3cf1ef717946f6f0e23` · harness: `05a9cf4f2fd3f613692eb3cf1ef717946f6f0e23`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 8779.2 | 8841.0 | 8841.0 | 1618.4 / 1654.8 | 1360.3 | 287.9 | 2111.4 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 3231.3 | 3267.7 | 3267.7 | 451.5 / 462.9 | 455.8 | 135.9 | 1045.2 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 2204.8 | 2211.4 | 2211.4 | 311.2 / 316.0 | 311.2 | 135.9 | 683.7 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 2177.3 | 2235.2 | 2235.2 | 410.8 / 412.2 | 330.5 | 139.8 | 520.7 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 8547.5 | 8607.6 | 8607.6 | 1882.6 / 1895.8 | 1652.1 | 335.4 | 1911.4 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1280.9 | 1386.8 | 1386.8 | 1888.4 / 1979.4 | 1520.1 | 311.3 | 567.3 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 5849.4 | 5887.8 | 5887.8 | 1063.0 / 1065.3 | 852.5 | 267.7 | 1353.0 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 5781.9 | 5806.3 | 5806.3 | 1069.0 / 1073.9 | 854.6 | 275.4 | 1297.7 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 3561.6 | 3588.7 | 3588.7 | 640.8 / 653.9 | 515.8 | 192.0 | 815.3 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1682878464 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 557.842431 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1409904640 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 629.145599 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 532.152319 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1974063104 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 606.076927 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1717817344 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 2075521024 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1593933824 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1735172096 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 542.638079 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1426395136 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 609.746943 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 536.870911 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1987887104 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 618.659839 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1732382720 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1949605888 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1508253696 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1697001472 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 548.929535 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1424846848 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 613.416959 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 530.055167 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1918164992 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 606.601215 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1661382656 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1980145664 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1536004096 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18306443510](https://github.com/openclaw/openclaw/actions/runs/52907218227/artifacts/18306443510).
