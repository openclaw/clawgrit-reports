# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1710.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1710.7 MB, gateway-tree 1415.7 MB, command-tree 739 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1710.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1710.7 MB, gateway-tree 1415.7 MB, command-tree 739 MB |
| Blocking findings | 4 |
| Warnings | 0 |
| Records | 2 (FAIL:2) |

## Proof Completeness

- Completeness: complete: 2
- Required obligations: 120 total, 0 missing, 0 failed
- Categories: command: 102, artifact: 2, cleanup: 2, collector: 2, invariant: 12

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261205-051835-5d8c57` |
| Generated | 2026-12-05T05:35:26.677Z |
| Mode | execution |
| Target | `local-build:/home/runner/work/openclaw/openclaw` |
| Platform | linux 7.0.0-1018-aws (x64) · v24.22.1 |
| Repeat / parallel | 1 / 1 |
| Auth | mock (openai) |
| Network frontage | port |

## Coverage

| Field | Value |
|---|---:|
| Records | 2 |
| Scenarios | 2 |
| States | 2 |
| FAIL | 2 |

## Findings

| Severity | Area | Scenario | Finding | Evidence |
|---|---|---|---|---|
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1710.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1710.7 MB, gateway-tree 1415.7 MB, command-tree 739 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 1879 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process max CPU interval \[277.4%, 307.3%\] crosses threshold 300%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1238.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 16994ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1238.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 15519ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1238.6 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 1879ms | 1710.7MB | n/a | 253.7% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 307.3% | 16114ms | 16994ms | 14678ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 1879ms | 1710.7 MB | 2206.6 MB | n/a | n/a | gateway peak RSS 1710.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1710.7 MB, gateway-tree 1415.7 MB, command-tree 739 MB |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1554.2 MB | 16114ms | 16994ms | agent-process max CPU interval \[277.4%, 307.3%\] crosses threshold 300%; CPU measurement is inconclusive |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1710.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 253.7% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1481.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 415.9% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1095 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 415.9% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1415.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 311.2% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 1238.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 307.3% (scenario agent-cold-warm-message/mock-openai-provider)
- tool-runtime: RSS 62.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 307.3% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 602.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 254.7% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 487.5 MB (scenario gateway-performance/many-bundled-plugins); CPU 223.4% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1952.3 MB | 432% | 1311.8 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1854.5 MB | 1094.3% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261205-051835-5d8c57/kova-gateway-performance-man-d48bd949-kova-261205-051835-5d8c57
Measurements:
- startup: listening 1ms; health 1879ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 128ms; post-ready p95 3ms; failures 20; final failures 0; slowest startup-sample/cold-start 129ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1710.7 MB; tracked total 2206.6 MB; max CPU 253.7%; samples 163; roles gateway 1710.7MB/253.7%, command-tree 739MB/389.9%, gateway-tree 1415.7MB/311.2%, status-cli 739MB/342.1%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3402.3ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - gateway peak RSS 1710.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1710.7 MB, gateway-tree 1415.7 MB, command-tree 739 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261205-051835-5d8c57/kova-agent-cold-warm-message-2c26dd1d-kova-261205-051835-5d8c57
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1238.6 MB; tracked total 1554.2 MB; max CPU 307.3%; samples 173; roles command-tree 1481.3MB/415.9%, agent-process 1238.6MB/307.3%, status-cli 1095MB/415.9%, agent-cli 390MB/224.7%; performance thresholds skipped 17 (instrumented)
- agent: turn 16994ms; cold/warm 16114ms/16994ms; cold-warm delta 0ms; pre-provider 15519ms; provider 1ms; metadata scans 5 (404.81ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 16950ms; max 16994ms; pre-provider p95 15476.95ms
- agent CLI attribution: cold known 9662ms / unattributed 5016ms; warm known 10162ms / unattributed 5357ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 2933.92ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - agent-process max CPU interval \[277.4%, 307.3%\] crosses threshold 300%; CPU measurement is inconclusive
  - warm agent turn took 16994ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 15519ms before provider work.
- Agent turns:
  - cold: total 16114ms; pre-provider 14678ms; provider 3ms; post-provider 1433ms; response true
    - active window: metadata scans 3 (268.29ms total, max 135.04ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14678ms; provider 3ms; post-provider 1433ms; unknown 8602.14ms; source agent.prepare 5405.12ms; plugins.metadata.scan 670.74ms
  - warm: total 16994ms; pre-provider 15519ms; provider 1ms; post-provider 1474ms; response true
    - active window: metadata scans 2 (136.52ms total, max 123.86ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 15519ms; provider 1ms; post-provider 1474ms; unknown 9443.14ms; source agent.prepare 5405.12ms; plugins.metadata.scan 670.74ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14678 ms | 9662 ms | 5016 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261205-051835-5d8c57/kova-agent-cold-warm-message-2c26dd1d-kova-261205-051835-5d8c57/openclaw/timeline.jsonl |
  | warm | 15519 ms | 10162 ms | 5357 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261205-051835-5d8c57/kova-agent-cold-warm-message-2c26dd1d-kova-261205-051835-5d8c57/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5573 ms | 1712 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4368 ms | 2074 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2823 ms | 842 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 277 ms | 277 ms |
  | cold | `plugins.metadata.scan` | `startup`, `cli.command-startup` x2 | 3 | 0 | 269 ms | 135 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 43 ms | 43 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 5419 ms | 2934 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 5189 ms | 1925 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2581 ms | 797 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 312 ms | 312 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 137 ms | 124 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 45 ms | 45 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261205-051835-5d8c57-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261205-051835-5d8c57-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261205-051835-5d8c57-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261205-051835-5d8c57/kova-gateway-performance-man-d48bd949-kova-261205-051835-5d8c57
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261205-051835-5d8c57/kova-agent-cold-warm-message-2c26dd1d-kova-261205-051835-5d8c57

## Target Cleanup

- Runtime: `kova-local-mx9ypezh-2aq-66512d5c`
- Result: removed
- Duration: 478ms

