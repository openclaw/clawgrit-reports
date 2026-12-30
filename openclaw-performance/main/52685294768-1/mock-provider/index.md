# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `f82d502e4a5362568bf4cd733671b6931554fd46` · harness: `f82d502e4a5362568bf4cd733671b6931554fd46`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 10245.7 | 10290.0 | 10290.0 | 1648.8 / 1649.9 | 1389.7 | 279.7 | 1842.2 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 3346.4 | 3738.1 | 3738.1 | 453.5 / 468.1 | 453.5 | 131.4 | 959.2 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 2466.0 | 2475.1 | 2475.1 | 302.4 / 308.4 | 308.4 | 135.7 | 558.0 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 2552.0 | 2582.7 | 2582.7 | 384.3 / 385.7 | 345.3 | 144.0 | 474.6 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 10054.8 | 10217.7 | 10217.7 | 1713.7 / 1791.9 | 1548.1 | 318.7 | 1914.6 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1183.0 | 1212.1 | 1212.1 | 1898.7 / 1915.3 | 1500.6 | 274.1 | 349.1 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 6822.2 | 6897.6 | 6897.6 | 1057.0 / 1071.1 | 853.7 | 231.5 | 1166.4 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 6773.6 | 6963.8 | 6963.8 | 992.1 / 1071.8 | 849.9 | 260.0 | 1163.4 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 4103.6 | 4110.4 | 4110.4 | 642.2 / 644.0 | 521.0 | 211.4 | 750.0 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1685725184 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 655.359999 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1399042048 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 801.636351 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 648.544255 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1729363968 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 749.207551 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1456463872 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 2008293376 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1560944640 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1730023424 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 648.019967 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1457221632 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 761.266175 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 620.756991 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1796935680 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 742.916095 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1541083136 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1987399680 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1573498880 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1728876544 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 652.738559 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1427693568 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 742.391807 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 630.718463 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1878970368 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 739.770367 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1623281664 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1990979584 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1549266944 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18214880556](https://github.com/openclaw/openclaw/actions/runs/52685294768/artifacts/18214880556).
