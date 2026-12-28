# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `985ae28da6290304e93aea19ba7c237532967b7c` · harness: `985ae28da6290304e93aea19ba7c237532967b7c`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 7958.5 | 7958.5 | 7958.5 | 997.5 / 997.5 | 849.7 | 247.9 | 866.5 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 7796.5 | 7796.5 | 7796.5 | 1000.4 / 1000.4 | 851.6 | 246.1 | 813.2 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 4045.4 | 4045.4 | 4045.4 | 651.7 / 651.7 | 525.8 | 231.7 | 463.5 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18024610864](https://github.com/openclaw/openclaw/actions/runs/52230353200/artifacts/18024610864).
