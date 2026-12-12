# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — agent-process peak RSS 1182.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1494.5 MB, agent-process 1182.3 MB, status-cli 764.1 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | agent-process peak RSS 1182.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1494.5 MB, agent-process 1182.3 MB, status-cli 764.1 MB |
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
| Run ID | `kova-261212-052217-97adcc` |
| Generated | 2026-12-12T05:33:04.072Z |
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
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process peak RSS 1182.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1494.5 MB, agent-process 1182.3 MB, status-cli 764.1 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | command-tree peak RSS 1494.5 MB exceeded threshold 1400 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold agent spent 14073ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 13552ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 15091ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold pre-provider latency was 14073ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 13552ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | cold provider was fast (1004ms), but OpenClaw spent 14073ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1182.3 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 215.4% | 15596ms | 15091ms | 14073ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1494.5 MB | 15596ms | 15091ms | agent-process peak RSS 1182.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1494.5 MB, agent-process 1182.3 MB, status-cli 764.1 MB |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- command-tree: RSS 1494.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 224.5% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 415.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 224.5% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1182.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 215.4% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 764.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 214.4% (scenario agent-cold-warm-message/mock-openai-provider)

## Selected Sample Details

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261212-052217-97adcc/kova-agent-cold-warm-message-2c26dd1d-kova-261212-052217-97adcc
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1182.3 MB; tracked total 1494.5 MB; max CPU 215.4%; samples 43; roles command-tree 1494.5MB/224.5%, agent-cli 415.7MB/224.5%, agent-process 1182.3MB/215.4%, status-cli 764.1MB/214.4%
- agent: turn 15596ms; cold/warm 15596ms/15091ms; cold-warm delta 505ms; pre-provider 14073ms; provider 1004ms; metadata scans 10 (523.73ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15570.75ms; max 15596ms; pre-provider p95 14046.95ms
- agent CLI attribution: cold known 9869ms / unattributed 4204ms; warm known 8709ms / unattributed 4843ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 5260.52ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - agent-process peak RSS 1182.3 MB exceeded threshold 1150 MB; observed role agent-process; top RSS roles: command-tree 1494.5 MB, agent-process 1182.3 MB, status-cli 764.1 MB
  - command-tree peak RSS 1494.5 MB exceeded threshold 1400 MB
  - cold agent spent 14073ms before provider work, over threshold 10000ms
  - warm agent spent 13552ms before provider work, over threshold 10000ms
  - warm agent turn took 15091ms, over threshold 15000ms
  - cold pre-provider latency was 14073ms, over threshold 10000ms
  - warm pre-provider latency was 13552ms, over threshold 10000ms
  - cold provider was fast (1004ms), but OpenClaw spent 14073ms before provider work.
- Agent turns:
  - cold: total 15596ms; pre-provider 14073ms; provider 1004ms; post-provider 519ms; response true
    - active window: metadata scans 5 (250.49ms total, max 136.66ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14073ms; provider 1004ms; post-provider 519ms; unknown 10889ms; source agent.prepare 1820.93ms; plugins.metadata.scan 1363.07ms
  - warm: total 15091ms; pre-provider 13552ms; provider 1097ms; post-provider 442ms; response true
    - active window: metadata scans 5 (273.24ms total, max 147.12ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13552ms; provider 1097ms; post-provider 442ms; unknown 10368ms; source agent.prepare 1820.93ms; plugins.metadata.scan 1363.07ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14073 ms | 9869 ms | 4204 ms | 1004 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261212-052217-97adcc/kova-agent-cold-warm-message-2c26dd1d-kova-261212-052217-97adcc/openclaw/timeline.jsonl |
  | warm | 13552 ms | 8709 ms | 4843 ms | 1097 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261212-052217-97adcc/kova-agent-cold-warm-message-2c26dd1d-kova-261212-052217-97adcc/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 12764 ms | 5261 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2740 ms | 1587 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 943 ms | 229 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 252 ms | 137 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 191 ms | 191 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 28 ms | 28 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 10284 ms | 4392 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2806 ms | 1629 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 878 ms | 203 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3, `agent.startup` x2 | 5 | 0 | 273 ms | 147 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 191 ms | 191 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 27 ms | 27 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261212-052217-97adcc-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261212-052217-97adcc-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/live-openai-candidate/kova-261212-052217-97adcc-diagnostic.summary.json
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/live-openai-candidate/artifacts/kova-261212-052217-97adcc/kova-agent-cold-warm-message-2c26dd1d-kova-261212-052217-97adcc

## Target Cleanup

- Runtime: `kova-local-mxjyx4pm-2d5-87ae55c0`
- Result: removed
- Duration: 462ms

