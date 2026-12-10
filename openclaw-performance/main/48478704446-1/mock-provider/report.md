# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1447 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1447 MB, gateway-tree 1374 MB, command-tree 577.1 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1447 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1447 MB, gateway-tree 1374 MB, command-tree 577.1 MB |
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
| Run ID | `kova-261210-052320-64b190` |
| Generated | 2026-12-10T05:45:53.337Z |
| Mode | execution |
| Target | `local-build:/home/runner/work/openclaw/openclaw` |
| Platform | linux 7.0.0-1018-aws (x64) · v24.22.1 |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1447 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1447 MB, gateway-tree 1374 MB, command-tree 577.1 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2162 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1383 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1383 MB, gateway-tree 1370.1 MB, uncategorized 567.4 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2284 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1406.8 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1406.8 MB, gateway-tree 1367.4 MB, uncategorized 568.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2106 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2162ms | 1406.8MB | n/a | 183% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 181.7% | 6969ms | 7481ms | 6651ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2162ms | 1447 MB | 1937.8 MB | n/a | n/a | gateway peak RSS 1447 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1447 MB, gateway-tree 1374 MB, command-tree 577.1 MB |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2284ms | 1383 MB | 1924.7 MB | n/a | n/a | gateway peak RSS 1383 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1383 MB, gateway-tree 1370.1 MB, uncategorized 567.4 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 2106ms | 1406.8 MB | 1982.9 MB | n/a | n/a | gateway peak RSS 1406.8 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1406.8 MB, gateway-tree 1367.4 MB, uncategorized 568.2 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1146.2 MB | 7035ms | 7462ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1142.7 MB | 6969ms | 7484ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1140.6 MB | 6962ms | 7481ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1447 MB (scenario gateway-performance/many-bundled-plugins); CPU 183.3% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1374 MB (scenario gateway-performance/many-bundled-plugins); CPU 219.9% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1073.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 213.7% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 836 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 213.7% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 844.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 184.5% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 568.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 150.8% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 374.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 138.5% (scenario gateway-performance/many-bundled-plugins)
- plugin-cli: RSS 305.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 142% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1879.3 MB | 385.3% | 1283.4 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1788.9 MB | 358.9% | — |
| gateway-performance / cold-start | complete | 1888.1 MB | 366.6% | 1274.5 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1682.5 MB | 368.2% | — |
| gateway-performance / cold-start | complete | 1846.3 MB | 366.7% | 1273.7 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1783.7 MB | 358.8% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-gateway-performance-man-005107f3-kova-261210-052320-64b190
Measurements:
- startup: listening 1ms; health 2162ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 246ms; post-ready p95 2ms; failures 12; final failures 0; slowest startup-sample/warm-restart 246ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1447 MB; tracked total 1937.8 MB; max CPU 183%; samples 46; roles gateway 1447MB/183%, gateway-tree 1374MB/219.9%, command-tree 577.1MB/181.8%, uncategorized 566MB/147.9%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2842.32ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1447 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1447 MB, gateway-tree 1374 MB, command-tree 577.1 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-gateway-performance-man-1e8be6a8-kova-261210-052320-64b190
Measurements:
- startup: listening 0ms; health 2284ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 243ms; post-ready p95 2ms; failures 13; final failures 0; slowest startup-sample/warm-restart 243ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1383 MB; tracked total 1924.7 MB; max CPU 182.9%; samples 46; roles gateway 1383MB/182.9%, gateway-tree 1370.1MB/213.8%, uncategorized 567.4MB/149.8%, command-tree 562.1MB/179.1%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2797.5ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1383 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1383 MB, gateway-tree 1370.1 MB, uncategorized 567.4 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-gateway-performance-man-958fde53-kova-261210-052320-64b190
Measurements:
- startup: listening 0ms; health 2106ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 99ms; post-ready p95 2ms; failures 13; final failures 0; slowest startup-sample/cold-start 99ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1406.8 MB; tracked total 1982.9 MB; max CPU 183.3%; samples 47; roles gateway 1406.8MB/183.3%, gateway-tree 1367.4MB/213.4%, command-tree 547.9MB/189.4%, uncategorized 568.2MB/150.8%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2809.14ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1406.8 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1406.8 MB, gateway-tree 1367.4 MB, uncategorized 568.2 MB

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-8e2a29af-kova-261210-052320-64b190
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 844.3 MB; tracked total 1146.2 MB; max CPU 168.4%; samples 26; roles command-tree 1073.6MB/213.7%, agent-process 844.3MB/168.4%, status-cli 812.3MB/213.7%, agent-cli 257.4MB/139.4%
- agent: turn 7462ms; cold/warm 7035ms/7462ms; cold-warm delta 0ms; pre-provider 7139ms; provider 0ms; metadata scans 5 (370.55ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7440.65ms; max 7462ms; pre-provider p95 7117.95ms
- agent CLI attribution: cold known 4806ms / unattributed 1912ms; warm known 5007ms / unattributed 2132ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1482.05ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 7035ms; pre-provider 6718ms; provider 2ms; post-provider 315ms; response true
    - active window: metadata scans 3 (229.75ms total, max 129.11ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6718ms; provider 2ms; post-provider 315ms; unknown 4507.57ms; source agent.prepare 1576.97ms; plugins.metadata.scan 633.46ms
  - warm: total 7462ms; pre-provider 7139ms; provider 0ms; post-provider 323ms; response true
    - active window: metadata scans 2 (140.8ms total, max 129.22ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7139ms; provider 0ms; post-provider 323ms; unknown 4928.57ms; source agent.prepare 1576.97ms; plugins.metadata.scan 633.46ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6718 ms | 4806 ms | 1912 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-8e2a29af-kova-261210-052320-64b190/openclaw/timeline.jsonl |
  | warm | 7139 ms | 5007 ms | 2132 ms | 0 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-8e2a29af-kova-261210-052320-64b190/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 4134 ms | 1320 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1870 ms | 897 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 872 ms | 235 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 230 ms | 129 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 186 ms | 186 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 27 ms | 27 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3935 ms | 1482 ms |
  | warm | `agent.startup` | `agent.startup` x8 | 8 | 0 | 2372 ms | 1421 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 703 ms | 190 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 185 ms | 185 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 140 ms | 129 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 27 ms | 27 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-2ab680e0-kova-261210-052320-64b190
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 840 MB; tracked total 1142.7 MB; max CPU 181.7%; samples 26; roles command-tree 1070MB/212.3%, agent-process 840MB/181.7%, status-cli 823.2MB/212.3%, agent-cli 261.6MB/136.7%
- agent: turn 7484ms; cold/warm 6969ms/7484ms; cold-warm delta 0ms; pre-provider 7168ms; provider 1ms; metadata scans 5 (406.76ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7458.25ms; max 7484ms; pre-provider p95 7142.15ms
- agent CLI attribution: cold known 4741ms / unattributed 1910ms; warm known 5011ms / unattributed 2157ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1476.44ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6969ms; pre-provider 6651ms; provider 3ms; post-provider 315ms; response true
    - active window: metadata scans 3 (264ms total, max 128.84ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6651ms; provider 3ms; post-provider 315ms; unknown 4376.86ms; source agent.prepare 1597.63ms; plugins.metadata.scan 676.51ms
  - warm: total 7484ms; pre-provider 7168ms; provider 1ms; post-provider 315ms; response true
    - active window: metadata scans 2 (142.76ms total, max 131.09ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7168ms; provider 1ms; post-provider 315ms; unknown 4893.86ms; source agent.prepare 1597.63ms; plugins.metadata.scan 676.51ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6651 ms | 4741 ms | 1910 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-2ab680e0-kova-261210-052320-64b190/openclaw/timeline.jsonl |
  | warm | 7168 ms | 5011 ms | 2157 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-2ab680e0-kova-261210-052320-64b190/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 4121 ms | 1322 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1801 ms | 870 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 885 ms | 235 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 264 ms | 129 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 187 ms | 187 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 3921 ms | 1476 ms |
  | warm | `agent.startup` | `agent.startup` x8 | 8 | 0 | 2372 ms | 1419 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 714 ms | 196 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 186 ms | 186 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 143 ms | 131 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-67b331a3-kova-261210-052320-64b190
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 837.9 MB; tracked total 1140.6 MB; max CPU 184.5%; samples 26; roles command-tree 1067.9MB/213.2%, agent-process 837.9MB/184.5%, status-cli 836MB/213.2%, agent-cli 302MB/134.5%
- agent: turn 7481ms; cold/warm 6962ms/7481ms; cold-warm delta 0ms; pre-provider 7178ms; provider 1ms; metadata scans 5 (379.3ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7455.05ms; max 7481ms; pre-provider p95 7151ms
- agent CLI attribution: cold known 4721ms / unattributed 1917ms; warm known 5039ms / unattributed 2139ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1487.42ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6962ms; pre-provider 6638ms; provider 3ms; post-provider 321ms; response true
    - active window: metadata scans 3 (246.21ms total, max 129.16ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6638ms; provider 3ms; post-provider 321ms; unknown 4383.19ms; source agent.prepare 1604.5ms; plugins.metadata.scan 650.31ms
  - warm: total 7481ms; pre-provider 7178ms; provider 1ms; post-provider 302ms; response true
    - active window: metadata scans 2 (133.09ms total, max 114.07ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7178ms; provider 1ms; post-provider 302ms; unknown 4923.19ms; source agent.prepare 1604.5ms; plugins.metadata.scan 650.31ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6638 ms | 4721 ms | 1917 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-67b331a3-kova-261210-052320-64b190/openclaw/timeline.jsonl |
  | warm | 7178 ms | 5039 ms | 2139 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-67b331a3-kova-261210-052320-64b190/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 4142 ms | 1314 ms |
  | cold | `agent.startup` | `agent.startup` x8 | 8 | 0 | 1775 ms | 880 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 872 ms | 236 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 245 ms | 129 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 190 ms | 190 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3933 ms | 1488 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2386 ms | 1423 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 734 ms | 199 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 185 ms | 185 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 133 ms | 114 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 25 ms | 25 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261210-052320-64b190-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261210-052320-64b190-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261210-052320-64b190-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-gateway-performance-man-005107f3-kova-261210-052320-64b190
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-gateway-performance-man-1e8be6a8-kova-261210-052320-64b190
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-gateway-performance-man-958fde53-kova-261210-052320-64b190
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-8e2a29af-kova-261210-052320-64b190
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-2ab680e0-kova-261210-052320-64b190
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261210-052320-64b190/kova-agent-cold-warm-message-67b331a3-kova-261210-052320-64b190

## Target Cleanup

- Runtime: `kova-local-mxh42s92-2fy-a0e52a48`
- Result: removed
- Duration: 448ms

