# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1274.2 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1587.2 MB, agent-process 1274.2 MB, status-cli 768.7 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1274.2 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1587.2 MB, agent-process 1274.2 MB, status-cli 768.7 MB |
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
| Run ID | `kova-261215-052341-4aaecd` |
| Generated | 2026-12-15T05:34:36.807Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1274.2 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1587.2 MB, agent-process 1274.2 MB, status-cli 768.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1274.2 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1587.2 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1274.2 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 13914ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1274.2 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 13228ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1274.2 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 15098ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1274.2 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 13914ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1274.2 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 13228ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1274.2 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1203ms), but OpenClaw spent 13914ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1274.2 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 170.8% | 15560ms | 15098ms | 13914ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1587.2 MB | 15560ms | 15098ms | agent-process peak RSS 1274.2 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1587.2 MB, agent-process 1274.2 MB, status-cli 768.7 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1587.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 213% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1274.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 170.8% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 768.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 213% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 419.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 173.9% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261215-052341-4aaecd/kova-agent-cold-warm-message-2c26dd1d-kova-261215-052341-4aaecd
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1274.2 MB; tracked total 1587.2 MB; max CPU 170.8%; samples 43; roles command-tree 1587.2MB/213%, agent-process 1274.2MB/170.8%, status-cli 768.7MB/213%, agent-cli 419.4MB/173.9%
- agent: turn 15560ms; cold/warm 15560ms/15098ms; cold-warm delta 462ms; pre-provider 13914ms; provider 1203ms; metadata scans 10 (512.7ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15536.9ms; max 15560ms; pre-provider p95 13879.7ms
- agent CLI attribution: cold known 9819ms / unattributed 4095ms; warm known 8515ms / unattributed 4713ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 5194.77ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1274.2 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1587.2 MB, agent-process 1274.2 MB, status-cli 768.7 MB
  - command-tree peak RSS 1587.2 MB exceeded threshold 1400 MB
  - cold agent spent 13914ms before provider work, over threshold 10000ms
  - warm agent spent 13228ms before provider work, over threshold 10000ms
  - warm agent turn took 15098ms, over threshold 15000ms
  - cold pre-provider latency was 13914ms, over threshold 10000ms
  - warm pre-provider latency was 13228ms, over threshold 10000ms
  - cold provider was fast (1203ms), but OpenClaw spent 13914ms before provider work.
- Agent turns:
  - cold: total 15560ms; pre-provider 13914ms; provider 1203ms; post-provider 443ms; response true
    - active window: metadata scans 5 (247.05ms total, max 136.44ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13914ms; provider 1203ms; post-provider 443ms; unknown 10842.45ms; source agent.prepare 1705.93ms; plugins.metadata.scan 1365.62ms
  - warm: total 15098ms; pre-provider 13228ms; provider 1445ms; post-provider 425ms; response true
    - active window: metadata scans 5 (265.65ms total, max 143.18ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13228ms; provider 1445ms; post-provider 425ms; unknown 10156.45ms; source agent.prepare 1705.93ms; plugins.metadata.scan 1365.62ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 13914 ms | 9819 ms | 4095 ms | 1203 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261215-052341-4aaecd/kova-agent-cold-warm-message-2c26dd1d-kova-261215-052341-4aaecd/openclaw/timeline.jsonl |
  | warm | 13228 ms | 8515 ms | 4713 ms | 1445 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261215-052341-4aaecd/kova-agent-cold-warm-message-2c26dd1d-kova-261215-052341-4aaecd/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 12635 ms | 5195 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2824 ms | 1598 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 848 ms | 216 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 246 ms | 137 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 193 ms | 193 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 25 ms | 25 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 10084 ms | 4297 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2780 ms | 1605 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 861 ms | 204 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 265 ms | 143 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 190 ms | 190 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261215-052341-4aaecd-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261215-052341-4aaecd-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261215-052341-4aaecd-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261215-052341-4aaecd/kova-agent-cold-warm-message-2c26dd1d-kova-261215-052341-4aaecd

## Target Cleanup

- Runtime: `kova-local-mxo9ahym-2bz-6539fa02`
- Result: removed
- Duration: 433ms

