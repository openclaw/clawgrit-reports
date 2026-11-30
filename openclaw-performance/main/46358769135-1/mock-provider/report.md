# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-005107f3-kova-261130-052227-14165a' took 15227ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261130-052227-14165a' took 15227ms, over threshold 15000ms |
| Blocking findings | 4 |
| Warnings | 0 |
| Records | 6 (FAIL:3, PASS:3) |

## Proof Completeness

- Completeness: complete: 6
- Required obligations: 200 total, 0 missing, 0 failed
- Categories: command: 146, artifact: 6, cleanup: 6, collector: 6, invariant: 36

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261130-052227-14165a` |
| Generated | 2026-11-30T05:45:23.786Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261130-052227-14165a' took 15227ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2239 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1600.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1600.5 MB, gateway-tree 1406.1 MB, uncategorized 627.6 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2239 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1619.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1619.1 MB, gateway-tree 1394.8 MB, uncategorized 571.9 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2675 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1585.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1585.3 MB, gateway-tree 1398.3 MB, uncategorized 573.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2362 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2362ms | 1600.5MB | n/a | 209.4% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 186.8% | 6605ms | 7255ms | 6300ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2239ms | 1600.5 MB | 1933.3 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-005107f3-kova-261130-052227-14165a' took 15227ms, over threshold 15000ms |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2675ms | 1619.1 MB | 1947.1 MB | n/a | n/a | gateway peak RSS 1619.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1619.1 MB, gateway-tree 1394.8 MB, uncategorized 571.9 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 2362ms | 1585.3 MB | 1958.7 MB | n/a | n/a | gateway peak RSS 1585.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1585.3 MB, gateway-tree 1398.3 MB, uncategorized 573.2 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1147.2 MB | 6605ms | 7261ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1161.3 MB | 6391ms | 7196ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1175.9 MB | 6611ms | 7255ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1619.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 243.9% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1406.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 267.9% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1103.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 218.5% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 872.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 189.4% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 825.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 207.9% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 627.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 154.7% (scenario gateway-performance/many-bundled-plugins)
- agent-cli: RSS 348.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 138.2% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 281.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 144.6% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1814 MB | 355.8% | 1315.5 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1883.8 MB | 365% | — |
| gateway-performance / cold-start | complete | 1868 MB | 369.2% | 1299.9 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1847.7 MB | 352.8% | — |
| gateway-performance / cold-start | complete | 1785.7 MB | 354.6% | 1304 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1891.5 MB | 379.1% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-gateway-performance-man-005107f3-kova-261130-052227-14165a
Measurements:
- startup: listening 1ms; health 2239ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 389ms; post-ready p95 2ms; failures 10; final failures 0; slowest startup-sample/warm-restart 389ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1600.5 MB; tracked total 1933.3 MB; max CPU 243.9%; samples 48; roles gateway 1600.5MB/243.9%, gateway-tree 1406.1MB/267.9%, uncategorized 627.6MB/152.6%, command-tree 537MB/182.1%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3218.12ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - ocm service restart 'kova-gateway-performance-man-005107f3-kova-261130-052227-14165a' took 15227ms, over threshold 15000ms
  - gateway peak RSS 1600.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1600.5 MB, gateway-tree 1406.1 MB, uncategorized 627.6 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-gateway-performance-man-1e8be6a8-kova-261130-052227-14165a
Measurements:
- startup: listening 1ms; health 2675ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 259ms; post-ready p95 2ms; failures 14; final failures 0; slowest startup-sample/warm-restart 259ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1619.1 MB; tracked total 1947.1 MB; max CPU 209.4%; samples 46; roles gateway 1619.1MB/209.4%, gateway-tree 1394.8MB/215.4%, uncategorized 571.9MB/154.7%, command-tree 557.2MB/179.7%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3152.58ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1619.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1619.1 MB, gateway-tree 1394.8 MB, uncategorized 571.9 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-gateway-performance-man-958fde53-kova-261130-052227-14165a
Measurements:
- startup: listening 0ms; health 2362ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 211ms; post-ready p95 2ms; failures 12; final failures 0; slowest startup-sample/warm-restart 211ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1585.3 MB; tracked total 1958.7 MB; max CPU 208.3%; samples 46; roles gateway 1585.3MB/208.3%, gateway-tree 1398.3MB/218.5%, uncategorized 573.2MB/152.6%, command-tree 523.3MB/185%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3156.99ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1585.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1585.3 MB, gateway-tree 1398.3 MB, uncategorized 573.2 MB

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-8e2a29af-kova-261130-052227-14165a
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 844 MB; tracked total 1147.2 MB; max CPU 186.7%; samples 26; roles command-tree 1074.1MB/215.8%, agent-process 844MB/186.7%, status-cli 814.5MB/207.9%, agent-cli 337.7MB/138.2%
- agent: turn 7261ms; cold/warm 6605ms/7261ms; cold-warm delta 0ms; pre-provider 6949ms; provider 1ms; metadata scans 7 (363.65ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7228.2ms; max 7261ms; pre-provider p95 6916.55ms
- agent CLI attribution: cold known 4609ms / unattributed 1691ms; warm known 4897ms / unattributed 2052ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1519.53ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6605ms; pre-provider 6300ms; provider 3ms; post-provider 302ms; response true
    - active window: metadata scans 4 (229.64ms total, max 118.62ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6300ms; provider 3ms; post-provider 302ms; unknown 3953.68ms; source agent.prepare 1728.67ms; plugins.metadata.scan 617.65ms
  - warm: total 7261ms; pre-provider 6949ms; provider 1ms; post-provider 311ms; response true
    - active window: metadata scans 3 (134.01ms total, max 105.78ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6949ms; provider 1ms; post-provider 311ms; unknown 4602.68ms; source agent.prepare 1728.67ms; plugins.metadata.scan 617.65ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6300 ms | 4609 ms | 1691 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-8e2a29af-kova-261130-052227-14165a/openclaw/timeline.jsonl |
  | warm | 6949 ms | 4897 ms | 2052 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-8e2a29af-kova-261130-052227-14165a/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3669 ms | 999 ms |
  | cold | `agent.startup` | `agent.startup` x8 | 8 | 0 | 1761 ms | 870 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 949 ms | 258 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 261 ms | 261 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 231 ms | 119 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 3312 ms | 1179 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2446 ms | 1519 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 783 ms | 215 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 258 ms | 258 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 134 ms | 106 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 29 ms | 29 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-2ab680e0-kova-261130-052227-14165a
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 861 MB; tracked total 1161.3 MB; max CPU 186.8%; samples 26; roles command-tree 1088.7MB/216.7%, agent-process 861MB/186.8%, status-cli 825.6MB/204.1%, agent-cli 348.4MB/100.8%
- agent: turn 7196ms; cold/warm 6391ms/7196ms; cold-warm delta 0ms; pre-provider 6900ms; provider 1ms; metadata scans 7 (355ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7155.75ms; max 7196ms; pre-provider p95 6859.25ms
- agent CLI attribution: cold known 4438ms / unattributed 1647ms; warm known 4875ms / unattributed 2025ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1502.64ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6391ms; pre-provider 6085ms; provider 2ms; post-provider 304ms; response true
    - active window: metadata scans 4 (221.69ms total, max 118.19ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6085ms; provider 2ms; post-provider 304ms; unknown 3791.29ms; source agent.prepare 1685.74ms; plugins.metadata.scan 607.97ms
  - warm: total 7196ms; pre-provider 6900ms; provider 1ms; post-provider 295ms; response true
    - active window: metadata scans 3 (133.31ms total, max 104.58ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6900ms; provider 1ms; post-provider 295ms; unknown 4606.29ms; source agent.prepare 1685.74ms; plugins.metadata.scan 607.97ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6085 ms | 4438 ms | 1647 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-2ab680e0-kova-261130-052227-14165a/openclaw/timeline.jsonl |
  | warm | 6900 ms | 4875 ms | 2025 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-2ab680e0-kova-261130-052227-14165a/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3557 ms | 980 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1712 ms | 855 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 880 ms | 214 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 256 ms | 256 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 221 ms | 118 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 29 ms | 29 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3279 ms | 1159 ms |
  | warm | `agent.startup` | `agent.startup` x8 | 8 | 0 | 2430 ms | 1503 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 802 ms | 219 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 255 ms | 255 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 133 ms | 104 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-67b331a3-kova-261130-052227-14165a
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 872.7 MB; tracked total 1175.9 MB; max CPU 189.4%; samples 26; roles command-tree 1103.1MB/218.5%, agent-process 872.7MB/189.4%, status-cli 761.8MB/204.4%, agent-cli 336MB/137.6%
- agent: turn 7255ms; cold/warm 6611ms/7255ms; cold-warm delta 0ms; pre-provider 6937ms; provider 1ms; metadata scans 7 (399.19ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7222.8ms; max 7255ms; pre-provider p95 6905.35ms
- agent CLI attribution: cold known 4596ms / unattributed 1708ms; warm known 4846ms / unattributed 2091ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1515.04ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6611ms; pre-provider 6304ms; provider 2ms; post-provider 305ms; response true
    - active window: metadata scans 4 (244.19ms total, max 140.35ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6304ms; provider 2ms; post-provider 305ms; unknown 3938.85ms; source agent.prepare 1696.04ms; plugins.metadata.scan 669.11ms
  - warm: total 7255ms; pre-provider 6937ms; provider 1ms; post-provider 317ms; response true
    - active window: metadata scans 3 (155ms total, max 126.49ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6937ms; provider 1ms; post-provider 317ms; unknown 4571.85ms; source agent.prepare 1696.04ms; plugins.metadata.scan 669.11ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6304 ms | 4596 ms | 1708 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-67b331a3-kova-261130-052227-14165a/openclaw/timeline.jsonl |
  | warm | 6937 ms | 4846 ms | 2091 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-67b331a3-kova-261130-052227-14165a/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3697 ms | 1025 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1739 ms | 863 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 950 ms | 246 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 260 ms | 260 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 244 ms | 140 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 28 ms | 28 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3335 ms | 1191 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2427 ms | 1515 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 747 ms | 185 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 245 ms | 245 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 155 ms | 126 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 25 ms | 25 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261130-052227-14165a-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261130-052227-14165a-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261130-052227-14165a-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-gateway-performance-man-005107f3-kova-261130-052227-14165a
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-gateway-performance-man-1e8be6a8-kova-261130-052227-14165a
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-gateway-performance-man-958fde53-kova-261130-052227-14165a
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-8e2a29af-kova-261130-052227-14165a
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-2ab680e0-kova-261130-052227-14165a
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261130-052227-14165a/kova-agent-cold-warm-message-67b331a3-kova-261130-052227-14165a

## Target Cleanup

- Runtime: `kova-local-mx2tn4oz-2cf-de1e0b5a`
- Result: removed
- Duration: 426ms

