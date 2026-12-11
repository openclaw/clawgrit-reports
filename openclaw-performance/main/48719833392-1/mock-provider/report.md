# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1551 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1551 MB, gateway-tree 1386.1 MB, uncategorized 566.7 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1551 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1551 MB, gateway-tree 1386.1 MB, uncategorized 566.7 MB |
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
| Run ID | `kova-261211-052219-69de81` |
| Generated | 2026-12-11T05:45:26.658Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1551 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1551 MB, gateway-tree 1386.1 MB, uncategorized 566.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2786 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1420.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1420.9 MB, gateway-tree 1318 MB, uncategorized 567.9 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2393 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1414.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1414.3 MB, gateway-tree 1370.8 MB, uncategorized 612.8 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 1907 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2393ms | 1420.9MB | n/a | 195.8% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 202.9% | 6554ms | 6984ms | 6192ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2786ms | 1551 MB | 2004.4 MB | n/a | n/a | gateway peak RSS 1551 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1551 MB, gateway-tree 1386.1 MB, uncategorized 566.7 MB |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2393ms | 1420.9 MB | 1935 MB | n/a | n/a | gateway peak RSS 1420.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1420.9 MB, gateway-tree 1318 MB, uncategorized 567.9 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 1907ms | 1414.3 MB | 1940.8 MB | n/a | n/a | gateway peak RSS 1414.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1414.3 MB, gateway-tree 1370.8 MB, uncategorized 612.8 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1152.9 MB | 6751ms | 6813ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1146.3 MB | 6554ms | 7036ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1167.5 MB | 6463ms | 6984ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1551 MB (scenario gateway-performance/many-bundled-plugins); CPU 247.3% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1386.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 289.2% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1095.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 233.9% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 869 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 195.7% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 612.8 MB (scenario gateway-performance/many-bundled-plugins); CPU 227.5% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 868.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 204% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 368 MB (scenario gateway-performance/many-bundled-plugins); CPU 139% (scenario gateway-performance/many-bundled-plugins)
- plugin-cli: RSS 263.5 MB (scenario gateway-performance/many-bundled-plugins); CPU 143.1% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1848.5 MB | 348.1% | 1290.8 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1815.4 MB | 348.9% | — |
| gateway-performance / cold-start | complete | 1801.4 MB | 301.1% | 1273.2 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1757.3 MB | 363.2% | — |
| gateway-performance / cold-start | complete | 1787.3 MB | 370.5% | 1276.8 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1746.2 MB | 305.8% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-gateway-performance-man-005107f3-kova-261211-052219-69de81
Measurements:
- startup: listening 2ms; health 2786ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 194ms; post-ready p95 2ms; failures 14; final failures 0; slowest startup-sample/warm-restart 194ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1551 MB; tracked total 2004.4 MB; max CPU 176.8%; samples 45; roles gateway 1551MB/176.8%, gateway-tree 1386.1MB/216.4%, command-tree 552.5MB/188.5%, uncategorized 566.7MB/153.1%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2793.26ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1551 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1551 MB, gateway-tree 1386.1 MB, uncategorized 566.7 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-gateway-performance-man-1e8be6a8-kova-261211-052219-69de81
Measurements:
- startup: listening 0ms; health 2393ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 187ms; post-ready p95 2ms; failures 13; final failures 0; slowest startup-sample/warm-restart 187ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1420.9 MB; tracked total 1935 MB; max CPU 195.8%; samples 43; roles gateway 1420.9MB/195.8%, uncategorized 567.9MB/227.5%, gateway-tree 1318MB/205%, command-tree 552.8MB/194.1%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2704.5ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1420.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1420.9 MB, gateway-tree 1318 MB, uncategorized 567.9 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-gateway-performance-man-958fde53-kova-261211-052219-69de81
Measurements:
- startup: listening 0ms; health 1907ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 194ms; post-ready p95 2ms; failures 10; final failures 0; slowest startup-sample/cold-start 194ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1414.3 MB; tracked total 1940.8 MB; max CPU 247.3%; samples 45; roles gateway 1414.3MB/247.3%, gateway-tree 1370.8MB/289.2%, uncategorized 612.8MB/152.3%, command-tree 557.6MB/177.8%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2639.77ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1414.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1414.3 MB, gateway-tree 1370.8 MB, uncategorized 612.8 MB

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-8e2a29af-kova-261211-052219-69de81
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 854.2 MB; tracked total 1152.9 MB; max CPU 200.7%; samples 25; roles command-tree 1080.7MB/230.4%, agent-process 854.2MB/200.7%, status-cli 854.1MB/195.7%, agent-cli 295.7MB/138.3%
- agent: turn 6813ms; cold/warm 6751ms/6813ms; cold-warm delta 0ms; pre-provider 6459ms; provider 1ms; metadata scans 5 (361.59ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6809.9ms; max 6813ms; pre-provider p95 6455.05ms
- agent CLI attribution: cold known 4500ms / unattributed 1880ms; warm known 4520ms / unattributed 1939ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1308.88ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6751ms; pre-provider 6380ms; provider 2ms; post-provider 369ms; response true
    - active window: metadata scans 3 (230.37ms total, max 128.85ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6380ms; provider 2ms; post-provider 369ms; unknown 4199.81ms; source agent.prepare 1562.67ms; plugins.metadata.scan 617.52ms
  - warm: total 6813ms; pre-provider 6459ms; provider 1ms; post-provider 353ms; response true
    - active window: metadata scans 2 (131.22ms total, max 121.9ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6459ms; provider 1ms; post-provider 353ms; unknown 4278.81ms; source agent.prepare 1562.67ms; plugins.metadata.scan 617.52ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6380 ms | 4500 ms | 1880 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-8e2a29af-kova-261211-052219-69de81/openclaw/timeline.jsonl |
  | warm | 6459 ms | 4520 ms | 1939 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-8e2a29af-kova-261211-052219-69de81/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3932 ms | 1244 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1685 ms | 844 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 894 ms | 252 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 231 ms | 129 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 173 ms | 173 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3515 ms | 1309 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2181 ms | 1296 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 668 ms | 168 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 162 ms | 162 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 131 ms | 122 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 24 ms | 24 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-2ab680e0-kova-261211-052219-69de81
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 847.5 MB; tracked total 1146.3 MB; max CPU 204%; samples 25; roles command-tree 1074MB/233.9%, status-cli 869MB/195%, agent-process 847.5MB/204%, agent-cli 336.7MB/139.9%
- agent: turn 7036ms; cold/warm 6554ms/7036ms; cold-warm delta 0ms; pre-provider 6689ms; provider 1ms; metadata scans 5 (377.55ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7011.9ms; max 7036ms; pre-provider p95 6664.15ms
- agent CLI attribution: cold known 4396ms / unattributed 1796ms; warm known 4694ms / unattributed 1995ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1366.93ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6554ms; pre-provider 6192ms; provider 2ms; post-provider 360ms; response true
    - active window: metadata scans 3 (233.4ms total, max 131.25ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6192ms; provider 2ms; post-provider 360ms; unknown 4063.83ms; source agent.prepare 1491.54ms; plugins.metadata.scan 636.63ms
  - warm: total 7036ms; pre-provider 6689ms; provider 1ms; post-provider 346ms; response true
    - active window: metadata scans 2 (144.15ms total, max 133.74ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6689ms; provider 1ms; post-provider 346ms; unknown 4560.83ms; source agent.prepare 1491.54ms; plugins.metadata.scan 636.63ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6192 ms | 4396 ms | 1796 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-2ab680e0-kova-261211-052219-69de81/openclaw/timeline.jsonl |
  | warm | 6689 ms | 4694 ms | 1995 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-2ab680e0-kova-261211-052219-69de81/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3784 ms | 1199 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1688 ms | 840 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 834 ms | 235 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 234 ms | 131 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 171 ms | 171 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 36 ms | 36 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3683 ms | 1367 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2265 ms | 1352 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 658 ms | 173 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 168 ms | 168 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 144 ms | 134 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 24 ms | 24 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-67b331a3-kova-261211-052219-69de81
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 868.3 MB; tracked total 1167.5 MB; max CPU 202.9%; samples 25; roles command-tree 1095.1MB/231.1%, agent-process 868.3MB/202.9%, status-cli 791.2MB/183.1%, agent-cli 353.4MB/139.6%
- agent: turn 6984ms; cold/warm 6463ms/6984ms; cold-warm delta 0ms; pre-provider 6653ms; provider 1ms; metadata scans 5 (366.67ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6957.95ms; max 6984ms; pre-provider p95 6625.85ms
- agent CLI attribution: cold known 4344ms / unattributed 1766ms; warm known 4683ms / unattributed 1970ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1384.86ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6463ms; pre-provider 6110ms; provider 3ms; post-provider 350ms; response true
    - active window: metadata scans 3 (228.65ms total, max 121.68ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6110ms; provider 3ms; post-provider 350ms; unknown 4026.73ms; source agent.prepare 1460.7ms; plugins.metadata.scan 622.57ms
  - warm: total 6984ms; pre-provider 6653ms; provider 1ms; post-provider 330ms; response true
    - active window: metadata scans 2 (138.02ms total, max 127.92ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6653ms; provider 1ms; post-provider 330ms; unknown 4569.73ms; source agent.prepare 1460.7ms; plugins.metadata.scan 622.57ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6110 ms | 4344 ms | 1766 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-67b331a3-kova-261211-052219-69de81/openclaw/timeline.jsonl |
  | warm | 6653 ms | 4683 ms | 1970 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-67b331a3-kova-261211-052219-69de81/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3825 ms | 1234 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1647 ms | 810 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 817 ms | 229 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 228 ms | 121 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 165 ms | 165 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 22 ms | 22 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3637 ms | 1353 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2279 ms | 1385 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 643 ms | 174 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 168 ms | 168 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 138 ms | 128 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 23 ms | 23 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261211-052219-69de81-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261211-052219-69de81-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261211-052219-69de81-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-gateway-performance-man-005107f3-kova-261211-052219-69de81
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-gateway-performance-man-1e8be6a8-kova-261211-052219-69de81
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-gateway-performance-man-958fde53-kova-261211-052219-69de81
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-8e2a29af-kova-261211-052219-69de81
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-2ab680e0-kova-261211-052219-69de81
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261211-052219-69de81/kova-agent-cold-warm-message-67b331a3-kova-261211-052219-69de81

## Target Cleanup

- Runtime: `kova-local-mxijhc0r-2c0-511461b3`
- Result: removed
- Duration: 6260ms

