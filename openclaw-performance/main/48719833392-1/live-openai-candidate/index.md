# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261211-052141-a11da3
- Generated: 2026-12-11T05:27:12.308Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,190 MB | 1,190 MB | 1,190 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 168 % | 168 % | 168 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 15,868 ms | 15,868 ms | 15,868 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,907 ms | 15,907 ms | 15,907 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 15,135 ms | 15,135 ms | 15,135 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 14,274 ms | 14,274 ms | 14,274 ms |

## Violations

Found 8 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,190 | <= 1150 |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,501 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 14,302 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 15,135 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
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
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16490221787](https://github.com/openclaw/openclaw/actions/runs/48719833392/artifacts/16490221787); its checksum is published under the bundles directory.
