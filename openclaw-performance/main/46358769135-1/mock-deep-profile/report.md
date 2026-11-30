# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261130-052158-f4bcb7' took 15561ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261130-052158-f4bcb7' took 15561ms, over threshold 15000ms |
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
| Run ID | `kova-261130-052158-f4bcb7` |
| Generated | 2026-11-30T05:38:50.275Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261130-052158-f4bcb7' took 15561ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2787 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1808 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1808 MB, gateway-tree 1436.2 MB, command-tree 819.3 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2787 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 18085ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1215.5 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 16414ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1215.5 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2787ms | 1808MB | n/a | 323.2% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 287.9% | 17126ms | 18085ms | 15450ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2787ms | 1808 MB | 2230.4 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261130-052158-f4bcb7' took 15561ms, over threshold 15000ms |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1530.5 MB | 17126ms | 18085ms | warm agent turn took 18085ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1808 MB (scenario gateway-performance/many-bundled-plugins); CPU 323.2% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1457.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 399.3% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1053.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 399.3% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1436.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 355.5% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 1215.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 287.9% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 627.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 261.7% (scenario gateway-performance/many-bundled-plugins)
- tool-runtime: RSS 59.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 287.9% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 484.6 MB (scenario gateway-performance/many-bundled-plugins); CPU 199.5% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1847.5 MB | 435.8% | 1310.6 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1923.9 MB | 454.3% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261130-052158-f4bcb7/kova-gateway-performance-man-d48bd949-kova-261130-052158-f4bcb7
Measurements:
- startup: listening 1ms; health 2787ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 132ms; post-ready p95 2ms; failures 26; final failures 0; slowest startup-sample/warm-restart 228ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1808 MB; tracked total 2230.4 MB; max CPU 323.2%; samples 167; roles gateway 1808MB/323.2%, command-tree 819.3MB/376%, gateway-tree 1436.2MB/355.5%, status-cli 819.3MB/376%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3304.51ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261130-052158-f4bcb7' took 15561ms, over threshold 15000ms
  - gateway peak RSS 1808 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1808 MB, gateway-tree 1436.2 MB, command-tree 819.3 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261130-052158-f4bcb7/kova-agent-cold-warm-message-2c26dd1d-kova-261130-052158-f4bcb7
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1215.5 MB; tracked total 1530.5 MB; max CPU 287.9%; samples 186; roles command-tree 1457.5MB/399.3%, agent-process 1215.5MB/287.9%, status-cli 1053.3MB/399.3%, agent-cli 453.6MB/248.2%; performance thresholds skipped 15 (instrumented)
- agent: turn 18085ms; cold/warm 17126ms/18085ms; cold-warm delta 0ms; pre-provider 16414ms; provider 1ms; metadata scans 7 (451.82ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 18037.05ms; max 18085ms; pre-provider p95 16365.8ms
- agent CLI attribution: cold known 10223ms / unattributed 5227ms; warm known 10791ms / unattributed 5623ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 3153.59ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - warm agent turn took 18085ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 16414ms before provider work.
- Agent turns:
  - cold: total 17126ms; pre-provider 15450ms; provider 3ms; post-provider 1673ms; response true
    - active window: metadata scans 4 (279.82ms total, max 123.94ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 15450ms; provider 3ms; post-provider 1673ms; unknown 8498.17ms; source agent.prepare 6232.87ms; plugins.metadata.scan 718.96ms
  - warm: total 18085ms; pre-provider 16414ms; provider 1ms; post-provider 1670ms; response true
    - active window: metadata scans 3 (172ms total, max 129.52ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 16414ms; provider 1ms; post-provider 1670ms; unknown 9462.17ms; source agent.prepare 6232.87ms; plugins.metadata.scan 718.96ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 15450 ms | 10223 ms | 5227 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261130-052158-f4bcb7/kova-agent-cold-warm-message-2c26dd1d-kova-261130-052158-f4bcb7/openclaw/timeline.jsonl |
  | warm | 16414 ms | 10791 ms | 5623 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261130-052158-f4bcb7/kova-agent-cold-warm-message-2c26dd1d-kova-261130-052158-f4bcb7/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5421 ms | 1415 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4623 ms | 2283 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 3169 ms | 934 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 389 ms | 389 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 279 ms | 124 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 52 ms | 52 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 5964 ms | 3153 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 4707 ms | 1612 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 3063 ms | 903 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 442 ms | 442 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 172 ms | 130 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 49 ms | 49 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261130-052158-f4bcb7-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261130-052158-f4bcb7-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261130-052158-f4bcb7-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261130-052158-f4bcb7/kova-gateway-performance-man-d48bd949-kova-261130-052158-f4bcb7
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261130-052158-f4bcb7/kova-agent-cold-warm-message-2c26dd1d-kova-261130-052158-f4bcb7

## Target Cleanup

- Runtime: `kova-local-mx2tmih0-2cu-d3a8b854`
- Result: removed
- Duration: 459ms

