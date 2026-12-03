# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261203-052601-f30ef3
- Generated: 2026-12-03T05:48:58.376Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,423 MB | 1,433 MB | 1,434 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,423 MB | 1,433 MB | 1,434 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 238 % | 243 % | 244 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 142 ms | 147 ms | 147 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 868 MB | 870 MB | 871 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 202 % | 204 % | 204 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 7,191 ms | 7,215 ms | 7,218 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 6,657 ms | 6,697 ms | 6,701 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 7,219 ms | 7,242 ms | 7,245 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 6,877 ms | 6,888 ms | 6,890 ms |

## Violations

Found 6 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,434 | <= 1177 |
| resource | resourceByRole.gateway-tree.peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,506 | <= 1440 |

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
- Tested SHA: 73ed4d9266cafc79fe0b89c69a6557b7746132af
- Workflow ref: main
- Workflow SHA: 73ed4d9266cafc79fe0b89c69a6557b7746132af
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

The complete Kova bundle remains in [Actions artifact 15690565750](https://github.com/openclaw/openclaw/actions/runs/47042139185/artifacts/15690565750); its checksum is published under the bundles directory.
