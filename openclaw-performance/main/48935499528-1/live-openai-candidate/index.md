# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261212-052217-97adcc
- Generated: 2026-12-12T05:33:04.070Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,182 MB | 1,182 MB | 1,182 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 215 % | 215 % | 215 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 15,571 ms | 15,571 ms | 15,571 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,596 ms | 15,596 ms | 15,596 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 15,091 ms | 15,091 ms | 15,091 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 14,047 ms | 14,047 ms | 14,047 ms |

## Violations

Found 8 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,182 | <= 1150 |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,495 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 14,073 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 15,091 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 33e1b62991eb956cee955bad39bcaf72a36216e1
- Workflow ref: main
- Workflow SHA: 33e1b62991eb956cee955bad39bcaf72a36216e1
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16600513132](https://github.com/openclaw/openclaw/actions/runs/48935499528/artifacts/16600513132); its checksum is published under the bundles directory.
