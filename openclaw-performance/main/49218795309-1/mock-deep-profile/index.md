# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261214-052444-c58646
- Generated: 2026-12-14T05:46:23.926Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,754 MB | 1,754 MB | 1,754 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,754 MB | 1,754 MB | 1,754 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 250 % | 250 % | 250 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 129 ms | 129 ms | 129 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,222 MB | 1,222 MB | 1,222 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 299 % | 299 % | 299 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 17,481 ms | 17,481 ms | 17,481 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 16,856 ms | 16,856 ms | 16,856 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 17,514 ms | 17,514 ms | 17,514 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 15,767 ms | 15,767 ms | 15,767 ms |

## Violations

Found 4 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,754 | <= 1177 |
| evidence | resourceCpuCoverage | 1 | agent-cold-warm-message | mock-openai-provider | ["CPU census lost unobserved process roles before counters could be captured"] | complete CPU interval evidence |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 17,514 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 1bd9287ddc2c9d43b7b153802477d46078673850
- Workflow ref: main
- Workflow SHA: 1bd9287ddc2c9d43b7b153802477d46078673850
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16720544278](https://github.com/openclaw/openclaw/actions/runs/49218795309/artifacts/16720544278); its checksum is published under the bundles directory.
