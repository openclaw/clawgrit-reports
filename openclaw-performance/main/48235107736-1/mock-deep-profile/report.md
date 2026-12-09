# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261209-052252-d322ca' took 16465ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261209-052252-d322ca' took 16465ms, over threshold 15000ms |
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
| Run ID | `kova-261209-052252-d322ca` |
| Generated | 2026-12-09T05:42:04.052Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261209-052252-d322ca' took 16465ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2258 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1733.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1733.7 MB, gateway-tree 1364 MB, command-tree 805.9 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2258 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process max CPU interval \[293.4%, 316.9%\] crosses threshold 300%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1187.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 22836ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1187.8 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 20751ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1187.8 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2258ms | 1733.7MB | n/a | 264.3% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 316.9% | 21603ms | 22836ms | 19542ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2258ms | 1733.7 MB | 2238.9 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261209-052252-d322ca' took 16465ms, over threshold 15000ms |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1506.4 MB | 21603ms | 22836ms | agent-process max CPU interval \[293.4%, 316.9%\] crosses threshold 300%; CPU measurement is inconclusive |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1733.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 264.3% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1432.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 394.9% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1089.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 394.9% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1364 MB (scenario gateway-performance/many-bundled-plugins); CPU 313.1% (scenario gateway-performance/many-bundled-plugins)
- tool-runtime: RSS 32.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 341.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1187.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 316.9% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 595.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 235.6% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 504 MB (scenario gateway-performance/many-bundled-plugins); CPU 201.3% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1796.4 MB | 429.6% | 1272.2 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1742.1 MB | 461.6% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261209-052252-d322ca/kova-gateway-performance-man-d48bd949-kova-261209-052252-d322ca
Measurements:
- startup: listening 2ms; health 2258ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 169ms; post-ready p95 2ms; failures 22; final failures 0; slowest startup-sample/warm-restart 255ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1733.7 MB; tracked total 2238.9 MB; max CPU 264.3%; samples 196; roles gateway 1733.7MB/264.3%, command-tree 805.9MB/374.9%, gateway-tree 1364MB/313.1%, status-cli 805.9MB/374.9%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3343.46ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261209-052252-d322ca' took 16465ms, over threshold 15000ms
  - gateway peak RSS 1733.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1733.7 MB, gateway-tree 1364 MB, command-tree 805.9 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261209-052252-d322ca/kova-agent-cold-warm-message-2c26dd1d-kova-261209-052252-d322ca
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1187.8 MB; tracked total 1506.4 MB; max CPU 316.9%; samples 230; roles command-tree 1432.7MB/394.9%, agent-process 1187.8MB/316.9%, status-cli 1089.5MB/394.9%, tool-runtime 32.3MB/341.8%; performance thresholds skipped 17 (instrumented)
- agent: turn 22836ms; cold/warm 21603ms/22836ms; cold-warm delta 0ms; pre-provider 20751ms; provider 1ms; metadata scans 5 (456.02ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 22774.35ms; max 22836ms; pre-provider p95 20690.55ms
- agent CLI attribution: cold known 13181ms / unattributed 6361ms; warm known 13703ms / unattributed 7048ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 3927.54ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - agent-process max CPU interval \[293.4%, 316.9%\] crosses threshold 300%; CPU measurement is inconclusive
  - warm agent turn took 22836ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 20751ms before provider work.
- Agent turns:
  - cold: total 21603ms; pre-provider 19542ms; provider 4ms; post-provider 2057ms; response true
    - active window: metadata scans 3 (293.5ms total, max 140.99ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 19542ms; provider 4ms; post-provider 2057ms; unknown 11085.36ms; source agent.prepare 7646.82ms; plugins.metadata.scan 809.82ms
  - warm: total 22836ms; pre-provider 20751ms; provider 1ms; post-provider 2084ms; response true
    - active window: metadata scans 2 (162.52ms total, max 145.06ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 20751ms; provider 1ms; post-provider 2084ms; unknown 12294.36ms; source agent.prepare 7646.82ms; plugins.metadata.scan 809.82ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 19542 ms | 13181 ms | 6361 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261209-052252-d322ca/kova-agent-cold-warm-message-2c26dd1d-kova-261209-052252-d322ca/openclaw/timeline.jsonl |
  | warm | 20751 ms | 13703 ms | 7048 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261209-052252-d322ca/kova-agent-cold-warm-message-2c26dd1d-kova-261209-052252-d322ca/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 7061 ms | 2141 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 6025 ms | 2851 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 4186 ms | 1342 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 440 ms | 440 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 293 ms | 141 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 65 ms | 65 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 7603 ms | 3928 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 6394 ms | 2383 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 3458 ms | 1130 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 380 ms | 380 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 162 ms | 145 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 66 ms | 66 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261209-052252-d322ca-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261209-052252-d322ca-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261209-052252-d322ca-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261209-052252-d322ca/kova-gateway-performance-man-d48bd949-kova-261209-052252-d322ca
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261209-052252-d322ca/kova-agent-cold-warm-message-2c26dd1d-kova-261209-052252-d322ca

## Target Cleanup

- Runtime: `kova-local-mxfombj9-2at-42c657bb`
- Result: removed
- Duration: 5684ms

