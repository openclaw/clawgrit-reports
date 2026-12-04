# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1602.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1602.7 MB, gateway-tree 1478.9 MB, uncategorized 570.6 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1602.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1602.7 MB, gateway-tree 1478.9 MB, uncategorized 570.6 MB |
| Blocking findings | 5 |
| Warnings | 0 |
| Records | 6 (FAIL:3, PASS:3) |

## Proof Completeness

- Completeness: complete: 6
- Required obligations: 200 total, 0 missing, 0 failed
- Categories: command: 146, artifact: 6, cleanup: 6, collector: 6, invariant: 36

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261204-052009-e07b41` |
| Generated | 2026-12-04T05:42:52.462Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1602.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1602.7 MB, gateway-tree 1478.9 MB, uncategorized 570.6 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2205 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree peak RSS 1478.9 MB exceeded threshold 1440 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2205 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1407 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1407 MB, gateway-tree 1406.2 MB, uncategorized 565 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2115 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | status-cli max CPU interval \[151.6%, 204.9%\] crosses threshold 200%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2115 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1414.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1414.1 MB, gateway-tree 1408.5 MB, uncategorized 578.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2307 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2205ms | 1414.1MB | n/a | 208.1% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 177.5% | 5852ms | 6395ms | 5524ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2205ms | 1602.7 MB | 2070.9 MB | n/a | n/a | gateway peak RSS 1602.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1602.7 MB, gateway-tree 1478.9 MB, uncategorized 570.6 MB |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2115ms | 1407 MB | 2026 MB | n/a | n/a | gateway peak RSS 1407 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1407 MB, gateway-tree 1406.2 MB, uncategorized 565 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 2307ms | 1414.1 MB | 2048.3 MB | n/a | n/a | gateway peak RSS 1414.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1414.1 MB, gateway-tree 1408.5 MB, uncategorized 578.2 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1169.3 MB | 5852ms | 6355ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1171.5 MB | 5784ms | 6395ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1156.3 MB | 6033ms | 6433ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1602.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 232.7% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1478.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 250.2% (scenario gateway-performance/many-bundled-plugins)
- uncategorized: RSS 578.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 249% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1097.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 210.8% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 866.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 187.3% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 811.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 210.8% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 356.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 140.9% (scenario gateway-performance/many-bundled-plugins)
- agent-cli: RSS 345.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 158.2% (scenario agent-cold-warm-message/mock-openai-provider)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 2007.9 MB | 319.5% | 1372.6 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1860.4 MB | 329.3% | — |
| gateway-performance / cold-start | complete | 1899.1 MB | 331.7% | 1369 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1817.6 MB | 326.6% | — |
| gateway-performance / cold-start | complete | 1970.5 MB | 302.5% | 1372.8 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1775.8 MB | 366.7% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-gateway-performance-man-005107f3-kova-261204-052009-e07b41
Measurements:
- startup: listening 1ms; health 2205ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 151ms; post-ready p95 2ms; failures 12; final failures 0; slowest startup-sample/cold-start 151ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1602.7 MB; tracked total 2070.9 MB; max CPU 172.9%; samples 51; roles gateway 1602.7MB/172.9%, gateway-tree 1478.9MB/220.4%, command-tree 527.8MB/186.3%, uncategorized 570.6MB/150.4%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 8879.36ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1602.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1602.7 MB, gateway-tree 1478.9 MB, uncategorized 570.6 MB
  - gateway-tree peak RSS 1478.9 MB exceeded threshold 1440 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-gateway-performance-man-1e8be6a8-kova-261204-052009-e07b41
Measurements:
- startup: listening 0ms; health 2115ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 96ms; post-ready p95 2ms; failures 11; final failures 0; slowest startup-sample/warm-restart 96ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1407 MB; tracked total 2026 MB; max CPU 208.1%; samples 49; roles gateway 1407MB/208.1%, gateway-tree 1406.2MB/250.2%, uncategorized 565MB/225.9%, command-tree 551.3MB/204.9%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 9214.51ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1407 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1407 MB, gateway-tree 1406.2 MB, uncategorized 565 MB
  - status-cli max CPU interval \[151.6%, 204.9%\] crosses threshold 200%; CPU measurement is inconclusive

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-gateway-performance-man-958fde53-kova-261204-052009-e07b41
Measurements:
- startup: listening 1ms; health 2307ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 160ms; post-ready p95 1ms; failures 12; final failures 0; slowest startup-sample/warm-restart 160ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1414.1 MB; tracked total 2048.3 MB; max CPU 232.7%; samples 49; roles gateway 1414.1MB/232.7%, uncategorized 578.2MB/249%, gateway-tree 1408.5MB/232.7%, command-tree 577MB/192.9%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 9121.7ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1414.1 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1414.1 MB, gateway-tree 1408.5 MB, uncategorized 578.2 MB

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-8e2a29af-kova-261204-052009-e07b41
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 865.4 MB; tracked total 1169.3 MB; max CPU 177.5%; samples 23; roles command-tree 1095.8MB/210.8%, agent-process 865.4MB/177.5%, status-cli 811.2MB/210.8%, agent-cli 230.4MB/142%
- agent: turn 6355ms; cold/warm 5852ms/6355ms; cold-warm delta 0ms; pre-provider 6029ms; provider 1ms; metadata scans 5 (320.31ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6329.85ms; max 6355ms; pre-provider p95 6003.75ms
- agent CLI attribution: cold known 3910ms / unattributed 1614ms; warm known 4224ms / unattributed 1805ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1205.2ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 5852ms; pre-provider 5524ms; provider 2ms; post-provider 326ms; response true
    - active window: metadata scans 3 (202.28ms total, max 110.63ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5524ms; provider 2ms; post-provider 326ms; unknown 3639.58ms; source agent.prepare 1345.28ms; plugins.metadata.scan 539.14ms
  - warm: total 6355ms; pre-provider 6029ms; provider 1ms; post-provider 325ms; response true
    - active window: metadata scans 2 (118.03ms total, max 106.86ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6029ms; provider 1ms; post-provider 325ms; unknown 4144.58ms; source agent.prepare 1345.28ms; plugins.metadata.scan 539.14ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 5524 ms | 3910 ms | 1614 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-8e2a29af-kova-261204-052009-e07b41/openclaw/timeline.jsonl |
  | warm | 6029 ms | 4224 ms | 1805 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-8e2a29af-kova-261204-052009-e07b41/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3317 ms | 1010 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1511 ms | 756 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 727 ms | 170 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 201 ms | 110 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 155 ms | 155 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 25 ms | 25 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3153 ms | 1143 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2100 ms | 1205 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 617 ms | 148 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 153 ms | 153 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 118 ms | 107 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 25 ms | 25 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-2ab680e0-kova-261204-052009-e07b41
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 866.9 MB; tracked total 1171.5 MB; max CPU 175.6%; samples 24; roles command-tree 1097.9MB/195.1%, agent-process 866.9MB/175.6%, status-cli 709.3MB/195.1%, agent-cli 231MB/140.9%
- agent: turn 6395ms; cold/warm 5784ms/6395ms; cold-warm delta 0ms; pre-provider 6048ms; provider 1ms; metadata scans 5 (341.48ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6364.45ms; max 6395ms; pre-provider p95 6018.9ms
- agent CLI attribution: cold known 3851ms / unattributed 1615ms; warm known 4230ms / unattributed 1818ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1249.19ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 5784ms; pre-provider 5466ms; provider 2ms; post-provider 316ms; response true
    - active window: metadata scans 3 (225.13ms total, max 109.2ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5466ms; provider 2ms; post-provider 316ms; unknown 3534.11ms; source agent.prepare 1369.62ms; plugins.metadata.scan 562.27ms
  - warm: total 6395ms; pre-provider 6048ms; provider 1ms; post-provider 346ms; response true
    - active window: metadata scans 2 (116.35ms total, max 105.97ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6048ms; provider 1ms; post-provider 346ms; unknown 4116.11ms; source agent.prepare 1369.62ms; plugins.metadata.scan 562.27ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 5466 ms | 3851 ms | 1615 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-2ab680e0-kova-261204-052009-e07b41/openclaw/timeline.jsonl |
  | warm | 6048 ms | 4230 ms | 1818 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-2ab680e0-kova-261204-052009-e07b41/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3240 ms | 993 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1504 ms | 750 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 720 ms | 172 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 227 ms | 110 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 152 ms | 152 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 24 ms | 24 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3147 ms | 1141 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2087 ms | 1249 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 651 ms | 153 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 152 ms | 152 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 116 ms | 106 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 23 ms | 23 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-67b331a3-kova-261204-052009-e07b41
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 853.2 MB; tracked total 1156.3 MB; max CPU 187.3%; samples 23; roles command-tree 1082.8MB/206.3%, agent-process 853.2MB/187.3%, status-cli 736.6MB/190.9%, agent-cli 345.1MB/158.2%
- agent: turn 6433ms; cold/warm 6033ms/6433ms; cold-warm delta 0ms; pre-provider 6117ms; provider 1ms; metadata scans 5 (355.25ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6413ms; max 6433ms; pre-provider p95 6095.75ms
- agent CLI attribution: cold known 4002ms / unattributed 1690ms; warm known 4267ms / unattributed 1850ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1211.21ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6033ms; pre-provider 5692ms; provider 2ms; post-provider 339ms; response true
    - active window: metadata scans 3 (227.93ms total, max 120.07ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 5692ms; provider 2ms; post-provider 339ms; unknown 3758.82ms; source agent.prepare 1347.18ms; plugins.metadata.scan 586ms
  - warm: total 6433ms; pre-provider 6117ms; provider 1ms; post-provider 315ms; response true
    - active window: metadata scans 2 (127.32ms total, max 110.46ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6117ms; provider 1ms; post-provider 315ms; unknown 4183.82ms; source agent.prepare 1347.18ms; plugins.metadata.scan 586ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 5692 ms | 4002 ms | 1690 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-67b331a3-kova-261204-052009-e07b41/openclaw/timeline.jsonl |
  | warm | 6117 ms | 4267 ms | 1850 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-67b331a3-kova-261204-052009-e07b41/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3410 ms | 1035 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1551 ms | 782 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 723 ms | 174 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 228 ms | 120 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 164 ms | 164 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3281 ms | 1187 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2045 ms | 1211 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 626 ms | 152 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 160 ms | 160 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 127 ms | 110 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 27 ms | 27 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261204-052009-e07b41-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261204-052009-e07b41-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261204-052009-e07b41-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-gateway-performance-man-005107f3-kova-261204-052009-e07b41
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-gateway-performance-man-1e8be6a8-kova-261204-052009-e07b41
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-gateway-performance-man-958fde53-kova-261204-052009-e07b41
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-8e2a29af-kova-261204-052009-e07b41
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-2ab680e0-kova-261204-052009-e07b41
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261204-052009-e07b41/kova-agent-cold-warm-message-67b331a3-kova-261204-052009-e07b41

## Target Cleanup

- Runtime: `kova-local-mx8jbkxw-2ny-3da1ea5e`
- Result: removed
- Duration: 6023ms

