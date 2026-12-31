# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `05a9cf4f2fd3f613692eb3cf1ef717946f6f0e23` · harness: `05a9cf4f2fd3f613692eb3cf1ef717946f6f0e23`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 12532.0 | 12532.0 | 12532.0 | 1631.9 / 1631.9 | 1371.7 | 271.6 | 979.5 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 4484.1 | 4484.1 | 4484.1 | 446.5 / 446.5 | 446.5 | 120.1 | 524.5 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 2895.4 | 2895.4 | 2895.4 | 376.1 / 376.1 | 304.3 | 124.1 | 271.7 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 3205.9 | 3205.9 | 3205.9 | 384.9 / 384.9 | 338.0 | 144.0 | 290.6 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 12469.2 | 12469.2 | 12469.2 | 1772.9 / 1772.9 | 1528.9 | 274.3 | 1011.1 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1134.9 | 1134.9 | 1134.9 | 1977.9 / 1977.9 | 1511.7 | 219.8 | 126.7 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 18422.0 | 18422.0 | 18422.0 | 1628.9 / 1628.9 | 1575.0 | 287.5 | 1507.3 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 18266.8 | 18266.8 | 18266.8 | 1558.7 / 1558.7 | 1504.7 | 234.6 | 1413.9 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 4996.6 | 4996.6 | 4996.6 | 672.0 / 672.0 | 521.0 | 168.1 | 392.1 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18307685358](https://github.com/openclaw/openclaw/actions/runs/52907218227/artifacts/18307685358).
