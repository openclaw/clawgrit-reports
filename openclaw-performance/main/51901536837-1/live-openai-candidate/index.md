# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `64df1d10ee0473e8c816c57a07c6049feb2d5196` · harness: `64df1d10ee0473e8c816c57a07c6049feb2d5196`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 7948.5 | 7948.5 | 7948.5 | 989.2 / 989.2 | 855.2 | 224.0 | 695.6 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 8396.6 | 8396.6 | 8396.6 | 996.4 / 996.4 | 848.8 | 231.4 | 728.4 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 4228.6 | 4228.6 | 4228.6 | 651.9 / 651.9 | 509.6 | 264.0 | 389.2 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17894435715](https://github.com/openclaw/openclaw/actions/runs/51901536837/artifacts/17894435715).
