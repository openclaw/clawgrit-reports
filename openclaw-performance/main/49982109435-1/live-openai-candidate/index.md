# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261217-051832-d90817
- Generated: 2026-12-17T05:24:08.060Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,237 MB | 1,237 MB | 1,237 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 156 % | 156 % | 156 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 14,785 ms | 14,785 ms | 14,785 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 14,827 ms | 14,827 ms | 14,827 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 13,991 ms | 13,991 ms | 13,991 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 13,374 ms | 13,374 ms | 13,374 ms |

## Violations

Found 7 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,237 | <= 1150 |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,550 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 13,408 | <= 10000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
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
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 17083207877](https://github.com/openclaw/openclaw/actions/runs/49982109435/artifacts/17083207877); its checksum is published under the bundles directory.
