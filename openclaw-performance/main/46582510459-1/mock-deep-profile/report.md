# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261201-052614-18f1af' took 18875ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261201-052614-18f1af' took 18875ms, over threshold 15000ms |
| Blocking findings | 5 |
| Warnings | 0 |
| Records | 2 (FAIL:2) |

## Proof Completeness

- Completeness: complete: 2
- Required obligations: 120 total, 0 missing, 0 failed
- Categories: command: 102, artifact: 2, cleanup: 2, collector: 2, invariant: 12

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261201-052614-18f1af` |
| Generated | 2026-12-01T05:46:15.826Z |
| Mode | execution |
| Target | `local-build:/home/runner/work/openclaw/openclaw` |
| Platform | linux 7.0.0-1020-azure (x64) · v24.22.1 |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261201-052614-18f1af' took 18875ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2715 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1748.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1748.4 MB, gateway-tree 1404.6 MB, command-tree 809.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2715 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | 2 event-loop delay signals found | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2715 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 23590ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1171.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 21590ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1171.8 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2715ms | 1748.4MB | n/a | 316.4% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 286.6% | 23271ms | 23590ms | 21152ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2715ms | 1748.4 MB | 2282.2 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261201-052614-18f1af' took 18875ms, over threshold 15000ms |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1488.3 MB | 23271ms | 23590ms | warm agent turn took 23590ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1748.4 MB (scenario gateway-performance/many-bundled-plugins); CPU 316.4% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1414.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 419.2% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1100.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 373.2% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1404.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 355.7% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 1171.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 286.6% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 632.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 239% (scenario gateway-performance/many-bundled-plugins)
- tool-runtime: RSS 29 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 286.6% (scenario agent-cold-warm-message/mock-openai-provider)
- plugin-cli: RSS 458.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 203.7% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1832.9 MB | 442.2% | 1306.7 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1872.6 MB | 467% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261201-052614-18f1af/kova-gateway-performance-man-d48bd949-kova-261201-052614-18f1af
Measurements:
- startup: listening 2ms; health 2715ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 4
- health: startup p95 172ms; post-ready p95 2ms; failures 25; final failures 0; slowest startup-sample/warm-restart 277ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1748.4 MB; tracked total 2282.2 MB; max CPU 316.4%; samples 207; roles gateway 1748.4MB/316.4%, command-tree 809.7MB/373.2%, gateway-tree 1404.6MB/355.7%, status-cli 809.7MB/373.2%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 4256.74ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261201-052614-18f1af' took 18875ms, over threshold 15000ms
  - gateway peak RSS 1748.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1748.4 MB, gateway-tree 1404.6 MB, command-tree 809.7 MB
  - 2 event-loop delay signals found

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261201-052614-18f1af/kova-agent-cold-warm-message-2c26dd1d-kova-261201-052614-18f1af
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1171.8 MB; tracked total 1488.3 MB; max CPU 286.6%; samples 243; roles command-tree 1414.6MB/419.2%, agent-process 1171.8MB/286.6%, status-cli 1100.8MB/365.1%, agent-cli 427MB/242.1%; performance thresholds skipped 17 (instrumented)
- agent: turn 23590ms; cold/warm 23271ms/23590ms; cold-warm delta 0ms; pre-provider 21590ms; provider 1ms; metadata scans 7 (561.56ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 23574.05ms; max 23590ms; pre-provider p95 21568.1ms
- agent CLI attribution: cold known 13463ms / unattributed 7689ms; warm known 13873ms / unattributed 7717ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 4604.23ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - warm agent turn took 23590ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 21590ms before provider work.
- Agent turns:
  - cold: total 23271ms; pre-provider 21152ms; provider 3ms; post-provider 2116ms; response true
    - active window: metadata scans 4 (367.86ms total, max 172.84ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 21152ms; provider 3ms; post-provider 2116ms; unknown 12402.07ms; source agent.prepare 7867.47ms; plugins.metadata.scan 882.46ms
  - warm: total 23590ms; pre-provider 21590ms; provider 1ms; post-provider 1999ms; response true
    - active window: metadata scans 3 (193.7ms total, max 147.15ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 21590ms; provider 1ms; post-provider 1999ms; unknown 12840.07ms; source agent.prepare 7867.47ms; plugins.metadata.scan 882.46ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 21152 ms | 13463 ms | 7689 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261201-052614-18f1af/kova-agent-cold-warm-message-2c26dd1d-kova-261201-052614-18f1af/openclaw/timeline.jsonl |
  | warm | 21590 ms | 13873 ms | 7717 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261201-052614-18f1af/kova-agent-cold-warm-message-2c26dd1d-kova-261201-052614-18f1af/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 6937 ms | 1846 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 6451 ms | 2932 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 4262 ms | 1260 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 379 ms | 379 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 367 ms | 172 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 69 ms | 69 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 8025 ms | 4604 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5634 ms | 1887 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 3606 ms | 1236 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 370 ms | 370 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 194 ms | 147 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 63 ms | 63 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261201-052614-18f1af-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261201-052614-18f1af-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261201-052614-18f1af-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261201-052614-18f1af/kova-gateway-performance-man-d48bd949-kova-261201-052614-18f1af
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261201-052614-18f1af/kova-agent-cold-warm-message-2c26dd1d-kova-261201-052614-18f1af

## Target Cleanup

- Runtime: `kova-local-mx497uom-2cr-2910d373`
- Result: removed
- Duration: 6284ms

