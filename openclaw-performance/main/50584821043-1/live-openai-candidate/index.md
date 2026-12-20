# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `c367357bbc14fb2fa3a8936026aa60114062de19` · harness: `c367357bbc14fb2fa3a8936026aa60114062de19`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 7942.7 | 7942.7 | 7942.7 | 963.8 / 963.8 | 834.7 | 212.0 | 884.3 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 7963.3 | 7963.3 | 7963.3 | 963.8 / 963.8 | 834.2 | 243.3 | 864.9 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 3947.9 | 3947.9 | 3947.9 | 642.1 / 642.1 | 520.6 | 223.4 | 447.2 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17349532277](https://github.com/openclaw/openclaw/actions/runs/50584821043/artifacts/17349532277).
