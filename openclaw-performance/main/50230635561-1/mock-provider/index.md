# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `43999e7ac28e7768fc2829b28b3a17497313ed69` · harness: `43999e7ac28e7768fc2829b28b3a17497313ed69`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 13267.7 | 13524.3 | 13524.3 | 1822.3 / 1826.6 | 1512.0 | 419.0 | 3151.1 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 5466.9 | 5523.0 | 5523.0 | 444.2 / 446.9 | 429.6 | 154.3 | 1475.3 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 4647.4 | 4785.8 | 4785.8 | 375.9 / 376.3 | 303.2 | 140.0 | 917.2 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 5299.5 | 5323.9 | 5323.9 | 402.8 / 404.4 | 332.5 | 140.0 | 1094.5 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 13416.5 | 13433.0 | 13433.0 | 1776.2 / 1780.7 | 1445.0 | 347.6 | 3266.7 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1140.6 | 1149.1 | 1149.1 | 2134.2 / 2143.9 | 1452.0 | 153.5 | 376.2 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 9367.3 | 9390.1 | 9390.1 | 1024.9 / 1031.4 | 832.1 | 271.0 | 1960.1 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 9434.2 | 9583.3 | 9583.3 | 1023.7 / 1036.7 | 833.3 | 251.6 | 2066.7 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 7013.7 | 7122.5 | 7122.5 | 826.3 / 857.3 | 591.6 | 223.5 | 1513.0 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/cpuPercentMax 418.9849937691474 exceeds 360
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1910861824 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 829.947903 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1585487872 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 1077.936127 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 542.638079 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 833.617919 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1797136384 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 960.495615 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1497157632 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 2106785792 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1508925440 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1915346944 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 841.482239 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1576951808 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 1083.179007 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 545.783807 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 817.364991 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1862463488 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 962.068479 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1515155456 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 2237911040 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1522397184 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/cpuPercentMax 401.02471423199296 exceeds 360
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1872441344 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 830.472191 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1583398912 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 1160.773631 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 540.016639 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 815.267839 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1867227136 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 978.321407 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1511747584 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 2248089600 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1522552832 exceeds 1234173952

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17199010219](https://github.com/openclaw/openclaw/actions/runs/50230635561/artifacts/17199010219).
