# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — Product CPU interval evidence is incomplete

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | Product CPU interval evidence is incomplete |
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
| Run ID | `kova-261217-051756-2ec46d` |
| Generated | 2026-12-17T05:37:50.415Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | Product CPU interval evidence is incomplete | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2971 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261217-051756-2ec46d' took 16317ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2971 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1729.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1729.7 MB, gateway-tree 1336 MB, command-tree 843.8 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2971 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 25003ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1154.9 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 22661ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1154.9 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2971ms | 1729.7MB | n/a | 248.4% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 276.3% | 24290ms | 25003ms | 21825ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2971ms | 1729.7 MB | 2223.8 MB | n/a | n/a | Product CPU interval evidence is incomplete |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1467.7 MB | 24290ms | 25003ms | warm agent turn took 25003ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1729.7 MB (scenario gateway-performance/many-bundled-plugins); CPU 248.4% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1393.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 448.2% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1117 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 383.6% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1336 MB (scenario gateway-performance/many-bundled-plugins); CPU 296.4% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 1154.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 276.3% (scenario agent-cold-warm-message/mock-openai-provider)
- tool-runtime: RSS 99.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 276.3% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 624.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 244% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 493.3 MB (scenario gateway-performance/many-bundled-plugins); CPU 187.9% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1830.9 MB | 443.6% | 1229.7 MB at +120.1 s |
| gateway-performance / warm-restart | complete | 1867.6 MB | 433.5% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261217-051756-2ec46d/kova-gateway-performance-man-d48bd949-kova-261217-051756-2ec46d
Measurements:
- startup: listening 2ms; health 2971ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 2
- health: startup p95 195ms; post-ready p95 2ms; failures 29; final failures 0; slowest startup-sample/warm-restart 262ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1729.7 MB; tracked total 2223.8 MB; max CPU 248.4%; samples 204; roles gateway 1729.7MB/248.4%, command-tree 843.8MB/410.5%, gateway-tree 1336MB/296.4%, status-cli 843.8MB/342.1%; performance thresholds skipped 10 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.command-startup 3266.32ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - Product CPU interval evidence is incomplete
  - ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261217-051756-2ec46d' took 16317ms, over threshold 15000ms
  - gateway peak RSS 1729.7 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1729.7 MB, gateway-tree 1336 MB, command-tree 843.8 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261217-051756-2ec46d/kova-agent-cold-warm-message-2c26dd1d-kova-261217-051756-2ec46d
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1154.9 MB; tracked total 1467.7 MB; max CPU 276.3%; samples 254; roles command-tree 1393.4MB/448.2%, agent-process 1154.9MB/276.3%, status-cli 1117MB/383.6%, agent-cli 397.5MB/237.9%; performance thresholds skipped 17 (instrumented)
- agent: turn 25003ms; cold/warm 24290ms/25003ms; cold-warm delta 0ms; pre-provider 22661ms; provider 1ms; metadata scans 4 (391.81ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 24967.35ms; max 25003ms; pre-provider p95 22619.2ms
- agent CLI attribution: cold known 14800ms / unattributed 7025ms; warm known 15278ms / unattributed 7383ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 4332.54ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 41/41/18
- Violations:
  - warm agent turn took 25003ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 22661ms before provider work.
- Agent turns:
  - cold: total 24290ms; pre-provider 21825ms; provider 4ms; post-provider 2461ms; response true
    - active window: metadata scans 2 (195.38ms total, max 177.75ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 21825ms; provider 4ms; post-provider 2461ms; unknown 11208.69ms; source agent.prepare 9855.44ms; plugins.metadata.scan 760.87ms
  - warm: total 25003ms; pre-provider 22661ms; provider 1ms; post-provider 2341ms; response true
    - active window: metadata scans 2 (196.43ms total, max 180.06ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 22661ms; provider 1ms; post-provider 2341ms; unknown 12044.69ms; source agent.prepare 9855.44ms; plugins.metadata.scan 760.87ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 21825 ms | 14800 ms | 7025 ms | 4 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261217-051756-2ec46d/kova-agent-cold-warm-message-2c26dd1d-kova-261217-051756-2ec46d/openclaw/timeline.jsonl |
  | warm | 22661 ms | 15278 ms | 7383 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261217-051756-2ec46d/kova-agent-cold-warm-message-2c26dd1d-kova-261217-051756-2ec46d/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 7791 ms | 2132 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 6781 ms | 3138 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 5254 ms | 1526 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 568 ms | 568 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 195 ms | 177 ms |
  | cold | `cli.main.register-primary` | `cli.startup` | 1 | 0 | 175 ms | 175 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 8346 ms | 4332 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 6841 ms | 2401 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 4602 ms | 1261 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 567 ms | 567 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 196 ms | 180 ms |
  | warm | `cli.main.register-primary` | `cli.startup` | 1 | 0 | 170 ms | 170 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261217-051756-2ec46d-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261217-051756-2ec46d-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261217-051756-2ec46d-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261217-051756-2ec46d/kova-gateway-performance-man-d48bd949-kova-261217-051756-2ec46d
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261217-051756-2ec46d/kova-agent-cold-warm-message-2c26dd1d-kova-261217-051756-2ec46d

## Target Cleanup

- Runtime: `kova-local-mxr3ysmf-29x-03ecb443`
- Result: removed
- Duration: 6091ms

