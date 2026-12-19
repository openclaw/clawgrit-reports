# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `fdeee9999c46a13a2956bc9bdad1b21ccce1a9a5` · harness: `fdeee9999c46a13a2956bc9bdad1b21ccce1a9a5`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 7911.8 | 7911.8 | 7911.8 | 961.4 / 961.4 | 841.3 | 239.9 | 623.1 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 8305.2 | 8305.2 | 8305.2 | 964.3 / 964.3 | 837.1 | 243.5 | 615.0 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 3914.6 | 3914.6 | 3914.6 | 630.6 / 630.6 | 520.4 | 208.0 | 329.2 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17293532268](https://github.com/openclaw/openclaw/actions/runs/50447629205/artifacts/17293532268).
