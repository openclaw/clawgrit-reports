# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261204-052020-9cd6f2
- Generated: 2026-12-04T05:36:41.302Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,689 MB | 1,689 MB | 1,689 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,689 MB | 1,689 MB | 1,689 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 264 % | 264 % | 264 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 122 ms | 122 ms | 122 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,213 MB | 1,213 MB | 1,213 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 269 % | 269 % | 269 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 16,335 ms | 16,335 ms | 16,335 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,860 ms | 15,860 ms | 15,860 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 16,360 ms | 16,360 ms | 16,360 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 14,935 ms | 14,935 ms | 14,935 ms |

## Violations

Found 4 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,689 | <= 1177 |
| resource | resourceByRole.gateway-tree.peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,478 | <= 1440 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 16,360 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 36b35b4938df1d30bd176572740892586c4a520b
- Workflow ref: main
- Workflow SHA: 36b35b4938df1d30bd176572740892586c4a520b
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15812039027](https://github.com/openclaw/openclaw/actions/runs/47272684992/artifacts/15812039027); its checksum is published under the bundles directory.
