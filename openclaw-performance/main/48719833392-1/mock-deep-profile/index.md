# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261211-052316-1f9d09
- Generated: 2026-12-11T05:42:20.486Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,732 MB | 1,732 MB | 1,732 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,732 MB | 1,732 MB | 1,732 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 273 % | 273 % | 273 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 156 ms | 156 ms | 156 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,232 MB | 1,232 MB | 1,232 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 312 % | 312 % | 312 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 23,057 ms | 23,057 ms | 23,057 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 22,375 ms | 22,375 ms | 22,375 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 23,093 ms | 23,093 ms | 23,093 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 20,784 ms | 20,784 ms | 20,784 ms |

## Violations

Found 6 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | warmReadyMs | 1 | gateway-performance | many-bundled-plugins | 16,136 | <= 15000 |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,732 | <= 1177 |
| evidence | resourceCpuCoverage | 1 | agent-cold-warm-message | mock-openai-provider | ["CPU census lost unobserved process roles before counters could be captured"] | complete CPU interval evidence |
| evidence | resourceByRole.agent-process.maxCpuPercent | 1 | agent-cold-warm-message | mock-openai-provider | {"lower":287.2,"upper":312.4} | <= 300 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 23,093 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 3f74cfc69cb0f5c611bef4f25e4b48dda3f4a817
- Workflow ref: main
- Workflow SHA: 3f74cfc69cb0f5c611bef4f25e4b48dda3f4a817
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16490677900](https://github.com/openclaw/openclaw/actions/runs/48719833392/artifacts/16490677900); its checksum is published under the bundles directory.
