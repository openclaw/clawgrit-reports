# QA performance

Status: **fail** · correctness: fail · regression: not-evaluated

Target: `2578d6dcb41598566186339ebacddea13245c78e` · harness: `2578d6dcb41598566186339ebacddea13245c78e`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | fail | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 10906.8 | 10906.8 | 10906.8 | 1700.8 / 1700.8 | 1427.9 | 244.3 | 664.3 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 3835.4 | 3835.4 | 3835.4 | 451.6 / 451.6 | 451.6 | 123.6 | 373.9 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 2471.0 | 2471.0 | 2471.0 | 332.4 / 332.4 | 332.4 | 143.9 | 206.0 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 2555.2 | 2555.2 | 2555.2 | 388.5 / 388.5 | 388.5 | 135.7 | 156.6 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 10490.3 | 10490.3 | 10490.3 | 1831.6 / 1831.6 | 1588.1 | 259.4 | 640.6 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1222.0 | 1222.0 | 1222.0 | 1947.0 / 1947.0 | 1545.0 | 132.1 | 102.0 |

## Verdict reasons
- failed sample or cleanup agent-cold-warm-message:mock-openai-provider#1
- correctness assertion failed agent-cold-warm-message:mock-openai-provider#1
- missing diagnostic artifact agent-cold-warm-message:mock-openai-provider#1/.heapsnapshot.br
- missing measurement agent-cold-warm-message:mock-openai-provider#1/cold-agent-turn/eventLoopMaxMs
- missing measurement agent-cold-warm-message:mock-openai-provider#1/cold-agent-turn/preProviderMs
- missing measurement agent-cold-warm-message:mock-openai-provider#1/cold-agent-turn/providerMs
- missing measurement agent-cold-warm-message:mock-openai-provider#1/cold-agent-turn/postProviderMs
- missing measurement agent-cold-warm-message:mock-openai-provider#1/cold-agent-turn/providerRequestCount
- no provider request agent-cold-warm-message:mock-openai-provider#1/cold-agent-turn
- missing phase agent-cold-warm-message:mock-openai-provider#1/warm-agent-turn
- missing phase agent-cold-warm-message:mock-openai-provider#1/status

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17827262035](https://github.com/openclaw/openclaw/actions/runs/51730425206/artifacts/17827262035).
