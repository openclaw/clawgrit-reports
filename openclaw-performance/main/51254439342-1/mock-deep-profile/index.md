# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `352b66386237161ad9fc27faa8b690b46f8f0a96` · harness: `352b66386237161ad9fc27faa8b690b46f8f0a96`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 11248.2 | 11248.2 | 11248.2 | 1715.3 / 1715.3 | 1424.7 | 252.2 | 551.5 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 3672.6 | 3672.6 | 3672.6 | 467.9 / 467.9 | 437.1 | 135.9 | 290.2 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 2619.7 | 2619.7 | 2619.7 | 331.9 / 331.9 | 331.9 | 143.8 | 152.0 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 2475.4 | 2475.4 | 2475.4 | 396.9 / 396.9 | 388.3 | 139.9 | 123.2 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 11044.2 | 11044.2 | 11044.2 | 1755.5 / 1755.5 | 1512.4 | 323.4 | 560.5 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1248.7 | 1248.7 | 1248.7 | 1955.0 / 1955.0 | 1546.3 | 262.6 | 82.1 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 16332.5 | 16332.5 | 16332.5 | 1563.9 / 1563.9 | 1509.9 | 279.6 | 813.8 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 16209.0 | 16209.0 | 16209.0 | 1644.7 / 1644.7 | 1590.8 | 243.9 | 729.8 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 4171.8 | 4171.8 | 4171.8 | 683.6 / 683.6 | 550.3 | 179.8 | 166.2 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17629868228](https://github.com/openclaw/openclaw/actions/runs/51254439342/artifacts/17629868228).
