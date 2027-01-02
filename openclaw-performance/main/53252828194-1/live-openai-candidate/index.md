# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `e0b8aee7c1ac58baea0bc88a43dc8fc41bb14191` · harness: `e0b8aee7c1ac58baea0bc88a43dc8fc41bb14191`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 11143.0 | 11143.0 | 11143.0 | 1001.6 / 1001.6 | 854.7 | 220.0 | 1385.4 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 11237.6 | 11237.6 | 11237.6 | 996.2 / 996.2 | 849.0 | 247.5 | 1360.5 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 6328.4 | 6328.4 | 6328.4 | 665.7 / 665.7 | 524.8 | 235.7 | 813.4 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18448110703](https://github.com/openclaw/openclaw/actions/runs/53252828194/artifacts/18448110703).
