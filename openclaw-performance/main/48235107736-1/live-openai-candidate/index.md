# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261209-052241-ee96a0
- Generated: 2026-12-09T05:28:15.338Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,214 MB | 1,214 MB | 1,214 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 189 % | 189 % | 189 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 15,663 ms | 15,663 ms | 15,663 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,700 ms | 15,700 ms | 15,700 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 14,957 ms | 14,957 ms | 14,957 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 14,087 ms | 14,087 ms | 14,087 ms |

## Violations

Found 7 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,214 | <= 1150 |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,525 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 14,116 | <= 10000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 5e3cd9f4ede728cac99371ea24f797ef040d38fe
- Workflow ref: main
- Workflow SHA: 5e3cd9f4ede728cac99371ea24f797ef040d38fe
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16252154811](https://github.com/openclaw/openclaw/actions/runs/48235107736/artifacts/16252154811); its checksum is published under the bundles directory.
