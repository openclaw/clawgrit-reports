# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-005107f3-kova-261206-051853-54be94' took 21157ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261206-051853-54be94' took 21157ms, over threshold 15000ms |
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
| Run ID | `kova-261206-051853-54be94` |
| Generated | 2026-12-06T05:50:02.771Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261206-051853-54be94' took 21157ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3249 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1408.6 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1408.6 MB, gateway-tree 1396.7 MB, uncategorized 594.9 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3249 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[123.1%, 226.3%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3249 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | 1 event-loop delay signals found | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3249 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261206-051853-54be94' took 20606ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3377 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1444.8 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1444.8 MB, gateway-tree 1395.1 MB, uncategorized 616.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3377 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[116.1%, 228.5%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3377 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | 1 event-loop delay signals found | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3377 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-958fde53-kova-261206-051853-54be94' took 20615ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3304 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1455.6 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1455.6 MB, gateway-tree 1384.5 MB, uncategorized 613.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3304 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[122.1%, 235.8%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3304 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | 1 event-loop delay signals found | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3304 |
| info | Kova | report | 15 additional finding(s) omitted from Markdown | see summary JSON |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 3304ms | 1444.8MB | n/a | 194.2% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | FAIL:3 | n/a | 0MB | n/a | 229.6% | 10688ms | 11556ms | 10198ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 3249ms | 1408.6 MB | 1947.7 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261206-051853-54be94' took 21157ms, over threshold 15000ms |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 3377ms | 1444.8 MB | 2035.2 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261206-051853-54be94' took 20606ms, over threshold 15000ms |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 3304ms | 1455.6 MB | 1995.7 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-958fde53-kova-261206-051853-54be94' took 20615ms, over threshold 15000ms |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1188.2 MB | 10482ms | 11435ms | cold agent spent 10010ms before provider work, over threshold 10000ms |
| 2 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1163.5 MB | 10727ms | 11556ms | cold agent spent 10241ms before provider work, over threshold 10000ms |
| 3 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1163 MB | 10688ms | 11654ms | cold agent spent 10198ms before provider work, over threshold 10000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1455.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 252.7% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1396.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 276.5% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1115.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 268.6% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 780.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 253% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 887.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 234.5% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 616.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 153.6% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 414.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 139.6% (scenario gateway-performance/many-bundled-plugins)
- plugin-cli: RSS 346.4 MB (scenario gateway-performance/many-bundled-plugins); CPU 139.9% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1818 MB | 346.1% | 1289.4 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1723.5 MB | 386.1% | — |
| gateway-performance / cold-start | complete | 1856.4 MB | 359.2% | 1287.9 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1861.4 MB | 353.6% | — |
| gateway-performance / cold-start | complete | 1812.4 MB | 336.8% | 1275.6 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1863.9 MB | 343.5% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-gateway-performance-man-005107f3-kova-261206-051853-54be94
Measurements:
- startup: listening 3ms; health 3249ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 4
- health: startup p95 360ms; post-ready p95 3ms; failures 15; final failures 0; slowest startup-sample/warm-restart 360ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1408.6 MB; tracked total 1947.7 MB; max CPU 252.7%; samples 64; roles gateway 1408.6MB/252.7%, gateway-tree 1396.7MB/276.5%, uncategorized 594.9MB/153.6%, command-tree 549.5MB/226.3%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 4422.04ms; embedded traces 0; liveness warnings 0; open spans 2 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-005107f3-kova-261206-051853-54be94' took 21157ms, over threshold 15000ms
  - gateway peak RSS 1408.6 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1408.6 MB, gateway-tree 1396.7 MB, uncategorized 594.9 MB
  - status-cli max CPU interval \[123.1%, 226.3%\] crosses threshold 200%; CPU measurement is inconclusive
  - 1 event-loop delay signals found

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-gateway-performance-man-1e8be6a8-kova-261206-051853-54be94
Measurements:
- startup: listening 1ms; health 3377ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 4
- health: startup p95 82ms; post-ready p95 1ms; failures 18; final failures 0; slowest startup-sample/warm-restart 150ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1444.8 MB; tracked total 2035.2 MB; max CPU 190.9%; samples 63; roles gateway 1444.8MB/190.9%, gateway-tree 1395.1MB/245.4%, command-tree 568.9MB/228.5%, uncategorized 616.2MB/150.6%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 4496.22ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261206-051853-54be94' took 20606ms, over threshold 15000ms
  - gateway peak RSS 1444.8 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1444.8 MB, gateway-tree 1395.1 MB, uncategorized 616.2 MB
  - status-cli max CPU interval \[116.1%, 228.5%\] crosses threshold 200%; CPU measurement is inconclusive
  - 1 event-loop delay signals found

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-gateway-performance-man-958fde53-kova-261206-051853-54be94
Measurements:
- startup: listening 0ms; health 3304ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 4
- health: startup p95 195ms; post-ready p95 2ms; failures 18; final failures 0; slowest startup-sample/cold-start 382ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1455.6 MB; tracked total 1995.7 MB; max CPU 194.2%; samples 63; roles gateway 1455.6MB/194.2%, gateway-tree 1384.5MB/242.7%, command-tree 562.6MB/235.8%, uncategorized 613.7MB/151.9%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 4437.44ms; embedded traces 0; liveness warnings 0; open spans 2 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-958fde53-kova-261206-051853-54be94' took 20615ms, over threshold 15000ms
  - gateway peak RSS 1455.6 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1455.6 MB, gateway-tree 1384.5 MB, uncategorized 613.7 MB
  - status-cli max CPU interval \[122.1%, 235.8%\] crosses threshold 200%; CPU measurement is inconclusive
  - 1 event-loop delay signals found

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-8e2a29af-kova-261206-051853-54be94
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 887.2 MB; tracked total 1188.2 MB; max CPU 234.5%; samples 36; roles command-tree 1115.8MB/268.6%, agent-process 887.2MB/234.5%, status-cli 765.2MB/253%, agent-cli 318.7MB/136.4%
- agent: turn 11435ms; cold/warm 10482ms/11435ms; cold-warm delta 0ms; pre-provider 10975ms; provider 1ms; metadata scans 5 (598.02ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 11387.35ms; max 11435ms; pre-provider p95 10926.75ms
- agent CLI attribution: cold known 7203ms / unattributed 2807ms; warm known 7745ms / unattributed 3230ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 2293.95ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 10010ms before provider work, over threshold 10000ms
  - warm agent spent 10975ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 10010ms, over threshold 10000ms
  - warm pre-provider latency was 10975ms, over threshold 10000ms
  - warm provider was fast (1ms), but OpenClaw spent 10975ms before provider work.
- Agent turns:
  - cold: total 10482ms; pre-provider 10010ms; provider 4ms; post-provider 468ms; response true
    - active window: metadata scans 3 (374.88ms total, max 197.55ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10010ms; provider 4ms; post-provider 468ms; unknown 6773.97ms; source agent.prepare 2258.52ms; plugins.metadata.scan 977.51ms
  - warm: total 11435ms; pre-provider 10975ms; provider 1ms; post-provider 459ms; response true
    - active window: metadata scans 2 (223.14ms total, max 207.55ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10975ms; provider 1ms; post-provider 459ms; unknown 7738.97ms; source agent.prepare 2258.52ms; plugins.metadata.scan 977.51ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 10010 ms | 7203 ms | 2807 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-8e2a29af-kova-261206-051853-54be94/openclaw/timeline.jsonl |
  | warm | 10975 ms | 7745 ms | 3230 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-8e2a29af-kova-261206-051853-54be94/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 6398 ms | 2083 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2753 ms | 1360 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1180 ms | 300 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 374 ms | 197 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 301 ms | 301 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 42 ms | 42 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 6038 ms | 2294 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3686 ms | 2231 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1083 ms | 260 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 310 ms | 310 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 222 ms | 207 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 43 ms | 43 ms |

### agent-cold-warm-message sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-2ab680e0-kova-261206-051853-54be94
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 858.8 MB; tracked total 1163.5 MB; max CPU 225.6%; samples 36; roles command-tree 1089.6MB/260.9%, agent-process 858.8MB/225.6%, status-cli 777.5MB/246.6%, agent-cli 304.3MB/131.7%
- agent: turn 11556ms; cold/warm 10727ms/11556ms; cold-warm delta 0ms; pre-provider 11091ms; provider 1ms; metadata scans 5 (589.46ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 11514.55ms; max 11556ms; pre-provider p95 11048.5ms
- agent CLI attribution: cold known 7319ms / unattributed 2922ms; warm known 7823ms / unattributed 3268ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 2312.97ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 10241ms before provider work, over threshold 10000ms
  - warm agent spent 11091ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 10241ms, over threshold 10000ms
  - warm pre-provider latency was 11091ms, over threshold 10000ms
  - warm provider was fast (1ms), but OpenClaw spent 11091ms before provider work.
- Agent turns:
  - cold: total 10727ms; pre-provider 10241ms; provider 4ms; post-provider 482ms; response true
    - active window: metadata scans 3 (367.53ms total, max 204.48ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10241ms; provider 4ms; post-provider 482ms; unknown 6944.22ms; source agent.prepare 2293.71ms; plugins.metadata.scan 1003.07ms
  - warm: total 11556ms; pre-provider 11091ms; provider 1ms; post-provider 464ms; response true
    - active window: metadata scans 2 (221.93ms total, max 205.02ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 11091ms; provider 1ms; post-provider 464ms; unknown 7794.22ms; source agent.prepare 2293.71ms; plugins.metadata.scan 1003.07ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 10241 ms | 7319 ms | 2922 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-2ab680e0-kova-261206-051853-54be94/openclaw/timeline.jsonl |
  | warm | 11091 ms | 7823 ms | 3268 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-2ab680e0-kova-261206-051853-54be94/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 6445 ms | 2094 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2840 ms | 1408 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1180 ms | 305 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 367 ms | 204 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 314 ms | 314 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 42 ms | 42 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 6068 ms | 2313 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3719 ms | 2258 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1111 ms | 271 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 309 ms | 309 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 222 ms | 205 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 43 ms | 43 ms |

### agent-cold-warm-message sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-67b331a3-kova-261206-051853-54be94
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 862.1 MB; tracked total 1163 MB; max CPU 229.6%; samples 37; roles command-tree 1090.3MB/265.4%, agent-process 862.1MB/229.6%, status-cli 780.8MB/250.1%, agent-cli 297.1MB/131.2%
- agent: turn 11654ms; cold/warm 10688ms/11654ms; cold-warm delta 0ms; pre-provider 11168ms; provider 1ms; metadata scans 5 (595.71ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 11605.7ms; max 11654ms; pre-provider p95 11119.5ms
- agent CLI attribution: cold known 7267ms / unattributed 2931ms; warm known 7849ms / unattributed 3319ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 2338.21ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - cold agent spent 10198ms before provider work, over threshold 10000ms
  - warm agent spent 11168ms before provider work, over threshold 10000ms
  - cold pre-provider latency was 10198ms, over threshold 10000ms
  - warm pre-provider latency was 11168ms, over threshold 10000ms
  - warm provider was fast (1ms), but OpenClaw spent 11168ms before provider work.
- Agent turns:
  - cold: total 10688ms; pre-provider 10198ms; provider 4ms; post-provider 486ms; response true
    - active window: metadata scans 3 (364.22ms total, max 196.17ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 10198ms; provider 4ms; post-provider 486ms; unknown 6908.44ms; source agent.prepare 2285.09ms; plugins.metadata.scan 1004.47ms
  - warm: total 11654ms; pre-provider 11168ms; provider 1ms; post-provider 485ms; response true
    - active window: metadata scans 2 (231.49ms total, max 213.46ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 11168ms; provider 1ms; post-provider 485ms; unknown 7878.44ms; source agent.prepare 2285.09ms; plugins.metadata.scan 1004.47ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 10198 ms | 7267 ms | 2931 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-67b331a3-kova-261206-051853-54be94/openclaw/timeline.jsonl |
  | warm | 11168 ms | 7849 ms | 3319 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-67b331a3-kova-261206-051853-54be94/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 6448 ms | 2110 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2761 ms | 1379 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1203 ms | 307 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 365 ms | 197 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 309 ms | 309 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 42 ms | 42 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 6136 ms | 2339 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 3726 ms | 2246 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 1083 ms | 271 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 314 ms | 314 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 232 ms | 214 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 43 ms | 43 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261206-051853-54be94-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261206-051853-54be94-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261206-051853-54be94-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-gateway-performance-man-005107f3-kova-261206-051853-54be94
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-gateway-performance-man-1e8be6a8-kova-261206-051853-54be94
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-gateway-performance-man-958fde53-kova-261206-051853-54be94
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-8e2a29af-kova-261206-051853-54be94
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-2ab680e0-kova-261206-051853-54be94
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261206-051853-54be94/kova-agent-cold-warm-message-67b331a3-kova-261206-051853-54be94

## Target Cleanup

- Runtime: `kova-local-mxbe5ne4-2e2-54768bed`
- Result: removed
- Duration: 3793ms

