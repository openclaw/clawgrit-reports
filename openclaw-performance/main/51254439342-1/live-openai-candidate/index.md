# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `352b66386237161ad9fc27faa8b690b46f8f0a96` · harness: `352b66386237161ad9fc27faa8b690b46f8f0a96`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 9299.4 | 9299.4 | 9299.4 | 1012.1 / 1012.1 | 858.7 | 231.9 | 989.5 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 8844.2 | 8844.2 | 8844.2 | 979.8 / 979.8 | 825.9 | 219.5 | 950.2 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 4845.9 | 4845.9 | 4845.9 | 647.3 / 647.3 | 520.1 | 192.0 | 507.9 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 17630506346](https://github.com/openclaw/openclaw/actions/runs/51254439342/artifacts/17630506346).
