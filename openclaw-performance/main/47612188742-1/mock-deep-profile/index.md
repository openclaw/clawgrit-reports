# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261206-051847-dfe358
- Generated: 2026-12-06T05:35:08.026Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,723 MB | 1,723 MB | 1,723 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,723 MB | 1,723 MB | 1,723 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 1,137 % | 1,137 % | 1,137 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 143 ms | 143 ms | 143 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,210 MB | 1,210 MB | 1,210 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 297 % | 297 % | 297 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 17,499 ms | 17,499 ms | 17,499 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 17,079 ms | 17,079 ms | 17,079 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 17,521 ms | 17,521 ms | 17,521 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 15,964 ms | 15,964 ms | 15,964 ms |

## Violations

Found 5 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,723 | <= 1177 |
| evidence | resourceByRole.gateway.maxCpuPercent | 1 | gateway-performance | many-bundled-plugins | {"lower":253.6,"upper":1136.5} | <= 340 |
| evidence | resourceByRole.gateway-tree.maxCpuPercent | 1 | gateway-performance | many-bundled-plugins | {"lower":253.6,"upper":1136.5} | <= 360 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 17,521 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 961a089f01ce514f77b2c6ab96ba8d6a1cb153d4
- Workflow ref: main
- Workflow SHA: 961a089f01ce514f77b2c6ab96ba8d6a1cb153d4
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15972352837](https://github.com/openclaw/openclaw/actions/runs/47612188742/artifacts/15972352837); its checksum is published under the bundles directory.
