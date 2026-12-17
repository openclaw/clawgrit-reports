# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1236.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1549.7 MB, agent-process 1236.5 MB, status-cli 782.2 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1236.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1549.7 MB, agent-process 1236.5 MB, status-cli 782.2 MB |
| Blocking findings | 7 |
| Warnings | 0 |
| Records | 1 (FAIL:1) |

## Proof Completeness

- Completeness: complete: 1
- Required obligations: 24 total, 0 missing, 0 failed
- Categories: command: 9, invariant: 12, artifact: 1, cleanup: 1, collector: 1

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261217-051832-d90817` |
| Generated | 2026-12-17T05:24:08.063Z |
| Mode | execution |
| Target | `local-build:/home/runner/work/openclaw/openclaw` |
| Platform | linux 7.0.0-1018-aws (x64) · v24.22.1 |
| Repeat / parallel | 1 / 1 |
| Auth | live (openai) |
| Network frontage | port |

## Coverage

| Field | Value |
|---|---:|
| Records | 1 |
| Scenarios | 1 |
| States | 1 |
| FAIL | 1 |

## Findings

| Severity | Area | Scenario | Finding | Evidence |
|---|---|---|---|---|
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1236.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1549.7 MB, agent-process 1236.5 MB, status-cli 782.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1236.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1549.7 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1236.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 13408ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1236.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 12726ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1236.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 13408ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1236.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 12726ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1236.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (983ms), but OpenClaw spent 13408ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1236.5 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 156.2% | 14827ms | 13991ms | 13408ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1549.7 MB | 14827ms | 13991ms | agent-process peak RSS 1236.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1549.7 MB, agent-process 1236.5 MB, status-cli 782.2 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1549.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 210.7% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1236.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 156.2% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 782.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 210.7% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 417.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 124.8% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261217-051832-d90817/kova-agent-cold-warm-message-2c26dd1d-kova-261217-051832-d90817
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1236.5 MB; tracked total 1549.7 MB; max CPU 156.2%; samples 40; roles command-tree 1549.7MB/210.7%, agent-process 1236.5MB/156.2%, status-cli 782.2MB/210.7%, agent-cli 417.6MB/124.8%
- agent: turn 14827ms; cold/warm 14827ms/13991ms; cold-warm delta 836ms; pre-provider 13408ms; provider 983ms; metadata scans 10 (485.52ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 14785.2ms; max 14827ms; pre-provider p95 13373.9ms
- agent CLI attribution: cold known 9532ms / unattributed 3876ms; warm known 8407ms / unattributed 4319ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 4881.65ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1236.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1549.7 MB, agent-process 1236.5 MB, status-cli 782.2 MB
  - command-tree peak RSS 1549.7 MB exceeded threshold 1400 MB
  - cold agent spent 13408ms before provider work, over threshold 10000ms
  - warm agent spent 12726ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 13408ms, over threshold 10000ms
  - warm pre-provider latency was 12726ms, over threshold 10000ms
  - cold provider was fast (983ms), but OpenClaw spent 13408ms before provider work.
- Agent turns:
  - cold: total 14827ms; pre-provider 13408ms; provider 983ms; post-provider 436ms; response true
    - active window: metadata scans 5 (235.96ms total, max 118.26ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13408ms; provider 983ms; post-provider 436ms; unknown 10506.27ms; source agent.prepare 1588.26ms; plugins.metadata.scan 1313.47ms
  - warm: total 13991ms; pre-provider 12726ms; provider 838ms; post-provider 427ms; response true
    - active window: metadata scans 5 (249.56ms total, max 124.21ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 12726ms; provider 838ms; post-provider 427ms; unknown 9824.27ms; source agent.prepare 1588.26ms; plugins.metadata.scan 1313.47ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 13408 ms | 9532 ms | 3876 ms | 983 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261217-051832-d90817/kova-agent-cold-warm-message-2c26dd1d-kova-261217-051832-d90817/openclaw/timeline.jsonl |
  | warm | 12726 ms | 8407 ms | 4319 ms | 838 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261217-051832-d90817/kova-agent-cold-warm-message-2c26dd1d-kova-261217-051832-d90817/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 12008 ms | 4881 ms |
  | cold | `agent.startup` | `agent.startup` x8 | 8 | 0 | 2805 ms | 1569 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 827 ms | 215 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 251 ms | 251 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 237 ms | 119 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 9633 ms | 4075 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2863 ms | 1625 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 759 ms | 214 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 256 ms | 256 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 249 ms | 124 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 29 ms | 29 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261217-051832-d90817-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261217-051832-d90817-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261217-051832-d90817-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261217-051832-d90817/kova-agent-cold-warm-message-2c26dd1d-kova-261217-051832-d90817

## Target Cleanup

- Runtime: `kova-local-mxr3zki9-2b8-a6b37b7b`
- Result: removed
- Duration: 454ms

