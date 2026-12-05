# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261205-051905-a214c4
- Generated: 2026-12-05T05:26:17.483Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,057 MB | 1,057 MB | 1,057 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 168 % | 168 % | 168 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 21,934 ms | 21,934 ms | 21,934 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 22,030 ms | 22,030 ms | 22,030 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 20,106 ms | 20,106 ms | 20,106 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 19,525 ms | 19,525 ms | 19,525 ms |

## Violations

Found 6 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 19,597 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 20,106 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 73af4692a687c83e5d7ab6bd5a07267e7cbc356d
- Workflow ref: main
- Workflow SHA: 73af4692a687c83e5d7ab6bd5a07267e7cbc356d
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15916574565](https://github.com/openclaw/openclaw/actions/runs/47482912179/artifacts/15916574565); its checksum is published under the bundles directory.
