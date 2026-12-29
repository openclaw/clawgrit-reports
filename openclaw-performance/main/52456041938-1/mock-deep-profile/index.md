# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `c21db19c0c9e695f5d3846760aee3dfd69a9f5b6` · harness: `c21db19c0c9e695f5d3846760aee3dfd69a9f5b6`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 17276.3 | 17276.3 | 17276.3 | 1670.2 / 1670.2 | 1388.2 | 303.3 | 1558.7 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 5963.1 | 5963.1 | 5963.1 | 451.2 / 451.2 | 440.0 | 124.2 | 828.2 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 4395.2 | 4395.2 | 4395.2 | 358.7 / 358.7 | 301.8 | 128.0 | 583.7 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 4137.4 | 4137.4 | 4137.4 | 378.2 / 378.2 | 335.6 | 139.8 | 386.9 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 16514.4 | 16514.4 | 16514.4 | 1729.8 / 1729.8 | 1470.4 | 383.7 | 1583.1 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1330.9 | 1330.9 | 1330.9 | 1824.1 / 1824.1 | 1480.8 | 343.6 | 213.1 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 23581.3 | 23581.3 | 23581.3 | 1635.4 / 1635.4 | 1581.4 | 264.2 | 2157.7 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 22933.3 | 22933.3 | 22933.3 | 1630.0 / 1630.0 | 1576.1 | 248.3 | 2042.8 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 6787.9 | 6787.9 | 6787.9 | 658.7 / 658.7 | 529.5 | 235.7 | 645.8 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18118321244](https://github.com/openclaw/openclaw/actions/runs/52456041938/artifacts/18118321244).
