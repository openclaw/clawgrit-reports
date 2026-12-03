# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261203-052556-c38b1f' took 22048ms, over threshold 15000ms

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261203-052556-c38b1f' took 22048ms, over threshold 15000ms |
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
| Run ID | `kova-261203-052556-c38b1f` |
| Generated | 2026-12-03T05:50:17.211Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261203-052556-c38b1f' took 22048ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3445 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1658.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1658.2 MB, gateway-tree 1493.1 MB, command-tree 740.3 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3445 |
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway-tree peak RSS 1493.1 MB exceeded threshold 1440 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 3445 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 28565ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1178.9 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 26216ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1178.9 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 3445ms | 1658.2MB | n/a | 293% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 282.9% | 27565ms | 28565ms | 25332ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 3445ms | 1658.2 MB | 2303 MB | n/a | n/a | ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261203-052556-c38b1f' took 22048ms, over threshold 15000ms |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1494.7 MB | 27565ms | 28565ms | warm agent turn took 28565ms, over threshold 15000ms |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1658.2 MB (scenario gateway-performance/many-bundled-plugins); CPU 293% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1421.5 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 436.6% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1493.1 MB (scenario gateway-performance/many-bundled-plugins); CPU 309.3% (scenario gateway-performance/many-bundled-plugins)
- status-cli: RSS 1090.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 436.6% (scenario agent-cold-warm-message/mock-openai-provider)
- agent-process: RSS 1178.9 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 282.9% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 622.8 MB (scenario gateway-performance/many-bundled-plugins); CPU 242.5% (scenario gateway-performance/many-bundled-plugins)
- tool-runtime: RSS 82.3 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 282.9% (scenario agent-cold-warm-message/mock-openai-provider)
- model-cli: RSS 477.8 MB (scenario gateway-performance/many-bundled-plugins); CPU 236.5% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1905.2 MB | 435.1% | 1380 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1791.8 MB | 427.6% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261203-052556-c38b1f/kova-gateway-performance-man-d48bd949-kova-261203-052556-c38b1f
Measurements:
- startup: listening 2ms; health 3445ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 366ms; post-ready p95 2ms; failures 34; final failures 0; slowest startup-sample/warm-restart 374ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1658.2 MB; tracked total 2303 MB; max CPU 293%; samples 289; roles gateway 1658.2MB/293%, command-tree 740.3MB/429.8%, gateway-tree 1493.1MB/309.3%, status-cli 740.3MB/377.6%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 14170.75ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - ocm service restart 'kova-gateway-performance-man-d48bd949-kova-261203-052556-c38b1f' took 22048ms, over threshold 15000ms
  - gateway peak RSS 1658.2 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1658.2 MB, gateway-tree 1493.1 MB, command-tree 740.3 MB
  - gateway-tree peak RSS 1493.1 MB exceeded threshold 1440 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261203-052556-c38b1f/kova-agent-cold-warm-message-2c26dd1d-kova-261203-052556-c38b1f
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1178.9 MB; tracked total 1494.7 MB; max CPU 282.9%; samples 288; roles command-tree 1421.5MB/436.6%, agent-process 1178.9MB/282.9%, status-cli 1090.9MB/436.6%, agent-cli 393.4MB/227.3%; performance thresholds skipped 17 (instrumented)
- agent: turn 28565ms; cold/warm 27565ms/28565ms; cold-warm delta 0ms; pre-provider 26216ms; provider 1ms; metadata scans 5 (608.15ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 28515ms; max 28565ms; pre-provider p95 26171.8ms
- agent CLI attribution: cold known 16249ms / unattributed 9083ms; warm known 16985ms / unattributed 9231ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 5109.32ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - warm agent turn took 28565ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 26216ms before provider work.
- Agent turns:
  - cold: total 27565ms; pre-provider 25332ms; provider 5ms; post-provider 2228ms; response true
    - active window: metadata scans 3 (377.23ms total, max 189.85ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 25332ms; provider 5ms; post-provider 2228ms; unknown 14983.12ms; source agent.prepare 9323.34ms; plugins.metadata.scan 1025.54ms
  - warm: total 28565ms; pre-provider 26216ms; provider 1ms; post-provider 2348ms; response true
    - active window: metadata scans 2 (230.92ms total, max 195.47ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 26216ms; provider 1ms; post-provider 2348ms; unknown 15867.12ms; source agent.prepare 9323.34ms; plugins.metadata.scan 1025.54ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 25332 ms | 16249 ms | 9083 ms | 5 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261203-052556-c38b1f/kova-agent-cold-warm-message-2c26dd1d-kova-261203-052556-c38b1f/openclaw/timeline.jsonl |
  | warm | 26216 ms | 16985 ms | 9231 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261203-052556-c38b1f/kova-agent-cold-warm-message-2c26dd1d-kova-261203-052556-c38b1f/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x10 | 10 | 0 | 8635 ms | 2536 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 7580 ms | 3570 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 5014 ms | 1540 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 486 ms | 486 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 377 ms | 190 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 80 ms | 80 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 9345 ms | 5109 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x12 | 12 | 0 | 7867 ms | 2889 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 4309 ms | 1439 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 489 ms | 489 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 231 ms | 195 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 83 ms | 83 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261203-052556-c38b1f-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261203-052556-c38b1f-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261203-052556-c38b1f-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261203-052556-c38b1f/kova-gateway-performance-man-d48bd949-kova-261203-052556-c38b1f
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261203-052556-c38b1f/kova-agent-cold-warm-message-2c26dd1d-kova-261203-052556-c38b1f

## Target Cleanup

- Runtime: `kova-local-mx7435te-2i6-2f025a5e`
- Result: removed
- Duration: 3611ms

