# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1711.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1711.7 MB, gateway-tree 1361.9 MB, command-tree 817.2 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1711.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1711.7 MB, gateway-tree 1361.9 MB, command-tree 817.2 MB |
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
| Run ID | `kova-261213-052225-568c94` |
| Generated | 2026-12-13T05:43:34.222Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1711.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1711.7 MB, gateway-tree 1361.9 MB, command-tree 817.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2263 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway max CPU interval \[227.9%, 1093.8%\] crosses threshold 340%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2263 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree max CPU interval \[243.8%, 1093.8%\] crosses threshold 360%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2263 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 16584ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1221.2 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 15030ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1221.2 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2263ms | 1711.7MB | n/a | 1093.8% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 299.1% | 15985ms | 16584ms | 14394ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2263ms | 1711.7 MB | 2181.1 MB | n/a | n/a | gateway peak RSS 1711.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1711.7 MB, gateway-tree 1361.9 MB, command-tree 817.2 MB |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1536.2 MB | 15985ms | 16584ms | warm agent turn took 16584ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1711.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 1093.8% (scenario gateway-performance/many-bundled-plugins)
- uncategorized: RSS 601.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 1143.1% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1463.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 441.9% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1361.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 1093.8% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 1221.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 299.1% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1054 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 383.8% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 495.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 193.4% (scenario gateway-performance/many-bundled-plugins)
- tool-runtime: RSS 61.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 299.1% (scenario agent-cold-warm-message/mock-openai-provider)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1856.5 MB | 437.8% | 1272.1 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1805.3 MB | 1120% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261213-052225-568c94/kova-gateway-performance-man-d48bd949-kova-261213-052225-568c94
Measurements:
- startup: listening 2ms; health 2263ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 201ms; post-ready p95 3ms; failures 25; final failures 0; slowest startup-sample/warm-restart 256ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1711.7 MB; tracked total 2181.1 MB; max CPU 1093.8%; samples 161; roles gateway 1711.7MB/1093.8%, uncategorized 601.2MB/1143.1%, gateway-tree 1361.9MB/1093.8%, command-tree 817.2MB/361.9%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2513.97ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - gateway peak RSS 1711.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1711.7 MB, gateway-tree 1361.9 MB, command-tree 817.2 MB
  - gateway max CPU interval \[227.9%, 1093.8%\] crosses threshold 340%; CPU measurement is inconclusive
  - gateway-tree max CPU interval \[243.8%, 1093.8%\] crosses threshold 360%; CPU measurement is inconclusive

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261213-052225-568c94/kova-agent-cold-warm-message-2c26dd1d-kova-261213-052225-568c94
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1221.2 MB; tracked total 1536.2 MB; max CPU 299.1%; samples 171; roles command-tree 1463.1MB/441.9%, agent-process 1221.2MB/299.1%, status-cli 1054MB/383.8%, agent-cli 401.8MB/238.4%; performance thresholds skipped 17 (instrumented)
- agent: turn 16584ms; cold/warm 15985ms/16584ms; cold-warm delta 0ms; pre-provider 15030ms; provider 1ms; metadata scans 5 (385.06ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 16554.05ms; max 16584ms; pre-provider p95 14998.2ms
- agent CLI attribution: cold known 9771ms / unattributed 4623ms; warm known 10030ms / unattributed 5000ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 2970.37ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - warm agent turn took 16584ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 15030ms before provider work.
- Agent turns:
  - cold: total 15985ms; pre-provider 14394ms; provider 3ms; post-provider 1588ms; response true
    - active window: metadata scans 3 (244.24ms total, max 119.26ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14394ms; provider 3ms; post-provider 1588ms; unknown 7849.45ms; source agent.prepare 5857.21ms; plugins.metadata.scan 687.34ms
  - warm: total 16584ms; pre-provider 15030ms; provider 1ms; post-provider 1553ms; response true
    - active window: metadata scans 2 (140.82ms total, max 126.13ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 15030ms; provider 1ms; post-provider 1553ms; unknown 8485.45ms; source agent.prepare 5857.21ms; plugins.metadata.scan 687.34ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14394 ms | 9771 ms | 4623 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261213-052225-568c94/kova-agent-cold-warm-message-2c26dd1d-kova-261213-052225-568c94/openclaw/timeline.jsonl |
  | warm | 15030 ms | 10030 ms | 5000 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261213-052225-568c94/kova-agent-cold-warm-message-2c26dd1d-kova-261213-052225-568c94/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5666 ms | 1729 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4390 ms | 2089 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 3150 ms | 910 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 308 ms | 308 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 245 ms | 119 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 48 ms | 48 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 5412 ms | 2970 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 5151 ms | 1897 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2710 ms | 784 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 312 ms | 312 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 141 ms | 126 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 45 ms | 45 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261213-052225-568c94-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261213-052225-568c94-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261213-052225-568c94-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261213-052225-568c94/kova-gateway-performance-man-d48bd949-kova-261213-052225-568c94
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261213-052225-568c94/kova-agent-cold-warm-message-2c26dd1d-kova-261213-052225-568c94

## Target Cleanup

- Runtime: `kova-local-mxled5nf-2dr-9826cdf4`
- Result: removed
- Duration: 440ms

