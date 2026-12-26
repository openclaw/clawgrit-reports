# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `64df1d10ee0473e8c816c57a07c6049feb2d5196` · harness: `64df1d10ee0473e8c816c57a07c6049feb2d5196`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 12591.6 | 12591.6 | 12591.6 | 1634.7 / 1634.7 | 1374.5 | 299.7 | 1007.6 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 4554.2 | 4554.2 | 4554.2 | 461.1 / 461.1 | 447.5 | 127.8 | 594.4 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 2901.2 | 2901.2 | 2901.2 | 373.5 / 373.5 | 300.8 | 135.5 | 338.3 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 3333.3 | 3333.3 | 3333.3 | 401.8 / 401.8 | 340.0 | 139.8 | 370.6 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 12105.9 | 12105.9 | 12105.9 | 1587.0 / 1587.0 | 1327.0 | 351.8 | 1089.8 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1391.8 | 1391.8 | 1391.8 | 1917.3 / 1917.3 | 1467.2 | 238.8 | 201.6 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 18497.9 | 18497.9 | 18497.9 | 1614.1 / 1614.1 | 1560.2 | 263.3 | 1561.3 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 18345.7 | 18345.7 | 18345.7 | 1618.9 / 1618.9 | 1564.8 | 239.9 | 1546.4 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 5113.7 | 5113.7 | 5113.7 | 658.4 / 658.4 | 525.3 | 253.8 | 460.0 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17893304249](https://github.com/openclaw/openclaw/actions/runs/51901536837/artifacts/17893304249).
