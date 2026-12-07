# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261207-052151-8f1295
- Generated: 2026-12-07T05:38:21.718Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,704 MB | 1,704 MB | 1,704 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,704 MB | 1,704 MB | 1,704 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 260 % | 260 % | 260 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 145 ms | 145 ms | 145 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,213 MB | 1,213 MB | 1,213 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 335 % | 335 % | 335 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 16,796 ms | 16,796 ms | 16,796 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 16,179 ms | 16,179 ms | 16,179 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 16,828 ms | 16,828 ms | 16,828 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 15,319 ms | 15,319 ms | 15,319 ms |

## Violations

Found 3 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,704 | <= 1177 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 16,828 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 22c9153d85f95c059c7f82c65ba2226b4f3ce88b
- Workflow ref: main
- Workflow SHA: 22c9153d85f95c059c7f82c65ba2226b4f3ce88b
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16032397522](https://github.com/openclaw/openclaw/actions/runs/47755310588/artifacts/16032397522); its checksum is published under the bundles directory.
