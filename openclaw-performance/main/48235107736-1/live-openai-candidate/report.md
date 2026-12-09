# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1214.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1524.7 MB, agent-process 1214.3 MB, status-cli 766.4 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1214.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1524.7 MB, agent-process 1214.3 MB, status-cli 766.4 MB |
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
| Run ID | `kova-261209-052241-ee96a0` |
| Generated | 2026-12-09T05:28:15.340Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1214.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1524.7 MB, agent-process 1214.3 MB, status-cli 766.4 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1214.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1524.7 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1214.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 14116ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1214.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 13536ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1214.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 14116ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1214.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 13536ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1214.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1152ms), but OpenClaw spent 14116ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1214.3 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 189.4% | 15700ms | 14957ms | 14116ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1524.7 MB | 15700ms | 14957ms | agent-process peak RSS 1214.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1524.7 MB, agent-process 1214.3 MB, status-cli 766.4 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1524.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 210.1% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1214.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 189.4% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 766.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 210.1% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 417.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 197% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261209-052241-ee96a0/kova-agent-cold-warm-message-2c26dd1d-kova-261209-052241-ee96a0
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1214.3 MB; tracked total 1524.7 MB; max CPU 189.4%; samples 42; roles command-tree 1524.7MB/210.1%, agent-process 1214.3MB/189.4%, status-cli 766.4MB/210.1%, agent-cli 417.5MB/197%
- agent: turn 15700ms; cold/warm 15700ms/14957ms; cold-warm delta 743ms; pre-provider 14116ms; provider 1152ms; metadata scans 10 (523.1ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15662.85ms; max 15700ms; pre-provider p95 14087ms
- agent CLI attribution: cold known 9920ms / unattributed 4196ms; warm known 8787ms / unattributed 4749ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 5202.02ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1214.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1524.7 MB, agent-process 1214.3 MB, status-cli 766.4 MB
  - command-tree peak RSS 1524.7 MB exceeded threshold 1400 MB
  - cold agent spent 14116ms before provider work, over threshold 10000ms
  - warm agent spent 13536ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 14116ms, over threshold 10000ms
  - warm pre-provider latency was 13536ms, over threshold 10000ms
  - cold provider was fast (1152ms), but OpenClaw spent 14116ms before provider work.
- Agent turns:
  - cold: total 15700ms; pre-provider 14116ms; provider 1152ms; post-provider 432ms; response true
    - active window: metadata scans 5 (266.15ms total, max 155.66ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14116ms; provider 1152ms; post-provider 432ms; unknown 11027.86ms; source agent.prepare 1707.96ms; plugins.metadata.scan 1380.18ms
  - warm: total 14957ms; pre-provider 13536ms; provider 979ms; post-provider 442ms; response true
    - active window: metadata scans 5 (256.95ms total, max 134.08ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13536ms; provider 979ms; post-provider 442ms; unknown 10447.86ms; source agent.prepare 1707.96ms; plugins.metadata.scan 1380.18ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14116 ms | 9920 ms | 4196 ms | 1152 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261209-052241-ee96a0/kova-agent-cold-warm-message-2c26dd1d-kova-261209-052241-ee96a0/openclaw/timeline.jsonl |
  | warm | 13536 ms | 8787 ms | 4749 ms | 979 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261209-052241-ee96a0/kova-agent-cold-warm-message-2c26dd1d-kova-261209-052241-ee96a0/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 12829 ms | 5202 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2753 ms | 1555 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 903 ms | 243 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 265 ms | 155 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 186 ms | 186 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 27 ms | 27 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 10581 ms | 4399 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2708 ms | 1572 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 805 ms | 245 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 258 ms | 134 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 189 ms | 189 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 25 ms | 25 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261209-052241-ee96a0-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261209-052241-ee96a0-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261209-052241-ee96a0-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261209-052241-ee96a0/kova-agent-cold-warm-message-2c26dd1d-kova-261209-052241-ee96a0

## Target Cleanup

- Runtime: `kova-local-mxfom3dd-2b9-3fdbde5e`
- Result: removed
- Duration: 444ms

