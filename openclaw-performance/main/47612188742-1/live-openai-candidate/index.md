# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261206-051946-99ebb3
- Generated: 2026-12-06T05:26:37.128Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,088 MB | 1,088 MB | 1,088 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 163 % | 163 % | 163 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 22,861 ms | 22,861 ms | 22,861 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 22,888 ms | 22,888 ms | 22,888 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 22,342 ms | 22,342 ms | 22,342 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 20,746 ms | 20,746 ms | 20,746 ms |

## Violations

Found 6 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 20,772 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 22,342 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 961a089f01ce514f77b2c6ab96ba8d6a1cb153d4
- Workflow ref: main
- Workflow SHA: 961a089f01ce514f77b2c6ab96ba8d6a1cb153d4
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15972550499](https://github.com/openclaw/openclaw/actions/runs/47612188742/artifacts/15972550499); its checksum is published under the bundles directory.
