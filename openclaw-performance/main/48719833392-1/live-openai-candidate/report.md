# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1189.8 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1500.8 MB, agent-process 1189.8 MB, status-cli 824.7 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1189.8 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1500.8 MB, agent-process 1189.8 MB, status-cli 824.7 MB |
| Blocking findings | 8 |
| Warnings | 0 |
| Records | 1 (FAIL:1) |

## Proof Completeness

- Completeness: complete: 1
- Required obligations: 24 total, 0 missing, 0 failed
- Categories: command: 9, invariant: 12, artifact: 1, cleanup: 1, collector: 1

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261211-052141-a11da3` |
| Generated | 2026-12-11T05:27:12.311Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1189.8 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1500.8 MB, agent-process 1189.8 MB, status-cli 824.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1189.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1500.8 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1189.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 14302ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1189.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 13735ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1189.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 15135ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1189.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 14302ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1189.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 13735ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1189.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1163ms), but OpenClaw spent 14302ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1189.8 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 167.7% | 15907ms | 15135ms | 14302ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1500.8 MB | 15907ms | 15135ms | agent-process peak RSS 1189.8 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1500.8 MB, agent-process 1189.8 MB, status-cli 824.7 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1500.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 213.9% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1189.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 167.7% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 824.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 213.9% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 368.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 152.6% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261211-052141-a11da3/kova-agent-cold-warm-message-2c26dd1d-kova-261211-052141-a11da3
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1189.8 MB; tracked total 1500.8 MB; max CPU 167.7%; samples 43; roles command-tree 1500.8MB/213.9%, agent-process 1189.8MB/167.7%, status-cli 824.7MB/213.9%, agent-cli 368.5MB/152.6%
- agent: turn 15907ms; cold/warm 15907ms/15135ms; cold-warm delta 772ms; pre-provider 14302ms; provider 1163ms; metadata scans 10 (536.09ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15868.4ms; max 15907ms; pre-provider p95 14273.65ms
- agent CLI attribution: cold known 10151ms / unattributed 4151ms; warm known 9083ms / unattributed 4652ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 5164.49ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1189.8 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1500.8 MB, agent-process 1189.8 MB, status-cli 824.7 MB
  - command-tree peak RSS 1500.8 MB exceeded threshold 1400 MB
  - cold agent spent 14302ms before provider work, over threshold 10000ms
  - warm agent spent 13735ms before provider work, over threshold 10000ms
  - warm agent turn took 15135ms, over threshold 15000ms
  - cold pre-provider latency was 14302ms, over threshold 10000ms
  - warm pre-provider latency was 13735ms, over threshold 10000ms
  - cold provider was fast (1163ms), but OpenClaw spent 14302ms before provider work.
- Agent turns:
  - cold: total 15907ms; pre-provider 14302ms; provider 1163ms; post-provider 442ms; response true
    - active window: metadata scans 5 (243.02ms total, max 133.7ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14302ms; provider 1163ms; post-provider 442ms; unknown 11293.6ms; source agent.prepare 1628.43ms; plugins.metadata.scan 1379.97ms
  - warm: total 15135ms; pre-provider 13735ms; provider 992ms; post-provider 408ms; response true
    - active window: metadata scans 5 (293.07ms total, max 169.85ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13735ms; provider 992ms; post-provider 408ms; unknown 10726.6ms; source agent.prepare 1628.43ms; plugins.metadata.scan 1379.97ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14302 ms | 10151 ms | 4151 ms | 1163 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261211-052141-a11da3/kova-agent-cold-warm-message-2c26dd1d-kova-261211-052141-a11da3/openclaw/timeline.jsonl |
  | warm | 13735 ms | 9083 ms | 4652 ms | 992 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261211-052141-a11da3/kova-agent-cold-warm-message-2c26dd1d-kova-261211-052141-a11da3/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 12969 ms | 5164 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2759 ms | 1548 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 889 ms | 240 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 244 ms | 133 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 185 ms | 185 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 10758 ms | 4266 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2729 ms | 1578 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 737 ms | 196 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 294 ms | 170 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 184 ms | 184 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 25 ms | 25 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261211-052141-a11da3-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261211-052141-a11da3-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261211-052141-a11da3-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261211-052141-a11da3/kova-agent-cold-warm-message-2c26dd1d-kova-261211-052141-a11da3

## Target Cleanup

- Runtime: `kova-local-mxijgi17-2cg-88ec2282`
- Result: removed
- Duration: 432ms

