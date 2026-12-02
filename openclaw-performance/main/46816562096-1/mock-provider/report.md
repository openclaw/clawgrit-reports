# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1416.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1456.1 MB, gateway 1416.7 MB, uncategorized 569.8 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1416.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1456.1 MB, gateway 1416.7 MB, uncategorized 569.8 MB |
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
| Run ID | `kova-261202-052449-3bca86` |
| Generated | 2026-12-02T05:47:53.138Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1416.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1456.1 MB, gateway 1416.7 MB, uncategorized 569.8 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2103 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree peak RSS 1456.1 MB exceeded threshold 1440 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2103 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1401.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1401.9 MB, gateway-tree 1379.8 MB, uncategorized 591.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2105 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1515.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1515.2 MB, gateway-tree 1370.2 MB, uncategorized 585.5 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2362 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2105ms | 1416.7MB | n/a | 250.2% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 192.8% | 6657ms | 7205ms | 6339ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2103ms | 1416.7 MB | 1983.1 MB | n/a | n/a | gateway peak RSS 1416.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1456.1 MB, gateway 1416.7 MB, uncategorized 569.8 MB |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2105ms | 1401.9 MB | 1984.9 MB | n/a | n/a | gateway peak RSS 1401.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1401.9 MB, gateway-tree 1379.8 MB, uncategorized 591.7 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 2362ms | 1515.2 MB | 1960.8 MB | n/a | n/a | gateway peak RSS 1515.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1515.2 MB, gateway-tree 1370.2 MB, uncategorized 585.5 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1133.7 MB | 6628ms | 7204ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1077.2 MB | 6657ms | 7205ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1168.3 MB | 6708ms | 7253ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1515.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 253.9% (scenario gateway-performance/many-bundled-plugins)
- uncategorized: RSS 591.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 272.1% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1456.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 258.5% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1095.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 228.3% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 865.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 194.4% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 831.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 228.3% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-cli: RSS 339.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 137.3% (scenario agent-cold-warm-message/mock-openai-provider)
- plugin-cli: RSS 237.3 MB (scenario gateway-performance/many-bundled-plugins); CPU 140.6% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1874.2 MB | 368.1% | 1349 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1680.5 MB | 363.8% | — |
| gateway-performance / cold-start | complete | 1901.5 MB | 352% | 1340.4 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1764.7 MB | 304.2% | — |
| gateway-performance / cold-start | complete | 1922 MB | 314.8% | 1328.9 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1807.6 MB | 335.4% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-gateway-performance-man-005107f3-kova-261202-052449-3bca86
Measurements:
- startup: listening 1ms; health 2103ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 111ms; post-ready p95 3ms; failures 12; final failures 0; slowest startup-sample/cold-start 111ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1416.7 MB; tracked total 1983.1 MB; max CPU 185.7%; samples 50; roles gateway-tree 1456.1MB/215.8%, gateway 1416.7MB/185.7%, uncategorized 569.8MB/165.1%, command-tree 539.9MB/185.3%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 7305.87ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1416.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway-tree 1456.1 MB, gateway 1416.7 MB, uncategorized 569.8 MB
  - gateway-tree peak RSS 1456.1 MB exceeded threshold 1440 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-gateway-performance-man-1e8be6a8-kova-261202-052449-3bca86
Measurements:
- startup: listening 0ms; health 2105ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 201ms; post-ready p95 3ms; failures 11; final failures 0; slowest startup-sample/warm-restart 201ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1401.9 MB; tracked total 1984.9 MB; max CPU 250.2%; samples 49; roles gateway 1401.9MB/250.2%, uncategorized 591.7MB/267.3%, gateway-tree 1379.8MB/258.5%, command-tree 551.6MB/188%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 7510.67ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1401.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1401.9 MB, gateway-tree 1379.8 MB, uncategorized 591.7 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-gateway-performance-man-958fde53-kova-261202-052449-3bca86
Measurements:
- startup: listening 0ms; health 2362ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 66ms; post-ready p95 3ms; failures 13; final failures 0; slowest startup-sample/cold-start 66ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1515.2 MB; tracked total 1960.8 MB; max CPU 253.9%; samples 49; roles gateway 1515.2MB/253.9%, uncategorized 585.5MB/272.1%, gateway-tree 1370.2MB/253.9%, command-tree 524.7MB/184.7%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 7577.83ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1515.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1515.2 MB, gateway-tree 1370.2 MB, uncategorized 585.5 MB

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-8e2a29af-kova-261202-052449-3bca86
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 856.2 MB; tracked total 1133.7 MB; max CPU 192.5%; samples 26; roles command-tree 1061.4MB/222.8%, agent-process 856.2MB/192.5%, status-cli 831.1MB/214.3%, agent-cli 339.2MB/137.3%
- agent: turn 7204ms; cold/warm 6628ms/7204ms; cold-warm delta 0ms; pre-provider 6883ms; provider 0ms; metadata scans 7 (384.7ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7175.2ms; max 7204ms; pre-provider p95 6853.85ms
- agent CLI attribution: cold known 4522ms / unattributed 1778ms; warm known 4836ms / unattributed 2047ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1435.66ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6628ms; pre-provider 6300ms; provider 3ms; post-provider 325ms; response true
    - active window: metadata scans 4 (240.69ms total, max 127.56ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6300ms; provider 3ms; post-provider 325ms; unknown 4038.74ms; source agent.prepare 1619.41ms; plugins.metadata.scan 641.85ms
  - warm: total 7204ms; pre-provider 6883ms; provider 0ms; post-provider 321ms; response true
    - active window: metadata scans 3 (144.01ms total, max 113.02ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6883ms; provider 0ms; post-provider 321ms; unknown 4621.74ms; source agent.prepare 1619.41ms; plugins.metadata.scan 641.85ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6300 ms | 4522 ms | 1778 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-8e2a29af-kova-261202-052449-3bca86/openclaw/timeline.jsonl |
  | warm | 6883 ms | 4836 ms | 2047 ms | 0 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-8e2a29af-kova-261202-052449-3bca86/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3676 ms | 1085 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1810 ms | 890 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 875 ms | 225 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 241 ms | 127 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 190 ms | 190 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3470 ms | 1246 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2417 ms | 1435 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 746 ms | 200 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 189 ms | 189 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 143 ms | 113 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 24 ms | 24 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-2ab680e0-kova-261202-052449-3bca86
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 854.4 MB; tracked total 1077.2 MB; max CPU 192.8%; samples 26; roles command-tree 1004.4MB/227.5%, agent-process 854.4MB/192.8%, status-cli 803.7MB/227.5%, agent-cli 335.7MB/134.8%
- agent: turn 7205ms; cold/warm 6657ms/7205ms; cold-warm delta 0ms; pre-provider 6888ms; provider 1ms; metadata scans 7 (388.89ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7177.6ms; max 7205ms; pre-provider p95 6860.55ms
- agent CLI attribution: cold known 4539ms / unattributed 1800ms; warm known 4852ms / unattributed 2036ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1432.76ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6657ms; pre-provider 6339ms; provider 2ms; post-provider 316ms; response true
    - active window: metadata scans 4 (244.09ms total, max 126.6ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6339ms; provider 2ms; post-provider 316ms; unknown 4060.42ms; source agent.prepare 1636.17ms; plugins.metadata.scan 642.41ms
  - warm: total 7205ms; pre-provider 6888ms; provider 1ms; post-provider 316ms; response true
    - active window: metadata scans 3 (144.8ms total, max 115.26ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6888ms; provider 1ms; post-provider 316ms; unknown 4609.42ms; source agent.prepare 1636.17ms; plugins.metadata.scan 642.41ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6339 ms | 4539 ms | 1800 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-2ab680e0-kova-261202-052449-3bca86/openclaw/timeline.jsonl |
  | warm | 6888 ms | 4852 ms | 2036 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-2ab680e0-kova-261202-052449-3bca86/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3662 ms | 1085 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1824 ms | 901 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 900 ms | 242 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 243 ms | 126 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 190 ms | 190 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3508 ms | 1258 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2419 ms | 1433 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 735 ms | 194 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 188 ms | 188 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 144 ms | 115 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-67b331a3-kova-261202-052449-3bca86
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 865.6 MB; tracked total 1168.3 MB; max CPU 194.4%; samples 26; roles command-tree 1095.5MB/228.3%, agent-process 865.6MB/194.4%, status-cli 800MB/228.3%, agent-cli 336MB/136.2%
- agent: turn 7253ms; cold/warm 6708ms/7253ms; cold-warm delta 0ms; pre-provider 6927ms; provider 1ms; metadata scans 7 (380.55ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7225.75ms; max 7253ms; pre-provider p95 6899.6ms
- agent CLI attribution: cold known 4572ms / unattributed 1807ms; warm known 4878ms / unattributed 2049ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 1433.53ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6708ms; pre-provider 6379ms; provider 3ms; post-provider 326ms; response true
    - active window: metadata scans 4 (234.09ms total, max 124.15ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6379ms; provider 3ms; post-provider 326ms; unknown 4058.3ms; source agent.prepare 1682.96ms; plugins.metadata.scan 637.74ms
  - warm: total 7253ms; pre-provider 6927ms; provider 1ms; post-provider 325ms; response true
    - active window: metadata scans 3 (146.46ms total, max 114.9ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6927ms; provider 1ms; post-provider 325ms; unknown 4606.3ms; source agent.prepare 1682.96ms; plugins.metadata.scan 637.74ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6379 ms | 4572 ms | 1807 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-67b331a3-kova-261202-052449-3bca86/openclaw/timeline.jsonl |
  | warm | 6927 ms | 4878 ms | 2049 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-67b331a3-kova-261202-052449-3bca86/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3717 ms | 1103 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1807 ms | 898 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 944 ms | 255 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 233 ms | 124 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 189 ms | 189 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3510 ms | 1259 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2432 ms | 1434 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 739 ms | 193 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 191 ms | 191 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 147 ms | 115 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 30 ms | 30 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261202-052449-3bca86-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261202-052449-3bca86-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261202-052449-3bca86-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-gateway-performance-man-005107f3-kova-261202-052449-3bca86
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-gateway-performance-man-1e8be6a8-kova-261202-052449-3bca86
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-gateway-performance-man-958fde53-kova-261202-052449-3bca86
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-8e2a29af-kova-261202-052449-3bca86
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-2ab680e0-kova-261202-052449-3bca86
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261202-052449-3bca86/kova-agent-cold-warm-message-67b331a3-kova-261202-052449-3bca86

## Target Cleanup

- Runtime: `kova-local-mx5olvgo-2bx-10679d3b`
- Result: removed
- Duration: 454ms

