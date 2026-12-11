# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261211-052219-69de81
- Generated: 2026-12-11T05:45:26.656Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,421 MB | 1,538 MB | 1,551 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,421 MB | 1,538 MB | 1,551 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 196 % | 242 % | 247 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 110 ms | 118 ms | 119 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 854 MB | 867 MB | 868 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 203 % | 204 % | 204 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 6,958 ms | 7,007 ms | 7,012 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 6,554 ms | 6,731 ms | 6,751 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 6,984 ms | 7,031 ms | 7,036 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 6,626 ms | 6,660 ms | 6,664 ms |

## Violations

Found 3 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,551 | <= 1177 |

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
- Tested SHA: 3f74cfc69cb0f5c611bef4f25e4b48dda3f4a817
- Workflow ref: main
- Workflow SHA: 3f74cfc69cb0f5c611bef4f25e4b48dda3f4a817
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

The complete Kova bundle remains in [Actions artifact 16490837871](https://github.com/openclaw/openclaw/actions/runs/48719833392/artifacts/16490837871); its checksum is published under the bundles directory.
