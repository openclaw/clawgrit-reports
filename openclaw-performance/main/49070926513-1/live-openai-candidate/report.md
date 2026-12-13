# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1182.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1474.6 MB, agent-process 1182.4 MB, status-cli 813.1 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1182.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1474.6 MB, agent-process 1182.4 MB, status-cli 813.1 MB |
| Blocking findings | 8 |
| Warnings | 0 |
| Records | 1 (FAIL:1) |

## Proof Completeness

- Completeness: complete: 1
- Required obligations: 24 total, 0 missing, 0 failed
- Categories: command: 9, invariant: 12, artifact: 1, cleanup: 1, collector: 1

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261213-052215-754ab5` |
| Generated | 2026-12-13T05:32:56.872Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1182.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1474.6 MB, agent-process 1182.4 MB, status-cli 813.1 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1474.6 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 13918ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 13590ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 15248ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 13918ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 13590ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (950ms), but OpenClaw spent 13918ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.4 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 170.2% | 15320ms | 15248ms | 13918ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1474.6 MB | 15320ms | 15248ms | agent-process peak RSS 1182.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1474.6 MB, agent-process 1182.4 MB, status-cli 813.1 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1474.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 213.6% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1182.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 170.2% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 813.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 213.6% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 432.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 104.7% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261213-052215-754ab5/kova-agent-cold-warm-message-2c26dd1d-kova-261213-052215-754ab5
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1182.4 MB; tracked total 1474.6 MB; max CPU 170.2%; samples 43; roles command-tree 1474.6MB/213.6%, agent-process 1182.4MB/170.2%, status-cli 813.1MB/213.6%, agent-cli 432.4MB/104.7%
- agent: turn 15320ms; cold/warm 15320ms/15248ms; cold-warm delta 72ms; pre-provider 13918ms; provider 950ms; metadata scans 10 (495.61ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15316.4ms; max 15320ms; pre-provider p95 13901.6ms
- agent CLI attribution: cold known 9753ms / unattributed 4165ms; warm known 8908ms / unattributed 4682ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 5204.72ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1182.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1474.6 MB, agent-process 1182.4 MB, status-cli 813.1 MB
  - command-tree peak RSS 1474.6 MB exceeded threshold 1400 MB
  - cold agent spent 13918ms before provider work, over threshold 10000ms
  - warm agent spent 13590ms before provider work, over threshold 10000ms
  - warm agent turn took 15248ms, over threshold 15000ms
  - cold pre-provider latency was 13918ms, over threshold 10000ms
  - warm pre-provider latency was 13590ms, over threshold 10000ms
  - cold provider was fast (950ms), but OpenClaw spent 13918ms before provider work.
- Agent turns:
  - cold: total 15320ms; pre-provider 13918ms; provider 950ms; post-provider 452ms; response true
    - active window: metadata scans 5 (242.47ms total, max 133.64ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13918ms; provider 950ms; post-provider 452ms; unknown 10883.07ms; source agent.prepare 1716.57ms; plugins.metadata.scan 1318.36ms
  - warm: total 15248ms; pre-provider 13590ms; provider 1251ms; post-provider 407ms; response true
    - active window: metadata scans 5 (253.14ms total, max 138.07ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13590ms; provider 1251ms; post-provider 407ms; unknown 10555.07ms; source agent.prepare 1716.57ms; plugins.metadata.scan 1318.36ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 13918 ms | 9753 ms | 4165 ms | 950 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261213-052215-754ab5/kova-agent-cold-warm-message-2c26dd1d-kova-261213-052215-754ab5/openclaw/timeline.jsonl |
  | warm | 13590 ms | 8908 ms | 4682 ms | 1251 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261213-052215-754ab5/kova-agent-cold-warm-message-2c26dd1d-kova-261213-052215-754ab5/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 12653 ms | 5204 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2677 ms | 1550 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 902 ms | 212 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 243 ms | 134 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 190 ms | 190 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 10951 ms | 4320 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2701 ms | 1565 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 816 ms | 200 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 254 ms | 138 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 184 ms | 184 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 25 ms | 25 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261213-052215-754ab5-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261213-052215-754ab5-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261213-052215-754ab5-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261213-052215-754ab5/kova-agent-cold-warm-message-2c26dd1d-kova-261213-052215-754ab5

## Target Cleanup

- Runtime: `kova-local-mxlecxt9-2dc-2f272247`
- Result: removed
- Duration: 425ms

