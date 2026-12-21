# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `7f5bba4ba4906492998f3e04a11414ba80768631` · harness: `7f5bba4ba4906492998f3e04a11414ba80768631`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 10099.1 | 10099.1 | 10099.1 | 982.9 / 982.9 | 835.4 | 230.9 | 746.9 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 10426.9 | 10426.9 | 10426.9 | 983.0 / 983.0 | 846.6 | 224.2 | 766.0 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 5347.8 | 5347.8 | 5347.8 | 642.4 / 642.4 | 514.2 | 160.0 | 412.0 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17409796777](https://github.com/openclaw/openclaw/actions/runs/50733990642/artifacts/17409796777).
