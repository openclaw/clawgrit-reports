# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `43999e7ac28e7768fc2829b28b3a17497313ed69` · harness: `43999e7ac28e7768fc2829b28b3a17497313ed69`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 10281.6 | 10281.6 | 10281.6 | 1889.5 / 1889.5 | 1528.8 | 281.1 | 958.8 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 4580.5 | 4580.5 | 4580.5 | 426.5 / 426.5 | 448.1 | 123.7 | 522.6 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 3603.4 | 3603.4 | 3603.4 | 365.0 / 365.0 | 330.5 | 152.0 | 302.8 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 4405.5 | 4405.5 | 4405.5 | 451.2 / 451.2 | 368.3 | 142.1 | 409.6 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 10565.0 | 10565.0 | 10565.0 | 1706.4 / 1706.4 | 1396.4 | 282.7 | 1097.9 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1173.0 | 1173.0 | 1173.0 | 2034.8 / 2034.8 | 1440.0 | 200.1 | 155.1 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 15522.0 | 15522.0 | 15522.0 | 1584.7 / 1584.7 | 1533.6 | 291.9 | 1346.9 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 15636.1 | 15636.1 | 15636.1 | 1646.7 / 1646.7 | 1595.6 | 287.4 | 1359.5 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 5373.9 | 5373.9 | 5373.9 | 900.6 / 900.6 | 617.3 | 235.5 | 451.8 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17197759447](https://github.com/openclaw/openclaw/actions/runs/50230635561/artifacts/17197759447).
