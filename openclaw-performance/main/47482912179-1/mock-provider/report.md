# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1448.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1448.7 MB, gateway-tree 1426.2 MB, uncategorized 580.6 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1448.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1448.7 MB, gateway-tree 1426.2 MB, uncategorized 580.6 MB |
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
| Run ID | `kova-261205-051838-061431` |
| Generated | 2026-12-05T05:42:16.729Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1448.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1448.7 MB, gateway-tree 1426.2 MB, uncategorized 580.6 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2005 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1434.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1434.1 MB, gateway-tree 1398.7 MB, uncategorized 584.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2552 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1420.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1420.9 MB, gateway-tree 1410.2 MB, uncategorized 586.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2866 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[125.6%, 210.8%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2866 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2552ms | 1434.1MB | n/a | 190% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 181.4% | 7082ms | 7609ms | 6740ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2005ms | 1448.7 MB | 1999.4 MB | n/a | n/a | gateway peak RSS 1448.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1448.7 MB, gateway-tree 1426.2 MB, uncategorized 580.6 MB |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2552ms | 1434.1 MB | 1920.3 MB | n/a | n/a | gateway peak RSS 1434.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1434.1 MB, gateway-tree 1398.7 MB, uncategorized 584.7 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 2866ms | 1420.9 MB | 2009.1 MB | n/a | n/a | gateway peak RSS 1420.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1420.9 MB, gateway-tree 1410.2 MB, uncategorized 586.7 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1120.9 MB | 7219ms | 7696ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1133.7 MB | 7082ms | 7609ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1143.2 MB | 7024ms | 7524ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1448.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 256.2% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1426.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 290.3% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1070.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 232% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 840.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 185.5% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 812.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 232% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 586.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 158.6% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 363.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 147% (scenario gateway-performance/many-bundled-plugins)
- agent-cli: RSS 306.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 153.4% (scenario agent-cold-warm-message/mock-openai-provider)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1981.7 MB | 385.7% | 1319.2 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1829.7 MB | 299.9% | — |
| gateway-performance / cold-start | complete | 1796.2 MB | 307.4% | 1293 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1808.4 MB | 370.2% | — |
| gateway-performance / cold-start | complete | 1904.4 MB | 328.5% | 1302.7 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1794.9 MB | 324.1% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-gateway-performance-man-005107f3-kova-261205-051838-061431
Measurements:
- startup: listening 2ms; health 2005ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 249ms; post-ready p95 3ms; failures 10; final failures 0; slowest startup-sample/cold-start 249ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1448.7 MB; tracked total 1999.4 MB; max CPU 256.2%; samples 49; roles gateway 1448.7MB/256.2%, gateway-tree 1426.2MB/290.3%, uncategorized 580.6MB/158.6%, command-tree 534.4MB/182.8%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3535.82ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1448.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1448.7 MB, gateway-tree 1426.2 MB, uncategorized 580.6 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-gateway-performance-man-1e8be6a8-kova-261205-051838-061431
Measurements:
- startup: listening 1ms; health 2552ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 244ms; post-ready p95 2ms; failures 14; final failures 0; slowest startup-sample/warm-restart 244ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1434.1 MB; tracked total 1920.3 MB; max CPU 190%; samples 46; roles gateway 1434.1MB/190%, gateway-tree 1398.7MB/219.8%, command-tree 540.7MB/191.7%, uncategorized 584.7MB/156.6%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3475.32ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1434.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1434.1 MB, gateway-tree 1398.7 MB, uncategorized 584.7 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-gateway-performance-man-958fde53-kova-261205-051838-061431
Measurements:
- startup: listening 0ms; health 2866ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 244ms; post-ready p95 2ms; failures 15; final failures 0; slowest startup-sample/warm-restart 244ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1420.9 MB; tracked total 2009.1 MB; max CPU 178.9%; samples 47; roles gateway 1420.9MB/178.9%, command-tree 531.5MB/210.8%, gateway-tree 1410.2MB/200.8%, status-cli 531.5MB/210.8%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3475.44ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1420.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1420.9 MB, gateway-tree 1410.2 MB, uncategorized 586.7 MB
  - status-cli max CPU interval \[125.6%, 210.8%\] crosses threshold 200%; CPU measurement is inconclusive

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-8e2a29af-kova-261205-051838-061431
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 826.5 MB; tracked total 1120.9 MB; max CPU 179.6%; samples 27; roles command-tree 1047.8MB/225.7%, agent-process 826.5MB/179.6%, status-cli 757.9MB/225.7%, agent-cli 306.5MB/136.8%
- agent: turn 7696ms; cold/warm 7219ms/7696ms; cold-warm delta 0ms; pre-provider 7353ms; provider 1ms; metadata scans 5 (374.79ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7672.15ms; max 7696ms; pre-provider p95 7329.25ms
- agent CLI attribution: cold known 4884ms / unattributed 1994ms; warm known 5166ms / unattributed 2187ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1503.04ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 7219ms; pre-provider 6878ms; provider 3ms; post-provider 338ms; response true
    - active window: metadata scans 3 (231.94ms total, max 126.19ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6878ms; provider 3ms; post-provider 338ms; unknown 4566.37ms; source agent.prepare 1683.3ms; plugins.metadata.scan 628.33ms
  - warm: total 7696ms; pre-provider 7353ms; provider 1ms; post-provider 342ms; response true
    - active window: metadata scans 2 (142.85ms total, max 131.07ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7353ms; provider 1ms; post-provider 342ms; unknown 5041.37ms; source agent.prepare 1683.3ms; plugins.metadata.scan 628.33ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6878 ms | 4884 ms | 1994 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-8e2a29af-kova-261205-051838-061431/openclaw/timeline.jsonl |
  | warm | 7353 ms | 5166 ms | 2187 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-8e2a29af-kova-261205-051838-061431/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 4336 ms | 1390 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1821 ms | 919 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 899 ms | 240 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 232 ms | 126 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 189 ms | 189 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 31 ms | 31 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 4018 ms | 1503 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2447 ms | 1475 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 786 ms | 186 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 193 ms | 193 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 143 ms | 131 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-2ab680e0-kova-261205-051838-061431
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 829.3 MB; tracked total 1133.7 MB; max CPU 181.4%; samples 27; roles command-tree 1060.3MB/232%, agent-process 829.3MB/181.4%, status-cli 770MB/232%, agent-cli 303.1MB/153.4%
- agent: turn 7609ms; cold/warm 7082ms/7609ms; cold-warm delta 0ms; pre-provider 7272ms; provider 1ms; metadata scans 5 (370.21ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7582.65ms; max 7609ms; pre-provider p95 7245.4ms
- agent CLI attribution: cold known 4760ms / unattributed 1980ms; warm known 5091ms / unattributed 2181ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1495.78ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 7082ms; pre-provider 6740ms; provider 2ms; post-provider 340ms; response true
    - active window: metadata scans 3 (241.31ms total, max 126ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6740ms; provider 2ms; post-provider 340ms; unknown 4471.71ms; source agent.prepare 1642.97ms; plugins.metadata.scan 625.32ms
  - warm: total 7609ms; pre-provider 7272ms; provider 1ms; post-provider 336ms; response true
    - active window: metadata scans 2 (128.9ms total, max 115.63ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7272ms; provider 1ms; post-provider 336ms; unknown 5003.71ms; source agent.prepare 1642.97ms; plugins.metadata.scan 625.32ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6740 ms | 4760 ms | 1980 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-2ab680e0-kova-261205-051838-061431/openclaw/timeline.jsonl |
  | warm | 7272 ms | 5091 ms | 2181 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-2ab680e0-kova-261205-051838-061431/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 4176 ms | 1331 ms |
  | cold | `agent.startup` | `agent.startup` x8 | 8 | 0 | 1787 ms | 881 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 888 ms | 234 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 241 ms | 126 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 187 ms | 187 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3983 ms | 1495 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2401 ms | 1441 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 757 ms | 190 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 190 ms | 190 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 129 ms | 116 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-67b331a3-kova-261205-051838-061431
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 840.1 MB; tracked total 1143.2 MB; max CPU 185.5%; samples 26; roles command-tree 1070.4MB/216.3%, agent-process 840.1MB/185.5%, status-cli 812.9MB/216.3%, agent-cli 259.8MB/148%
- agent: turn 7524ms; cold/warm 7024ms/7524ms; cold-warm delta 0ms; pre-provider 7181ms; provider 1ms; metadata scans 5 (361.23ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7499ms; max 7524ms; pre-provider p95 7156.5ms
- agent CLI attribution: cold known 4737ms / unattributed 1954ms; warm known 5024ms / unattributed 2157ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1476.9ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 7024ms; pre-provider 6691ms; provider 3ms; post-provider 330ms; response true
    - active window: metadata scans 3 (233.4ms total, max 126.48ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6691ms; provider 3ms; post-provider 330ms; unknown 4446.98ms; source agent.prepare 1617.52ms; plugins.metadata.scan 626.5ms
  - warm: total 7524ms; pre-provider 7181ms; provider 1ms; post-provider 342ms; response true
    - active window: metadata scans 2 (127.83ms total, max 114.77ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7181ms; provider 1ms; post-provider 342ms; unknown 4936.98ms; source agent.prepare 1617.52ms; plugins.metadata.scan 626.5ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6691 ms | 4737 ms | 1954 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-67b331a3-kova-261205-051838-061431/openclaw/timeline.jsonl |
  | warm | 7181 ms | 5024 ms | 2157 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-67b331a3-kova-261205-051838-061431/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 4182 ms | 1337 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1770 ms | 891 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 880 ms | 233 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 233 ms | 126 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 189 ms | 189 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 3934 ms | 1477 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2387 ms | 1428 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 739 ms | 182 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 184 ms | 184 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 128 ms | 115 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 31 ms | 31 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261205-051838-061431-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261205-051838-061431-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261205-051838-061431-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-gateway-performance-man-005107f3-kova-261205-051838-061431
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-gateway-performance-man-1e8be6a8-kova-261205-051838-061431
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-gateway-performance-man-958fde53-kova-261205-051838-061431
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-8e2a29af-kova-261205-051838-061431
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-2ab680e0-kova-261205-051838-061431
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261205-051838-061431/kova-agent-cold-warm-message-67b331a3-kova-261205-051838-061431

## Target Cleanup

- Runtime: `kova-local-mx9ypgxh-2bj-ea7fa303`
- Result: removed
- Duration: 497ms

