# QA performance

Status: **pass** · correctness: pass · regression: fail

Target: `2cf102d83d52b250e5144879ffe7c2e44ede46d2` · harness: `2cf102d83d52b250e5144879ffe7c2e44ede46d2`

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
| gateway-performance:many-bundled-plugins / cold-start (none) | 3 | 18471.1 | 18544.4 | 18544.4 | 1590.3 / 1684.9 | 1405.7 | 327.2 | 5343.1 |
| gateway-performance:many-bundled-plugins / status (none) | 3 | 5909.8 | 6184.7 | 6184.7 | 456.6 / 458.3 | 439.4 | 139.9 | 2558.8 |
| gateway-performance:many-bundled-plugins / plugins-list (none) | 3 | 4410.1 | 4448.3 | 4448.3 | 331.4 / 375.1 | 300.9 | 135.8 | 1932.6 |
| gateway-performance:many-bundled-plugins / models-list (none) | 3 | 4398.1 | 4435.8 | 4435.8 | 411.0 / 412.9 | 338.3 | 140.0 | 1289.1 |
| gateway-performance:many-bundled-plugins / warm-start (none) | 3 | 18067.0 | 18283.3 | 18283.3 | 1643.7 / 1653.3 | 1378.2 | 359.5 | 5598.2 |
| gateway-performance:many-bundled-plugins / health-tail (none) | 3 | 1271.1 | 1407.7 | 1407.7 | 1875.0 / 1906.3 | 1455.7 | 307.1 | 710.8 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (none) | 3 | 11003.7 | 11386.9 | 11386.9 | 1056.6 / 1063.1 | 834.4 | 295.7 | 3307.4 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (none) | 3 | 11076.5 | 11629.9 | 11629.9 | 1031.6 / 1061.4 | 832.9 | 279.9 | 3354.0 |
| agent-cold-warm-message:mock-openai-provider / status (none) | 3 | 6873.0 | 7050.0 | 7050.0 | 642.2 / 647.5 | 520.2 | 247.1 | 2178.6 |

## Verdict reasons
- gateway-performance:many-bundled-plugins#1/cold-start/tree/observedPeakRssBytes 1662521344 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/cold-start/eventLoopMaxMs 1056.964607 exceeds 500
- gateway-performance:many-bundled-plugins#1/cold-start/observedPeakRssBytes 1377935360 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/status/eventLoopMaxMs 1352.663039 exceeds 500
- gateway-performance:many-bundled-plugins#1/plugins-list/eventLoopMaxMs 930.611199 exceeds 500
- gateway-performance:many-bundled-plugins#1/models-list/eventLoopMaxMs 1182.793727 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/durationMs 18067.01636000001 exceeds 15000
- gateway-performance:many-bundled-plugins#1/warm-start/tree/observedPeakRssBytes 1698086912 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/warm-start/eventLoopMaxMs 840.433663 exceeds 500
- gateway-performance:many-bundled-plugins#1/warm-start/observedPeakRssBytes 1409396736 exceeds 1234173952
- gateway-performance:many-bundled-plugins#1/health-tail/tree/observedPeakRssBytes 1998897152 exceeds 1509949440
- gateway-performance:many-bundled-plugins#1/health-tail/observedPeakRssBytes 1526386688 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/cold-start/tree/observedPeakRssBytes 1667522560 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/cold-start/eventLoopMaxMs 1129.316351 exceeds 500
- gateway-performance:many-bundled-plugins#2/cold-start/observedPeakRssBytes 1381457920 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/status/eventLoopMaxMs 1330.642943 exceeds 500
- gateway-performance:many-bundled-plugins#2/plugins-list/eventLoopMaxMs 994.574335 exceeds 500
- gateway-performance:many-bundled-plugins#2/models-list/eventLoopMaxMs 1109.393407 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/durationMs 18283.286751000036 exceeds 15000
- gateway-performance:many-bundled-plugins#2/warm-start/tree/observedPeakRssBytes 1733566464 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/warm-start/cpuPercentMax 351.5128860969087 exceeds 340
- gateway-performance:many-bundled-plugins#2/warm-start/eventLoopMaxMs 1232.076799 exceeds 500
- gateway-performance:many-bundled-plugins#2/warm-start/observedPeakRssBytes 1445105664 exceeds 1234173952
- gateway-performance:many-bundled-plugins#2/health-tail/tree/observedPeakRssBytes 1965154304 exceeds 1509949440
- gateway-performance:many-bundled-plugins#2/health-tail/observedPeakRssBytes 1483968512 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/cold-start/tree/observedPeakRssBytes 1766748160 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/cold-start/eventLoopMaxMs 1071.644671 exceeds 500
- gateway-performance:many-bundled-plugins#3/cold-start/observedPeakRssBytes 1474007040 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/status/eventLoopMaxMs 1470.103551 exceeds 500
- gateway-performance:many-bundled-plugins#3/plugins-list/eventLoopMaxMs 848.822271 exceeds 500
- gateway-performance:many-bundled-plugins#3/models-list/eventLoopMaxMs 1020.264447 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/durationMs 18012.81745100004 exceeds 15000
- gateway-performance:many-bundled-plugins#3/warm-start/tree/observedPeakRssBytes 1723592704 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/warm-start/eventLoopMaxMs 1276.116991 exceeds 500
- gateway-performance:many-bundled-plugins#3/warm-start/observedPeakRssBytes 1404342272 exceeds 1234173952
- gateway-performance:many-bundled-plugins#3/health-tail/tree/observedPeakRssBytes 1966088192 exceeds 1509949440
- gateway-performance:many-bundled-plugins#3/health-tail/observedPeakRssBytes 1486790656 exceeds 1234173952
- agent-cold-warm-message:mock-openai-provider#1/cold-agent-turn/preProviderMs 10202.741455078125 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#1/warm-agent-turn/preProviderMs 10140.55029296875 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#2/cold-agent-turn/preProviderMs 10668.124755859375 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#2/warm-agent-turn/preProviderMs 10293.06689453125 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#3/cold-agent-turn/preProviderMs 10255.96728515625 exceeds 10000
- agent-cold-warm-message:mock-openai-provider#3/warm-agent-turn/preProviderMs 10839.691162109375 exceeds 10000

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.


Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/qa-performance.md](source/qa-performance.md).

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17514912297](https://github.com/openclaw/openclaw/actions/runs/50979336329/artifacts/17514912297).
