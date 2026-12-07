# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1704.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1704.2 MB, gateway-tree 1415.2 MB, command-tree 730.5 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1704.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1704.2 MB, gateway-tree 1415.2 MB, command-tree 730.5 MB |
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
| Run ID | `kova-261207-052151-8f1295` |
| Generated | 2026-12-07T05:38:21.721Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1704.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1704.2 MB, gateway-tree 1415.2 MB, command-tree 730.5 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2048 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 16828ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1212.6 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 15354ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1212.6 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2048ms | 1704.2MB | n/a | 260.2% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 334.5% | 16179ms | 16828ms | 14656ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2048ms | 1704.2 MB | 2211.2 MB | n/a | n/a | gateway peak RSS 1704.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1704.2 MB, gateway-tree 1415.2 MB, command-tree 730.5 MB |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1533.9 MB | 16179ms | 16828ms | warm agent turn took 16828ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1704.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 260.2% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1460.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 432.4% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1119.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 387.5% (scenario gateway-performance/many-bundled-plugins)
- gateway-tree: RSS 1415.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 315.1% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 1212.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 334.5% (scenario agent-cold-warm-message/mock-openai-provider)
- tool-runtime: RSS 61.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 334.5% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 639.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 238% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 498.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 196.4% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1829.4 MB | 435.2% | 1318.6 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1780.9 MB | 449.1% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261207-052151-8f1295/kova-gateway-performance-man-d48bd949-kova-261207-052151-8f1295
Measurements:
- startup: listening 1ms; health 2048ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 122ms; post-ready p95 2ms; failures 20; final failures 0; slowest startup-sample/cold-start 155ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1704.2 MB; tracked total 2211.2 MB; max CPU 260.2%; samples 167; roles gateway 1704.2MB/260.2%, command-tree 730.5MB/403.3%, gateway-tree 1415.2MB/315.1%, status-cli 730.5MB/387.5%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3328.25ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - gateway peak RSS 1704.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1704.2 MB, gateway-tree 1415.2 MB, command-tree 730.5 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261207-052151-8f1295/kova-agent-cold-warm-message-2c26dd1d-kova-261207-052151-8f1295
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1212.6 MB; tracked total 1533.9 MB; max CPU 334.5%; samples 174; roles command-tree 1460.7MB/432.4%, agent-process 1212.6MB/334.5%, status-cli 1119.9MB/364.1%, agent-cli 406.9MB/219.1%; performance thresholds skipped 17 (instrumented)
- agent: turn 16828ms; cold/warm 16179ms/16828ms; cold-warm delta 0ms; pre-provider 15354ms; provider 1ms; metadata scans 5 (391.68ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 16795.55ms; max 16828ms; pre-provider p95 15319.1ms
- agent CLI attribution: cold known 9880ms / unattributed 4776ms; warm known 10093ms / unattributed 5261ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 2814.35ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - warm agent turn took 16828ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 15354ms before provider work.
- Agent turns:
  - cold: total 16179ms; pre-provider 14656ms; provider 3ms; post-provider 1520ms; response true
    - active window: metadata scans 3 (257.19ms total, max 125.54ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14656ms; provider 3ms; post-provider 1520ms; unknown 8280.04ms; source agent.prepare 5685.25ms; plugins.metadata.scan 690.71ms
  - warm: total 16828ms; pre-provider 15354ms; provider 1ms; post-provider 1473ms; response true
    - active window: metadata scans 2 (134.49ms total, max 121.14ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 15354ms; provider 1ms; post-provider 1473ms; unknown 8978.04ms; source agent.prepare 5685.25ms; plugins.metadata.scan 690.71ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14656 ms | 9880 ms | 4776 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261207-052151-8f1295/kova-agent-cold-warm-message-2c26dd1d-kova-261207-052151-8f1295/openclaw/timeline.jsonl |
  | warm | 15354 ms | 10093 ms | 5261 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261207-052151-8f1295/kova-agent-cold-warm-message-2c26dd1d-kova-261207-052151-8f1295/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5731 ms | 1747 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4525 ms | 2008 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 3072 ms | 963 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 282 ms | 282 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 256 ms | 125 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 47 ms | 47 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 5474 ms | 2814 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 5229 ms | 1954 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2613 ms | 808 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 277 ms | 277 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 134 ms | 121 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 50 ms | 50 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261207-052151-8f1295-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261207-052151-8f1295-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261207-052151-8f1295-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261207-052151-8f1295/kova-gateway-performance-man-d48bd949-kova-261207-052151-8f1295
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261207-052151-8f1295/kova-agent-cold-warm-message-2c26dd1d-kova-261207-052151-8f1295

## Target Cleanup

- Runtime: `kova-local-mxctpb6e-2ay-387dc5f9`
- Result: removed
- Duration: 437ms

