# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261202-052450-60e62b
- Generated: 2026-12-02T05:32:55.994Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,076 MB | 1,076 MB | 1,076 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 182 % | 182 % | 182 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 26,533 ms | 26,533 ms | 26,533 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 26,640 ms | 26,640 ms | 26,640 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 24,507 ms | 24,507 ms | 24,507 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 24,280 ms | 24,280 ms | 24,280 ms |

## Violations

Found 6 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 24,374 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 24,507 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 08a1e0af76b568decb53c68b6d82d880a986eab6
- Workflow ref: main
- Workflow SHA: 08a1e0af76b568decb53c68b6d82d880a986eab6
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15573958408](https://github.com/openclaw/openclaw/actions/runs/46816562096/artifacts/15573958408); its checksum is published under the bundles directory.
