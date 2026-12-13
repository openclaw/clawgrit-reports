# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261213-052225-568c94
- Generated: 2026-12-13T05:43:34.220Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,712 MB | 1,712 MB | 1,712 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,712 MB | 1,712 MB | 1,712 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 1,094 % | 1,094 % | 1,094 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 137 ms | 137 ms | 137 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,221 MB | 1,221 MB | 1,221 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 299 % | 299 % | 299 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 16,554 ms | 16,554 ms | 16,554 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,985 ms | 15,985 ms | 15,985 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 16,584 ms | 16,584 ms | 16,584 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 14,998 ms | 14,998 ms | 14,998 ms |

## Violations

Found 5 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,712 | <= 1177 |
| evidence | resourceByRole.gateway.maxCpuPercent | 1 | gateway-performance | many-bundled-plugins | {"lower":227.9,"upper":1093.8} | <= 340 |
| evidence | resourceByRole.gateway-tree.maxCpuPercent | 1 | gateway-performance | many-bundled-plugins | {"lower":243.8,"upper":1093.8} | <= 360 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 16,584 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 48c19c874e86272d4c4608da5c06cc62437e8c19
- Workflow ref: main
- Workflow SHA: 48c19c874e86272d4c4608da5c06cc62437e8c19
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16658363568](https://github.com/openclaw/openclaw/actions/runs/49070926513/artifacts/16658363568); its checksum is published under the bundles directory.
