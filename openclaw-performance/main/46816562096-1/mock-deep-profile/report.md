# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1743.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1743.3 MB, gateway-tree 1450.9 MB, command-tree 723 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1743.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1743.3 MB, gateway-tree 1450.9 MB, command-tree 723 MB |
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
| Run ID | `kova-261202-052527-a780bf` |
| Generated | 2026-12-02T05:41:53.323Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1743.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1743.3 MB, gateway-tree 1450.9 MB, command-tree 723 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 1868 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree peak RSS 1450.9 MB exceeded threshold 1440 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 1868 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 15493ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1207.4 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 14210ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1207.4 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 1868ms | 1743.3MB | n/a | 280.2% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 333.9% | 15270ms | 15493ms | 13853ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 1868ms | 1743.3 MB | 2230.3 MB | n/a | n/a | gateway peak RSS 1743.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1743.3 MB, gateway-tree 1450.9 MB, command-tree 723 MB |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1522.4 MB | 15270ms | 15493ms | warm agent turn took 15493ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1743.3 MB (scenario gateway-performance/many-bundled-plugins); CPU 280.2% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1449.6 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 412.1% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1450.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 310.4% (scenario gateway-performance/many-bundled-plugins)
- status-cli: RSS 1010.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 387.4% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1207.4 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 333.9% (scenario agent-cold-warm-message/mock-openai-provider)
- tool-runtime: RSS 62.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 333.9% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 629.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 265% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 485.9 MB (scenario gateway-performance/many-bundled-plugins); CPU 193.8% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1998 MB | 437.4% | 1344.4 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1781.2 MB | 452.8% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261202-052527-a780bf/kova-gateway-performance-man-d48bd949-kova-261202-052527-a780bf
Measurements:
- startup: listening 1ms; health 1868ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 111ms; post-ready p95 2ms; failures 18; final failures 0; slowest startup-sample/warm-restart 157ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1743.3 MB; tracked total 2230.3 MB; max CPU 280.2%; samples 178; roles gateway 1743.3MB/280.2%, command-tree 723MB/411.5%, gateway-tree 1450.9MB/310.4%, status-cli 723MB/350.4%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 7340.93ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - gateway peak RSS 1743.3 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1743.3 MB, gateway-tree 1450.9 MB, command-tree 723 MB
  - gateway-tree peak RSS 1450.9 MB exceeded threshold 1440 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261202-052527-a780bf/kova-agent-cold-warm-message-2c26dd1d-kova-261202-052527-a780bf
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1207.4 MB; tracked total 1522.4 MB; max CPU 333.9%; samples 161; roles command-tree 1449.6MB/412.1%, agent-process 1207.4MB/333.9%, status-cli 1010.7MB/387.4%, agent-cli 370MB/220.9%; performance thresholds skipped 17 (instrumented)
- agent: turn 15493ms; cold/warm 15270ms/15493ms; cold-warm delta 0ms; pre-provider 14210ms; provider 1ms; metadata scans 7 (435.13ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 15481.85ms; max 15493ms; pre-provider p95 14192.15ms
- agent CLI attribution: cold known 9238ms / unattributed 4615ms; warm known 9481ms / unattributed 4729ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 2879.7ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - warm agent turn took 15493ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 14210ms before provider work.
- Agent turns:
  - cold: total 15270ms; pre-provider 13853ms; provider 3ms; post-provider 1414ms; response true
    - active window: metadata scans 4 (247.07ms total, max 119.38ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 13853ms; provider 3ms; post-provider 1414ms; unknown 8008.46ms; source agent.prepare 5151.3ms; plugins.metadata.scan 693.24ms
  - warm: total 15493ms; pre-provider 14210ms; provider 1ms; post-provider 1282ms; response true
    - active window: metadata scans 3 (188.06ms total, max 162.91ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 14210ms; provider 1ms; post-provider 1282ms; unknown 8365.46ms; source agent.prepare 5151.3ms; plugins.metadata.scan 693.24ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 13853 ms | 9238 ms | 4615 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261202-052527-a780bf/kova-agent-cold-warm-message-2c26dd1d-kova-261202-052527-a780bf/openclaw/timeline.jsonl |
  | warm | 14210 ms | 9481 ms | 4729 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261202-052527-a780bf/kova-agent-cold-warm-message-2c26dd1d-kova-261202-052527-a780bf/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 4922 ms | 1384 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4236 ms | 1974 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2864 ms | 848 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 311 ms | 311 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x3, `startup` | 4 | 0 | 247 ms | 119 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 46 ms | 46 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 5236 ms | 2880 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 4504 ms | 1593 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2288 ms | 777 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 282 ms | 282 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x3 | 3 | 0 | 189 ms | 163 ms |
  | warm | `cli.main.register-primary` | `cli.startup` | 1 | 0 | 94 ms | 94 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261202-052527-a780bf-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261202-052527-a780bf-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261202-052527-a780bf-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261202-052527-a780bf/kova-gateway-performance-man-d48bd949-kova-261202-052527-a780bf
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261202-052527-a780bf/kova-agent-cold-warm-message-2c26dd1d-kova-261202-052527-a780bf

## Target Cleanup

- Runtime: `kova-local-mx5omofx-2ce-8a0a6972`
- Result: removed
- Duration: 422ms

