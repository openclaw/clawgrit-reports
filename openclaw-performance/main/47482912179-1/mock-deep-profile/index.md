# OpenClaw Performance Report

- Lane: mock-deep-profile
- Run: kova-261205-051835-5d8c57
- Generated: 2026-12-05T05:35:26.674Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 2
- Repeat: 1

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,711 MB | 1,711 MB | 1,711 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,711 MB | 1,711 MB | 1,711 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 254 % | 254 % | 254 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 142 ms | 142 ms | 142 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 1,239 MB | 1,239 MB | 1,239 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 307 % | 307 % | 307 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 16,950 ms | 16,950 ms | 16,950 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 16,114 ms | 16,114 ms | 16,114 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 16,994 ms | 16,994 ms | 16,994 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 15,477 ms | 15,477 ms | 15,477 ms |

## Violations

Found 4 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,711 | <= 1177 |
| evidence | resourceByRole.agent-process.maxCpuPercent | 1 | agent-cold-warm-message | mock-openai-provider | {"lower":277.4,"upper":307.3} | <= 300 |
| agent-latency | totalTurnMs | 1 | agent-cold-warm-message | mock-openai-provider | 16,994 | <= 15000 |
| agent-latency | agentLatencyDiagnosis | 1 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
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
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 1
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:agent-cold-warm-message

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 15918265434](https://github.com/openclaw/openclaw/actions/runs/47482912179/artifacts/15918265434); its checksum is published under the bundles directory.
