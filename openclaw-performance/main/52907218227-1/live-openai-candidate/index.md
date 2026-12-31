# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `05a9cf4f2fd3f613692eb3cf1ef717946f6f0e23` · harness: `05a9cf4f2fd3f613692eb3cf1ef717946f6f0e23`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 11109.4 | 11109.4 | 11109.4 | 996.3 / 996.3 | 849.3 | 239.3 | 1356.0 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 11588.0 | 11588.0 | 11588.0 | 999.7 / 999.7 | 852.2 | 208.0 | 1408.0 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 6392.6 | 6392.6 | 6392.6 | 650.9 / 650.9 | 524.8 | 190.0 | 839.1 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18305754073](https://github.com/openclaw/openclaw/actions/runs/52907218227/artifacts/18305754073).
