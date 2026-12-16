# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261216-051918-c5de29
- Generated: 2026-12-16T05:30:09.303Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,233 MB | 1,233 MB | 1,233 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 160 % | 160 % | 160 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 15,077 ms | 15,077 ms | 15,077 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,120 ms | 15,120 ms | 15,120 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 14,263 ms | 14,263 ms | 14,263 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 13,544 ms | 13,544 ms | 13,544 ms |

## Violations

Found 7 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,233 | <= 1150 |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,535 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 13,578 | <= 10000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: b8516f3d84f36dc6c84e11ef188f59bda80f7c23
- Workflow ref: main
- Workflow SHA: b8516f3d84f36dc6c84e11ef188f59bda80f7c23
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16965494554](https://github.com/openclaw/openclaw/actions/runs/49724704066/artifacts/16965494554); its checksum is published under the bundles directory.
