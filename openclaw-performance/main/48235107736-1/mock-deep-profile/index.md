# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261209-052252-d322ca
- Generated: 2026-12-09T05:42:04.049Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,734 MB | 1,734 MB | 1,734 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,734 MB | 1,734 MB | 1,734 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 264 % | 264 % | 264 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 149 ms | 149 ms | 149 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,188 MB | 1,188 MB | 1,188 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 317 % | 317 % | 317 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 22,774 ms | 22,774 ms | 22,774 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 21,603 ms | 21,603 ms | 21,603 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 22,836 ms | 22,836 ms | 22,836 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 20,691 ms | 20,691 ms | 20,691 ms |

## Violations

Found 5 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | warmReadyMs | 1 | gateway-performance | many-bundled-plugins | 16,465 | <= 15000 |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,734 | <= 1177 |
| evidence | resourceByRole.agent-process.maxCpuPercent | 1 | agent-cold-warm-message | mock-openai-provider | {"lower":293.4,"upper":316.9} | <= 300 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 22,836 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 5e3cd9f4ede728cac99371ea24f797ef040d38fe
- Workflow ref: main
- Workflow SHA: 5e3cd9f4ede728cac99371ea24f797ef040d38fe
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16253855176](https://github.com/openclaw/openclaw/actions/runs/48235107736/artifacts/16253855176); its checksum is published under the bundles directory.
