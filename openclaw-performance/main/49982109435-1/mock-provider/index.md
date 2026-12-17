# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261217-051832-f9b160
- Generated: 2026-12-17T05:41:27.160Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,480 MB | 1,506 MB | 1,509 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,480 MB | 1,506 MB | 1,509 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 188 % | 251 % | 258 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 74.7 ms | 111 ms | 115 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 790 MB | 846 MB | 852 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 157 % | 159 % | 159 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 7,068 ms | 7,287 ms | 7,311 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 6,768 ms | 6,779 ms | 6,780 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 7,084 ms | 7,323 ms | 7,350 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 6,766 ms | 6,975 ms | 6,998 ms |

## Violations

Found 3 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,509 | <= 1177 |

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
- Tested SHA: f7bbd863b9633dbc31bce5c4d744e05dca9a5d6e
- Workflow ref: main
- Workflow SHA: f7bbd863b9633dbc31bce5c4d744e05dca9a5d6e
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

The complete Kova bundle remains in [Actions artifact 17083704771](https://github.com/openclaw/openclaw/actions/runs/49982109435/artifacts/17083704771); its checksum is published under the bundles directory.
