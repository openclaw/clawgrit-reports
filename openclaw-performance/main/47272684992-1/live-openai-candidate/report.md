# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — cold agent spent 25413ms before provider work, over threshold 10000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | cold agent spent 25413ms before provider work, over threshold 10000ms |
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
| Run ID | `kova-261204-051939-94fe5d` |
| Generated | 2026-12-04T05:27:57.256Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1412.9 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1102 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 25413ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1102 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 24025ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1102 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 25888ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1102 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 25413ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1102 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 24025ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1102 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1216ms), but OpenClaw spent 25413ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1102 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 169.7% | 27514ms | 25888ms | 25413ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1412.9 MB | 27514ms | 25888ms | command-tree peak RSS 1412.9 MB exceeded threshold 1400 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1412.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 235.7% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1102 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 169.7% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 740 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 235.7% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 429.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 169% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261204-051939-94fe5d/kova-agent-cold-warm-message-2c26dd1d-kova-261204-051939-94fe5d
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1102 MB; tracked total 1412.9 MB; max CPU 169.7%; samples 67; roles command-tree 1412.9MB/235.7%, agent-process 1102MB/169.7%, status-cli 740MB/235.7%, agent-cli 429.6MB/169%
- agent: turn 27514ms; cold/warm 27514ms/25888ms; cold-warm delta 1626ms; pre-provider 25413ms; provider 1216ms; metadata scans 10 (874.43ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 27432.7ms; max 27514ms; pre-provider p95 25343.6ms
- agent CLI attribution: cold known 17139ms / unattributed 8274ms; warm known 15088ms / unattributed 8937ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 9936.59ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - command-tree peak RSS 1412.9 MB exceeded threshold 1400 MB
  - cold agent spent 25413ms before provider work, over threshold 10000ms
  - warm agent spent 24025ms before provider work, over threshold 10000ms
  - warm agent turn took 25888ms, over threshold 15000ms
  - cold pre-provider latency was 25413ms, over threshold 10000ms
  - warm pre-provider latency was 24025ms, over threshold 10000ms
  - cold provider was fast (1216ms), but OpenClaw spent 25413ms before provider work.
- Agent turns:
  - cold: total 27514ms; pre-provider 25413ms; provider 1216ms; post-provider 885ms; response true
    - active window: metadata scans 5 (424.15ms total, max 203.3ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 25413ms; provider 1216ms; post-provider 885ms; unknown 20634.28ms; source agent.prepare 2490.62ms; plugins.metadata.scan 2288.1ms
  - warm: total 25888ms; pre-provider 24025ms; provider 999ms; post-provider 864ms; response true
    - active window: metadata scans 5 (450.28ms total, max 224.81ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 24025ms; provider 999ms; post-provider 864ms; unknown 19246.28ms; source agent.prepare 2490.62ms; plugins.metadata.scan 2288.1ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 25413 ms | 17139 ms | 8274 ms | 1216 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261204-051939-94fe5d/kova-agent-cold-warm-message-2c26dd1d-kova-261204-051939-94fe5d/openclaw/timeline.jsonl |
  | warm | 24025 ms | 15088 ms | 8937 ms | 999 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261204-051939-94fe5d/kova-agent-cold-warm-message-2c26dd1d-kova-261204-051939-94fe5d/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 23355 ms | 9937 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4274 ms | 2490 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1317 ms | 321 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 424 ms | 203 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 317 ms | 317 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 48 ms | 48 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 18953 ms | 8313 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4468 ms | 2629 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1173 ms | 300 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 452 ms | 225 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 314 ms | 314 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 46 ms | 46 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261204-051939-94fe5d-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261204-051939-94fe5d-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261204-051939-94fe5d-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261204-051939-94fe5d/kova-agent-cold-warm-message-2c26dd1d-kova-261204-051939-94fe5d

## Target Cleanup

- Runtime: `kova-local-mx8jax9p-2g8-c75e7c5a`
- Result: removed
- Duration: 3752ms

