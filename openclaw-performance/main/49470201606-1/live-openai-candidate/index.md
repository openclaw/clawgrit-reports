# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261215-052341-4aaecd
- Generated: 2026-12-15T05:34:36.804Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,274 MB | 1,274 MB | 1,274 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 171 % | 171 % | 171 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 15,537 ms | 15,537 ms | 15,537 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,560 ms | 15,560 ms | 15,560 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 15,098 ms | 15,098 ms | 15,098 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 13,880 ms | 13,880 ms | 13,880 ms |

## Violations

Found 8 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,274 | <= 1150 |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,587 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 13,914 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 15,098 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 97aba5068a91eb3ff2eca4f622aa3fb66987d533
- Workflow ref: main
- Workflow SHA: 97aba5068a91eb3ff2eca4f622aa3fb66987d533
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16847267781](https://github.com/openclaw/openclaw/actions/runs/49470201606/artifacts/16847267781); its checksum is published under the bundles directory.
