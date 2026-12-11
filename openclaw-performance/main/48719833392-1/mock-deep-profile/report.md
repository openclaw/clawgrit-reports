# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261211-052316-1f9d09' took 16136ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261211-052316-1f9d09' took 16136ms, over threshold 15000ms |
| Blocking findings | 6 |
| Warnings | 0 |
| Records | 2 (FAIL:2) |

## Proof Completeness

- Completeness: complete: 2
- Required obligations: 120 total, 0 missing, 0 failed
- Categories: command: 102, artifact: 2, cleanup: 2, collector: 2, invariant: 12

## Run

| Field | Value |
|---|---|
| Run ID | `kova-261211-052316-1f9d09` |
| Generated | 2026-12-11T05:42:20.489Z |
| Mode | execution |
| Target | `local-build:/home/runner/work/openclaw/openclaw` |
| Platform | linux 7.0.0-1020-azure (x64) · v24.22.1 |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261211-052316-1f9d09' took 16136ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2239 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1731.8 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1731.8 MB, gateway-tree 1383.3 MB, command-tree 749.9 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2239 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | Product CPU interval evidence is incomplete | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1231.7 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | agent-process max CPU interval \[287.2%, 312.4%\] crosses threshold 300%; CPU measurement is inconclusive | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1231.7 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 23093ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1231.7 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 20818ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1231.7 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2239ms | 1731.8MB | n/a | 273.2% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 312.4% | 22375ms | 23093ms | 20133ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2239ms | 1731.8 MB | 2199.1 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261211-052316-1f9d09' took 16136ms, over threshold 15000ms |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1548.4 MB | 22375ms | 23093ms | Product CPU interval evidence is incomplete |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1731.8 MB (scenario gateway-performance/many-bundled-plugins); CPU 273.2% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1474.8 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 418.1% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1106.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 418.1% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1383.3 MB (scenario gateway-performance/many-bundled-plugins); CPU 285.2% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 1231.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 312.4% (scenario agent-cold-warm-message/mock-openai-provider)
- tool-runtime: RSS 35.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 312.4% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 610.5 MB (scenario gateway-performance/many-bundled-plugins); CPU 230.9% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 503.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 224% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1922.5 MB | 423.7% | 1292.4 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1794.6 MB | 438.7% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261211-052316-1f9d09/kova-gateway-performance-man-d48bd949-kova-261211-052316-1f9d09
Measurements:
- startup: listening 2ms; health 2239ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 159ms; post-ready p95 3ms; failures 25; final failures 0; slowest startup-sample/warm-restart 160ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1731.8 MB; tracked total 2199.1 MB; max CPU 273.2%; samples 196; roles gateway 1731.8MB/273.2%, command-tree 749.9MB/394.1%, gateway-tree 1383.3MB/285.2%, status-cli 749.9MB/335.1%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 3389.12ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261211-052316-1f9d09' took 16136ms, over threshold 15000ms
  - gateway peak RSS 1731.8 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1731.8 MB, gateway-tree 1383.3 MB, command-tree 749.9 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261211-052316-1f9d09/kova-agent-cold-warm-message-2c26dd1d-kova-261211-052316-1f9d09
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1231.7 MB; tracked total 1548.4 MB; max CPU 312.4%; samples 235; roles command-tree 1474.8MB/418.1%, agent-process 1231.7MB/312.4%, status-cli 1106.6MB/418.1%, agent-cli 397.4MB/221.7%; performance thresholds skipped 17 (instrumented)
- agent: turn 23093ms; cold/warm 22375ms/23093ms; cold-warm delta 0ms; pre-provider 20818ms; provider 1ms; metadata scans 5 (442.25ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 23057.1ms; max 23093ms; pre-provider p95 20783.75ms
- agent CLI attribution: cold known 13451ms / unattributed 6682ms; warm known 13679ms / unattributed 7139ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 3992.63ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - Product CPU interval evidence is incomplete
  - agent-process max CPU interval \[287.2%, 312.4%\] crosses threshold 300%; CPU measurement is inconclusive
  - warm agent turn took 23093ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 20818ms before provider work.
- Agent turns:
  - cold: total 22375ms; pre-provider 20133ms; provider 3ms; post-provider 2239ms; response true
    - active window: metadata scans 3 (283.75ms total, max 145.64ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 20133ms; provider 3ms; post-provider 2239ms; unknown 11578.68ms; source agent.prepare 7756.83ms; plugins.metadata.scan 797.49ms
  - warm: total 23093ms; pre-provider 20818ms; provider 1ms; post-provider 2274ms; response true
    - active window: metadata scans 2 (158.5ms total, max 145.37ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 20818ms; provider 1ms; post-provider 2274ms; unknown 12263.68ms; source agent.prepare 7756.83ms; plugins.metadata.scan 797.49ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 20133 ms | 13451 ms | 6682 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261211-052316-1f9d09/kova-agent-cold-warm-message-2c26dd1d-kova-261211-052316-1f9d09/openclaw/timeline.jsonl |
  | warm | 20818 ms | 13679 ms | 7139 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261211-052316-1f9d09/kova-agent-cold-warm-message-2c26dd1d-kova-261211-052316-1f9d09/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 7094 ms | 2143 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 6262 ms | 2962 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 4164 ms | 1318 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 455 ms | 455 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 284 ms | 146 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 65 ms | 65 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 7420 ms | 3993 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 6354 ms | 2321 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 3590 ms | 1229 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 436 ms | 436 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 158 ms | 145 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 63 ms | 63 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261211-052316-1f9d09-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261211-052316-1f9d09-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261211-052316-1f9d09-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261211-052316-1f9d09/kova-gateway-performance-man-d48bd949-kova-261211-052316-1f9d09
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261211-052316-1f9d09/kova-agent-cold-warm-message-2c26dd1d-kova-261211-052316-1f9d09

## Target Cleanup

- Runtime: `kova-local-mxijijsh-2vh-a1742065`
- Result: removed
- Duration: 5748ms

