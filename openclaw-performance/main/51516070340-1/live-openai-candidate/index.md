# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `705e1137e158f61c4f6d71420572fed61faff0ec` · harness: `705e1137e158f61c4f6d71420572fed61faff0ec`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 8879.7 | 8879.7 | 8879.7 | 1000.8 / 1000.8 | 847.5 | 215.4 | 983.0 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 8718.4 | 8718.4 | 8718.4 | 1004.7 / 1004.7 | 858.0 | 195.7 | 914.6 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 4799.8 | 4799.8 | 4799.8 | 697.0 / 697.0 | 522.2 | 188.0 | 578.1 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17739524448](https://github.com/openclaw/openclaw/actions/runs/51516070340/artifacts/17739524448).
