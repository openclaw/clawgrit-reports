# QA performance

Status: **pass** · correctness: pass · regression: not-evaluated

Target: `fdeee9999c46a13a2956bc9bdad1b21ccce1a9a5` · harness: `fdeee9999c46a13a2956bc9bdad1b21ccce1a9a5`

Profile: diagnostic · lane: mock-deep-profile · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| gateway-performance:many-bundled-plugins | 1 | gateway-process | pass | confirmed |
| agent-cold-warm-message:mock-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gateway-performance:many-bundled-plugins / cold-start (cpu-heap-trace) | 1 | 11659.0 | 11659.0 | 11659.0 | 1885.1 / 1885.1 | 1591.3 | 307.3 | 732.4 |
| gateway-performance:many-bundled-plugins / status (cpu-heap-trace) | 1 | 4185.2 | 4185.2 | 4185.2 | 459.6 / 459.6 | 444.4 | 135.9 | 363.2 |
| gateway-performance:many-bundled-plugins / plugins-list (cpu-heap-trace) | 1 | 3067.3 | 3067.3 | 3067.3 | 398.6 / 398.6 | 328.2 | 131.7 | 154.8 |
| gateway-performance:many-bundled-plugins / models-list (cpu-heap-trace) | 1 | 3475.9 | 3475.9 | 3475.9 | 439.3 / 439.3 | 368.8 | 143.7 | 215.3 |
| gateway-performance:many-bundled-plugins / warm-start (cpu-heap-trace) | 1 | 11612.7 | 11612.7 | 11612.7 | 1755.4 / 1755.4 | 1503.2 | 303.6 | 791.6 |
| gateway-performance:many-bundled-plugins / health-tail (cpu-heap-trace) | 1 | 1079.6 | 1079.6 | 1079.6 | 1988.0 / 1988.0 | 1547.9 | 163.9 | 107.1 |
| agent-cold-warm-message:mock-openai-provider / cold-agent-turn (cpu-heap-trace) | 1 | 17107.2 | 17107.2 | 17107.2 | 1581.3 / 1581.3 | 1530.1 | 310.5 | 1082.7 |
| agent-cold-warm-message:mock-openai-provider / warm-agent-turn (cpu-heap-trace) | 1 | 17146.2 | 17146.2 | 17146.2 | 1600.0 / 1600.0 | 1549.0 | 260.4 | 1164.6 |
| agent-cold-warm-message:mock-openai-provider / status (cpu-heap-trace) | 1 | 4189.3 | 4189.3 | 4189.3 | 672.0 / 672.0 | 542.4 | 163.9 | 258.4 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17293706627](https://github.com/openclaw/openclaw/actions/runs/50447629205/artifacts/17293706627).
