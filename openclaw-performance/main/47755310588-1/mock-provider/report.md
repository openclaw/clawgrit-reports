# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-005107f3-kova-261207-052115-38c905' took 21430ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261207-052115-38c905' took 21430ms, over threshold 15000ms |
| Blocking findings | 27 |
| Warnings | 0 |
| Records | 6 (FAIL:6) |

## Proof Completeness

- Completeness: complete: 6
- Required obligations: 200 total, 0 missing, 0 failed
- Categories: command: 146, artifact: 6, cleanup: 6, collector: 6, invariant: 36

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261207-052115-38c905` |
| Generated | 2026-12-07T05:52:56.862Z |
| Mode | execution |
| Target | `local-build:/home/runner/work/openclaw/openclaw` |
| Platform | linux 7.0.0-1020-azure (x64) · v24.22.1 |
| Repeat / parallel | 3 / 1 |
| Auth | mock (openai) |
| Network frontage | port |

## Coverage

| Field | Value |
|---|---:|
| Records | 6 |
| Scenarios | 2 |
| States | 2 |
| FAIL | 6 |

## Findings

| Severity | Area | Scenario | Finding | Evidence |
|---|---|---|---|---|
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261207-052115-38c905' took 21430ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3954 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1350.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1405.4 MB, gateway 1350.2 MB, uncategorized 644.1 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3954 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[162.4%, 212.4%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3954 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | 1 event-loop delay signals found | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3954 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261207-052115-38c905' took 21040ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3837 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1357.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1418.2 MB, gateway 1357.2 MB, uncategorized 591.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3837 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[118.6%, 245%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3837 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | 3 event-loop delay signals found | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3837 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-958fde53-kova-261207-052115-38c905' took 21305ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3314 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1372.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1400.7 MB, gateway 1372.1 MB, command-tree 623.8 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3314 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU at least 202.2% exceeded threshold 200% (upper bound 253%) | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3314 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | 2 event-loop delay signals found | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3314 |
| info | Kova | report | 15 additional finding(s) omitted from Markdown | see summary JSON |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 3837ms | 1357.2MB | n/a | 243.5% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | FAIL:3 | n/a | 0MB | n/a | 221% | 10848ms | 11618ms | 10339ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 3954ms | 1350.2 MB | 2101.2 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261207-052115-38c905' took 21430ms, over threshold 15000ms |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 3837ms | 1357.2 MB | 2036 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261207-052115-38c905' took 21040ms, over threshold 15000ms |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 3314ms | 1372.1 MB | 2095.1 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-958fde53-kova-261207-052115-38c905' took 21305ms, over threshold 15000ms |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1159 MB | 10848ms | 11590ms | cold agent spent 10339ms before provider work, over threshold 10000ms |
| 2 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1144.6 MB | 10903ms | 11811ms | cold agent spent 10390ms before provider work, over threshold 10000ms |
| 3 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1199.7 MB | 10573ms | 11618ms | cold agent spent 10074ms before provider work, over threshold 10000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway-tree: RSS 1418.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 283.4% (scenario gateway-performance/many-bundled-plugins)
- gateway: RSS 1372.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 253.9% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1126.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 270.2% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 785.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 263.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 898.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 234.4% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 644.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 158.1% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 410.5 MB (scenario gateway-performance/many-bundled-plugins); CPU 142.1% (scenario gateway-performance/many-bundled-plugins)
- plugin-cli: RSS 344.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 138.9% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1828.7 MB | 346.8% | 1307.7 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1707.9 MB | 353.6% | — |
| gateway-performance / cold-start | complete | 1861.7 MB | 370.7% | 1317.9 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1693 MB | 328.1% | — |
| gateway-performance / cold-start | complete | 1750.8 MB | 339.4% | 1299.4 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1735.5 MB | 358.4% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-gateway-performance-man-005107f3-kova-261207-052115-38c905
Measurements:
- startup: listening 3ms; health 3954ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 4
- health: startup p95 110ms; post-ready p95 2ms; failures 19; final failures 0; slowest final/final 202ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1350.2 MB; tracked total 2101.2 MB; max CPU 243.5%; samples 64; roles gateway-tree 1405.4MB/283.4%, gateway 1350.2MB/243.5%, uncategorized 644.1MB/158.1%, command-tree 625.7MB/212.4%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 5131.81ms; embedded traces 0; liveness warnings 0; open spans 2 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-005107f3-kova-261207-052115-38c905' took 21430ms, over threshold 15000ms
  - gateway peak RSS 1350.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1405.4 MB, gateway 1350.2 MB, uncategorized 644.1 MB
  - status-cli max CPU interval \[162.4%, 212.4%\] crosses threshold 200%; CPU measurement is inconclusive
  - 1 event-loop delay signals found

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-gateway-performance-man-1e8be6a8-kova-261207-052115-38c905
Measurements:
- startup: listening 0ms; health 3837ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 4
- health: startup p95 63ms; post-ready p95 2ms; failures 21; final failures 0; slowest startup-sample/warm-restart 143ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1357.2 MB; tracked total 2036 MB; max CPU 185.9%; samples 63; roles gateway-tree 1418.2MB/216.7%, command-tree 550MB/245%, gateway 1357.2MB/185.9%, status-cli 550MB/245%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 5118.16ms; embedded traces 0; liveness warnings 0; open spans 2 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261207-052115-38c905' took 21040ms, over threshold 15000ms
  - gateway peak RSS 1357.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1418.2 MB, gateway 1357.2 MB, uncategorized 591.7 MB
  - status-cli max CPU interval \[118.6%, 245%\] crosses threshold 200%; CPU measurement is inconclusive
  - 3 event-loop delay signals found

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-gateway-performance-man-958fde53-kova-261207-052115-38c905
Measurements:
- startup: listening 0ms; health 3314ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 4
- health: startup p95 267ms; post-ready p95 2ms; failures 16; final failures 0; slowest startup-sample/cold-start 267ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1372.1 MB; tracked total 2095.1 MB; max CPU 253.9%; samples 65; roles gateway-tree 1400.7MB/279.9%, gateway 1372.1MB/253.9%, command-tree 623.8MB/253%, status-cli 623.8MB/253%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 5146.91ms; embedded traces 0; liveness warnings 0; open spans 3 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-958fde53-kova-261207-052115-38c905' took 21305ms, over threshold 15000ms
  - gateway peak RSS 1372.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1400.7 MB, gateway 1372.1 MB, command-tree 623.8 MB
  - status-cli max CPU at least 202.2% exceeded threshold 200% (upper bound 253%)
  - 2 event-loop delay signals found

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-8e2a29af-kova-261207-052115-38c905
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 858.4 MB; tracked total 1159 MB; max CPU 221%; samples 36; roles command-tree 1086.8MB/263.8%, agent-process 858.4MB/221%, status-cli 764.5MB/263.8%, agent-cli 294.7MB/133.2%
- agent: turn 11590ms; cold/warm 10848ms/11590ms; cold-warm delta 0ms; pre-provider 11099ms; provider 1ms; metadata scans 5 (612.72ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 11552.9ms; max 11590ms; pre-provider p95 11061ms
- agent CLI attribution: cold known 7509ms / unattributed 2830ms; warm known 7869ms / unattributed 3230ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 2318.99ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 10339ms before provider work, over threshold 10000ms
  - warm agent spent 11099ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 10339ms, over threshold 10000ms
  - warm pre-provider latency was 11099ms, over threshold 10000ms
  - warm provider was fast (1ms), but OpenClaw spent 11099ms before provider work.
- Agent turns:
  - cold: total 10848ms; pre-provider 10339ms; provider 4ms; post-provider 505ms; response true
    - active window: metadata scans 3 (377.08ms total, max 204.93ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10339ms; provider 4ms; post-provider 505ms; unknown 6949.54ms; source agent.prepare 2366.14ms; plugins.metadata.scan 1023.32ms
  - warm: total 11590ms; pre-provider 11099ms; provider 1ms; post-provider 490ms; response true
    - active window: metadata scans 2 (235.64ms total, max 218.83ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 11099ms; provider 1ms; post-provider 490ms; unknown 7709.54ms; source agent.prepare 2366.14ms; plugins.metadata.scan 1023.32ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 10339 ms | 7509 ms | 2830 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-8e2a29af-kova-261207-052115-38c905/openclaw/timeline.jsonl |
  | warm | 11099 ms | 7869 ms | 3230 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-8e2a29af-kova-261207-052115-38c905/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 6611 ms | 2126 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2844 ms | 1400 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1314 ms | 349 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 377 ms | 205 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 316 ms | 316 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 44 ms | 44 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 6158 ms | 2319 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3791 ms | 2290 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1051 ms | 269 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 309 ms | 309 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 236 ms | 219 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 43 ms | 43 ms |

### agent-cold-warm-message sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-2ab680e0-kova-261207-052115-38c905
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 843.4 MB; tracked total 1144.6 MB; max CPU 208.8%; samples 36; roles command-tree 1071.6MB/245.3%, agent-process 843.4MB/208.8%, status-cli 785.1MB/245.3%, agent-cli 230.9MB/129%
- agent: turn 11811ms; cold/warm 10903ms/11811ms; cold-warm delta 0ms; pre-provider 11314ms; provider 1ms; metadata scans 5 (610.24ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 11765.6ms; max 11811ms; pre-provider p95 11267.8ms
- agent CLI attribution: cold known 7493ms / unattributed 2897ms; warm known 8030ms / unattributed 3284ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 2381.32ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 10390ms before provider work, over threshold 10000ms
  - warm agent spent 11314ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 10390ms, over threshold 10000ms
  - warm pre-provider latency was 11314ms, over threshold 10000ms
  - warm provider was fast (1ms), but OpenClaw spent 11314ms before provider work.
- Agent turns:
  - cold: total 10903ms; pre-provider 10390ms; provider 4ms; post-provider 509ms; response true
    - active window: metadata scans 3 (382.89ms total, max 204.76ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10390ms; provider 4ms; post-provider 509ms; unknown 6951.04ms; source agent.prepare 2425.54ms; plugins.metadata.scan 1013.42ms
  - warm: total 11811ms; pre-provider 11314ms; provider 1ms; post-provider 496ms; response true
    - active window: metadata scans 2 (227.35ms total, max 210.76ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 11314ms; provider 1ms; post-provider 496ms; unknown 7875.04ms; source agent.prepare 2425.54ms; plugins.metadata.scan 1013.42ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 10390 ms | 7493 ms | 2897 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-2ab680e0-kova-261207-052115-38c905/openclaw/timeline.jsonl |
  | warm | 11314 ms | 8030 ms | 3284 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-2ab680e0-kova-261207-052115-38c905/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 6587 ms | 2145 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2848 ms | 1419 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1329 ms | 360 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 383 ms | 205 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 310 ms | 310 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 46 ms | 46 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 6272 ms | 2381 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3834 ms | 2316 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1097 ms | 284 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 316 ms | 316 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 227 ms | 211 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 43 ms | 43 ms |

### agent-cold-warm-message sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-67b331a3-kova-261207-052115-38c905
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 898.8 MB; tracked total 1199.7 MB; max CPU 234.4%; samples 37; roles command-tree 1126.8MB/270.2%, agent-process 898.8MB/234.4%, status-cli 783.1MB/245.8%, agent-cli 294.8MB/133.1%
- agent: turn 11618ms; cold/warm 10573ms/11618ms; cold-warm delta 0ms; pre-provider 11110ms; provider 2ms; metadata scans 5 (600.76ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 11565.75ms; max 11618ms; pre-provider p95 11058.2ms
- agent CLI attribution: cold known 7294ms / unattributed 2780ms; warm known 7874ms / unattributed 3236ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 2323.51ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 10074ms before provider work, over threshold 10000ms
  - warm agent spent 11110ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 10074ms, over threshold 10000ms
  - warm pre-provider latency was 11110ms, over threshold 10000ms
  - warm provider was fast (2ms), but OpenClaw spent 11110ms before provider work.
- Agent turns:
  - cold: total 10573ms; pre-provider 10074ms; provider 4ms; post-provider 495ms; response true
    - active window: metadata scans 3 (373.61ms total, max 200.93ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10074ms; provider 4ms; post-provider 495ms; unknown 6699.93ms; source agent.prepare 2357.7ms; plugins.metadata.scan 1016.37ms
  - warm: total 11618ms; pre-provider 11110ms; provider 2ms; post-provider 506ms; response true
    - active window: metadata scans 2 (227.15ms total, max 209.37ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 11110ms; provider 2ms; post-provider 506ms; unknown 7735.93ms; source agent.prepare 2357.7ms; plugins.metadata.scan 1016.37ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 10074 ms | 7294 ms | 2780 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-67b331a3-kova-261207-052115-38c905/openclaw/timeline.jsonl |
  | warm | 11110 ms | 7874 ms | 3236 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-67b331a3-kova-261207-052115-38c905/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 6414 ms | 2074 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2787 ms | 1382 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1269 ms | 350 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 374 ms | 201 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 307 ms | 307 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 42 ms | 42 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 6115 ms | 2324 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3763 ms | 2271 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1091 ms | 286 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 313 ms | 313 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 227 ms | 209 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 43 ms | 43 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261207-052115-38c905-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261207-052115-38c905-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261207-052115-38c905-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-gateway-performance-man-005107f3-kova-261207-052115-38c905
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-gateway-performance-man-1e8be6a8-kova-261207-052115-38c905
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-gateway-performance-man-958fde53-kova-261207-052115-38c905
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-8e2a29af-kova-261207-052115-38c905
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-2ab680e0-kova-261207-052115-38c905
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261207-052115-38c905/kova-agent-cold-warm-message-67b331a3-kova-261207-052115-38c905

## Target Cleanup

- Runtime: `kova-local-mxctojiz-2gb-c36a8b77`
- Result: removed
- Duration: 3707ms

