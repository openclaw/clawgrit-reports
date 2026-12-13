# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1522.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.3 MB, gateway-tree 1375.4 MB, uncategorized 574.9 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1522.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.3 MB, gateway-tree 1375.4 MB, uncategorized 574.9 MB |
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
| Run ID | `kova-261213-052433-697a52` |
| Generated | 2026-12-13T05:50:59.053Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1522.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.3 MB, gateway-tree 1375.4 MB, uncategorized 574.9 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2159 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1436.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1436.2 MB, gateway-tree 1391.5 MB, uncategorized 571.6 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 1713 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1447.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1447.5 MB, gateway-tree 1378.5 MB, uncategorized 598.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 1729 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 1729ms | 1447.5MB | n/a | 232.2% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 189% | 5921ms | 6268ms | 5563ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2159ms | 1522.3 MB | 2001.9 MB | n/a | n/a | gateway peak RSS 1522.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.3 MB, gateway-tree 1375.4 MB, uncategorized 574.9 MB |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 1713ms | 1436.2 MB | 2029.3 MB | n/a | n/a | gateway peak RSS 1436.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1436.2 MB, gateway-tree 1391.5 MB, uncategorized 571.6 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 1729ms | 1447.5 MB | 2007 MB | n/a | n/a | gateway peak RSS 1447.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1447.5 MB, gateway-tree 1378.5 MB, uncategorized 598.2 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1150.4 MB | 5921ms | 6395ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1092.3 MB | 5953ms | 6248ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1165.6 MB | 5775ms | 6268ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1522.3 MB (scenario gateway-performance/many-bundled-plugins); CPU 255.5% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1391.5 MB (scenario gateway-performance/many-bundled-plugins); CPU 281% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1092.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 208.3% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 598.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 236.5% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 862.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 190.3% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 811.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 198.1% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 363.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 155% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 358.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 143.2% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1890 MB | 324% | 1283.1 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1785 MB | 312.3% | — |
| gateway-performance / cold-start | complete | 1850.4 MB | 305.3% | 1280.5 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1743.8 MB | 349.1% | — |
| gateway-performance / cold-start | complete | 1766.2 MB | 293.7% | 1271.1 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1722.7 MB | 313.1% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-gateway-performance-man-005107f3-kova-261213-052433-697a52
Measurements:
- startup: listening 2ms; health 2159ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 143ms; post-ready p95 2ms; failures 12; final failures 0; slowest startup-sample/cold-start 143ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1522.3 MB; tracked total 2001.9 MB; max CPU 202.9%; samples 43; roles gateway 1522.3MB/202.9%, gateway-tree 1375.4MB/248.2%, uncategorized 574.9MB/235.8%, command-tree 559.7MB/178.3%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2312.8ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1522.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1522.3 MB, gateway-tree 1375.4 MB, uncategorized 574.9 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-gateway-performance-man-1e8be6a8-kova-261213-052433-697a52
Measurements:
- startup: listening 1ms; health 1713ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 203ms; post-ready p95 1ms; failures 8; final failures 0; slowest startup-sample/warm-restart 203ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1436.2 MB; tracked total 2029.3 MB; max CPU 255.5%; samples 43; roles gateway 1436.2MB/255.5%, gateway-tree 1391.5MB/279.4%, uncategorized 571.6MB/211.1%, command-tree 565.4MB/172.2%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2243.61ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1436.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1436.2 MB, gateway-tree 1391.5 MB, uncategorized 571.6 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-gateway-performance-man-958fde53-kova-261213-052433-697a52
Measurements:
- startup: listening 1ms; health 1729ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 114ms; post-ready p95 1ms; failures 10; final failures 0; slowest startup-sample/warm-restart 114ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1447.5 MB; tracked total 2007 MB; max CPU 232.2%; samples 43; roles gateway 1447.5MB/232.2%, gateway-tree 1378.5MB/281%, uncategorized 598.2MB/236.5%, command-tree 558MB/176.7%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2245.41ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1447.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1447.5 MB, gateway-tree 1378.5 MB, uncategorized 598.2 MB

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-8e2a29af-kova-261213-052433-697a52
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 847 MB; tracked total 1150.4 MB; max CPU 189%; samples 23; roles command-tree 1077.3MB/208.2%, agent-process 847MB/189%, status-cli 760.8MB/197%, agent-cli 336.1MB/139.8%
- agent: turn 6395ms; cold/warm 5921ms/6395ms; cold-warm delta 0ms; pre-provider 6080ms; provider 1ms; metadata scans 5 (340.67ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6371.3ms; max 6395ms; pre-provider p95 6054.15ms
- agent CLI attribution: cold known 4003ms / unattributed 1560ms; warm known 4295ms / unattributed 1785ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1254.95ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 5921ms; pre-provider 5563ms; provider 3ms; post-provider 355ms; response true
    - active window: metadata scans 3 (215.79ms total, max 115.35ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5563ms; provider 3ms; post-provider 355ms; unknown 3513.98ms; source agent.prepare 1469.77ms; plugins.metadata.scan 579.25ms
  - warm: total 6395ms; pre-provider 6080ms; provider 1ms; post-provider 314ms; response true
    - active window: metadata scans 2 (124.88ms total, max 114.95ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6080ms; provider 1ms; post-provider 314ms; unknown 4030.98ms; source agent.prepare 1469.77ms; plugins.metadata.scan 579.25ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 5563 ms | 4003 ms | 1560 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-8e2a29af-kova-261213-052433-697a52/openclaw/timeline.jsonl |
  | warm | 6080 ms | 4295 ms | 1785 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-8e2a29af-kova-261213-052433-697a52/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3459 ms | 1080 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1544 ms | 763 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 793 ms | 186 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 216 ms | 115 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 155 ms | 155 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 21 ms | 21 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3316 ms | 1224 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2096 ms | 1255 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 676 ms | 152 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 160 ms | 160 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 125 ms | 115 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 21 ms | 21 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-2ab680e0-kova-261213-052433-697a52
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 850.8 MB; tracked total 1092.3 MB; max CPU 190.3%; samples 23; roles command-tree 1020.1MB/208.3%, agent-process 850.8MB/190.3%, status-cli 758.8MB/198.1%, agent-cli 280.8MB/153.7%
- agent: turn 6248ms; cold/warm 5953ms/6248ms; cold-warm delta 0ms; pre-provider 5937ms; provider 1ms; metadata scans 5 (336.7ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6233.25ms; max 6248ms; pre-provider p95 5918.45ms
- agent CLI attribution: cold known 3985ms / unattributed 1581ms; warm known 4194ms / unattributed 1743ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1217.26ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 5953ms; pre-provider 5566ms; provider 4ms; post-provider 383ms; response true
    - active window: metadata scans 3 (211.27ms total, max 114.43ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5566ms; provider 4ms; post-provider 383ms; unknown 3529.68ms; source agent.prepare 1460.28ms; plugins.metadata.scan 576.04ms
  - warm: total 6248ms; pre-provider 5937ms; provider 1ms; post-provider 310ms; response true
    - active window: metadata scans 2 (125.43ms total, max 115.39ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5937ms; provider 1ms; post-provider 310ms; unknown 3900.68ms; source agent.prepare 1460.28ms; plugins.metadata.scan 576.04ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 5566 ms | 3985 ms | 1581 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-2ab680e0-kova-261213-052433-697a52/openclaw/timeline.jsonl |
  | warm | 5937 ms | 4194 ms | 1743 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-2ab680e0-kova-261213-052433-697a52/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 3481 ms | 1109 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1538 ms | 751 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 774 ms | 185 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 211 ms | 114 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 153 ms | 153 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 22 ms | 22 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3280 ms | 1217 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1994 ms | 1179 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 690 ms | 162 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 153 ms | 153 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 125 ms | 115 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 22 ms | 22 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-67b331a3-kova-261213-052433-697a52
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 862.5 MB; tracked total 1165.6 MB; max CPU 181.8%; samples 23; roles command-tree 1092.5MB/199.9%, agent-process 862.5MB/181.8%, status-cli 811.6MB/198%, agent-cli 363.9MB/155%
- agent: turn 6268ms; cold/warm 5775ms/6268ms; cold-warm delta 0ms; pre-provider 5959ms; provider 1ms; metadata scans 5 (334.38ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6243.35ms; max 6268ms; pre-provider p95 5932.8ms
- agent CLI attribution: cold known 3878ms / unattributed 1557ms; warm known 4250ms / unattributed 1709ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1248.08ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 5775ms; pre-provider 5435ms; provider 3ms; post-provider 337ms; response true
    - active window: metadata scans 3 (207.77ms total, max 112.29ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5435ms; provider 3ms; post-provider 337ms; unknown 3429.49ms; source agent.prepare 1431ms; plugins.metadata.scan 574.51ms
  - warm: total 6268ms; pre-provider 5959ms; provider 1ms; post-provider 308ms; response true
    - active window: metadata scans 2 (126.61ms total, max 116.61ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5959ms; provider 1ms; post-provider 308ms; unknown 3953.49ms; source agent.prepare 1431ms; plugins.metadata.scan 574.51ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 5435 ms | 3878 ms | 1557 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-67b331a3-kova-261213-052433-697a52/openclaw/timeline.jsonl |
  | warm | 5959 ms | 4250 ms | 1709 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-67b331a3-kova-261213-052433-697a52/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3391 ms | 1064 ms |
  | cold | `agent.startup` | `agent.startup` x8 | 8 | 0 | 1507 ms | 757 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 745 ms | 183 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 208 ms | 112 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 151 ms | 151 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 20 ms | 20 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3278 ms | 1212 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2078 ms | 1248 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 685 ms | 146 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 150 ms | 150 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 127 ms | 117 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 22 ms | 22 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261213-052433-697a52-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261213-052433-697a52-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261213-052433-697a52-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-gateway-performance-man-005107f3-kova-261213-052433-697a52
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-gateway-performance-man-1e8be6a8-kova-261213-052433-697a52
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-gateway-performance-man-958fde53-kova-261213-052433-697a52
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-8e2a29af-kova-261213-052433-697a52
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-2ab680e0-kova-261213-052433-697a52
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261213-052433-697a52/kova-agent-cold-warm-message-67b331a3-kova-261213-052433-697a52

## Target Cleanup

- Runtime: `kova-local-mxlefwok-2dc-0875b144`
- Result: removed
- Duration: 5641ms

