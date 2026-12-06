# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — cold agent spent 20772ms before provider work, over threshold 10000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | cold agent spent 20772ms before provider work, over threshold 10000ms |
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
| Run ID | `kova-261206-051946-99ebb3` |
| Generated | 2026-12-06T05:26:37.130Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 20772ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1087.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 20246ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1087.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 22342ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1087.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 20772ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1087.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 20246ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1087.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1094ms), but OpenClaw spent 20772ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1087.8 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 163.2% | 22888ms | 22342ms | 20772ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1394.7 MB | 22888ms | 22342ms | cold agent spent 20772ms before provider work, over threshold 10000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1394.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 216.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1087.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 163.2% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 733.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 216.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 441.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 95.5% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261206-051946-99ebb3/kova-agent-cold-warm-message-2c26dd1d-kova-261206-051946-99ebb3
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1087.8 MB; tracked total 1394.7 MB; max CPU 163.2%; samples 57; roles command-tree 1394.7MB/216.8%, agent-process 1087.8MB/163.2%, status-cli 733.8MB/216.8%, agent-cli 441.5MB/95.5%
- agent: turn 22888ms; cold/warm 22888ms/22342ms; cold-warm delta 546ms; pre-provider 20772ms; provider 1094ms; metadata scans 10 (690.2ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 22860.7ms; max 22888ms; pre-provider p95 20745.7ms
- agent CLI attribution: cold known 14037ms / unattributed 6735ms; warm known 11833ms / unattributed 8413ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 7598.61ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 20772ms before provider work, over threshold 10000ms
  - warm agent spent 20246ms before provider work, over threshold 10000ms
  - warm agent turn took 22342ms, over threshold 15000ms
  - cold pre-provider latency was 20772ms, over threshold 10000ms
  - warm pre-provider latency was 20246ms, over threshold 10000ms
  - cold provider was fast (1094ms), but OpenClaw spent 20772ms before provider work.
- Agent turns:
  - cold: total 22888ms; pre-provider 20772ms; provider 1094ms; post-provider 1022ms; response true
    - active window: metadata scans 5 (335.62ms total, max 169.34ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 20772ms; provider 1094ms; post-provider 1022ms; unknown 17220.38ms; source agent.prepare 1815.52ms; plugins.metadata.scan 1736.1ms
  - warm: total 22342ms; pre-provider 20246ms; provider 1090ms; post-provider 1006ms; response true
    - active window: metadata scans 5 (354.58ms total, max 175.06ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 20246ms; provider 1090ms; post-provider 1006ms; unknown 16694.38ms; source agent.prepare 1815.52ms; plugins.metadata.scan 1736.1ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 20772 ms | 14037 ms | 6735 ms | 1094 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261206-051946-99ebb3/kova-agent-cold-warm-message-2c26dd1d-kova-261206-051946-99ebb3/openclaw/timeline.jsonl |
  | warm | 20246 ms | 11833 ms | 8413 ms | 1090 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261206-051946-99ebb3/kova-agent-cold-warm-message-2c26dd1d-kova-261206-051946-99ebb3/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 17807 ms | 7599 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4298 ms | 2971 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 964 ms | 249 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 335 ms | 169 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 246 ms | 246 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 35 ms | 35 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 15106 ms | 6670 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3425 ms | 2063 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 854 ms | 211 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 355 ms | 175 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 247 ms | 247 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 32 ms | 32 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261206-051946-99ebb3-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261206-051946-99ebb3-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261206-051946-99ebb3-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261206-051946-99ebb3/kova-agent-cold-warm-message-2c26dd1d-kova-261206-051946-99ebb3

## Target Cleanup

- Runtime: `kova-local-mxbe6sho-2ar-3938f05f`
- Result: removed
- Duration: 6415ms

