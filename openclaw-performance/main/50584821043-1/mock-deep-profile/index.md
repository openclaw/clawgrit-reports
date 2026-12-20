# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `c367357bbc14fb2fa3a8936026aa60114062de19` · harness: `c367357bbc14fb2fa3a8936026aa60114062de19`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 14586.3 | 14586.3 | 14586.3 | 1906.8 / 1906.8 | 1583.6 | 326.9 | 1308.8 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 4111.0 | 4111.0 | 4111.0 | 444.3 / 444.3 | 444.3 | 127.4 | 420.7 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 3184.0 | 3184.0 | 3184.0 | 397.8 / 397.8 | 327.5 | 147.6 | 377.6 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 3732.4 | 3732.4 | 3732.4 | 399.3 / 399.3 | 387.3 | 139.6 | 315.6 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 14194.4 | 14194.4 | 14194.4 | 1872.8 / 1872.8 | 1515.5 | 478.4 | 1260.4 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1215.5 | 1215.5 | 1215.5 | 1952.8 / 1952.8 | 1519.5 | 221.4 | 133.7 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 18557.5 | 18557.5 | 18557.5 | 1660.2 / 1660.2 | 1606.2 | 235.3 | 1439.9 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 18639.3 | 18639.3 | 18639.3 | 1590.1 / 1590.1 | 1536.2 | 279.8 | 1347.4 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 5184.8 | 5184.8 | 5184.8 | 664.6 / 664.6 | 544.8 | 187.9 | 410.3 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17348774204](https://github.com/openclaw/openclaw/actions/runs/50584821043/artifacts/17348774204).
