# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-005107f3-kova-261209-052203-99e353' took 19238ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261209-052203-99e353' took 19238ms, over threshold 15000ms |
| Blocking findings | 16 |
| Warnings | 0 |
| Records | 6 (FAIL:6) |

## Proof Completeness

- Completeness: complete: 6
- Required obligations: 200 total, 0 missing, 0 failed
- Categories: command: 146, artifact: 6, cleanup: 6, collector: 6, invariant: 36

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261209-052203-99e353` |
| Generated | 2026-12-09T05:51:09.512Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261209-052203-99e353' took 19238ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3265 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1399.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1399.7 MB, gateway-tree 1365.7 MB, uncategorized 623 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3265 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[127.9%, 208.2%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3265 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261209-052203-99e353' took 18733ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3372 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1463.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1463.1 MB, gateway-tree 1365.9 MB, uncategorized 622.8 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3372 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-958fde53-kova-261209-052203-99e353' took 18831ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3415 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1428.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1428.1 MB, gateway-tree 1360.5 MB, command-tree 575.6 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3415 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 10176ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 851.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 10176ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 851.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (2ms), but OpenClaw spent 10176ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 851.3 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent spent 10259ms before provider work, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 835.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm pre-provider latency was 10259ms, over threshold 10000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 835.6 |
| info | Kova | report | 4 additional finding(s) omitted from Markdown | see summary JSON |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 3372ms | 1428.1MB | n/a | 179.9% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | FAIL:3 | n/a | 0MB | n/a | 187.8% | 9811ms | 10660ms | 9394ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 3265ms | 1399.7 MB | 1960.7 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261209-052203-99e353' took 19238ms, over threshold 15000ms |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 3372ms | 1463.1 MB | 1973.3 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261209-052203-99e353' took 18733ms, over threshold 15000ms |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 3415ms | 1428.1 MB | 2004.5 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-958fde53-kova-261209-052203-99e353' took 18831ms, over threshold 15000ms |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1155.4 MB | 9768ms | 10587ms | warm agent spent 10176ms before provider work, over threshold 10000ms |
| 2 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1139.1 MB | 10032ms | 10660ms | warm agent spent 10259ms before provider work, over threshold 10000ms |
| 3 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1144.6 MB | 9811ms | 10715ms | warm agent spent 10296ms before provider work, over threshold 10000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1463.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 265.9% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1365.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 289.9% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1081.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 241.7% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 623 MB (scenario gateway-performance/many-bundled-plugins); CPU 245.4% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 851.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 223.4% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 842 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 238% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 386 MB (scenario gateway-performance/many-bundled-plugins); CPU 142.5% (scenario gateway-performance/many-bundled-plugins)
- plugin-cli: RSS 363.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 142.4% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1745.6 MB | 307.6% | 1276.1 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1807.8 MB | 354.1% | — |
| gateway-performance / cold-start | complete | 1800.9 MB | 346.3% | 1269.1 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1782.6 MB | 372.5% | — |
| gateway-performance / cold-start | complete | 1780.4 MB | 368.1% | 1262.5 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1796 MB | 355.2% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-gateway-performance-man-005107f3-kova-261209-052203-99e353
Measurements:
- startup: listening 2ms; health 3265ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 133ms; post-ready p95 2ms; failures 17; final failures 0; slowest startup-sample/warm-restart 133ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1399.7 MB; tracked total 1960.7 MB; max CPU 265.9%; samples 59; roles gateway 1399.7MB/265.9%, gateway-tree 1365.7MB/289.9%, uncategorized 623MB/217.2%, command-tree 588.5MB/208.2%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 4073.21ms; embedded traces 0; liveness warnings 0; open spans 2 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-005107f3-kova-261209-052203-99e353' took 19238ms, over threshold 15000ms
  - gateway peak RSS 1399.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1399.7 MB, gateway-tree 1365.7 MB, uncategorized 623 MB
  - status-cli max CPU interval \[127.9%, 208.2%\] crosses threshold 200%; CPU measurement is inconclusive

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-gateway-performance-man-1e8be6a8-kova-261209-052203-99e353
Measurements:
- startup: listening 1ms; health 3372ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 249ms; post-ready p95 1ms; failures 17; final failures 0; slowest startup-sample/warm-restart 249ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1463.1 MB; tracked total 1973.3 MB; max CPU 179.1%; samples 57; roles gateway 1463.1MB/179.1%, uncategorized 622.8MB/245.4%, gateway-tree 1365.9MB/221%, command-tree 606.4MB/204.7%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3996.99ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261209-052203-99e353' took 18733ms, over threshold 15000ms
  - gateway peak RSS 1463.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1463.1 MB, gateway-tree 1365.9 MB, uncategorized 622.8 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-gateway-performance-man-958fde53-kova-261209-052203-99e353
Measurements:
- startup: listening 1ms; health 3415ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 248ms; post-ready p95 2ms; failures 18; final failures 0; slowest startup-sample/warm-restart 347ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1428.1 MB; tracked total 2004.5 MB; max CPU 179.9%; samples 57; roles gateway 1428.1MB/179.9%, uncategorized 572.1MB/225.3%, gateway-tree 1360.5MB/217.9%, command-tree 575.6MB/187%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 4036.18ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-958fde53-kova-261209-052203-99e353' took 18831ms, over threshold 15000ms
  - gateway peak RSS 1428.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1428.1 MB, gateway-tree 1360.5 MB, command-tree 575.6 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-8e2a29af-kova-261209-052203-99e353
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 851.3 MB; tracked total 1155.4 MB; max CPU 187.2%; samples 34; roles command-tree 1081.5MB/238%, agent-process 851.3MB/187.2%, status-cli 842MB/238%, agent-cli 333.3MB/129.1%
- agent: turn 10587ms; cold/warm 9768ms/10587ms; cold-warm delta 0ms; pre-provider 10176ms; provider 2ms; metadata scans 5 (527.77ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 10546.05ms; max 10587ms; pre-provider p95 10135.2ms
- agent CLI attribution: cold known 6776ms / unattributed 2584ms; warm known 7155ms / unattributed 3021ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 2126.36ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - warm agent spent 10176ms before provider work, over threshold 10000ms
  - warm pre-provider latency was 10176ms, over threshold 10000ms
  - warm provider was fast (2ms), but OpenClaw spent 10176ms before provider work.
- Agent turns:
  - cold: total 9768ms; pre-provider 9360ms; provider 4ms; post-provider 404ms; response true
    - active window: metadata scans 3 (330.25ms total, max 179.63ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 9360ms; provider 4ms; post-provider 404ms; unknown 6297.29ms; source agent.prepare 2166.97ms; plugins.metadata.scan 895.74ms
  - warm: total 10587ms; pre-provider 10176ms; provider 2ms; post-provider 409ms; response true
    - active window: metadata scans 2 (197.52ms total, max 181.35ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10176ms; provider 2ms; post-provider 409ms; unknown 7113.29ms; source agent.prepare 2166.97ms; plugins.metadata.scan 895.74ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 9360 ms | 6776 ms | 2584 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-8e2a29af-kova-261209-052203-99e353/openclaw/timeline.jsonl |
  | warm | 10176 ms | 7155 ms | 3021 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-8e2a29af-kova-261209-052203-99e353/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 6039 ms | 1953 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2570 ms | 1268 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1170 ms | 312 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 330 ms | 179 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 276 ms | 276 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 38 ms | 38 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5573 ms | 2127 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3400 ms | 2020 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 995 ms | 280 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 277 ms | 277 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 197 ms | 181 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 40 ms | 40 ms |

### agent-cold-warm-message sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-2ab680e0-kova-261209-052203-99e353
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 835.6 MB; tracked total 1139.1 MB; max CPU 223.4%; samples 34; roles command-tree 1065.8MB/241.7%, status-cli 836.4MB/236.2%, agent-process 835.6MB/223.4%, agent-cli 316.8MB/134.5%
- agent: turn 10660ms; cold/warm 10032ms/10660ms; cold-warm delta 0ms; pre-provider 10259ms; provider 2ms; metadata scans 5 (556.53ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 10628.6ms; max 10660ms; pre-provider p95 10226.5ms
- agent CLI attribution: cold known 6941ms / unattributed 2668ms; warm known 7214ms / unattributed 3045ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 2183.5ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - warm agent spent 10259ms before provider work, over threshold 10000ms
  - warm pre-provider latency was 10259ms, over threshold 10000ms
  - warm provider was fast (2ms), but OpenClaw spent 10259ms before provider work.
- Agent turns:
  - cold: total 10032ms; pre-provider 9609ms; provider 4ms; post-provider 419ms; response true
    - active window: metadata scans 3 (375.82ms total, max 180.67ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 9609ms; provider 4ms; post-provider 419ms; unknown 6486.23ms; source agent.prepare 2198.81ms; plugins.metadata.scan 923.96ms
  - warm: total 10660ms; pre-provider 10259ms; provider 2ms; post-provider 399ms; response true
    - active window: metadata scans 2 (180.71ms total, max 164.55ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10259ms; provider 2ms; post-provider 399ms; unknown 7136.23ms; source agent.prepare 2198.81ms; plugins.metadata.scan 923.96ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 9609 ms | 6941 ms | 2668 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-2ab680e0-kova-261209-052203-99e353/openclaw/timeline.jsonl |
  | warm | 10259 ms | 7214 ms | 3045 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-2ab680e0-kova-261209-052203-99e353/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 6130 ms | 1983 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2620 ms | 1270 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1227 ms | 322 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 375 ms | 181 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 283 ms | 283 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 41 ms | 41 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5700 ms | 2184 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3434 ms | 2038 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 973 ms | 273 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 283 ms | 283 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 181 ms | 165 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 39 ms | 39 ms |

### agent-cold-warm-message sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-67b331a3-kova-261209-052203-99e353
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 845.6 MB; tracked total 1144.6 MB; max CPU 187.8%; samples 34; roles command-tree 1072.2MB/235.7%, agent-process 845.6MB/187.8%, status-cli 833.3MB/235.7%, agent-cli 320.1MB/131.9%
- agent: turn 10715ms; cold/warm 9811ms/10715ms; cold-warm delta 0ms; pre-provider 10296ms; provider 1ms; metadata scans 5 (538.82ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 10669.8ms; max 10715ms; pre-provider p95 10250.9ms
- agent CLI attribution: cold known 6798ms / unattributed 2596ms; warm known 7224ms / unattributed 3072ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 2168.41ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - warm agent spent 10296ms before provider work, over threshold 10000ms
  - warm pre-provider latency was 10296ms, over threshold 10000ms
  - warm provider was fast (1ms), but OpenClaw spent 10296ms before provider work.
- Agent turns:
  - cold: total 9811ms; pre-provider 9394ms; provider 4ms; post-provider 413ms; response true
    - active window: metadata scans 3 (350.5ms total, max 174.61ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 9394ms; provider 4ms; post-provider 413ms; unknown 6296.23ms; source agent.prepare 2194.71ms; plugins.metadata.scan 903.06ms
  - warm: total 10715ms; pre-provider 10296ms; provider 1ms; post-provider 418ms; response true
    - active window: metadata scans 2 (188.32ms total, max 165.23ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10296ms; provider 1ms; post-provider 418ms; unknown 7198.23ms; source agent.prepare 2194.71ms; plugins.metadata.scan 903.06ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 9394 ms | 6798 ms | 2596 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-67b331a3-kova-261209-052203-99e353/openclaw/timeline.jsonl |
  | warm | 10296 ms | 7224 ms | 3072 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-67b331a3-kova-261209-052203-99e353/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 6018 ms | 1962 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2571 ms | 1268 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1190 ms | 317 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 351 ms | 175 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 274 ms | 274 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 41 ms | 41 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 5680 ms | 2168 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3410 ms | 2016 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1006 ms | 273 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 277 ms | 277 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 188 ms | 165 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 38 ms | 38 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261209-052203-99e353-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261209-052203-99e353-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261209-052203-99e353-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-gateway-performance-man-005107f3-kova-261209-052203-99e353
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-gateway-performance-man-1e8be6a8-kova-261209-052203-99e353
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-gateway-performance-man-958fde53-kova-261209-052203-99e353
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-8e2a29af-kova-261209-052203-99e353
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-2ab680e0-kova-261209-052203-99e353
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261209-052203-99e353/kova-agent-cold-warm-message-67b331a3-kova-261209-052203-99e353

## Target Cleanup

- Runtime: `kova-local-mxfola9k-2kt-8eb784f7`
- Result: removed
- Duration: 2380ms

