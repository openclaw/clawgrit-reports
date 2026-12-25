# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `2578d6dcb41598566186339ebacddea13245c78e` · harness: `2578d6dcb41598566186339ebacddea13245c78e`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 11065.0 | 11065.0 | 11065.0 | 1001.1 / 1001.1 | 853.0 | 228.0 | 1189.8 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 10977.6 | 10977.6 | 10977.6 | 986.1 / 986.1 | 848.3 | 227.2 | 1131.5 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 6153.5 | 6153.5 | 6153.5 | 646.4 / 646.4 | 521.7 | 192.0 | 650.2 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17826623256](https://github.com/openclaw/openclaw/actions/runs/51730425206/artifacts/17826623256).
