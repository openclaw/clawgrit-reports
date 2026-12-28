# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `985ae28da6290304e93aea19ba7c237532967b7c` · harness: `985ae28da6290304e93aea19ba7c237532967b7c`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 11099.2 | 11099.2 | 11099.2 | 1710.9 / 1710.9 | 1451.2 | 260.0 | 724.8 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 3492.8 | 3492.8 | 3492.8 | 452.6 / 452.6 | 446.4 | 127.9 | 308.9 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 2742.4 | 2742.4 | 2742.4 | 383.3 / 383.3 | 301.7 | 139.6 | 260.5 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 2631.9 | 2631.9 | 2631.9 | 347.2 / 347.2 | 347.3 | 131.7 | 174.3 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 10677.0 | 10677.0 | 10677.0 | 1586.3 / 1586.3 | 1333.2 | 323.9 | 659.1 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1419.6 | 1419.6 | 1419.6 | 1979.0 / 1979.0 | 1537.5 | 273.8 | 155.5 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 17584.8 | 17584.8 | 17584.8 | 1620.8 / 1620.8 | 1566.9 | 251.8 | 1145.2 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 17342.3 | 17342.3 | 17342.3 | 1563.0 / 1563.0 | 1509.3 | 275.7 | 1200.5 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 4219.6 | 4219.6 | 4219.6 | 647.4 / 647.4 | 532.8 | 203.8 | 250.7 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18024441668](https://github.com/openclaw/openclaw/actions/runs/52230353200/artifacts/18024441668).
