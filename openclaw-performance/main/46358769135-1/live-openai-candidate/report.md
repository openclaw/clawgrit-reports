# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — cold agent spent 14787ms before provider work, over threshold 10000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | cold agent spent 14787ms before provider work, over threshold 10000ms |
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
| Run ID | `kova-261130-052202-fdad6f` |
| Generated | 2026-11-30T05:27:21.374Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1405.7 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1094.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 14787ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1094.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 14498ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1094.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 16099ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1094.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 14787ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1094.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 14498ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1094.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1199ms), but OpenClaw spent 14787ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1094.4 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 165% | 16623ms | 16099ms | 14787ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1405.7 MB | 16623ms | 16099ms | command-tree peak RSS 1405.7 MB exceeded threshold 1400 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1405.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 189.6% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1094.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 165% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 652.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 180.7% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 420.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 147.7% (scenario agent-cold-warm-message/mock-openai-provider)
- package-manager: RSS 57.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 125.1% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261130-052202-fdad6f/kova-agent-cold-warm-message-2c26dd1d-kova-261130-052202-fdad6f
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1094.4 MB; tracked total 1405.7 MB; max CPU 165%; samples 44; roles command-tree 1405.7MB/189.6%, agent-process 1094.4MB/165%, status-cli 652.5MB/180.7%, agent-cli 420.6MB/147.7%
- agent: turn 16623ms; cold/warm 16623ms/16099ms; cold-warm delta 524ms; pre-provider 14787ms; provider 1199ms; metadata scans 10 (510.91ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 16596.8ms; max 16623ms; pre-provider p95 14772.55ms
- agent CLI attribution: cold known 9964ms / unattributed 4823ms; warm known 9297ms / unattributed 5201ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 5575.55ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - command-tree peak RSS 1405.7 MB exceeded threshold 1400 MB
  - cold agent spent 14787ms before provider work, over threshold 10000ms
  - warm agent spent 14498ms before provider work, over threshold 10000ms
  - warm agent turn took 16099ms, over threshold 15000ms
  - cold pre-provider latency was 14787ms, over threshold 10000ms
  - warm pre-provider latency was 14498ms, over threshold 10000ms
  - cold provider was fast (1199ms), but OpenClaw spent 14787ms before provider work.
- Agent turns:
  - cold: total 16623ms; pre-provider 14787ms; provider 1199ms; post-provider 637ms; response true
    - active window: metadata scans 5 (248.78ms total, max 110.56ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14787ms; provider 1199ms; post-provider 637ms; unknown 12143.93ms; source agent.prepare 1365.13ms; plugins.metadata.scan 1277.94ms
  - warm: total 16099ms; pre-provider 14498ms; provider 959ms; post-provider 642ms; response true
    - active window: metadata scans 5 (262.13ms total, max 119.38ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14498ms; provider 959ms; post-provider 642ms; unknown 11854.93ms; source agent.prepare 1365.13ms; plugins.metadata.scan 1277.94ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14787 ms | 9964 ms | 4823 ms | 1199 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261130-052202-fdad6f/kova-agent-cold-warm-message-2c26dd1d-kova-261130-052202-fdad6f/openclaw/timeline.jsonl |
  | warm | 14498 ms | 9297 ms | 5201 ms | 959 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261130-052202-fdad6f/kova-agent-cold-warm-message-2c26dd1d-kova-261130-052202-fdad6f/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 13322 ms | 5575 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2637 ms | 1566 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 737 ms | 173 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 249 ms | 111 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 227 ms | 227 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 24 ms | 24 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 12154 ms | 4757 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2493 ms | 1523 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 630 ms | 159 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 261 ms | 120 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 222 ms | 222 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 23 ms | 23 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261130-052202-fdad6f-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261130-052202-fdad6f-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261130-052202-fdad6f-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261130-052202-fdad6f/kova-agent-cold-warm-message-2c26dd1d-kova-261130-052202-fdad6f

## Target Cleanup

- Runtime: `kova-local-mx2tml1d-2c9-371726ee`
- Result: removed
- Duration: 5493ms

