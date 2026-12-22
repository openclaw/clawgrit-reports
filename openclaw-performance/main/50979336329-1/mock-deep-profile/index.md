# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `2cf102d83d52b250e5144879ffe7c2e44ede46d2` · harness: `2cf102d83d52b250e5144879ffe7c2e44ede46d2`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 11487.8 | 11487.8 | 11487.8 | 1686.8 / 1686.8 | 1409.4 | 279.9 | 708.3 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 3494.4 | 3494.4 | 3494.4 | 427.7 / 427.7 | 427.7 | 131.8 | 349.9 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 3083.9 | 3083.9 | 3083.9 | 391.3 / 391.3 | 330.7 | 127.9 | 348.9 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 2716.1 | 2716.1 | 2716.1 | 432.4 / 432.4 | 387.2 | 143.9 | 179.7 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 11396.0 | 11396.0 | 11396.0 | 1622.8 / 1622.8 | 1347.2 | 271.6 | 738.3 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1377.7 | 1377.7 | 1377.7 | 1966.1 / 1966.1 | 1536.3 | 293.4 | 157.9 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 17014.1 | 17014.1 | 17014.1 | 1560.1 / 1560.1 | 1506.2 | 287.2 | 1099.8 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 16780.0 | 16780.0 | 16780.0 | 1561.6 / 1561.6 | 1507.7 | 363.3 | 1066.2 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 4333.4 | 4333.4 | 4333.4 | 667.5 / 667.5 | 546.5 | 172.1 | 292.4 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17513813938](https://github.com/openclaw/openclaw/actions/runs/50979336329/artifacts/17513813938).
