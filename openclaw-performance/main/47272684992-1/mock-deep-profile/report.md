# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1689.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1689.2 MB, gateway-tree 1478.2 MB, command-tree 762.5 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1689.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1689.2 MB, gateway-tree 1478.2 MB, command-tree 762.5 MB |
| Blocking findings | 4 |
| Warnings | 0 |
| Records | 2 (FAIL:2) |

## Proof Completeness

- Completeness: complete: 2
- Required obligations: 120 total, 0 missing, 0 failed
- Categories: command: 102, artifact: 2, cleanup: 2, collector: 2, invariant: 12

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261204-052020-9cd6f2` |
| Generated | 2026-12-04T05:36:41.305Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1689.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1689.2 MB, gateway-tree 1478.2 MB, command-tree 762.5 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 1816 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree peak RSS 1478.2 MB exceeded threshold 1440 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 1816 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 16360ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1212.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 14960ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1212.5 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 1816ms | 1689.2MB | n/a | 264.4% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 269.4% | 15860ms | 16360ms | 14455ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 1816ms | 1689.2 MB | 2305.4 MB | n/a | n/a | gateway peak RSS 1689.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1689.2 MB, gateway-tree 1478.2 MB, command-tree 762.5 MB |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1531.9 MB | 15860ms | 16360ms | warm agent turn took 16360ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1689.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 264.4% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1458.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 413.4% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1478.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 288.4% (scenario gateway-performance/many-bundled-plugins)
- status-cli: RSS 1094.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 405.7% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1212.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 269.4% (scenario agent-cold-warm-message/mock-openai-provider)
- tool-runtime: RSS 62.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 269.4% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 632.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 266.9% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 472.8 MB (scenario gateway-performance/many-bundled-plugins); CPU 228.1% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 2045.6 MB | 411.4% | 1370.7 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1830.5 MB | 441.5% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261204-052020-9cd6f2/kova-gateway-performance-man-d48bd949-kova-261204-052020-9cd6f2
Measurements:
- startup: listening 1ms; health 1816ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 128ms; post-ready p95 2ms; failures 20; final failures 0; slowest startup-sample/warm-restart 166ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1689.2 MB; tracked total 2305.4 MB; max CPU 264.4%; samples 176; roles gateway 1689.2MB/264.4%, command-tree 762.5MB/390.8%, gateway-tree 1478.2MB/288.4%, status-cli 762.5MB/357.9%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 7306.86ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - gateway peak RSS 1689.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1689.2 MB, gateway-tree 1478.2 MB, command-tree 762.5 MB
  - gateway-tree peak RSS 1478.2 MB exceeded threshold 1440 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261204-052020-9cd6f2/kova-agent-cold-warm-message-2c26dd1d-kova-261204-052020-9cd6f2
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1212.5 MB; tracked total 1531.9 MB; max CPU 269.4%; samples 170; roles command-tree 1458.3MB/413.4%, agent-process 1212.5MB/269.4%, status-cli 1094.5MB/405.7%, agent-cli 400.4MB/216.4%; performance thresholds skipped 17 (instrumented)
- agent: turn 16360ms; cold/warm 15860ms/16360ms; cold-warm delta 0ms; pre-provider 14960ms; provider 1ms; metadata scans 5 (420.82ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 16335ms; max 16360ms; pre-provider p95 14934.75ms
- agent CLI attribution: cold known 9352ms / unattributed 5103ms; warm known 9895ms / unattributed 5065ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 2851.46ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - warm agent turn took 16360ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 14960ms before provider work.
- Agent turns:
  - cold: total 15860ms; pre-provider 14455ms; provider 3ms; post-provider 1402ms; response true
    - active window: metadata scans 3 (248.56ms total, max 120.24ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14455ms; provider 3ms; post-provider 1402ms; unknown 8341.14ms; source agent.prepare 5435.34ms; plugins.metadata.scan 678.52ms
  - warm: total 16360ms; pre-provider 14960ms; provider 1ms; post-provider 1399ms; response true
    - active window: metadata scans 2 (172.26ms total, max 159.71ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14960ms; provider 1ms; post-provider 1399ms; unknown 8846.14ms; source agent.prepare 5435.34ms; plugins.metadata.scan 678.52ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 14455 ms | 9352 ms | 5103 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261204-052020-9cd6f2/kova-agent-cold-warm-message-2c26dd1d-kova-261204-052020-9cd6f2/openclaw/timeline.jsonl |
  | warm | 14960 ms | 9895 ms | 5065 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261204-052020-9cd6f2/kova-agent-cold-warm-message-2c26dd1d-kova-261204-052020-9cd6f2/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5234 ms | 1543 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4207 ms | 2059 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2818 ms | 844 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 320 ms | 320 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 249 ms | 121 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 44 ms | 44 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 5323 ms | 2852 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 4822 ms | 1749 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2618 ms | 775 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 277 ms | 277 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 172 ms | 160 ms |
  | warm | `cli.main.register-primary` | `cli.startup` | 1 | 0 | 100 ms | 100 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261204-052020-9cd6f2-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261204-052020-9cd6f2-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261204-052020-9cd6f2-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261204-052020-9cd6f2/kova-gateway-performance-man-d48bd949-kova-261204-052020-9cd6f2
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261204-052020-9cd6f2/kova-agent-cold-warm-message-2c26dd1d-kova-261204-052020-9cd6f2

## Target Cleanup

- Runtime: `kova-local-mx8jbtgq-2at-e5e441dd`
- Result: removed
- Duration: 436ms

