# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-005107f3-kova-261201-052623-e15c51' took 17716ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261201-052623-e15c51' took 17716ms, over threshold 15000ms |
| Blocking findings | 10 |
| Warnings | 0 |
| Records | 6 (FAIL:3, PASS:3) |

## Proof Completeness

- Completeness: complete: 6
- Required obligations: 200 total, 0 missing, 0 failed
- Categories: command: 146, artifact: 6, cleanup: 6, collector: 6, invariant: 36

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261201-052623-e15c51` |
| Generated | 2026-12-01T05:53:11.328Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261201-052623-e15c51' took 17716ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2833 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1620.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1620.9 MB, gateway-tree 1399.4 MB, uncategorized 631.3 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2833 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[121.8%, 224.7%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2833 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261201-052623-e15c51' took 17708ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2976 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1554.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1554.5 MB, gateway-tree 1400.2 MB, uncategorized 631.3 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2976 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[121.6%, 210.9%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2976 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-958fde53-kova-261201-052623-e15c51' took 17633ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2990 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1634.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1634.3 MB, gateway-tree 1441.8 MB, uncategorized 630.3 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2990 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree peak RSS 1441.8 MB exceeded threshold 1440 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2990 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[119.6%, 213.3%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2990 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2976ms | 1620.9MB | n/a | 195.8% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 194.8% | 7657ms | 8544ms | 7282ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2833ms | 1620.9 MB | 1943.1 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261201-052623-e15c51' took 17716ms, over threshold 15000ms |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2976ms | 1554.5 MB | 1942.7 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261201-052623-e15c51' took 17708ms, over threshold 15000ms |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 2990ms | 1634.3 MB | 1949 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-958fde53-kova-261201-052623-e15c51' took 17633ms, over threshold 15000ms |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1134 MB | 7648ms | 8494ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1113 MB | 7717ms | 8686ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1133.4 MB | 7657ms | 8544ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1634.3 MB (scenario gateway-performance/many-bundled-plugins); CPU 198.6% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1441.8 MB (scenario gateway-performance/many-bundled-plugins); CPU 240.7% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1060.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 230.2% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 842.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 224.7% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 833.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 199.3% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 631.3 MB (scenario gateway-performance/many-bundled-plugins); CPU 190.8% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 393 MB (scenario gateway-performance/many-bundled-plugins); CPU 138.7% (scenario gateway-performance/many-bundled-plugins)
- agent-cli: RSS 379.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 133.4% (scenario agent-cold-warm-message/mock-openai-provider)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1894.7 MB | 345.8% | 1305.9 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1825.5 MB | 338.7% | — |
| gateway-performance / cold-start | complete | 1817.8 MB | 346% | 1303.7 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1932.1 MB | 359.4% | — |
| gateway-performance / cold-start | complete | 1791.9 MB | 342.9% | 1300.2 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1780.8 MB | 358.1% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-gateway-performance-man-005107f3-kova-261201-052623-e15c51
Measurements:
- startup: listening 2ms; health 2833ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 391ms; post-ready p95 2ms; failures 15; final failures 0; slowest startup-sample/warm-restart 391ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1620.9 MB; tracked total 1943.1 MB; max CPU 195.8%; samples 52; roles gateway 1620.9MB/195.8%, command-tree 540.2MB/224.7%, gateway-tree 1399.4MB/208.6%, status-cli 540.2MB/224.7%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3799.23ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-005107f3-kova-261201-052623-e15c51' took 17716ms, over threshold 15000ms
  - gateway peak RSS 1620.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1620.9 MB, gateway-tree 1399.4 MB, uncategorized 631.3 MB
  - status-cli max CPU interval \[121.8%, 224.7%\] crosses threshold 200%; CPU measurement is inconclusive

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-gateway-performance-man-1e8be6a8-kova-261201-052623-e15c51
Measurements:
- startup: listening 0ms; health 2976ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 304ms; post-ready p95 3ms; failures 15; final failures 0; slowest startup-sample/warm-restart 304ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1554.5 MB; tracked total 1942.7 MB; max CPU 186.6%; samples 52; roles gateway 1554.5MB/186.6%, gateway-tree 1400.2MB/217.2%, command-tree 539.8MB/210.9%, uncategorized 631.3MB/181.9%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3848.51ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-1e8be6a8-kova-261201-052623-e15c51' took 17708ms, over threshold 15000ms
  - gateway peak RSS 1554.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1554.5 MB, gateway-tree 1400.2 MB, uncategorized 631.3 MB
  - status-cli max CPU interval \[121.6%, 210.9%\] crosses threshold 200%; CPU measurement is inconclusive

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-gateway-performance-man-958fde53-kova-261201-052623-e15c51
Measurements:
- startup: listening 1ms; health 2990ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 324ms; post-ready p95 2ms; failures 16; final failures 0; slowest startup-sample/warm-restart 324ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1634.3 MB; tracked total 1949 MB; max CPU 198.6%; samples 52; roles gateway 1634.3MB/198.6%, gateway-tree 1441.8MB/240.7%, command-tree 543.4MB/213.3%, uncategorized 630.3MB/167.5%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3903.7ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-958fde53-kova-261201-052623-e15c51' took 17633ms, over threshold 15000ms
  - gateway peak RSS 1634.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1634.3 MB, gateway-tree 1441.8 MB, uncategorized 630.3 MB
  - gateway-tree peak RSS 1441.8 MB exceeded threshold 1440 MB
  - status-cli max CPU interval \[119.6%, 213.3%\] crosses threshold 200%; CPU measurement is inconclusive

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-8e2a29af-kova-261201-052623-e15c51
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 831 MB; tracked total 1134 MB; max CPU 199.3%; samples 29; roles command-tree 1060.9MB/230.2%, status-cli 842.9MB/220.7%, agent-process 831MB/199.3%, agent-cli 229.9MB/133%
- agent: turn 8494ms; cold/warm 7648ms/8494ms; cold-warm delta 0ms; pre-provider 8143ms; provider 1ms; metadata scans 7 (438.28ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 8451.7ms; max 8494ms; pre-provider p95 8099.8ms
- agent CLI attribution: cold known 5162ms / unattributed 2117ms; warm known 5557ms / unattributed 2586ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1804.19ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 7648ms; pre-provider 7279ms; provider 3ms; post-provider 366ms; response true
    - active window: metadata scans 4 (279.58ms total, max 140.26ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7279ms; provider 3ms; post-provider 366ms; unknown 4855.51ms; source agent.prepare 1690.82ms; plugins.metadata.scan 732.67ms
  - warm: total 8494ms; pre-provider 8143ms; provider 1ms; post-provider 350ms; response true
    - active window: metadata scans 3 (158.7ms total, max 133.56ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 8143ms; provider 1ms; post-provider 350ms; unknown 5719.51ms; source agent.prepare 1690.82ms; plugins.metadata.scan 732.67ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 7279 ms | 5162 ms | 2117 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-8e2a29af-kova-261201-052623-e15c51/openclaw/timeline.jsonl |
  | warm | 8143 ms | 5557 ms | 2586 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-8e2a29af-kova-261201-052623-e15c51/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 4352 ms | 1219 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2082 ms | 1036 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 889 ms | 218 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 280 ms | 141 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 190 ms | 190 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 34 ms | 34 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3896 ms | 1403 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2871 ms | 1804 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 800 ms | 204 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 190 ms | 190 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 160 ms | 134 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 33 ms | 33 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-2ab680e0-kova-261201-052623-e15c51
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 809.7 MB; tracked total 1113 MB; max CPU 192.9%; samples 29; roles command-tree 1039.5MB/223.2%, status-cli 837.7MB/223.2%, agent-process 809.7MB/192.9%, agent-cli 370.4MB/133.4%
- agent: turn 8686ms; cold/warm 7717ms/8686ms; cold-warm delta 0ms; pre-provider 8317ms; provider 1ms; metadata scans 7 (466.36ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 8637.55ms; max 8686ms; pre-provider p95 8268.25ms
- agent CLI attribution: cold known 5113ms / unattributed 2229ms; warm known 5690ms / unattributed 2627ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1862.4ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 7717ms; pre-provider 7342ms; provider 3ms; post-provider 372ms; response true
    - active window: metadata scans 4 (309.56ms total, max 151.1ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7342ms; provider 3ms; post-provider 372ms; unknown 4824.31ms; source agent.prepare 1762.01ms; plugins.metadata.scan 755.68ms
  - warm: total 8686ms; pre-provider 8317ms; provider 1ms; post-provider 368ms; response true
    - active window: metadata scans 3 (156.8ms total, max 132.34ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 8317ms; provider 1ms; post-provider 368ms; unknown 5799.31ms; source agent.prepare 1762.01ms; plugins.metadata.scan 755.68ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 7342 ms | 5113 ms | 2229 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-2ab680e0-kova-261201-052623-e15c51/openclaw/timeline.jsonl |
  | warm | 8317 ms | 5690 ms | 2627 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-2ab680e0-kova-261201-052623-e15c51/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 4265 ms | 1183 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2057 ms | 1030 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 910 ms | 231 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 309 ms | 152 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 201 ms | 201 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 31 ms | 31 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3894 ms | 1404 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2964 ms | 1862 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 852 ms | 210 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 193 ms | 193 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 157 ms | 132 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 33 ms | 33 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-67b331a3-kova-261201-052623-e15c51
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 833.9 MB; tracked total 1133.4 MB; max CPU 194.8%; samples 29; roles command-tree 1060.9MB/224.9%, agent-process 833.9MB/194.8%, status-cli 828.6MB/223.2%, agent-cli 379.7MB/131%
- agent: turn 8544ms; cold/warm 7657ms/8544ms; cold-warm delta 0ms; pre-provider 8193ms; provider 1ms; metadata scans 7 (448.94ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 8499.65ms; max 8544ms; pre-provider p95 8147.45ms
- agent CLI attribution: cold known 5164ms / unattributed 2118ms; warm known 5593ms / unattributed 2600ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1819.15ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 7657ms; pre-provider 7282ms; provider 3ms; post-provider 372ms; response true
    - active window: metadata scans 4 (290.61ms total, max 148.96ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7282ms; provider 3ms; post-provider 372ms; unknown 4817.45ms; source agent.prepare 1723.04ms; plugins.metadata.scan 741.51ms
  - warm: total 8544ms; pre-provider 8193ms; provider 1ms; post-provider 350ms; response true
    - active window: metadata scans 3 (158.33ms total, max 134.11ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 8193ms; provider 1ms; post-provider 350ms; unknown 5728.45ms; source agent.prepare 1723.04ms; plugins.metadata.scan 741.51ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 7282 ms | 5164 ms | 2118 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-67b331a3-kova-261201-052623-e15c51/openclaw/timeline.jsonl |
  | warm | 8193 ms | 5593 ms | 2600 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-67b331a3-kova-261201-052623-e15c51/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 4256 ms | 1184 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2122 ms | 1054 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 914 ms | 226 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 292 ms | 149 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 201 ms | 201 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3866 ms | 1386 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2912 ms | 1819 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 809 ms | 205 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 192 ms | 192 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 158 ms | 134 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 33 ms | 33 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261201-052623-e15c51-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261201-052623-e15c51-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261201-052623-e15c51-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-gateway-performance-man-005107f3-kova-261201-052623-e15c51
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-gateway-performance-man-1e8be6a8-kova-261201-052623-e15c51
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-gateway-performance-man-958fde53-kova-261201-052623-e15c51
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-8e2a29af-kova-261201-052623-e15c51
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-2ab680e0-kova-261201-052623-e15c51
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261201-052623-e15c51/kova-agent-cold-warm-message-67b331a3-kova-261201-052623-e15c51

## Target Cleanup

- Runtime: `kova-local-mx4981kt-2bs-b930017b`
- Result: removed
- Duration: 5585ms

