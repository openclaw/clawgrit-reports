# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `e0b8aee7c1ac58baea0bc88a43dc8fc41bb14191` · harness: `e0b8aee7c1ac58baea0bc88a43dc8fc41bb14191`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 13981.1 | 13981.1 | 13981.1 | 1706.5 / 1706.5 | 1446.6 | 279.2 | 889.7 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 5131.7 | 5131.7 | 5131.7 | 454.7 / 454.7 | 446.1 | 130.4 | 568.3 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 3152.6 | 3152.6 | 3152.6 | 377.8 / 377.8 | 302.2 | 131.7 | 246.3 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 3494.7 | 3494.7 | 3494.7 | 365.5 / 365.5 | 337.4 | 134.1 | 240.5 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 13195.8 | 13195.8 | 13195.8 | 1594.8 / 1594.8 | 1335.0 | 262.2 | 801.3 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1344.8 | 1344.8 | 1344.8 | 1914.8 / 1914.8 | 1485.9 | 349.6 | 167.6 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 19676.8 | 19676.8 | 19676.8 | 1638.9 / 1638.9 | 1585.0 | 319.1 | 1146.1 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 19635.2 | 19635.2 | 19635.2 | 1634.1 / 1634.1 | 1580.2 | 311.7 | 1110.7 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 5262.8 | 5262.8 | 5262.8 | 662.7 / 662.7 | 532.6 | 148.0 | 309.4 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18447607706](https://github.com/openclaw/openclaw/actions/runs/53252828194/artifacts/18447607706).
