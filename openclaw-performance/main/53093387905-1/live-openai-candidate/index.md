# QA performance

Status: **pass** · correctness: pass · regression: pass

Target: `956f60bc86bce3cc7dd1e753c5732be2167934b4` · harness: `956f60bc86bce3cc7dd1e753c5732be2167934b4`

Profile: diagnostic · lane: live-openai-candidate · repeats: 1

| Workload | Repeat | Boundary | Status | Cleanup |
| --- | ---: | --- | --- | --- |
| agent-cold-warm-message:live-openai-provider | 1 | local-cli | pass | confirmed |

## Measurements

| Workload / phase | n | Median ms | p95 ms | Max ms | Observed tree RSS median / max MiB | Root RSS max MiB | Observed tree CPU max % | Sampler total ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| agent-cold-warm-message:live-openai-provider / cold-agent-turn (none) | 1 | 7623.2 | 7623.2 | 7623.2 | 1004.0 / 1004.0 | 857.0 | 224.0 | 609.4 |
| agent-cold-warm-message:live-openai-provider / warm-agent-turn (none) | 1 | 7655.7 | 7655.7 | 7655.7 | 1001.9 / 1001.9 | 852.8 | 215.8 | 608.6 |
| agent-cold-warm-message:live-openai-provider / status (none) | 1 | 3913.6 | 3913.6 | 3913.6 | 645.0 / 645.0 | 529.7 | 208.0 | 313.9 |

## Verdict reasons

RSS peaks and CPU are periodically observed process-tree samples, not exhaustive OS high-water marks or exited-child CPU totals. Instrumented results are diagnostic only.

## Full diagnostic artifact

The complete QA Lab diagnostics remain in [Actions artifact 18383297286](https://github.com/openclaw/openclaw/actions/runs/53093387905/artifacts/18383297286).
