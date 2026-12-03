# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1433.6 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1506 MB, gateway 1433.6 MB, uncategorized 574.2 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1433.6 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1506 MB, gateway 1433.6 MB, uncategorized 574.2 MB |
| Blocking findings | 6 |
| Warnings | 0 |
| Records | 6 (FAIL:3, PASS:3) |

## Proof Completeness

- Completeness: complete: 6
- Required obligations: 200 total, 0 missing, 0 failed
- Categories: command: 146, artifact: 6, cleanup: 6, collector: 6, invariant: 36

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261203-052601-f30ef3` |
| Generated | 2026-12-03T05:48:58.378Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1433.6 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1506 MB, gateway 1433.6 MB, uncategorized 574.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2217 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree peak RSS 1506 MB exceeded threshold 1440 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2217 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1401 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1478.8 MB, gateway 1401 MB, uncategorized 598.1 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2501 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree peak RSS 1478.8 MB exceeded threshold 1440 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2501 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1423.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1465.7 MB, gateway 1423.4 MB, uncategorized 564.1 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2439 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree peak RSS 1465.7 MB exceeded threshold 1440 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2439 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2439ms | 1423.4MB | n/a | 238.1% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 201.9% | 6657ms | 7219ms | 6323ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2217ms | 1433.6 MB | 1997.8 MB | n/a | n/a | gateway peak RSS 1433.6 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1506 MB, gateway 1433.6 MB, uncategorized 574.2 MB |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2501ms | 1401 MB | 2010.9 MB | n/a | n/a | gateway peak RSS 1401 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1478.8 MB, gateway 1401 MB, uncategorized 598.1 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 2439ms | 1423.4 MB | 1985 MB | n/a | n/a | gateway peak RSS 1423.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1465.7 MB, gateway 1423.4 MB, uncategorized 564.1 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1172.1 MB | 6701ms | 7245ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1174.3 MB | 6657ms | 7219ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1085 MB | 6578ms | 7079ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway-tree: RSS 1506 MB (scenario gateway-performance/many-bundled-plugins); CPU 282.1% (scenario gateway-performance/many-bundled-plugins)
- gateway: RSS 1433.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 243.5% (scenario gateway-performance/many-bundled-plugins)
- uncategorized: RSS 598.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 260.7% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1101.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 234.9% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 870.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 203.9% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 825.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 221.8% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 360.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 146.3% (scenario gateway-performance/many-bundled-plugins)
- agent-cli: RSS 337.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 143.3% (scenario agent-cold-warm-message/mock-openai-provider)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1976.9 MB | 337.4% | 1363.6 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1725.3 MB | 353% | — |
| gateway-performance / cold-start | complete | 1997.5 MB | 319% | 1367.8 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1737.3 MB | 306.7% | — |
| gateway-performance / cold-start | complete | 1897.1 MB | 314.1% | 1359.8 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1710.8 MB | 342% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-gateway-performance-man-005107f3-kova-261203-052601-f30ef3
Measurements:
- startup: listening 1ms; health 2217ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 215ms; post-ready p95 2ms; failures 12; final failures 0; slowest startup-sample/cold-start 215ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1433.6 MB; tracked total 1997.8 MB; max CPU 184.7%; samples 50; roles gateway-tree 1506MB/195.6%, gateway 1433.6MB/184.7%, command-tree 526.8MB/186.9%, uncategorized 574.2MB/159.9%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 7372.7ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1433.6 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1506 MB, gateway 1433.6 MB, uncategorized 574.2 MB
  - gateway-tree peak RSS 1506 MB exceeded threshold 1440 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-gateway-performance-man-1e8be6a8-kova-261203-052601-f30ef3
Measurements:
- startup: listening 0ms; health 2501ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 220ms; post-ready p95 2ms; failures 12; final failures 0; slowest startup-sample/warm-restart 220ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1401 MB; tracked total 2010.9 MB; max CPU 238.1%; samples 49; roles gateway-tree 1478.8MB/282.1%, gateway 1401MB/238.1%, uncategorized 598.1MB/250.9%, command-tree 549.9MB/189.9%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 7721.48ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1401 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1478.8 MB, gateway 1401 MB, uncategorized 598.1 MB
  - gateway-tree peak RSS 1478.8 MB exceeded threshold 1440 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-gateway-performance-man-958fde53-kova-261203-052601-f30ef3
Measurements:
- startup: listening 0ms; health 2439ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 123ms; post-ready p95 2ms; failures 13; final failures 0; slowest startup-sample/cold-start 123ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1423.4 MB; tracked total 1985 MB; max CPU 243.5%; samples 50; roles gateway-tree 1465.7MB/243.5%, uncategorized 564.1MB/260.7%, gateway 1423.4MB/243.5%, command-tree 530.8MB/183.6%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 7597.67ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1423.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1465.7 MB, gateway 1423.4 MB, uncategorized 564.1 MB
  - gateway-tree peak RSS 1465.7 MB exceeded threshold 1440 MB

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-8e2a29af-kova-261203-052601-f30ef3
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 868 MB; tracked total 1172.1 MB; max CPU 201.9%; samples 26; roles command-tree 1099MB/232.9%, agent-process 868MB/201.9%, status-cli 807.1MB/221.8%, agent-cli 334.2MB/143.3%
- agent: turn 7245ms; cold/warm 6701ms/7245ms; cold-warm delta 0ms; pre-provider 6917ms; provider 1ms; metadata scans 5 (345.3ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7217.8ms; max 7245ms; pre-provider p95 6889.7ms
- agent CLI attribution: cold known 4472ms / unattributed 1899ms; warm known 4824ms / unattributed 2093ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1413.31ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6701ms; pre-provider 6371ms; provider 3ms; post-provider 327ms; response true
    - active window: metadata scans 3 (217.9ms total, max 122.86ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6371ms; provider 3ms; post-provider 327ms; unknown 4206.01ms; source agent.prepare 1579.98ms; plugins.metadata.scan 585.01ms
  - warm: total 7245ms; pre-provider 6917ms; provider 1ms; post-provider 327ms; response true
    - active window: metadata scans 2 (127.4ms total, max 115.79ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6917ms; provider 1ms; post-provider 327ms; unknown 4752.01ms; source agent.prepare 1579.98ms; plugins.metadata.scan 585.01ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6371 ms | 4472 ms | 1899 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-8e2a29af-kova-261203-052601-f30ef3/openclaw/timeline.jsonl |
  | warm | 6917 ms | 4824 ms | 2093 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-8e2a29af-kova-261203-052601-f30ef3/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 3831 ms | 1176 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1709 ms | 881 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 856 ms | 221 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 217 ms | 122 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 184 ms | 184 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 29 ms | 29 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3700 ms | 1367 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2308 ms | 1413 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 723 ms | 180 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 189 ms | 189 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 128 ms | 116 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-2ab680e0-kova-261203-052601-f30ef3
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 870.5 MB; tracked total 1174.3 MB; max CPU 203.9%; samples 26; roles command-tree 1101.2MB/234.9%, agent-process 870.5MB/203.9%, status-cli 806.7MB/218.5%, agent-cli 334.2MB/136.6%
- agent: turn 7219ms; cold/warm 6657ms/7219ms; cold-warm delta 0ms; pre-provider 6906ms; provider 1ms; metadata scans 5 (347.41ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7190.9ms; max 7219ms; pre-provider p95 6876.85ms
- agent CLI attribution: cold known 4471ms / unattributed 1852ms; warm known 4836ms / unattributed 2070ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1409.78ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6657ms; pre-provider 6323ms; provider 3ms; post-provider 331ms; response true
    - active window: metadata scans 3 (221.69ms total, max 123.75ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6323ms; provider 3ms; post-provider 331ms; unknown 4178.26ms; source agent.prepare 1551.74ms; plugins.metadata.scan 593ms
  - warm: total 7219ms; pre-provider 6906ms; provider 1ms; post-provider 312ms; response true
    - active window: metadata scans 2 (125.72ms total, max 113.45ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6906ms; provider 1ms; post-provider 312ms; unknown 4761.26ms; source agent.prepare 1551.74ms; plugins.metadata.scan 593ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6323 ms | 4471 ms | 1852 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-2ab680e0-kova-261203-052601-f30ef3/openclaw/timeline.jsonl |
  | warm | 6906 ms | 4836 ms | 2070 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-2ab680e0-kova-261203-052601-f30ef3/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3859 ms | 1186 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1710 ms | 881 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 816 ms | 204 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 222 ms | 124 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 188 ms | 188 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3681 ms | 1360 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2313 ms | 1410 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 733 ms | 178 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 182 ms | 182 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 125 ms | 113 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-67b331a3-kova-261203-052601-f30ef3
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 786.2 MB; tracked total 1085 MB; max CPU 201.3%; samples 26; roles command-tree 1012.9MB/232.4%, status-cli 825.5MB/197.8%, agent-process 786.2MB/201.3%, agent-cli 337.5MB/136.4%
- agent: turn 7079ms; cold/warm 6578ms/7079ms; cold-warm delta 0ms; pre-provider 6775ms; provider 1ms; metadata scans 5 (350.88ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7053.95ms; max 7079ms; pre-provider p95 6749.75ms
- agent CLI attribution: cold known 4428ms / unattributed 1842ms; warm known 4738ms / unattributed 2037ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1387.43ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6578ms; pre-provider 6270ms; provider 3ms; post-provider 305ms; response true
    - active window: metadata scans 3 (225.88ms total, max 122.28ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6270ms; provider 3ms; post-provider 305ms; unknown 4124.37ms; source agent.prepare 1545.85ms; plugins.metadata.scan 599.78ms
  - warm: total 7079ms; pre-provider 6775ms; provider 1ms; post-provider 303ms; response true
    - active window: metadata scans 2 (125ms total, max 113.43ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6775ms; provider 1ms; post-provider 303ms; unknown 4629.37ms; source agent.prepare 1545.85ms; plugins.metadata.scan 599.78ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6270 ms | 4428 ms | 1842 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-67b331a3-kova-261203-052601-f30ef3/openclaw/timeline.jsonl |
  | warm | 6775 ms | 4738 ms | 2037 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-67b331a3-kova-261203-052601-f30ef3/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3834 ms | 1178 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1673 ms | 886 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 842 ms | 215 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 226 ms | 122 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 183 ms | 183 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 29 ms | 29 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3644 ms | 1342 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2251 ms | 1387 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 705 ms | 176 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 183 ms | 183 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 125 ms | 113 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 24 ms | 24 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261203-052601-f30ef3-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261203-052601-f30ef3-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261203-052601-f30ef3-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-gateway-performance-man-005107f3-kova-261203-052601-f30ef3
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-gateway-performance-man-1e8be6a8-kova-261203-052601-f30ef3
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-gateway-performance-man-958fde53-kova-261203-052601-f30ef3
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-8e2a29af-kova-261203-052601-f30ef3
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-2ab680e0-kova-261203-052601-f30ef3
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261203-052601-f30ef3/kova-agent-cold-warm-message-67b331a3-kova-261203-052601-f30ef3

## Target Cleanup

- Runtime: `kova-local-mx7439d2-2av-6a539c41`
- Result: removed
- Duration: 427ms

