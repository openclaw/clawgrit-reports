# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261212-052137-a2f537
- Generated: 2026-12-12T05:49:00.616Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,456 MB | 1,516 MB | 1,522 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,456 MB | 1,516 MB | 1,522 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 213 % | 252 % | 256 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 120 ms | 124 ms | 124 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 869 MB | 882 MB | 883 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 197 % | 200 % | 200 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 6,609 ms | 6,691 ms | 6,701 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 6,249 ms | 6,271 ms | 6,273 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 6,628 ms | 6,714 ms | 6,723 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 6,274 ms | 6,364 ms | 6,374 ms |

## Violations

Found 3 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,522 | <= 1177 |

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
- Tested SHA: 33e1b62991eb956cee955bad39bcaf72a36216e1
- Workflow ref: main
- Workflow SHA: 33e1b62991eb956cee955bad39bcaf72a36216e1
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

The complete Kova bundle remains in [Actions artifact 16601300759](https://github.com/openclaw/openclaw/actions/runs/48935499528/artifacts/16601300759); its checksum is published under the bundles directory.
