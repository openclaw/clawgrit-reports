# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1233.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1534.6 MB, agent-process 1233.4 MB, status-cli 735.2 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1233.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1534.6 MB, agent-process 1233.4 MB, status-cli 735.2 MB |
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
| Run ID | `kova-261216-051918-c5de29` |
| Generated | 2026-12-16T05:30:09.305Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1233.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1534.6 MB, agent-process 1233.4 MB, status-cli 735.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1233.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1534.6 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1233.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 13578ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1233.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 12895ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1233.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 13578ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1233.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 12895ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1233.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1097ms), but OpenClaw spent 13578ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1233.4 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 159.7% | 15120ms | 14263ms | 13578ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1534.6 MB | 15120ms | 14263ms | agent-process peak RSS 1233.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1534.6 MB, agent-process 1233.4 MB, status-cli 735.2 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1534.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 216.2% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1233.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 159.7% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 735.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 216.2% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 402.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 63.1% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261216-051918-c5de29/kova-agent-cold-warm-message-2c26dd1d-kova-261216-051918-c5de29
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1233.4 MB; tracked total 1534.6 MB; max CPU 159.7%; samples 42; roles command-tree 1534.6MB/216.2%, agent-process 1233.4MB/159.7%, status-cli 735.2MB/216.2%, agent-cli 402.8MB/63.1%
- agent: turn 15120ms; cold/warm 15120ms/14263ms; cold-warm delta 857ms; pre-provider 13578ms; provider 1097ms; metadata scans 10 (488.2ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15077.15ms; max 15120ms; pre-provider p95 13543.85ms
- agent CLI attribution: cold known 9646ms / unattributed 3932ms; warm known 8512ms / unattributed 4383ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 4966.35ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1233.4 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1534.6 MB, agent-process 1233.4 MB, status-cli 735.2 MB
  - command-tree peak RSS 1534.6 MB exceeded threshold 1400 MB
  - cold agent spent 13578ms before provider work, over threshold 10000ms
  - warm agent spent 12895ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 13578ms, over threshold 10000ms
  - warm pre-provider latency was 12895ms, over threshold 10000ms
  - cold provider was fast (1097ms), but OpenClaw spent 13578ms before provider work.
- Agent turns:
  - cold: total 15120ms; pre-provider 13578ms; provider 1097ms; post-provider 445ms; response true
    - active window: metadata scans 5 (234.68ms total, max 114.36ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13578ms; provider 1097ms; post-provider 445ms; unknown 10585.94ms; source agent.prepare 1653.55ms; plugins.metadata.scan 1338.51ms
  - warm: total 14263ms; pre-provider 12895ms; provider 921ms; post-provider 447ms; response true
    - active window: metadata scans 5 (253.52ms total, max 130.23ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 12895ms; provider 921ms; post-provider 447ms; unknown 9902.94ms; source agent.prepare 1653.55ms; plugins.metadata.scan 1338.51ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 13578 ms | 9646 ms | 3932 ms | 1097 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261216-051918-c5de29/kova-agent-cold-warm-message-2c26dd1d-kova-261216-051918-c5de29/openclaw/timeline.jsonl |
  | warm | 12895 ms | 8512 ms | 4383 ms | 921 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261216-051918-c5de29/kova-agent-cold-warm-message-2c26dd1d-kova-261216-051918-c5de29/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 12184 ms | 4967 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2785 ms | 1615 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 866 ms | 218 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 256 ms | 256 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 236 ms | 115 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 9725 ms | 4105 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2903 ms | 1657 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 788 ms | 215 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 261 ms | 261 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 254 ms | 131 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 31 ms | 31 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261216-051918-c5de29-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261216-051918-c5de29-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261216-051918-c5de29-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261216-051918-c5de29/kova-agent-cold-warm-message-2c26dd1d-kova-261216-051918-c5de29

## Target Cleanup

- Runtime: `kova-local-mxpokpeb-2bk-e81c61e5`
- Result: removed
- Duration: 477ms

