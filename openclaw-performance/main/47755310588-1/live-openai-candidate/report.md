# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1155.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1469.8 MB, agent-process 1155.4 MB, status-cli 774.7 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1155.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1469.8 MB, agent-process 1155.4 MB, status-cli 774.7 MB |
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
| Run ID | `kova-261207-052255-b5719c` |
| Generated | 2026-12-07T05:30:46.178Z |
| Mode | execution |
| Target | `local-build:/home/runner/work/openclaw/openclaw` |
| Platform | linux 7.0.0-1020-azure (x64) · v24.22.1 |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1155.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1469.8 MB, agent-process 1155.4 MB, status-cli 774.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1155.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1469.8 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1155.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 20387ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1155.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 17952ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1155.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 19985ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1155.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 20387ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1155.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 17952ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1155.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1030ms), but OpenClaw spent 20387ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1155.4 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 168.6% | 22385ms | 19985ms | 20387ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1469.8 MB | 22385ms | 19985ms | agent-process peak RSS 1155.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1469.8 MB, agent-process 1155.4 MB, status-cli 774.7 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1469.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 198.6% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1155.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 168.6% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 774.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 198.6% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 419.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 146% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261207-052255-b5719c/kova-agent-cold-warm-message-2c26dd1d-kova-261207-052255-b5719c
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1155.4 MB; tracked total 1469.8 MB; max CPU 168.6%; samples 55; roles command-tree 1469.8MB/198.6%, agent-process 1155.4MB/168.6%, status-cli 774.7MB/198.6%, agent-cli 419.2MB/146%
- agent: turn 22385ms; cold/warm 22385ms/19985ms; cold-warm delta 2400ms; pre-provider 20387ms; provider 1030ms; metadata scans 10 (669.29ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 22265ms; max 22385ms; pre-provider p95 20265.25ms
- agent CLI attribution: cold known 14168ms / unattributed 6219ms; warm known 11527ms / unattributed 6425ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 7131.67ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1155.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1469.8 MB, agent-process 1155.4 MB, status-cli 774.7 MB
  - command-tree peak RSS 1469.8 MB exceeded threshold 1400 MB
  - cold agent spent 20387ms before provider work, over threshold 10000ms
  - warm agent spent 17952ms before provider work, over threshold 10000ms
  - warm agent turn took 19985ms, over threshold 15000ms
  - cold pre-provider latency was 20387ms, over threshold 10000ms
  - warm pre-provider latency was 17952ms, over threshold 10000ms
  - cold provider was fast (1030ms), but OpenClaw spent 20387ms before provider work.
- Agent turns:
  - cold: total 22385ms; pre-provider 20387ms; provider 1030ms; post-provider 968ms; response true
    - active window: metadata scans 5 (322.79ms total, max 176.21ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 20387ms; provider 1030ms; post-provider 968ms; unknown 16321.86ms; source agent.prepare 2295.51ms; plugins.metadata.scan 1769.63ms
  - warm: total 19985ms; pre-provider 17952ms; provider 1129ms; post-provider 904ms; response true
    - active window: metadata scans 5 (346.5ms total, max 184.17ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 17952ms; provider 1129ms; post-provider 904ms; unknown 13886.86ms; source agent.prepare 2295.51ms; plugins.metadata.scan 1769.63ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 20387 ms | 14168 ms | 6219 ms | 1030 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261207-052255-b5719c/kova-agent-cold-warm-message-2c26dd1d-kova-261207-052255-b5719c/openclaw/timeline.jsonl |
  | warm | 17952 ms | 11527 ms | 6425 ms | 1129 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261207-052255-b5719c/kova-agent-cold-warm-message-2c26dd1d-kova-261207-052255-b5719c/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 17258 ms | 7131 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4506 ms | 3033 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1260 ms | 355 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 323 ms | 176 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 252 ms | 252 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 33 ms | 33 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 13845 ms | 5924 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3591 ms | 2130 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1036 ms | 247 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 347 ms | 184 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 250 ms | 250 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 35 ms | 35 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261207-052255-b5719c-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261207-052255-b5719c-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261207-052255-b5719c-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261207-052255-b5719c/kova-agent-cold-warm-message-2c26dd1d-kova-261207-052255-b5719c

## Target Cleanup

- Runtime: `kova-local-mxctqp4w-2it-a650fd8c`
- Result: removed
- Duration: 6633ms

