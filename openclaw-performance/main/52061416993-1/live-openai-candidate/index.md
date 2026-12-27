# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `5cfccf5714e44deed56ebe9d9decbb71955db383` · harness: `5cfccf5714e44deed56ebe9d9decbb71955db383`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 7296.2 | 7296.2 | 7296.2 | 1000.0 / 1000.0 | 852.1 | 243.4 | 891.5 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 7293.0 | 7293.0 | 7293.0 | 998.5 / 998.5 | 849.7 | 227.2 | 783.6 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 3670.1 | 3670.1 | 3670.1 | 664.7 / 664.7 | 521.0 | 164.0 | 425.2 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17956558202](https://github.com/openclaw/openclaw/actions/runs/52061416993/artifacts/17956558202).
