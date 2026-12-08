# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261208-051922-a66e11
- Generated: 2026-12-08T05:24:54.842Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,104 MB | 1,104 MB | 1,104 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 165 % | 165 % | 165 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 15,313 ms | 15,313 ms | 15,313 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 15,340 ms | 15,340 ms | 15,340 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 14,806 ms | 14,806 ms | 14,806 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 13,719 ms | 13,719 ms | 13,719 ms |

## Violations

Found 5 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 13,756 | <= 10000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 1930248fbcaec19a069f9debd2cac0ae4f8c991e
- Workflow ref: main
- Workflow SHA: 1930248fbcaec19a069f9debd2cac0ae4f8c991e
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16138377295](https://github.com/openclaw/openclaw/actions/runs/47992920417/artifacts/16138377295); its checksum is published under the bundles directory.
