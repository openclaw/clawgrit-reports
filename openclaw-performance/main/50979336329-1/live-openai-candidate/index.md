# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `2cf102d83d52b250e5144879ffe7c2e44ede46d2` · harness: `2cf102d83d52b250e5144879ffe7c2e44ede46d2`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 11192.7 | 11192.7 | 11192.7 | 968.7 / 968.7 | 815.4 | 211.9 | 1278.8 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 11059.6 | 11059.6 | 11059.6 | 974.3 / 974.3 | 820.5 | 214.2 | 1241.2 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 6253.8 | 6253.8 | 6253.8 | 635.0 / 635.0 | 517.2 | 191.6 | 714.9 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17515280002](https://github.com/openclaw/openclaw/actions/runs/50979336329/artifacts/17515280002).
