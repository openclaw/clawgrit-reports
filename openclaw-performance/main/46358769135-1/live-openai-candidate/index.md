# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261130-052202-fdad6f
- Generated: 2026-11-30T05:27:21.372Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,094 MB | 1,094 MB | 1,094 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 165 % | 165 % | 165 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 16,597 ms | 16,597 ms | 16,597 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 16,623 ms | 16,623 ms | 16,623 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 16,099 ms | 16,099 ms | 16,099 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 14,773 ms | 14,773 ms | 14,773 ms |

## Violations

Found 7 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,406 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 14,787 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 16,099 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 744744ec1d310a80db78944a3250a99449bfa788
- Workflow ref: main
- Workflow SHA: 744744ec1d310a80db78944a3250a99449bfa788
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15350166935](https://github.com/openclaw/openclaw/actions/runs/46358769135/artifacts/15350166935); its checksum is published under the bundles directory.
