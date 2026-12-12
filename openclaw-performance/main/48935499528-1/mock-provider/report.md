# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1522.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.2 MB, gateway-tree 1371.4 MB, command-tree 584 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1522.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.2 MB, gateway-tree 1371.4 MB, command-tree 584 MB |
| Blocking findings | 3 |
| Warnings | 0 |
| Records | 6 (FAIL:3, PASS:3) |

## Proof Completeness

- Completeness: complete: 6
- Required obligations: 200 total, 0 missing, 0 failed
- Categories: command: 146, artifact: 6, cleanup: 6, collector: 6, invariant: 36

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261212-052137-a2f537` |
| Generated | 2026-12-12T05:49:00.619Z |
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
| FAIL | 3 |
| PASS | 3 |

## Findings

| Severity | Area | Scenario | Finding | Evidence |
|---|---|---|---|---|
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1522.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.2 MB, gateway-tree 1371.4 MB, command-tree 584 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2397 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1422.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1422.4 MB, gateway-tree 1316 MB, uncategorized 568.9 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2288 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1456.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1456.3 MB, gateway-tree 1362.8 MB, command-tree 595.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2521 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2397ms | 1456.3MB | n/a | 213.1% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 197% | 6249ms | 6628ms | 5916ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2397ms | 1522.2 MB | 1951.8 MB | n/a | n/a | gateway peak RSS 1522.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.2 MB, gateway-tree 1371.4 MB, command-tree 584 MB |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2288ms | 1422.4 MB | 1931.1 MB | n/a | n/a | gateway peak RSS 1422.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1422.4 MB, gateway-tree 1316 MB, uncategorized 568.9 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 2521ms | 1456.3 MB | 1977.5 MB | n/a | n/a | gateway peak RSS 1456.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1456.3 MB, gateway-tree 1362.8 MB, command-tree 595.7 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1123.4 MB | 6200ms | 6596ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1123.3 MB | 6249ms | 6628ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1116.4 MB | 6273ms | 6723ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1522.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 256.3% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1371.4 MB (scenario gateway-performance/many-bundled-plugins); CPU 280.3% (scenario gateway-performance/many-bundled-plugins)
- uncategorized: RSS 581.5 MB (scenario gateway-performance/many-bundled-plugins); CPU 261.8% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1050.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 227.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 883.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 199.8% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 725 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 194.5% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 369 MB (scenario gateway-performance/many-bundled-plugins); CPU 140.7% (scenario gateway-performance/many-bundled-plugins)
- agent-cli: RSS 331 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 139.5% (scenario agent-cold-warm-message/mock-openai-provider)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1826.7 MB | 346% | 1284.7 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1817.4 MB | 336.5% | — |
| gateway-performance / cold-start | complete | 1871.2 MB | 326.4% | 1272.4 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1784.2 MB | 376.7% | — |
| gateway-performance / cold-start | complete | 1866.9 MB | 341.5% | 1266.6 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1732.4 MB | 351.4% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-gateway-performance-man-005107f3-kova-261212-052137-a2f537
Measurements:
- startup: listening 2ms; health 2397ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 283ms; post-ready p95 2ms; failures 12; final failures 0; slowest startup-sample/warm-restart 283ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1522.2 MB; tracked total 1951.8 MB; max CPU 256.3%; samples 47; roles gateway 1522.2MB/256.3%, gateway-tree 1371.4MB/280.3%, command-tree 584MB/178.7%, uncategorized 581.5MB/151.1%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2529.24ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1522.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.2 MB, gateway-tree 1371.4 MB, command-tree 584 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-gateway-performance-man-1e8be6a8-kova-261212-052137-a2f537
Measurements:
- startup: listening 0ms; health 2288ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 212ms; post-ready p95 1ms; failures 13; final failures 0; slowest startup-sample/warm-restart 212ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1422.4 MB; tracked total 1931.1 MB; max CPU 188.1%; samples 43; roles gateway 1422.4MB/188.1%, uncategorized 568.9MB/230.2%, gateway-tree 1316MB/229.9%, command-tree 550MB/182.2%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2434.18ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1422.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1422.4 MB, gateway-tree 1316 MB, uncategorized 568.9 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-gateway-performance-man-958fde53-kova-261212-052137-a2f537
Measurements:
- startup: listening 1ms; health 2521ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 227ms; post-ready p95 2ms; failures 13; final failures 0; slowest startup-sample/cold-start 227ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1456.3 MB; tracked total 1977.5 MB; max CPU 213.1%; samples 43; roles gateway 1456.3MB/213.1%, uncategorized 572.1MB/261.8%, gateway-tree 1362.8MB/243.5%, command-tree 595.7MB/178.3%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2470.26ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1456.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1456.3 MB, gateway-tree 1362.8 MB, command-tree 595.7 MB

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-8e2a29af-kova-261212-052137-a2f537
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 848.2 MB; tracked total 1123.4 MB; max CPU 197%; samples 25; roles command-tree 1050.1MB/226%, agent-process 848.2MB/197%, status-cli 707.1MB/191.1%, agent-cli 315.8MB/129%
- agent: turn 6596ms; cold/warm 6200ms/6596ms; cold-warm delta 0ms; pre-provider 6264ms; provider 0ms; metadata scans 5 (363.89ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6576.2ms; max 6596ms; pre-provider p95 6243.1ms
- agent CLI attribution: cold known 4142ms / unattributed 1704ms; warm known 4430ms / unattributed 1834ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1304.49ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6200ms; pre-provider 5846ms; provider 2ms; post-provider 352ms; response true
    - active window: metadata scans 3 (226.64ms total, max 124.73ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5846ms; provider 2ms; post-provider 352ms; unknown 3732.95ms; source agent.prepare 1504.88ms; plugins.metadata.scan 608.17ms
  - warm: total 6596ms; pre-provider 6264ms; provider 0ms; post-provider 332ms; response true
    - active window: metadata scans 2 (137.25ms total, max 125.95ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6264ms; provider 0ms; post-provider 332ms; unknown 4150.95ms; source agent.prepare 1504.88ms; plugins.metadata.scan 608.17ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 5846 ms | 4142 ms | 1704 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-8e2a29af-kova-261212-052137-a2f537/openclaw/timeline.jsonl |
  | warm | 6264 ms | 4430 ms | 1834 ms | 0 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-8e2a29af-kova-261212-052137-a2f537/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3601 ms | 1126 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1608 ms | 803 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 801 ms | 191 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 226 ms | 124 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 160 ms | 160 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 22 ms | 22 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3544 ms | 1305 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2101 ms | 1263 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 705 ms | 162 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 162 ms | 162 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 137 ms | 126 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 23 ms | 23 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-2ab680e0-kova-261212-052137-a2f537
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 883.2 MB; tracked total 1123.3 MB; max CPU 196.9%; samples 25; roles command-tree 1050.1MB/226.9%, agent-process 883.2MB/196.9%, status-cli 664.9MB/194.5%, agent-cli 331MB/130.2%
- agent: turn 6628ms; cold/warm 6249ms/6628ms; cold-warm delta 0ms; pre-provider 6293ms; provider 1ms; metadata scans 5 (364.57ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6609.05ms; max 6628ms; pre-provider p95 6274.15ms
- agent CLI attribution: cold known 4253ms / unattributed 1663ms; warm known 4445ms / unattributed 1848ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1283.02ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6249ms; pre-provider 5916ms; provider 3ms; post-provider 330ms; response true
    - active window: metadata scans 3 (233.85ms total, max 114.26ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5916ms; provider 3ms; post-provider 330ms; unknown 3715.78ms; source agent.prepare 1564.31ms; plugins.metadata.scan 635.91ms
  - warm: total 6628ms; pre-provider 6293ms; provider 1ms; post-provider 334ms; response true
    - active window: metadata scans 2 (130.72ms total, max 119.54ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6293ms; provider 1ms; post-provider 334ms; unknown 4092.78ms; source agent.prepare 1564.31ms; plugins.metadata.scan 635.91ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 5916 ms | 4253 ms | 1663 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-2ab680e0-kova-261212-052137-a2f537/openclaw/timeline.jsonl |
  | warm | 6293 ms | 4445 ms | 1848 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-2ab680e0-kova-261212-052137-a2f537/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3707 ms | 1197 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1656 ms | 801 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 837 ms | 207 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 234 ms | 115 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 158 ms | 158 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 24 ms | 24 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3461 ms | 1279 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2130 ms | 1283 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 727 ms | 171 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 161 ms | 161 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 131 ms | 120 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 23 ms | 23 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-67b331a3-kova-261212-052137-a2f537
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 869.2 MB; tracked total 1116.4 MB; max CPU 199.8%; samples 25; roles command-tree 1043.6MB/227.8%, agent-process 869.2MB/199.8%, status-cli 725MB/190.2%, agent-cli 294.1MB/139.5%
- agent: turn 6723ms; cold/warm 6273ms/6723ms; cold-warm delta 0ms; pre-provider 6398ms; provider 1ms; metadata scans 5 (380.97ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6700.5ms; max 6723ms; pre-provider p95 6374.25ms
- agent CLI attribution: cold known 4251ms / unattributed 1672ms; warm known 4521ms / unattributed 1877ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1290.38ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6273ms; pre-provider 5923ms; provider 3ms; post-provider 347ms; response true
    - active window: metadata scans 3 (247.71ms total, max 121.3ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5923ms; provider 3ms; post-provider 347ms; unknown 3688.32ms; source agent.prepare 1600.76ms; plugins.metadata.scan 633.92ms
  - warm: total 6723ms; pre-provider 6398ms; provider 1ms; post-provider 324ms; response true
    - active window: metadata scans 2 (133.26ms total, max 121.94ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6398ms; provider 1ms; post-provider 324ms; unknown 4163.32ms; source agent.prepare 1600.76ms; plugins.metadata.scan 633.92ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 5923 ms | 4251 ms | 1672 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-67b331a3-kova-261212-052137-a2f537/openclaw/timeline.jsonl |
  | warm | 6398 ms | 4521 ms | 1877 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-67b331a3-kova-261212-052137-a2f537/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3725 ms | 1185 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1643 ms | 800 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 825 ms | 198 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 247 ms | 121 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 161 ms | 161 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 22 ms | 22 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3501 ms | 1290 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2162 ms | 1258 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 776 ms | 189 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 158 ms | 158 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 132 ms | 121 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 23 ms | 23 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261212-052137-a2f537-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261212-052137-a2f537-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261212-052137-a2f537-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-gateway-performance-man-005107f3-kova-261212-052137-a2f537
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-gateway-performance-man-1e8be6a8-kova-261212-052137-a2f537
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-gateway-performance-man-958fde53-kova-261212-052137-a2f537
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-8e2a29af-kova-261212-052137-a2f537
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-2ab680e0-kova-261212-052137-a2f537
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261212-052137-a2f537/kova-agent-cold-warm-message-67b331a3-kova-261212-052137-a2f537

## Target Cleanup

- Runtime: `kova-local-mxjywa1e-2by-2a9470c2`
- Result: removed
- Duration: 6019ms

