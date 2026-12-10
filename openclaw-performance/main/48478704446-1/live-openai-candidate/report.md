# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1151.9 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1463.3 MB, agent-process 1151.9 MB, status-cli 794.1 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1151.9 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1463.3 MB, agent-process 1151.9 MB, status-cli 794.1 MB |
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
| Run ID | `kova-261210-052224-b1e10c` |
| Generated | 2026-12-10T05:28:04.109Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1151.9 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1463.3 MB, agent-process 1151.9 MB, status-cli 794.1 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1151.9 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1463.3 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1151.9 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 14231ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1151.9 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 13252ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1151.9 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 14231ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1151.9 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 13252ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1151.9 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1102ms), but OpenClaw spent 14231ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1151.9 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 172.9% | 15785ms | 14905ms | 14231ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1463.3 MB | 15785ms | 14905ms | agent-process peak RSS 1151.9 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1463.3 MB, agent-process 1151.9 MB, status-cli 794.1 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1463.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 210.1% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1151.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 172.9% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 794.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 210.1% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 397.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 178.3% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261210-052224-b1e10c/kova-agent-cold-warm-message-2c26dd1d-kova-261210-052224-b1e10c
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1151.9 MB; tracked total 1463.3 MB; max CPU 172.9%; samples 42; roles command-tree 1463.3MB/210.1%, agent-process 1151.9MB/172.9%, status-cli 794.1MB/210.1%, agent-cli 397.8MB/178.3%
- agent: turn 15785ms; cold/warm 15785ms/14905ms; cold-warm delta 880ms; pre-provider 14231ms; provider 1102ms; metadata scans 10 (510.29ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15741ms; max 15785ms; pre-provider p95 14182.05ms
- agent CLI attribution: cold known 10012ms / unattributed 4219ms; warm known 8551ms / unattributed 4701ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 5184ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1151.9 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1463.3 MB, agent-process 1151.9 MB, status-cli 794.1 MB
  - command-tree peak RSS 1463.3 MB exceeded threshold 1400 MB
  - cold agent spent 14231ms before provider work, over threshold 10000ms
  - warm agent spent 13252ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 14231ms, over threshold 10000ms
  - warm pre-provider latency was 13252ms, over threshold 10000ms
  - cold provider was fast (1102ms), but OpenClaw spent 14231ms before provider work.
- Agent turns:
  - cold: total 15785ms; pre-provider 14231ms; provider 1102ms; post-provider 452ms; response true
    - active window: metadata scans 5 (242.18ms total, max 130.21ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14231ms; provider 1102ms; post-provider 452ms; unknown 11191.48ms; source agent.prepare 1688.29ms; plugins.metadata.scan 1351.23ms
  - warm: total 14905ms; pre-provider 13252ms; provider 1214ms; post-provider 439ms; response true
    - active window: metadata scans 5 (268.11ms total, max 143.49ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13252ms; provider 1214ms; post-provider 439ms; unknown 10212.48ms; source agent.prepare 1688.29ms; plugins.metadata.scan 1351.23ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14231 ms | 10012 ms | 4219 ms | 1102 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261210-052224-b1e10c/kova-agent-cold-warm-message-2c26dd1d-kova-261210-052224-b1e10c/openclaw/timeline.jsonl |
  | warm | 13252 ms | 8551 ms | 4701 ms | 1214 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261210-052224-b1e10c/kova-agent-cold-warm-message-2c26dd1d-kova-261210-052224-b1e10c/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 12791 ms | 5184 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2767 ms | 1559 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 921 ms | 246 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 243 ms | 131 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 189 ms | 189 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 25 ms | 25 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 10120 ms | 4325 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2754 ms | 1608 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 767 ms | 203 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 269 ms | 144 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 186 ms | 186 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261210-052224-b1e10c-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261210-052224-b1e10c-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261210-052224-b1e10c-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261210-052224-b1e10c/kova-agent-cold-warm-message-2c26dd1d-kova-261210-052224-b1e10c

## Target Cleanup

- Runtime: `kova-local-mxh41kzl-2ck-bae87af9`
- Result: removed
- Duration: 454ms

