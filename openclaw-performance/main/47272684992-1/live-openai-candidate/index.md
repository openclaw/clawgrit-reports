# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261204-051939-94fe5d
- Generated: 2026-12-04T05:27:57.253Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,102 MB | 1,102 MB | 1,102 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 170 % | 170 % | 170 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 27,433 ms | 27,433 ms | 27,433 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 27,514 ms | 27,514 ms | 27,514 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 25,888 ms | 25,888 ms | 25,888 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 25,344 ms | 25,344 ms | 25,344 ms |

## Violations

Found 7 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,413 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 25,413 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 25,888 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 36b35b4938df1d30bd176572740892586c4a520b
- Workflow ref: main
- Workflow SHA: 36b35b4938df1d30bd176572740892586c4a520b
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15812052634](https://github.com/openclaw/openclaw/actions/runs/47272684992/artifacts/15812052634); its checksum is published under the bundles directory.
