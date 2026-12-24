# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `705e1137e158f61c4f6d71420572fed61faff0ec` · harness: `705e1137e158f61c4f6d71420572fed61faff0ec`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 13715.1 | 13715.1 | 13715.1 | 1765.4 / 1765.4 | 1489.3 | 258.2 | 1055.4 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 4801.7 | 4801.7 | 4801.7 | 452.9 / 452.9 | 452.9 | 127.8 | 627.8 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 3358.9 | 3358.9 | 3358.9 | 389.0 / 389.0 | 332.2 | 135.8 | 337.7 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 3553.9 | 3553.9 | 3553.9 | 385.3 / 385.3 | 385.3 | 139.7 | 312.3 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 13703.4 | 13703.4 | 13703.4 | 1790.3 / 1790.3 | 1510.4 | 287.7 | 1140.2 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1233.6 | 1233.6 | 1233.6 | 1963.6 / 1963.6 | 1511.4 | 308.4 | 143.5 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 19651.8 | 19651.8 | 19651.8 | 1648.7 / 1648.7 | 1594.7 | 307.3 | 1756.4 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 20491.4 | 20491.4 | 20491.4 | 1645.3 / 1645.3 | 1591.2 | 383.7 | 1714.4 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 5629.1 | 5629.1 | 5629.1 | 661.2 / 661.2 | 552.7 | 158.6 | 524.8 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17740316863](https://github.com/openclaw/openclaw/actions/runs/51516070340/artifacts/17740316863).
