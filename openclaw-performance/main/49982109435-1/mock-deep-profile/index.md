# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261217-051756-2ec46d
- Generated: 2026-12-17T05:37:50.412Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,730 MB | 1,730 MB | 1,730 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,730 MB | 1,730 MB | 1,730 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 248 % | 248 % | 248 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 88.7 ms | 88.7 ms | 88.7 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,155 MB | 1,155 MB | 1,155 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 276 % | 276 % | 276 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 24,967 ms | 24,967 ms | 24,967 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 24,290 ms | 24,290 ms | 24,290 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 25,003 ms | 25,003 ms | 25,003 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 22,619 ms | 22,619 ms | 22,619 ms |

## Violations

Found 5 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| evidence | resourceCpuCoverage | 1 | gateway-performance | many-bundled-plugins | ["CPU census lost unobserved process roles before counters could be captured"] | complete CPU interval evidence |
| threshold | warmReadyMs | 1 | gateway-performance | many-bundled-plugins | 16,317 | <= 15000 |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,730 | <= 1177 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 25,003 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: f7bbd863b9633dbc31bce5c4d744e05dca9a5d6e
- Workflow ref: main
- Workflow SHA: f7bbd863b9633dbc31bce5c4d744e05dca9a5d6e
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 17084357627](https://github.com/openclaw/openclaw/actions/runs/49982109435/artifacts/17084357627); its checksum is published under the bundles directory.
