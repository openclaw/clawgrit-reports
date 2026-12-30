# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `f82d502e4a5362568bf4cd733671b6931554fd46` · harness: `f82d502e4a5362568bf4cd733671b6931554fd46`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 10461.2 | 10461.2 | 10461.2 | 1648.4 / 1648.4 | 1378.5 | 244.0 | 544.7 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 3636.0 | 3636.0 | 3636.0 | 462.7 / 462.7 | 431.8 | 135.7 | 327.2 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 2630.9 | 2630.9 | 2630.9 | 346.7 / 346.7 | 299.2 | 123.8 | 193.9 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 2529.9 | 2529.9 | 2529.9 | 354.8 / 354.8 | 337.1 | 135.4 | 125.5 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 10220.3 | 10220.3 | 10220.3 | 1640.0 / 1640.0 | 1379.7 | 245.6 | 566.6 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1303.9 | 1303.9 | 1303.9 | 1985.5 / 1985.5 | 1481.0 | 187.5 | 125.6 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 16241.4 | 16241.4 | 16241.4 | 1598.7 / 1598.7 | 1544.9 | 235.4 | 809.8 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 16057.4 | 16057.4 | 16057.4 | 1577.2 / 1577.2 | 1523.2 | 286.5 | 747.2 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 4021.3 | 4021.3 | 4021.3 | 647.2 / 647.2 | 512.3 | 207.6 | 195.9 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18214895560](https://github.com/openclaw/openclaw/actions/runs/52685294768/artifacts/18214895560).
