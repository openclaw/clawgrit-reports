# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1290.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1602.7 MB, agent-process 1290.5 MB, status-cli 737.6 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1290.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1602.7 MB, agent-process 1290.5 MB, status-cli 737.6 MB |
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
| Run ID | `kova-261214-052454-f2c9d4` |
| Generated | 2026-12-14T05:35:37.872Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1290.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1602.7 MB, agent-process 1290.5 MB, status-cli 737.6 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1290.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1602.7 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1290.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 14095ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1290.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 13394ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1290.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 14095ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1290.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 13394ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1290.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (928ms), but OpenClaw spent 14095ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1290.5 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 169.3% | 15482ms | 14946ms | 14095ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1602.7 MB | 15482ms | 14946ms | agent-process peak RSS 1290.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1602.7 MB, agent-process 1290.5 MB, status-cli 737.6 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1602.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 215.5% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1290.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 169.3% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 737.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 215.5% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 426.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 163.6% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261214-052454-f2c9d4/kova-agent-cold-warm-message-2c26dd1d-kova-261214-052454-f2c9d4
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1290.5 MB; tracked total 1602.7 MB; max CPU 169.3%; samples 42; roles command-tree 1602.7MB/215.5%, agent-process 1290.5MB/169.3%, status-cli 737.6MB/215.5%, agent-cli 426.8MB/163.6%
- agent: turn 15482ms; cold/warm 15482ms/14946ms; cold-warm delta 536ms; pre-provider 14095ms; provider 928ms; metadata scans 10 (525.06ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15455.2ms; max 15482ms; pre-provider p95 14059.95ms
- agent CLI attribution: cold known 9956ms / unattributed 4139ms; warm known 8799ms / unattributed 4595ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 5275.11ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1290.5 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1602.7 MB, agent-process 1290.5 MB, status-cli 737.6 MB
  - command-tree peak RSS 1602.7 MB exceeded threshold 1400 MB
  - cold agent spent 14095ms before provider work, over threshold 10000ms
  - warm agent spent 13394ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 14095ms, over threshold 10000ms
  - warm pre-provider latency was 13394ms, over threshold 10000ms
  - cold provider was fast (928ms), but OpenClaw spent 14095ms before provider work.
- Agent turns:
  - cold: total 15482ms; pre-provider 14095ms; provider 928ms; post-provider 459ms; response true
    - active window: metadata scans 5 (251.67ms total, max 137.98ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14095ms; provider 928ms; post-provider 459ms; unknown 10877.54ms; source agent.prepare 1824.46ms; plugins.metadata.scan 1393ms
  - warm: total 14946ms; pre-provider 13394ms; provider 1087ms; post-provider 465ms; response true
    - active window: metadata scans 5 (273.39ms total, max 145.43ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13394ms; provider 1087ms; post-provider 465ms; unknown 10176.54ms; source agent.prepare 1824.46ms; plugins.metadata.scan 1393ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14095 ms | 9956 ms | 4139 ms | 928 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261214-052454-f2c9d4/kova-agent-cold-warm-message-2c26dd1d-kova-261214-052454-f2c9d4/openclaw/timeline.jsonl |
  | warm | 13394 ms | 8799 ms | 4595 ms | 1087 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261214-052454-f2c9d4/kova-agent-cold-warm-message-2c26dd1d-kova-261214-052454-f2c9d4/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 12844 ms | 5275 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2780 ms | 1612 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 928 ms | 219 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 251 ms | 138 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 191 ms | 191 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 10374 ms | 4429 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2837 ms | 1650 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 896 ms | 205 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 274 ms | 146 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 193 ms | 193 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 27 ms | 27 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261214-052454-f2c9d4-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261214-052454-f2c9d4-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261214-052454-f2c9d4-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261214-052454-f2c9d4/kova-agent-cold-warm-message-2c26dd1d-kova-261214-052454-f2c9d4

## Target Cleanup

- Runtime: `kova-local-mxmtw748-2el-30a3993a`
- Result: removed
- Duration: 465ms

