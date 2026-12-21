# QA performance

Status: **fail** · correctness: fail · regression: not-evaluated

Target: `7f5bba4ba4906492998f3e04a11414ba80768631` · harness: `7f5bba4ba4906492998f3e04a11414ba80768631`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | fail | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 11698.9 | 11698.9 | 11698.9 | 1761.9 / 1761.9 | 1507.7 | 283.9 | 761.0 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 3435.7 | 3435.7 | 3435.7 | 436.7 / 436.7 | 436.7 | 131.5 | 360.6 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 3063.6 | 3063.6 | 3063.6 | 402.4 / 402.4 | 328.3 | 148.0 | 362.8 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 2798.8 | 2798.8 | 2798.8 | 387.3 / 387.3 | 387.3 | 147.6 | 203.8 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 11577.4 | 11577.4 | 11577.4 | 1692.6 / 1692.6 | 1437.5 | 280.4 | 821.9 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1235.5 | 1235.5 | 1235.5 | 1905.0 / 1905.0 | 1548.1 | 254.2 | 97.3 |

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

The complete QA Lab diagnostics remain in [Actions artifact 17410007796](https://github.com/openclaw/openclaw/actions/runs/50733990642/artifacts/17410007796).
