# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — cold agent spent 13756ms before provider work, over threshold 10000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | cold agent spent 13756ms before provider work, over threshold 10000ms |
| Blocking findings | 5 |
| Warnings | 0 |
| Records | 1 (FAIL:1) |

## Proof Completeness

- Completeness: complete: 1
- Required obligations: 24 total, 0 missing, 0 failed
- Categories: command: 9, invariant: 12, artifact: 1, cleanup: 1, collector: 1

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261208-051922-a66e11` |
| Generated | 2026-12-08T05:24:54.845Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 13756ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1103.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 13010ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1103.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 13756ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1103.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 13010ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1103.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1151ms), but OpenClaw spent 13756ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1103.6 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 165.3% | 15340ms | 14806ms | 13756ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1398.6 MB | 15340ms | 14806ms | cold agent spent 13756ms before provider work, over threshold 10000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1398.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 212.1% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1103.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 165.3% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 827.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 212.1% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 419.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 120% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261208-051922-a66e11/kova-agent-cold-warm-message-2c26dd1d-kova-261208-051922-a66e11
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1103.6 MB; tracked total 1398.6 MB; max CPU 165.3%; samples 41; roles command-tree 1398.6MB/212.1%, agent-process 1103.6MB/165.3%, status-cli 827.4MB/212.1%, agent-cli 419.4MB/120%
- agent: turn 15340ms; cold/warm 15340ms/14806ms; cold-warm delta 534ms; pre-provider 13756ms; provider 1151ms; metadata scans 10 (506.45ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15313.3ms; max 15340ms; pre-provider p95 13718.7ms
- agent CLI attribution: cold known 9656ms / unattributed 4100ms; warm known 8391ms / unattributed 4619ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 5061.68ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 13756ms before provider work, over threshold 10000ms
  - warm agent spent 13010ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 13756ms, over threshold 10000ms
  - warm pre-provider latency was 13010ms, over threshold 10000ms
  - cold provider was fast (1151ms), but OpenClaw spent 13756ms before provider work.
- Agent turns:
  - cold: total 15340ms; pre-provider 13756ms; provider 1151ms; post-provider 433ms; response true
    - active window: metadata scans 5 (241.88ms total, max 134ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13756ms; provider 1151ms; post-provider 433ms; unknown 10711.25ms; source agent.prepare 1700.9ms; plugins.metadata.scan 1343.85ms
  - warm: total 14806ms; pre-provider 13010ms; provider 1362ms; post-provider 434ms; response true
    - active window: metadata scans 5 (264.57ms total, max 140.34ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13010ms; provider 1362ms; post-provider 434ms; unknown 9965.25ms; source agent.prepare 1700.9ms; plugins.metadata.scan 1343.85ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 13756 ms | 9656 ms | 4100 ms | 1151 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261208-051922-a66e11/kova-agent-cold-warm-message-2c26dd1d-kova-261208-051922-a66e11/openclaw/timeline.jsonl |
  | warm | 13010 ms | 8391 ms | 4619 ms | 1362 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261208-051922-a66e11/kova-agent-cold-warm-message-2c26dd1d-kova-261208-051922-a66e11/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 12353 ms | 5061 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2663 ms | 1524 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 969 ms | 265 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 242 ms | 134 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 187 ms | 187 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 9921 ms | 4238 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2728 ms | 1584 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 732 ms | 192 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 263 ms | 140 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 182 ms | 182 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 24 ms | 24 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261208-051922-a66e11-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261208-051922-a66e11-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261208-051922-a66e11-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261208-051922-a66e11/kova-agent-cold-warm-message-2c26dd1d-kova-261208-051922-a66e11

## Target Cleanup

- Runtime: `kova-local-mxe91z8w-2bf-9051f787`
- Result: removed
- Duration: 441ms

