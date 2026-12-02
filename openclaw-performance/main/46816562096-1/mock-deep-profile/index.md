# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261202-052527-a780bf
- Generated: 2026-12-02T05:41:53.320Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,743 MB | 1,743 MB | 1,743 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,743 MB | 1,743 MB | 1,743 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 280 % | 280 % | 280 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 133 ms | 133 ms | 133 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,207 MB | 1,207 MB | 1,207 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 334 % | 334 % | 334 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 15,482 ms | 15,482 ms | 15,482 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,270 ms | 15,270 ms | 15,270 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 15,493 ms | 15,493 ms | 15,493 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 14,192 ms | 14,192 ms | 14,192 ms |

## Violations

Found 4 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,743 | <= 1177 |
| resource | resourceByRole.gateway-tree.peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,451 | <= 1440 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 15,493 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 08a1e0af76b568decb53c68b6d82d880a986eab6
- Workflow ref: main
- Workflow SHA: 08a1e0af76b568decb53c68b6d82d880a986eab6
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15574284109](https://github.com/openclaw/openclaw/actions/runs/46816562096/artifacts/15574284109); its checksum is published under the bundles directory.
