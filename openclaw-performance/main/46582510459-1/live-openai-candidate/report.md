# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — cold agent spent 24569ms before provider work, over threshold 10000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | cold agent spent 24569ms before provider work, over threshold 10000ms |
| Blocking findings | 6 |
| Warnings | 0 |
| Records | 1 (FAIL:1) |

## Proof Completeness

- Completeness: complete: 1
- Required obligations: 24 total, 0 missing, 0 failed
- Categories: command: 9, invariant: 12, artifact: 1, cleanup: 1, collector: 1

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261201-052605-4087dc` |
| Generated | 2026-12-01T05:34:42.151Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 24569ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1086.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 23585ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1086.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 25384ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1086.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 24569ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1086.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 23585ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1086.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1467ms), but OpenClaw spent 24569ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1086.6 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 180.3% | 26871ms | 25384ms | 24569ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1397.7 MB | 26871ms | 25384ms | cold agent spent 24569ms before provider work, over threshold 10000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1397.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 239.2% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1086.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 180.3% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 749.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 239.2% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 387.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 186.6% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261201-052605-4087dc/kova-agent-cold-warm-message-2c26dd1d-kova-261201-052605-4087dc
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1086.6 MB; tracked total 1397.7 MB; max CPU 180.3%; samples 66; roles command-tree 1397.7MB/239.2%, agent-process 1086.6MB/180.3%, status-cli 749.2MB/239.2%, agent-cli 387.4MB/186.6%
- agent: turn 26871ms; cold/warm 26871ms/25384ms; cold-warm delta 1487ms; pre-provider 24569ms; provider 1467ms; metadata scans 10 (858.53ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 26796.65ms; max 26871ms; pre-provider p95 24519.8ms
- agent CLI attribution: cold known 16470ms / unattributed 8099ms; warm known 14565ms / unattributed 9020ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 9112.49ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 24569ms before provider work, over threshold 10000ms
  - warm agent spent 23585ms before provider work, over threshold 10000ms
  - warm agent turn took 25384ms, over threshold 15000ms
  - cold pre-provider latency was 24569ms, over threshold 10000ms
  - warm pre-provider latency was 23585ms, over threshold 10000ms
  - cold provider was fast (1467ms), but OpenClaw spent 24569ms before provider work.
- Agent turns:
  - cold: total 26871ms; pre-provider 24569ms; provider 1467ms; post-provider 835ms; response true
    - active window: metadata scans 5 (419.77ms total, max 200.98ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 24569ms; provider 1467ms; post-provider 835ms; unknown 20015.68ms; source agent.prepare 2450.48ms; plugins.metadata.scan 2102.84ms
  - warm: total 25384ms; pre-provider 23585ms; provider 1016ms; post-provider 783ms; response true
    - active window: metadata scans 5 (438.76ms total, max 228.24ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 23585ms; provider 1016ms; post-provider 783ms; unknown 19031.68ms; source agent.prepare 2450.48ms; plugins.metadata.scan 2102.84ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 24569 ms | 16470 ms | 8099 ms | 1467 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261201-052605-4087dc/kova-agent-cold-warm-message-2c26dd1d-kova-261201-052605-4087dc/openclaw/timeline.jsonl |
  | warm | 23585 ms | 14565 ms | 9020 ms | 1016 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261201-052605-4087dc/kova-agent-cold-warm-message-2c26dd1d-kova-261201-052605-4087dc/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 21975 ms | 9112 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4341 ms | 2622 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1309 ms | 325 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 421 ms | 201 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 267 ms | 267 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 47 ms | 47 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 17822 ms | 7788 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4573 ms | 2778 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1142 ms | 280 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 439 ms | 229 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 267 ms | 267 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 43 ms | 43 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261201-052605-4087dc-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261201-052605-4087dc-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261201-052605-4087dc-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261201-052605-4087dc/kova-agent-cold-warm-message-2c26dd1d-kova-261201-052605-4087dc

## Target Cleanup

- Runtime: `kova-local-mx497nnu-2ib-4f30fb6d`
- Result: removed
- Duration: 3609ms

