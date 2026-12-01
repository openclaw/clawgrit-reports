# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261201-052623-e15c51
- Generated: 2026-12-01T05:53:11.325Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,621 MB | 1,633 MB | 1,634 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,621 MB | 1,633 MB | 1,634 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 196 % | 198 % | 199 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 156 ms | 177 ms | 179 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 831 MB | 834 MB | 834 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 195 % | 199 % | 199 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 8,500 ms | 8,624 ms | 8,638 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 7,657 ms | 7,711 ms | 7,717 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 8,544 ms | 8,672 ms | 8,686 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 8,147 ms | 8,256 ms | 8,268 ms |

## Violations

Found 10 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | warmReadyMs | 3 | gateway-performance | many-bundled-plugins | 17,716 | <= 15000 |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,621 | <= 1177 |
| evidence | resourceByRole.status-cli.maxCpuPercent | 3 | gateway-performance | many-bundled-plugins | {"lower":121.8,"upper":224.7} | <= 200 |
| resource | resourceByRole.gateway-tree.peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,442 | <= 1440 |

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
- Tested SHA: 584d0dc626277197090ea4a3f607254b1fb249a5
- Workflow ref: main
- Workflow SHA: 584d0dc626277197090ea4a3f607254b1fb249a5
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

The complete Kova bundle remains in [Actions artifact 15457108564](https://github.com/openclaw/openclaw/actions/runs/46582510459/artifacts/15457108564); its checksum is published under the bundles directory.
