# Kova OpenClaw Runtime Report

> **❌ [FAIL]** — gateway peak RSS 1754.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1754.4 MB, gateway-tree 1295.4 MB, command-tree 778.4 MB

## Verdict

| Field | Value |
|---|---|
| Verdict | FAIL |
| Reason | gateway peak RSS 1754.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1754.4 MB, gateway-tree 1295.4 MB, command-tree 778.4 MB |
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
| Run ID | `kova-261214-052444-c58646` |
| Generated | 2026-12-14T05:46:23.928Z |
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
| fail | OpenClaw | gateway-performance/many-bundled-plugins | gateway peak RSS 1754.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1754.4 MB, gateway-tree 1295.4 MB, command-tree 778.4 MB | resourceScope: product; resourceContract: primary-role-product-scope-v4; readinessHealthReadyMs: 2411 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | Product CPU interval evidence is incomplete | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1222.1 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm agent turn took 17514ms, over threshold 15000ms | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1222.1 |
| fail | OpenClaw | agent-cold-warm-message/mock-openai-provider | warm provider was fast (1ms), but OpenClaw spent 15797ms before provider work. | resourceScope: product; resourceContract: primary-role-product-scope-v4; agent-processRssMb: 1222.1 |

## Performance Summary

- Resource measurement scope: product
- Resource headline contract: `primary-role-product-scope-v4`

| Scenario | Samples | Status | Health Ready | Gateway RSS | Tracked RSS | CPU | Cold Turn | Warm Turn | Cold Pre-Provider |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| gateway-performance/many-bundled-plugins | 1 | FAIL:1 | 2411ms | 1754.4MB | n/a | 250% | n/a | n/a | n/a |
| agent-cold-warm-message/mock-openai-provider | 1 | FAIL:1 | n/a | 0MB | n/a | 299% | 16856ms | 17514ms | 15203ms |

## Samples

| Sample | Status | Scenario | Upgrade From | Health Ready | Gateway RSS | Tracked RSS | Cold Turn | Warm Turn | Blocker |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | FAIL | gateway-performance/many-bundled-plugins |  | 2411ms | 1754.4 MB | 2139.1 MB | n/a | n/a | gateway peak RSS 1754.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1754.4 MB, gateway-tree 1295.4 MB, command-tree 778.4 MB |
| 1 | FAIL | agent-cold-warm-message/mock-openai-provider |  | unknown | 0 MB | 1537.7 MB | 16856ms | 17514ms | Product CPU interval evidence is incomplete |

## Resource Roles

- Measurement scope: product
- Headline contract: `primary-role-product-scope-v4`
- gateway: RSS 1754.4 MB (scenario gateway-performance/many-bundled-plugins); CPU 250% (scenario gateway-performance/many-bundled-plugins)
- command-tree: RSS 1464.7 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 435.8% (scenario agent-cold-warm-message/mock-openai-provider)
- status-cli: RSS 1050.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 395.5% (scenario agent-cold-warm-message/mock-openai-provider)
- gateway-tree: RSS 1295.4 MB (scenario gateway-performance/many-bundled-plugins); CPU 290% (scenario gateway-performance/many-bundled-plugins)
- agent-process: RSS 1222.1 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 299% (scenario agent-cold-warm-message/mock-openai-provider)
- tool-runtime: RSS 58.2 MB (scenario agent-cold-warm-message/mock-openai-provider); CPU 299% (scenario agent-cold-warm-message/mock-openai-provider)
- uncategorized: RSS 599.5 MB (scenario gateway-performance/many-bundled-plugins); CPU 239.4% (scenario gateway-performance/many-bundled-plugins)
- model-cli: RSS 503.5 MB (scenario gateway-performance/many-bundled-plugins); CPU 201.4% (scenario gateway-performance/many-bundled-plugins)

## Continuous Startup Resources

Gateway-tree observation from before the first phase command through matching readiness and terminal CPU read. Separate evidence; not added to command budget samples.

| Scenario / Phase | Coverage | Peak RSS | Max CPU | Settled RSS |
|---|---|---:|---:|---|
| gateway-performance / cold-start | complete | 1874.4 MB | 460% | 1211.4 MB at +120.0 s |
| gateway-performance / warm-restart | complete | 1871 MB | 425.3% | — |

## Selected Sample Details

### gateway-performance sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261214-052444-c58646/kova-gateway-performance-man-d48bd949-kova-261214-052444-c58646
Measurements:
- startup: listening 1ms; health 2411ms; readiness ready (gateway became healthy within the readiness threshold); gateway running; restarts 1
- health: startup p95 142ms; post-ready p95 2ms; failures 25; final failures 0; slowest startup-sample/warm-restart 206ms
- resources: scope product; contract primary-role-product-scope-v4; gateway RSS 1754.4 MB; tracked total 2139.1 MB; max CPU 250%; samples 171; roles gateway 1754.4MB/250%, command-tree 778.4MB/370.9%, gateway-tree 1295.4MB/290%, status-cli 778.4MB/370.9%; performance thresholds skipped 8 (instrumented)
- agent: not-run
- Agent turn stats: count 0; p95 n/a; max n/a; pre-provider p95 n/a
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages 0; warm reuse true
- diagnostics: timeline available; slowest span cli.main.gateway-run-bootstrap 2739.84ms; embedded traces 0; liveness warnings 0; open spans 1 (0 required); node CPU/heap/trace 13/13/7
- Violations:
  - gateway peak RSS 1754.4 MB exceeded threshold 1177 MB; observed role gateway; top RSS roles: gateway 1754.4 MB, gateway-tree 1295.4 MB, command-tree 778.4 MB

### agent-cold-warm-message sample 1

- Status: FAIL
- Cleanup: destroyed
- Artifact root: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261214-052444-c58646/kova-agent-cold-warm-message-2c26dd1d-kova-261214-052444-c58646
Measurements:
- startup: listening unknown; health unknown; readiness unknown; gateway disabled; restarts 0
- health: startup p95 not-collected; post-ready p95 not-collected; failures at least 0; final failures not-collected
- resources: scope product; contract primary-role-product-scope-v4; agent-process RSS 1222.1 MB; tracked total 1537.7 MB; max CPU 299%; samples 179; roles command-tree 1464.7MB/435.8%, agent-process 1222.1MB/299%, status-cli 1050.1MB/395.5%, agent-cli 381.6MB/240.7%; performance thresholds skipped 17 (instrumented)
- agent: turn 17514ms; cold/warm 16856ms/17514ms; cold-warm delta 0ms; pre-provider 15797ms; provider 1ms; metadata scans 5 (387.4ms); event-loop n/a; polls 0; cleanup n/a; diagnosis pre-provider-stall; leaks 0
- Agent turn stats: count 2; p95 17481.1ms; max 17514ms; pre-provider p95 15767.3ms
- agent CLI attribution: cold known 10336ms / unattributed 4867ms; warm known 10280ms / unattributed 5517ms
- plugins/runtime: missing deps 0; plugin failures 0; runtime deps not-observed; warm restages n/a; warm reuse n/a
- diagnostics: timeline available; slowest span agent.startup 2848.71ms; embedded traces 0; liveness warnings 0; open spans 0 (0 required); node CPU/heap/trace 43/43/14
- Violations:
  - Product CPU interval evidence is incomplete
  - warm agent turn took 17514ms, over threshold 15000ms
  - warm provider was fast (1ms), but OpenClaw spent 15797ms before provider work.
- Agent turns:
  - cold: total 16856ms; pre-provider 15203ms; provider 3ms; post-provider 1650ms; response true
    - active window: metadata scans 3 (243.42ms total, max 125.71ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 15203ms; provider 3ms; post-provider 1650ms; unknown 8047.8ms; source agent.prepare 6475.4ms; plugins.metadata.scan 679.8ms
  - warm: total 17514ms; pre-provider 15797ms; provider 1ms; post-provider 1716ms; response true
    - active window: metadata scans 2 (143.98ms total, max 126.93ms); event-loop samples 0 max unknown
    - breakdown: pre-provider 15797ms; provider 1ms; post-provider 1716ms; unknown 8641.8ms; source agent.prepare 6475.4ms; plugins.metadata.scan 679.8ms
- Agent CLI pre-provider attribution:
  - Spans are clipped to the active turn timestamp window; collector-specific name and phase rules select attributed work.

  | turn | pre-provider | known | unattributed | provider | timeline |
  |---|---:|---:|---:|---:|---|
  | cold | 15203 ms | 10336 ms | 4867 ms | 3 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261214-052444-c58646/kova-agent-cold-warm-message-2c26dd1d-kova-261214-052444-c58646/openclaw/timeline.jsonl |
  | warm | 15797 ms | 10280 ms | 5517 ms | 1 ms | /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261214-052444-c58646/kova-agent-cold-warm-message-2c26dd1d-kova-261214-052444-c58646/openclaw/timeline.jsonl |

  | turn | span | phase(s) | count | errors | clipped | max |
  |---|---|---|---:|---:|---:|---:|
  | cold | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5783 ms | 1729 ms |
  | cold | `agent.startup` | `agent.startup` x9 | 9 | 0 | 4654 ms | 2228 ms |
  | cold | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 3568 ms | 1046 ms |
  | cold | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 335 ms | 335 ms |
  | cold | `plugins.metadata.scan` | `cli.command-startup` x2, `startup` | 3 | 0 | 243 ms | 125 ms |
  | cold | `entry.run-main-import` | `cli.startup` | 1 | 0 | 53 ms | 53 ms |
  | warm | `agent.startup` | `agent.startup` x9 | 9 | 0 | 5615 ms | 2849 ms |
  | warm | `cli.command-startup` | `cli.command-startup` x11 | 11 | 0 | 5304 ms | 1969 ms |
  | warm | `agent.prepare` | `agent.prepare` x13 | 13 | 0 | 2907 ms | 855 ms |
  | warm | `cli.main.database-engine-selection` | `cli.startup` | 1 | 0 | 286 ms | 286 ms |
  | warm | `plugins.metadata.scan` | `cli.command-startup` x2 | 2 | 0 | 144 ms | 127 ms |
  | warm | `entry.run-main-import` | `cli.startup` | 1 | 0 | 47 ms | 47 ms |

## Artifacts

- markdown-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261214-052444-c58646-diagnostic.md
- json-report: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261214-052444-c58646-diagnostic.json
- summary-json: /home/runner/work/openclaw/openclaw/.artifacts/kova/reports/mock-deep-profile/kova-261214-052444-c58646-diagnostic.summary.json
- collector-root gateway-performance#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261214-052444-c58646/kova-gateway-performance-man-d48bd949-kova-261214-052444-c58646
- collector-root agent-cold-warm-message#1: /home/runner/work/openclaw/openclaw/.artifacts/kova/home/mock-deep-profile/artifacts/kova-261214-052444-c58646/kova-agent-cold-warm-message-2c26dd1d-kova-261214-052444-c58646

## Target Cleanup

- Runtime: `kova-local-mxmtvzoe-2cz-8a0118e6`
- Result: removed
- Duration: 434ms

