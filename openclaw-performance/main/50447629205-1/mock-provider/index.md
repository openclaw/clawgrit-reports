# QA performance

Status: **fail** · correctness: fail · regression: fail

Target: `fdeee9999c46a13a2956bc9bdad1b21ccce1a9a5` · harness: `fdeee9999c46a13a2956bc9bdad1b21ccce1a9a5`

Profile: diagnostic · lane: mock-provider · repeats: 3

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| gateway-performance:many-bundled-plugins | 2 | gateway-process | fail | confirmed |
| gateway-performance:many-bundled-plugins | 3 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 2 | local-cli | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 3 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (none) | 2 | 17211.7 | 17250.3 | 17250.3 | 1830.2 / 1963.1 | 1503.9 | 431.6 | 3452.3 |
| gateway-performance:many-bundled-plugins / status (none) | 2 | 6166.6 | 6325.5 | 6325.5 | 438.2 / 452.2 | 438.2 | 129.9 | 1491.8 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 2 | 4897.6 | 4920.3 | 4920.3 | 322.0 / 346.1 | 297.4 | 135.9 | 857.3 |
| gateway-performance:many-bundled-plugins / models-list (none) | 2 | 5448.8 | 5573.6 | 5573.6 | 404.3 / 410.6 | 335.7 | 144.0 | 1029.2 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 2 | 16982.7 | 17365.1 | 17365.1 | 1729.3 / 1732.9 | 1425.9 | 391.1 | 4226.7 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 2 | 1151.4 | 1161.9 | 1161.9 | 2003.6 / 2015.6 | 1459.3 | 179.1 | 331.8 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 10768.4 | 10834.6 | 10834.6 | 958.7 / 1018.4 | 833.3 | 247.3 | 3179.8 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 10748.2 | 10900.9 | 10900.9 | 1018.2 / 1030.6 | 834.6 | 267.5 | 3003.3 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 6288.1 | 6292.3 | 6292.3 | 624.6 / 644.9 | 518.6 | 239.9 | 1797.7 |

## Verdict reasons
- failed sample or cleanup gateway-performance:many-bundled-plugins#2
- correctness assertion failed gateway-performance:many-bundled-plugins#2
- missing measurement gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs
- missing phase gateway-performance:many-bundled-plugins#2/status
- missing phase gateway-performance:many-bundled-plugins#2/plugins-list
- missing phase gateway-performance:many-bundled-plugins#2/models-list
- missing phase gateway-performance:many-bundled-plugins#2/warm-start
- missing phase gateway-performance:many-bundled-plugins#2/health-tail
- gateway-performance:many-bundled-plugins#1/cold-start/tree/cpuPercentMax 431.5542868136305 exceeds 360
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 2058412032 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 971.505663 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1570828288 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 1012.400127 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 668.467199 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 1022.885887 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/durationMs 17365.142063000007 exceeds 15000
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1817112576 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 1186.988031 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1495146496 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 2113556480 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1519161344 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/cpuPercentMax 366.71102541413154 exceeds 360
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1902628864 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1535520768 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1919139840 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 1009.254399 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1576964096 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 1132.462079 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 667.942911 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 1013.972991 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/durationMs 16982.725893000024 exceeds 15000
- gateway-performance:many-bundled-plugins#3/warm-start/tree/cpuPercentMax 391.1372904610714 exceeds 360
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1813258240 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 1157.627903 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1491591168 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 2100912128 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1530138624 exceeds 1234173952
- agent-cold-warm-message:mock-openai-provider#1/cold-agent-turn/preProviderMs 10134.5029296875 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#1/warm-agent-turn/preProviderMs 10074.468017578125 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#2/cold-agent-turn/preProviderMs 10125.355712890625 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#2/warm-agent-turn/preProviderMs 10244.240966796875 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#3/cold-agent-turn/preProviderMs 10019.12548828125 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#3/warm-agent-turn/preProviderMs 10038.2177734375 exceeds 10000

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17293883486](https://github.com/openclaw/openclaw/actions/runs/50447629205/artifacts/17293883486).
