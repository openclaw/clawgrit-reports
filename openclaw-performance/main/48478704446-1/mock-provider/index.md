# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261210-052320-64b190
- Generated: 2026-12-10T05:45:53.334Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,407 MB | 1,443 MB | 1,447 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,407 MB | 1,443 MB | 1,447 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 183 % | 183 % | 183 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 124 ms | 132 ms | 133 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 840 MB | 844 MB | 844 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 182 % | 184 % | 185 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 7,455 ms | 7,458 ms | 7,458 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 6,969 ms | 7,028 ms | 7,035 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 7,481 ms | 7,484 ms | 7,484 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 7,142 ms | 7,150 ms | 7,151 ms |

## Violations

Found 3 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,447 | <= 1177 |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| gateway-performance | many-bundled-plugins | FAIL |  |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | PASS |  |
| agent-cold-warm-message | mock-openai-provider | PASS |  |
| agent-cold-warm-message | mock-openai-provider | PASS |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 964f589f68b4d0d16c0f334638e6b84f273f9f61
- Workflow ref: main
- Workflow SHA: 964f589f68b4d0d16c0f334638e6b84f273f9f61
- Kova repository: openclaw/Kova
- Kova ref: 5f1ac692af2058217c793aa06af9e28dbf46c1bd
- Kova profile: diagnostic
- Kova scenario timeout: 300000ms
- Lane auth: mock
- Lane model: gpt-5.6-luna
- Lane repeat: 3
- Include filters: scenario:fresh-install,scenario:gateway-performance,scenario:bundled-plugin-startup,scenario:agent-cold-warm-message

## Source probes

Additional gateway boot, memory, plugin pressure, mock hello-loop, CLI startup, and SQLite state smoke numbers are in [source/index.md](source/index.md).

## Full diagnostic artifact

The complete Kova bundle remains in [Actions artifact 16371445363](https://github.com/openclaw/openclaw/actions/runs/48478704446/artifacts/16371445363); its checksum is published under the bundles directory.
