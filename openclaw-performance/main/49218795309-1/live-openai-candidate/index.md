# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261214-052454-f2c9d4
- Generated: 2026-12-14T05:35:37.869Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,291 MB | 1,291 MB | 1,291 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 169 % | 169 % | 169 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 15,455 ms | 15,455 ms | 15,455 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,482 ms | 15,482 ms | 15,482 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 14,946 ms | 14,946 ms | 14,946 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 14,060 ms | 14,060 ms | 14,060 ms |

## Violations

Found 7 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,291 | <= 1150 |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,603 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 14,095 | <= 10000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 1bd9287ddc2c9d43b7b153802477d46078673850
- Workflow ref: main
- Workflow SHA: 1bd9287ddc2c9d43b7b153802477d46078673850
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16719879828](https://github.com/openclaw/openclaw/actions/runs/49218795309/artifacts/16719879828); its checksum is published under the bundles directory.
