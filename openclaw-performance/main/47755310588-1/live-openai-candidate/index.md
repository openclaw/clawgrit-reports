# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261207-052255-b5719c
- Generated: 2026-12-07T05:30:46.175Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,155 MB | 1,155 MB | 1,155 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 169 % | 169 % | 169 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 22,265 ms | 22,265 ms | 22,265 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 22,385 ms | 22,385 ms | 22,385 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 19,985 ms | 19,985 ms | 19,985 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 20,265 ms | 20,265 ms | 20,265 ms |

## Violations

Found 8 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,155 | <= 1150 |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,470 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 20,387 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 19,985 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 22c9153d85f95c059c7f82c65ba2226b4f3ce88b
- Workflow ref: main
- Workflow SHA: 22c9153d85f95c059c7f82c65ba2226b4f3ce88b
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16032263188](https://github.com/openclaw/openclaw/actions/runs/47755310588/artifacts/16032263188); its checksum is published under the bundles directory.
