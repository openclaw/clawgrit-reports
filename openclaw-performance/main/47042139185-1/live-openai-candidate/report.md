# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — cold agent spent 19967ms before provider work, over threshold 10000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | cold agent spent 19967ms before provider work, over threshold 10000ms |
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
| Run ID | `kova-261203-052606-44ddae` |
| Generated | 2026-12-03T05:32:45.077Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1445.2 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1137.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 19967ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1137.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 18321ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1137.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 20663ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1137.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 19967ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1137.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 18321ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1137.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1481ms), but OpenClaw spent 19967ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1137.6 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 167.1% | 22601ms | 20663ms | 19967ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1445.2 MB | 22601ms | 20663ms | command-tree peak RSS 1445.2 MB exceeded threshold 1400 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1445.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 221.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1137.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 167.1% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 735.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 221.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 425.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 105.6% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261203-052606-44ddae/kova-agent-cold-warm-message-2c26dd1d-kova-261203-052606-44ddae
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1137.6 MB; tracked total 1445.2 MB; max CPU 167.1%; samples 55; roles command-tree 1445.2MB/221.8%, agent-process 1137.6MB/167.1%, status-cli 735.2MB/221.8%, agent-cli 425.3MB/105.6%
- agent: turn 22601ms; cold/warm 22601ms/20663ms; cold-warm delta 1938ms; pre-provider 19967ms; provider 1481ms; metadata scans 10 (678.39ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 22504.1ms; max 22601ms; pre-provider p95 19884.7ms
- agent CLI attribution: cold known 13279ms / unattributed 6688ms; warm known 11410ms / unattributed 6911ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 7340.11ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - command-tree peak RSS 1445.2 MB exceeded threshold 1400 MB
  - cold agent spent 19967ms before provider work, over threshold 10000ms
  - warm agent spent 18321ms before provider work, over threshold 10000ms
  - warm agent turn took 20663ms, over threshold 15000ms
  - cold pre-provider latency was 19967ms, over threshold 10000ms
  - warm pre-provider latency was 18321ms, over threshold 10000ms
  - cold provider was fast (1481ms), but OpenClaw spent 19967ms before provider work.
- Agent turns:
  - cold: total 22601ms; pre-provider 19967ms; provider 1481ms; post-provider 1153ms; response true
    - active window: metadata scans 5 (329.56ms total, max 149.27ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 19967ms; provider 1481ms; post-provider 1153ms; unknown 16508.92ms; source agent.prepare 1735.41ms; plugins.metadata.scan 1722.67ms
  - warm: total 20663ms; pre-provider 18321ms; provider 1412ms; post-provider 930ms; response true
    - active window: metadata scans 5 (348.83ms total, max 172.66ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 18321ms; provider 1412ms; post-provider 930ms; unknown 14862.92ms; source agent.prepare 1735.41ms; plugins.metadata.scan 1722.67ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 19967 ms | 13279 ms | 6688 ms | 1481 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261203-052606-44ddae/kova-agent-cold-warm-message-2c26dd1d-kova-261203-052606-44ddae/openclaw/timeline.jsonl |
  | warm | 18321 ms | 11410 ms | 6911 ms | 1412 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261203-052606-44ddae/kova-agent-cold-warm-message-2c26dd1d-kova-261203-052606-44ddae/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 17275 ms | 7340 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3843 ms | 2546 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 908 ms | 219 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 331 ms | 150 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 233 ms | 233 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 34 ms | 34 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 14566 ms | 6181 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3148 ms | 1943 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 828 ms | 222 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 349 ms | 173 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 235 ms | 235 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 32 ms | 32 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261203-052606-44ddae-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261203-052606-44ddae-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261203-052606-44ddae-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261203-052606-44ddae/kova-agent-cold-warm-message-2c26dd1d-kova-261203-052606-44ddae

## Target Cleanup

- Runtime: `kova-local-mx743dqp-2ar-a104bf6f`
- Result: removed
- Duration: 6465ms

