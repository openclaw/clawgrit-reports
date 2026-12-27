# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `5cfccf5714e44deed56ebe9d9decbb71955db383` · harness: `5cfccf5714e44deed56ebe9d9decbb71955db383`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 10429.0 | 10429.0 | 10429.0 | 1679.5 / 1679.5 | 1419.0 | 239.8 | 937.4 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 3551.9 | 3551.9 | 3551.9 | 457.4 / 457.4 | 426.3 | 123.7 | 452.3 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 2582.2 | 2582.2 | 2582.2 | 384.2 / 384.2 | 302.1 | 117.7 | 383.3 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 2584.1 | 2584.1 | 2584.1 | 391.9 / 391.9 | 329.6 | 147.8 | 295.7 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 9648.3 | 9648.3 | 9648.3 | 1605.2 / 1605.2 | 1360.1 | 246.3 | 825.8 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1317.5 | 1317.5 | 1317.5 | 1940.5 / 1940.5 | 1536.8 | 271.9 | 179.7 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 15189.2 | 15189.2 | 15189.2 | 1568.6 / 1568.6 | 1514.7 | 203.9 | 1132.5 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 15563.8 | 15563.8 | 15563.8 | 1566.5 / 1566.5 | 1512.5 | 287.8 | 1447.7 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 4012.1 | 4012.1 | 4012.1 | 633.3 / 633.3 | 524.3 | 179.4 | 334.7 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17957117033](https://github.com/openclaw/openclaw/actions/runs/52061416993/artifacts/17957117033).
