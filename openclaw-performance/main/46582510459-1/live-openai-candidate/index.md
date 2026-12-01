# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261201-052605-4087dc
- Generated: 2026-12-01T05:34:42.148Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,087 MB | 1,087 MB | 1,087 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 180 % | 180 % | 180 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 26,797 ms | 26,797 ms | 26,797 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 26,871 ms | 26,871 ms | 26,871 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 25,384 ms | 25,384 ms | 25,384 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 24,520 ms | 24,520 ms | 24,520 ms |

## Violations

Found 6 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 24,569 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 25,384 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 584d0dc626277197090ea4a3f607254b1fb249a5
- Workflow ref: main
- Workflow SHA: 584d0dc626277197090ea4a3f607254b1fb249a5
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15456780690](https://github.com/openclaw/openclaw/actions/runs/46582510459/artifacts/15456780690); its checksum is published under the bundles directory.
