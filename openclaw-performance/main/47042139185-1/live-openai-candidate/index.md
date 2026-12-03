# OpenClaw Performance Report

- Lane: live-openai-candidate
- Run: kova-261203-052606-44ddae
- Generated: 2026-12-03T05:32:45.075Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 1
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,138 MB | 1,138 MB | 1,138 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 167 % | 167 % | 167 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 22,504 ms | 22,504 ms | 22,504 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 22,601 ms | 22,601 ms | 22,601 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 20,663 ms | 20,663 ms | 20,663 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 19,885 ms | 19,885 ms | 19,885 ms |

## Violations

Found 7 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| resource | resourceByRole.command-tree.peakRssMb | 1 | agent-cold-warm-message | mock-openai-provider | 1,445 | <= 1400 |
| agent-latency | preProviderMs | 4 | agent-cold-warm-message | mock-openai-provider | 19,967 | <= 10000 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 20,663 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 73ed4d9266cafc79fe0b89c69a6557b7746132af
- Workflow ref: main
- Workflow SHA: 73ed4d9266cafc79fe0b89c69a6557b7746132af
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: live
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15688818866](https://github.com/openclaw/openclaw/actions/runs/47042139185/artifacts/15688818866); its checksum is published under the bundles directory.
