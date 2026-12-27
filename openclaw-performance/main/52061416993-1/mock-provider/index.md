# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `5cfccf5714e44deed56ebe9d9decbb71955db383` · harness: `5cfccf5714e44deed56ebe9d9decbb71955db383`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 16030.3 | 16060.7 | 16060.7 | 1659.5 / 1725.5 | 1429.2 | 359.6 | 4748.1 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 5850.3 | 5957.7 | 5957.7 | 451.8 / 453.0 | 446.0 | 150.2 | 2639.7 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 4041.1 | 4211.2 | 4211.2 | 373.4 / 383.7 | 301.6 | 131.8 | 1522.1 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 3874.6 | 3926.9 | 3926.9 | 408.2 / 413.5 | 335.8 | 147.9 | 1037.8 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 15468.9 | 15812.6 | 15812.6 | 1676.1 / 1702.9 | 1436.4 | 311.3 | 4687.9 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1266.3 | 1553.8 | 1553.8 | 1806.5 / 1902.1 | 1449.0 | 341.7 | 626.6 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 10834.4 | 10885.7 | 10885.7 | 990.1 / 1063.9 | 848.3 | 264.8 | 3089.1 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 10821.7 | 11044.8 | 11044.8 | 990.3 / 1047.8 | 845.3 | 252.0 | 3102.1 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 6623.9 | 6751.2 | 6751.2 | 658.8 / 667.3 | 525.5 | 203.9 | 1942.2 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1740128256 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 1040.187391 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1467351040 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 1321.205759 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 916.455423 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 1034.420223 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/durationMs 15468.907292000018 exceeds 15000
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1736622080 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 1191.182335 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1463300096 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 1994526720 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1519435776 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1733328896 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 1031.798783 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1461690368 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 1296.039935 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 938.999807 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 1021.313023 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/durationMs 15812.587925 exceeds 15000
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1785602048 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/cpuPercentMax 379.71591933209584 exceeds 340
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 1176.502271 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1506136064 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1878331392 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1496313856 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1809276928 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 1033.371647 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1498583040 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 1267.728383 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 852.492287 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 1026.031615 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/durationMs 15448.211797000025 exceeds 15000
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1757491200 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 1178.599423 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1484763136 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1894256640 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1474220032 exceeds 1234173952
- agent-cold-warm-message:mock-openai-provider#2/cold-agent-turn/preProviderMs 10133.95068359375 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#2/warm-agent-turn/preProviderMs 10065.024169921875 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#3/cold-agent-turn/preProviderMs 10117.86474609375 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#3/warm-agent-turn/preProviderMs 10284.896728515625 exceeds 10000

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17957401917](https://github.com/openclaw/openclaw/actions/runs/52061416993/artifacts/17957401917).
