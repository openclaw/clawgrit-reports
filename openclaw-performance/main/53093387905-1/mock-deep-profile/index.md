# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `956f60bc86bce3cc7dd1e753c5732be2167934b4` · harness: `956f60bc86bce3cc7dd1e753c5732be2167934b4`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 11010.4 | 11010.4 | 11010.4 | 1766.3 / 1766.3 | 1487.6 | 299.2 | 680.6 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 3442.7 | 3442.7 | 3442.7 | 453.5 / 453.5 | 425.8 | 135.9 | 301.6 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 2534.1 | 2534.1 | 2534.1 | 374.2 / 374.2 | 303.4 | 127.8 | 214.0 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 2666.3 | 2666.3 | 2666.3 | 375.1 / 375.1 | 338.4 | 140.0 | 180.7 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 10723.0 | 10723.0 | 10723.0 | 1913.4 / 1913.4 | 1669.9 | 340.9 | 690.1 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1212.8 | 1212.8 | 1212.8 | 2042.8 / 2042.8 | 1551.6 | 302.5 | 136.5 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 17277.6 | 17277.6 | 17277.6 | 1575.5 / 1575.5 | 1521.5 | 303.6 | 1027.8 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 16902.6 | 16902.6 | 16902.6 | 1622.2 / 1622.2 | 1568.4 | 399.7 | 1022.5 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 4155.6 | 4155.6 | 4155.6 | 634.4 / 634.4 | 521.8 | 187.4 | 259.7 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18383089882](https://github.com/openclaw/openclaw/actions/runs/53093387905/artifacts/18383089882).
