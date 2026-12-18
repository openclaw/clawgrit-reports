# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `43999e7ac28e7768fc2829b28b3a17497313ed69` · harness: `43999e7ac28e7768fc2829b28b3a17497313ed69`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 7852.2 | 7852.2 | 7852.2 | 971.2 / 971.2 | 837.9 | 228.0 | 648.0 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 7783.0 | 7783.0 | 7783.0 | 971.8 / 971.8 | 838.2 | 231.7 | 610.9 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 5084.0 | 5084.0 | 5084.0 | 782.8 / 782.8 | 583.8 | 188.0 | 372.9 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17197413899](https://github.com/openclaw/openclaw/actions/runs/50230635561/artifacts/17197413899).
