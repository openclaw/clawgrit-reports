# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `c21db19c0c9e695f5d3846760aee3dfd69a9f5b6` · harness: `c21db19c0c9e695f5d3846760aee3dfd69a9f5b6`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 9379.0 | 9379.0 | 9379.0 | 999.6 / 999.6 | 851.7 | 215.5 | 892.4 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 8850.8 | 8850.8 | 8850.8 | 997.8 / 997.8 | 849.1 | 214.3 | 848.5 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 4738.2 | 4738.2 | 4738.2 | 647.5 / 647.5 | 525.5 | 184.0 | 474.9 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18118046189](https://github.com/openclaw/openclaw/actions/runs/52456041938/artifacts/18118046189).
