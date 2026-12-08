# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1688.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1688.4 MB, gateway-tree 1421.4 MB, command-tree 777.1 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1688.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1688.4 MB, gateway-tree 1421.4 MB, command-tree 777.1 MB |
| Blocking findings | 3 |
| Warnings | 0 |
| Records | 2 (FAIL:2) |

## Proof Completeness

- Completeness: complete: 2
- Required obligations: 120 total, 0 missing, 0 failed
- Categories: command: 102, artifact: 2, cleanup: 2, collector: 2, invariant: 12

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261208-051929-2b212e` |
| Generated | 2026-12-08T05:35:46.486Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1688.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1688.4 MB, gateway-tree 1421.4 MB, command-tree 777.1 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2174 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 17360ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1175.9 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 15784ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1175.9 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2174ms | 1688.4MB | n/a | 256.5% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 269.3% | 16258ms | 17360ms | 14673ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2174ms | 1688.4 MB | 2220.1 MB | n/a | n/a | gateway peak RSS 1688.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1688.4 MB, gateway-tree 1421.4 MB, command-tree 777.1 MB |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1491.1 MB | 16258ms | 17360ms | warm agent turn took 17360ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1688.4 MB (scenario gateway-performance/many-bundled-plugins); CPU 256.5% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1417.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 403% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1421.4 MB (scenario gateway-performance/many-bundled-plugins); CPU 292.6% (scenario gateway-performance/many-bundled-plugins)
- status-cli: RSS 1015.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 403% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1175.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 269.3% (scenario agent-cold-warm-message/mock-openai-provider)
- tool-runtime: RSS 60 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 269.3% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 592.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 230.9% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 498.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 193.2% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1838.1 MB | 402% | 1316.4 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1679.3 MB | 409.1% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261208-051929-2b212e/kova-gateway-performance-man-d48bd949-kova-261208-051929-2b212e
Measurements:
- startup: listening 2ms; health 2174ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 142ms; post-ready p95 2ms; failures 23; final failures 0; slowest startup-sample/cold-start 241ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1688.4 MB; tracked total 2220.1 MB; max CPU 256.5%; samples 162; roles gateway 1688.4MB/256.5%, command-tree 777.1MB/359.7%, gateway-tree 1421.4MB/292.6%, status-cli 740.4MB/353.4%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2788.69ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - gateway peak RSS 1688.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1688.4 MB, gateway-tree 1421.4 MB, command-tree 777.1 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261208-051929-2b212e/kova-agent-cold-warm-message-2c26dd1d-kova-261208-051929-2b212e
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1175.9 MB; tracked total 1491.1 MB; max CPU 269.3%; samples 176; roles command-tree 1417.9MB/403%, agent-process 1175.9MB/269.3%, status-cli 1015.6MB/403%, agent-cli 373.7MB/225.8%; performance thresholds skipped 17 (instrumented)
- agent: turn 17360ms; cold/warm 16258ms/17360ms; cold-warm delta 0ms; pre-provider 15784ms; provider 1ms; metadata scans 5 (371.3ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 17304.9ms; max 17360ms; pre-provider p95 15728.45ms
- agent CLI attribution: cold known 9942ms / unattributed 4731ms; warm known 10280ms / unattributed 5504ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 2840.99ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - warm agent turn took 17360ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 15784ms before provider work.
- Agent turns:
  - cold: total 16258ms; pre-provider 14673ms; provider 3ms; post-provider 1582ms; response true
    - active window: metadata scans 3 (230.46ms total, max 120.9ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14673ms; provider 3ms; post-provider 1582ms; unknown 8308.68ms; source agent.prepare 5692.88ms; plugins.metadata.scan 671.44ms
  - warm: total 17360ms; pre-provider 15784ms; provider 1ms; post-provider 1575ms; response true
    - active window: metadata scans 2 (140.84ms total, max 127.67ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 15784ms; provider 1ms; post-provider 1575ms; unknown 9419.68ms; source agent.prepare 5692.88ms; plugins.metadata.scan 671.44ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14673 ms | 9942 ms | 4731 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261208-051929-2b212e/kova-agent-cold-warm-message-2c26dd1d-kova-261208-051929-2b212e/openclaw/timeline.jsonl |
  | warm | 15784 ms | 10280 ms | 5504 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261208-051929-2b212e/kova-agent-cold-warm-message-2c26dd1d-kova-261208-051929-2b212e/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 5728 ms | 1749 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4378 ms | 2070 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 3110 ms | 939 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 310 ms | 310 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 230 ms | 121 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 49 ms | 49 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 5577 ms | 2841 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 5420 ms | 2039 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2582 ms | 822 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 280 ms | 280 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 141 ms | 128 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 48 ms | 48 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261208-051929-2b212e-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261208-051929-2b212e-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261208-051929-2b212e-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261208-051929-2b212e/kova-gateway-performance-man-d48bd949-kova-261208-051929-2b212e
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261208-051929-2b212e/kova-agent-cold-warm-message-2c26dd1d-kova-261208-051929-2b212e

## Target Cleanup

- Runtime: `kova-local-mxe924b8-2c6-0cd1a369`
- Result: removed
- Duration: 456ms

