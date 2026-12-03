# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261203-052556-c38b1f
- Generated: 2026-12-03T05:50:17.207Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,658 MB | 1,658 MB | 1,658 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,658 MB | 1,658 MB | 1,658 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 293 % | 293 % | 293 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 184 ms | 184 ms | 184 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,179 MB | 1,179 MB | 1,179 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 283 % | 283 % | 283 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 28,515 ms | 28,515 ms | 28,515 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 27,565 ms | 27,565 ms | 27,565 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 28,565 ms | 28,565 ms | 28,565 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 26,172 ms | 26,172 ms | 26,172 ms |

## Violations

Found 5 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | warmReadyMs | 1 | gateway-performance | many-bundled-plugins | 22,048 | <= 15000 |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,658 | <= 1177 |
| resource | resourceByRole.gateway-tree.peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,493 | <= 1440 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 28,565 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 73ed4d9266cafc79fe0b89c69a6557b7746132af
- Workflow ref: main
- Workflow SHA: 73ed4d9266cafc79fe0b89c69a6557b7746132af
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15689728027](https://github.com/openclaw/openclaw/actions/runs/47042139185/artifacts/15689728027); its checksum is published under the bundles directory.
