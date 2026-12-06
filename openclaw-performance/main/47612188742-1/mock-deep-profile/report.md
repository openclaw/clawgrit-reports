# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1722.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1722.9 MB, gateway-tree 1403.9 MB, command-tree 754.7 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1722.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1722.9 MB, gateway-tree 1403.9 MB, command-tree 754.7 MB |
| Blocking findings | 5 |
| Warnings | 0 |
| Records | 2 (FAIL:2) |

## Proof Completeness

- Completeness: complete: 2
- Required obligations: 120 total, 0 missing, 0 failed
- Categories: command: 102, artifact: 2, cleanup: 2, collector: 2, invariant: 12

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261206-051847-dfe358` |
| Generated | 2026-12-06T05:35:08.029Z |
| Mode | execution |
| Target | `local-build:/home/runner/work/openclaw/openclaw` |
| Platform | linux 7.0.0-1018-aws (x64) · v24.22.1 |
| Repeat / parallel | 1 / 1 |
| Auth | mock (openai) |
| Network frontage | port |

## Coverage

| Field | Value |
|---|---:|
| Records | 2 |
| Scenarios | 2 |
| States | 2 |
| FAIL | 2 |

## Findings

| Severity | Area | Scenario | Finding | Evidence |
|---|---|---|---|---|
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1722.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1722.9 MB, gateway-tree 1403.9 MB, command-tree 754.7 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2554 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway max CPU interval \[253.6%, 1136.5%\] crosses threshold 340%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2554 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree max CPU interval \[253.6%, 1136.5%\] crosses threshold 360%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2554 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 17521ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1209.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 15990ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1209.5 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2554ms | 1722.9MB | n/a | 1136.5% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 297.3% | 17079ms | 17521ms | 15472ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2554ms | 1722.9 MB | 2225.7 MB | n/a | n/a | gateway peak RSS 1722.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1722.9 MB, gateway-tree 1403.9 MB, command-tree 754.7 MB |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1525.7 MB | 17079ms | 17521ms | warm agent turn took 17521ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1722.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 1136.5% (scenario gateway-performance/many-bundled-plugins)
- uncategorized: RSS 627.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 1190.9% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1452.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 393.4% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1403.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 1136.5% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 1209.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 297.3% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1081.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 393.4% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 489 MB (scenario gateway-performance/many-bundled-plugins); CPU 202.8% (scenario gateway-performance/many-bundled-plugins)
- tool-runtime: RSS 59.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 297.3% (scenario agent-cold-warm-message/mock-openai-provider)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1886.7 MB | 437.8% | 1298 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1805.9 MB | 1134.9% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261206-051847-dfe358/kova-gateway-performance-man-d48bd949-kova-261206-051847-dfe358
Measurements:
- startup: listening 2ms; health 2554ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 122ms; post-ready p95 3ms; failures 26; final failures 0; slowest startup-sample/warm-restart 133ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1722.9 MB; tracked total 2225.7 MB; max CPU 1136.5%; samples 166; roles gateway 1722.9MB/1136.5%, uncategorized 627.2MB/1190.9%, gateway-tree 1403.9MB/1136.5%, command-tree 754.7MB/369.8%; performance thresholds skipped 6 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2894.08ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - gateway peak RSS 1722.9 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1722.9 MB, gateway-tree 1403.9 MB, command-tree 754.7 MB
  - gateway max CPU interval \[253.6%, 1136.5%\] crosses threshold 340%; CPU measurement is inconclusive
  - gateway-tree max CPU interval \[253.6%, 1136.5%\] crosses threshold 360%; CPU measurement is inconclusive

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261206-051847-dfe358/kova-agent-cold-warm-message-2c26dd1d-kova-261206-051847-dfe358
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1209.5 MB; tracked total 1525.7 MB; max CPU 297.3%; samples 180; roles command-tree 1452.8MB/393.4%, agent-process 1209.5MB/297.3%, status-cli 1081.3MB/393.4%, agent-cli 374.8MB/227.7%; performance thresholds skipped 17 (instrumented)
- agent: turn 17521ms; cold/warm 17079ms/17521ms; cold-warm delta 0ms; pre-provider 15990ms; provider 1ms; metadata scans 5 (398.73ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 17498.9ms; max 17521ms; pre-provider p95 15964.1ms
- agent CLI attribution: cold known 10016ms / unattributed 5456ms; warm known 10574ms / unattributed 5416ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 2882.67ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - warm agent turn took 17521ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 15990ms before provider work.
- Agent turns:
  - cold: total 17079ms; pre-provider 15472ms; provider 3ms; post-provider 1604ms; response true
    - active window: metadata scans 3 (260.95ms total, max 122.8ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 15472ms; provider 3ms; post-provider 1604ms; unknown 9236.3ms; source agent.prepare 5533.13ms; plugins.metadata.scan 702.57ms
  - warm: total 17521ms; pre-provider 15990ms; provider 1ms; post-provider 1530ms; response true
    - active window: metadata scans 2 (137.78ms total, max 122.67ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 15990ms; provider 1ms; post-provider 1530ms; unknown 9754.3ms; source agent.prepare 5533.13ms; plugins.metadata.scan 702.57ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 15472 ms | 10016 ms | 5456 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261206-051847-dfe358/kova-agent-cold-warm-message-2c26dd1d-kova-261206-051847-dfe358/openclaw/timeline.jsonl |
  | warm | 15990 ms | 10574 ms | 5416 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261206-051847-dfe358/kova-agent-cold-warm-message-2c26dd1d-kova-261206-051847-dfe358/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 5876 ms | 1810 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4718 ms | 2037 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2762 ms | 831 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 286 ms | 286 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 261 ms | 123 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 51 ms | 51 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 5782 ms | 2882 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5357 ms | 2003 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2772 ms | 784 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 287 ms | 287 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 137 ms | 122 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 47 ms | 47 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261206-051847-dfe358-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261206-051847-dfe358-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261206-051847-dfe358-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261206-051847-dfe358/kova-gateway-performance-man-d48bd949-kova-261206-051847-dfe358
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261206-051847-dfe358/kova-agent-cold-warm-message-2c26dd1d-kova-261206-051847-dfe358

## Target Cleanup

- Runtime: `kova-local-mxbe5ild-2bc-14c02447`
- Result: removed
- Duration: 456ms

