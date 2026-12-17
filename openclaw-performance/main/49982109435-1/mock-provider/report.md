# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1508.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1508.5 MB, gateway-tree 1301.8 MB, uncategorized 607.6 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1508.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1508.5 MB, gateway-tree 1301.8 MB, uncategorized 607.6 MB |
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
| Run ID | `kova-261217-051832-f9b160` |
| Generated | 2026-12-17T05:41:27.163Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1508.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1508.5 MB, gateway-tree 1301.8 MB, uncategorized 607.6 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 1923 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1480.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1480.2 MB, gateway-tree 1291.1 MB, uncategorized 608.9 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2169 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1469.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1469.3 MB, gateway-tree 1335 MB, command-tree 616.2 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2405 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 3 | FAIL:3 | 2169ms | 1480.2MB | n/a | 188% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 3 | PASS:3 | n/a | 0MB | n/a | 156.5% | 6768ms | 7084ms | 6457ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 1923ms | 1508.5 MB | 1867.2 MB | n/a | n/a | gateway peak RSS 1508.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1508.5 MB, gateway-tree 1301.8 MB, uncategorized 607.6 MB |
| 2 | FAIL | gateway-performance/many-bundled-plugins |  | 2169ms | 1480.2 MB | 1851.9 MB | n/a | n/a | gateway peak RSS 1480.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1480.2 MB, gateway-tree 1291.1 MB, uncategorized 608.9 MB |
| 3 | FAIL | gateway-performance/many-bundled-plugins |  | 2405ms | 1469.3 MB | 1980.1 MB | n/a | n/a | gateway peak RSS 1469.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1469.3 MB, gateway-tree 1335 MB, command-tree 616.2 MB |
| 1 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1088.3 MB | 6768ms | 7084ms |  |
| 2 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1089.5 MB | 6780ms | 6993ms |  |
| 3 | PASS | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1156.5 MB | 6569ms | 7350ms |  |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1508.5 MB (scenario gateway-performance/many-bundled-plugins); CPU 258.3% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1335 MB (scenario gateway-performance/many-bundled-plugins); CPU 282.4% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1083.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 215.6% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 852.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 159.2% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 840.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 215.6% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 608.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 150.7% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 345.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 136.9% (scenario gateway-performance/many-bundled-plugins)
- agent-cli: RSS 327.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 145.4% (scenario agent-cold-warm-message/mock-openai-provider)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1775.2 MB | 298.8% | 1219.2 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1835.8 MB | 383.1% | — |
| gateway-performance / cold-start | complete | 1856.2 MB | 341% | 1205.5 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1798.6 MB | 349.3% | — |
| gateway-performance / cold-start | complete | 1789.8 MB | 310.9% | 1207.5 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1845.3 MB | 338.3% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-gateway-performance-man-005107f3-kova-261217-051832-f9b160
Measurements:
- startup: listening 1ms; health 1923ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 208ms; post-ready p95 2ms; failures 11; final failures 0; slowest startup-sample/cold-start 208ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1508.5 MB; tracked total 1867.2 MB; max CPU 188%; samples 45; roles gateway 1508.5MB/188%, gateway-tree 1301.8MB/218.3%, uncategorized 607.6MB/150.7%, command-tree 575.5MB/174.7%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2394.68ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1508.5 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1508.5 MB, gateway-tree 1301.8 MB, uncategorized 607.6 MB

### gateway-performance sample 2

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-gateway-performance-man-1e8be6a8-kova-261217-051832-f9b160
Measurements:
- startup: listening 1ms; health 2169ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 219ms; post-ready p95 1ms; failures 11; final failures 0; slowest startup-sample/cold-start 219ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1480.2 MB; tracked total 1851.9 MB; max CPU 258.3%; samples 45; roles gateway 1480.2MB/258.3%, gateway-tree 1291.1MB/282.4%, uncategorized 608.9MB/145%, command-tree 573.6MB/176.9%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2548.87ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1480.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1480.2 MB, gateway-tree 1291.1 MB, uncategorized 608.9 MB

### gateway-performance sample 3

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-gateway-performance-man-958fde53-kova-261217-051832-f9b160
Measurements:
- startup: listening 0ms; health 2405ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 209ms; post-ready p95 2ms; failures 14; final failures 0; slowest startup-sample/cold-start 209ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1469.3 MB; tracked total 1980.1 MB; max CPU 167.5%; samples 45; roles gateway 1469.3MB/167.5%, command-tree 616.2MB/198.2%, gateway-tree 1335MB/195.6%, status-cli 616.2MB/198.2%
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2516.71ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 0/0/0
- Violations:
  - gateway peak RSS 1469.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1469.3 MB, gateway-tree 1335 MB, command-tree 616.2 MB

### agent-cold-warm-message sample 1

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-8e2a29af-kova-261217-051832-f9b160
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 789.4 MB; tracked total 1088.3 MB; max CPU 155.2%; samples 26; roles command-tree 1016MB/204.5%, status-cli 840.6MB/204.5%, agent-process 789.4MB/155.2%, agent-cli 304.8MB/142.9%
- agent: turn 7084ms; cold/warm 6768ms/7084ms; cold-warm delta 0ms; pre-provider 6782ms; provider 1ms; metadata scans 4 (268.57ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7068.2ms; max 7084ms; pre-provider p95 6765.75ms
- agent CLI attribution: cold known 4686ms / unattributed 1771ms; warm known 4785ms / unattributed 1997ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1447.74ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6768ms; pre-provider 6457ms; provider 2ms; post-provider 309ms; response true
    - active window: metadata scans 2 (151.56ms total, max 135.69ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6457ms; provider 2ms; post-provider 309ms; unknown 4401.86ms; source agent.prepare 1520.83ms; plugins.metadata.scan 534.31ms
  - warm: total 7084ms; pre-provider 6782ms; provider 1ms; post-provider 301ms; response true
    - active window: metadata scans 2 (117.01ms total, max 103.82ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6782ms; provider 1ms; post-provider 301ms; unknown 4726.86ms; source agent.prepare 1520.83ms; plugins.metadata.scan 534.31ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6457 ms | 4686 ms | 1771 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-8e2a29af-kova-261217-051832-f9b160/openclaw/timeline.jsonl |
  | warm | 6782 ms | 4785 ms | 1997 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-8e2a29af-kova-261217-051832-f9b160/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 4335 ms | 1342 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1720 ms | 867 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 800 ms | 209 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 242 ms | 242 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 152 ms | 136 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3826 ms | 1448 ms |
  | warm | `agent.startup` | `agent.startup` x8 | 8 | 0 | 2246 ms | 1317 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 723 ms | 181 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 233 ms | 233 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 118 ms | 104 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 27 ms | 27 ms |

### agent-cold-warm-message sample 2

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-2ab680e0-kova-261217-051832-f9b160
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 789.6 MB; tracked total 1089.5 MB; max CPU 156.5%; samples 25; roles command-tree 1016.6MB/212.3%, agent-process 789.6MB/156.5%, status-cli 781.5MB/212.3%, agent-cli 327.9MB/145.4%
- agent: turn 6993ms; cold/warm 6780ms/6993ms; cold-warm delta 0ms; pre-provider 6687ms; provider 1ms; metadata scans 4 (249.92ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 6982.35ms; max 6993ms; pre-provider p95 6676.4ms
- agent CLI attribution: cold known 4648ms / unattributed 1827ms; warm known 4694ms / unattributed 1993ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1335.26ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6780ms; pre-provider 6475ms; provider 2ms; post-provider 303ms; response true
    - active window: metadata scans 2 (131.5ms total, max 118.74ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6475ms; provider 2ms; post-provider 303ms; unknown 4491.23ms; source agent.prepare 1456.29ms; plugins.metadata.scan 527.48ms
  - warm: total 6993ms; pre-provider 6687ms; provider 1ms; post-provider 305ms; response true
    - active window: metadata scans 2 (118.42ms total, max 105.32ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6687ms; provider 1ms; post-provider 305ms; unknown 4703.23ms; source agent.prepare 1456.29ms; plugins.metadata.scan 527.48ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6475 ms | 4648 ms | 1827 ms | 2 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-2ab680e0-kova-261217-051832-f9b160/openclaw/timeline.jsonl |
  | warm | 6687 ms | 4694 ms | 1993 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-2ab680e0-kova-261217-051832-f9b160/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 3973 ms | 1265 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1882 ms | 947 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 773 ms | 203 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 239 ms | 239 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 131 ms | 119 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 27 ms | 27 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3590 ms | 1335 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 2275 ms | 1322 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 681 ms | 193 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 237 ms | 237 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 118 ms | 105 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |

### agent-cold-warm-message sample 3

- Status: PASS
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-67b331a3-kova-261217-051832-f9b160
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 852.3 MB; tracked total 1156.5 MB; max CPU 159.2%; samples 26; roles command-tree 1083.1MB/215.6%, agent-process 852.3MB/159.2%, status-cli 805.3MB/215.6%, agent-cli 269.6MB/134%
- agent: turn 7350ms; cold/warm 6569ms/7350ms; cold-warm delta 0ms; pre-provider 7038ms; provider 1ms; metadata scans 4 (267.51ms); event-loop n/a; polls 0; cleanup n/a; diagnosis agent-latency-attributed; leaks 0
- Agent turn stats: count 2; p95 7310.95ms; max 7350ms; pre-provider p95 6998.25ms
- agent CLI attribution: cold known 4454ms / unattributed 1789ms; warm known 5028ms / unattributed 2010ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span cli.command-startup 1470.31ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 0/0/0
- Agent turns:
  - cold: total 6569ms; pre-provider 6243ms; provider 3ms; post-provider 323ms; response true
    - active window: metadata scans 2 (133.06ms total, max 118.64ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 6243ms; provider 3ms; post-provider 323ms; unknown 4200.38ms; source agent.prepare 1507.2ms; plugins.metadata.scan 535.42ms
  - warm: total 7350ms; pre-provider 7038ms; provider 1ms; post-provider 311ms; response true
    - active window: metadata scans 2 (134.45ms total, max 119.54ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 7038ms; provider 1ms; post-provider 311ms; unknown 4995.38ms; source agent.prepare 1507.2ms; plugins.metadata.scan 535.42ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 6243 ms | 4454 ms | 1789 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-67b331a3-kova-261217-051832-f9b160/openclaw/timeline.jsonl |
  | warm | 7038 ms | 5028 ms | 2010 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-67b331a3-kova-261217-051832-f9b160/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 3975 ms | 1259 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 1676 ms | 839 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 799 ms | 210 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 239 ms | 239 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 133 ms | 119 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 26 ms | 26 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 4030 ms | 1470 ms |
  | warm | `agent.startup` | `agent.startup` x8 | 8 | 0 | 2347 ms | 1354 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 710 ms | 194 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 265 ms | 265 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 135 ms | 120 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 28 ms | 28 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261217-051832-f9b160-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261217-051832-f9b160-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-provider/kova-261217-051832-f9b160-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-gateway-performance-man-005107f3-kova-261217-051832-f9b160
- collector-root gateway-performance#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-gateway-performance-man-1e8be6a8-kova-261217-051832-f9b160
- collector-root gateway-performance#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-gateway-performance-man-958fde53-kova-261217-051832-f9b160
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-8e2a29af-kova-261217-051832-f9b160
- collector-root agent-cold-warm-message#2: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-2ab680e0-kova-261217-051832-f9b160
- collector-root agent-cold-warm-message#3: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-provider/artifacts/kova-261217-051832-f9b160/kova-agent-cold-warm-message-67b331a3-kova-261217-051832-f9b160

## Target Cleanup

- Runtime: `kova-local-mxr3zkjt-2af-ee498cf4`
- Result: removed
- Duration: 11713ms

