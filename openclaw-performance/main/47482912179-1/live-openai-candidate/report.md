# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — cold agent spent 19597ms before provider work, over threshold 10000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | cold agent spent 19597ms before provider work, over threshold 10000ms |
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
| Run ID | `kova-261205-051905-a214c4` |
| Generated | 2026-12-05T05:26:17.485Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 19597ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1056.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 18153ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1056.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 20106ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1056.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 19597ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1056.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 18153ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1056.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1092ms), but OpenClaw spent 19597ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1056.5 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 168.4% | 22030ms | 20106ms | 19597ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1368.6 MB | 22030ms | 20106ms | cold agent spent 19597ms before provider work, over threshold 10000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1368.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 227.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1056.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 168.4% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 718.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 227.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 432.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 140.9% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261205-051905-a214c4/kova-agent-cold-warm-message-2c26dd1d-kova-261205-051905-a214c4
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1056.5 MB; tracked total 1368.6 MB; max CPU 168.4%; samples 54; roles command-tree 1368.6MB/227.8%, agent-process 1056.5MB/168.4%, status-cli 718.4MB/227.8%, agent-cli 432.9MB/140.9%
- agent: turn 22030ms; cold/warm 22030ms/20106ms; cold-warm delta 1924ms; pre-provider 19597ms; provider 1092ms; metadata scans 10 (666.7ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 21933.8ms; max 22030ms; pre-provider p95 19524.8ms
- agent CLI attribution: cold known 13084ms / unattributed 6513ms; warm known 11327ms / unattributed 6826ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 7454.99ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 19597ms before provider work, over threshold 10000ms
  - warm agent spent 18153ms before provider work, over threshold 10000ms
  - warm agent turn took 20106ms, over threshold 15000ms
  - cold pre-provider latency was 19597ms, over threshold 10000ms
  - warm pre-provider latency was 18153ms, over threshold 10000ms
  - cold provider was fast (1092ms), but OpenClaw spent 19597ms before provider work.
- Agent turns:
  - cold: total 22030ms; pre-provider 19597ms; provider 1092ms; post-provider 1341ms; response true
    - active window: metadata scans 5 (325.62ms total, max 149.75ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 19597ms; provider 1092ms; post-provider 1341ms; unknown 16128.11ms; source agent.prepare 1767.92ms; plugins.metadata.scan 1700.97ms
  - warm: total 20106ms; pre-provider 18153ms; provider 1001ms; post-provider 952ms; response true
    - active window: metadata scans 5 (341.08ms total, max 163.28ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 18153ms; provider 1001ms; post-provider 952ms; unknown 14684.11ms; source agent.prepare 1767.92ms; plugins.metadata.scan 1700.97ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 19597 ms | 13084 ms | 6513 ms | 1092 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261205-051905-a214c4/kova-agent-cold-warm-message-2c26dd1d-kova-261205-051905-a214c4/openclaw/timeline.jsonl |
  | warm | 18153 ms | 11327 ms | 6826 ms | 1001 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261205-051905-a214c4/kova-agent-cold-warm-message-2c26dd1d-kova-261205-051905-a214c4/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 17474 ms | 7455 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3479 ms | 1847 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 965 ms | 248 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 326 ms | 150 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 235 ms | 235 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 35 ms | 35 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 14571 ms | 6412 ms |
  | warm | `agent.startup` | `agent.startup` x8 | 8 | 0 | 3228 ms | 1896 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 802 ms | 215 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 341 ms | 163 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 226 ms | 226 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 33 ms | 33 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261205-051905-a214c4-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261205-051905-a214c4-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261205-051905-a214c4-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261205-051905-a214c4/kova-agent-cold-warm-message-2c26dd1d-kova-261205-051905-a214c4

## Target Cleanup

- Runtime: `kova-local-mx9yq25n-2al-72507d7d`
- Result: removed
- Duration: 6967ms

