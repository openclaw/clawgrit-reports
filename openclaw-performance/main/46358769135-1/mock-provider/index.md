# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261130-052227-14165a
- Generated: 2026-11-30T05:45:23.784Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,601 MB | 1,617 MB | 1,619 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,601 MB | 1,617 MB | 1,619 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 209 % | 240 % | 244 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 128 ms | 142 ms | 143 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 861 MB | 872 MB | 873 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 187 % | 189 % | 189 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 7,223 ms | 7,228 ms | 7,228 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 6,605 ms | 6,610 ms | 6,611 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 7,255 ms | 7,260 ms | 7,261 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 6,905 ms | 6,915 ms | 6,917 ms |

## Violations

Found 4 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | warmReadyMs | 1 | gateway-performance | many-bundled-plugins | 15,227 | <= 15000 |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,601 | <= 1177 |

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
- Tested SHA: 744744ec1d310a80db78944a3250a99449bfa788
- Workflow ref: main
- Workflow SHA: 744744ec1d310a80db78944a3250a99449bfa788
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

The complete Kova bundle remains in [Actions artifact 15350119720](https://github.com/openclaw/openclaw/actions/runs/46358769135/artifacts/15350119720); its checksum is published under the bundles directory.
