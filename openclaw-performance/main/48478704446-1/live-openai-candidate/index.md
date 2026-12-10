# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261210-052224-b1e10c
- Generated: 2026-12-10T05:28:04.107Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,152 MB | 1,152 MB | 1,152 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 173 % | 173 % | 173 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 15,741 ms | 15,741 ms | 15,741 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,785 ms | 15,785 ms | 15,785 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 14,905 ms | 14,905 ms | 14,905 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 14,182 ms | 14,182 ms | 14,182 ms |

## Violations

Found 7 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,152 | <= 1150 |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,463 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 14,231 | <= 10000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 964f589f68b4d0d16c0f334638e6b84f273f9f61
- Workflow ref: main
- Workflow SHA: 964f589f68b4d0d16c0f334638e6b84f273f9f61
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16370180773](https://github.com/openclaw/openclaw/actions/runs/48478704446/artifacts/16370180773); its checksum is published under the bundles directory.
