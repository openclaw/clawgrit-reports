# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — cold agent spent 24374ms before provider work, over threshold 10000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | cold agent spent 24374ms before provider work, over threshold 10000ms |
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
| Run ID | `kova-261202-052450-60e62b` |
| Generated | 2026-12-02T05:32:55.998Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 24374ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1076.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 22488ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1076.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 24507ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1076.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 24374ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1076.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 22488ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1076.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1491ms), but OpenClaw spent 24374ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1076.3 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 181.5% | 26640ms | 24507ms | 24374ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1366.2 MB | 26640ms | 24507ms | cold agent spent 24374ms before provider work, over threshold 10000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1366.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 254.6% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1076.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 181.5% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 733.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 254.6% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 387.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 190.4% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261202-052450-60e62b/kova-agent-cold-warm-message-2c26dd1d-kova-261202-052450-60e62b
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1076.3 MB; tracked total 1366.2 MB; max CPU 181.5%; samples 64; roles command-tree 1366.2MB/254.6%, agent-process 1076.3MB/181.5%, status-cli 733.4MB/254.6%, agent-cli 387.5MB/190.4%
- agent: turn 26640ms; cold/warm 26640ms/24507ms; cold-warm delta 2133ms; pre-provider 24374ms; provider 1491ms; metadata scans 10 (831.78ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 26533.35ms; max 26640ms; pre-provider p95 24279.7ms
- agent CLI attribution: cold known 16537ms / unattributed 7837ms; warm known 14117ms / unattributed 8371ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 9723.18ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 24374ms before provider work, over threshold 10000ms
  - warm agent spent 22488ms before provider work, over threshold 10000ms
  - warm agent turn took 24507ms, over threshold 15000ms
  - cold pre-provider latency was 24374ms, over threshold 10000ms
  - warm pre-provider latency was 22488ms, over threshold 10000ms
  - cold provider was fast (1491ms), but OpenClaw spent 24374ms before provider work.
- Agent turns:
  - cold: total 26640ms; pre-provider 24374ms; provider 1491ms; post-provider 775ms; response true
    - active window: metadata scans 5 (408.89ms total, max 192.5ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 24374ms; provider 1491ms; post-provider 775ms; unknown 19816.66ms; source agent.prepare 2388ms; plugins.metadata.scan 2169.34ms
  - warm: total 24507ms; pre-provider 22488ms; provider 1250ms; post-provider 769ms; response true
    - active window: metadata scans 5 (422.89ms total, max 207.64ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 22488ms; provider 1250ms; post-provider 769ms; unknown 17930.66ms; source agent.prepare 2388ms; plugins.metadata.scan 2169.34ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 24374 ms | 16537 ms | 7837 ms | 1491 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261202-052450-60e62b/kova-agent-cold-warm-message-2c26dd1d-kova-261202-052450-60e62b/openclaw/timeline.jsonl |
  | warm | 22488 ms | 14117 ms | 8371 ms | 1250 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261202-052450-60e62b/kova-agent-cold-warm-message-2c26dd1d-kova-261202-052450-60e62b/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 22731 ms | 9723 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4038 ms | 2344 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1253 ms | 305 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 409 ms | 192 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 310 ms | 310 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 44 ms | 44 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 17637 ms | 7747 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4163 ms | 2455 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1133 ms | 274 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 422 ms | 207 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 306 ms | 306 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 45 ms | 45 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261202-052450-60e62b-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261202-052450-60e62b-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261202-052450-60e62b-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261202-052450-60e62b/kova-agent-cold-warm-message-2c26dd1d-kova-261202-052450-60e62b

## Target Cleanup

- Runtime: `kova-local-mx5olwe7-2em-3cf496ed`
- Result: removed
- Duration: 3618ms

