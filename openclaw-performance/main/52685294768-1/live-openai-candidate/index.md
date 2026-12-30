# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `f82d502e4a5362568bf4cd733671b6931554fd46` · harness: `f82d502e4a5362568bf4cd733671b6931554fd46`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 7159.0 | 7159.0 | 7159.0 | 999.3 / 999.3 | 850.5 | 251.5 | 812.1 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 7212.4 | 7212.4 | 7212.4 | 996.7 / 996.7 | 862.9 | 231.8 | 772.4 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 3720.9 | 3720.9 | 3720.9 | 654.0 / 654.0 | 517.9 | 192.0 | 441.6 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18214057965](https://github.com/openclaw/openclaw/actions/runs/52685294768/artifacts/18214057965).
