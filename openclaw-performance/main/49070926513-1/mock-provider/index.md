# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261213-052433-697a52
- Generated: 2026-12-13T05:50:59.051Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,448 MB | 1,515 MB | 1,522 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,448 MB | 1,515 MB | 1,522 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 232 % | 253 % | 256 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 116 ms | 123 ms | 123 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 851 MB | 861 MB | 863 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 189 % | 190 % | 190 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 6,243 ms | 6,359 ms | 6,371 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 5,921 ms | 5,950 ms | 5,953 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 6,268 ms | 6,382 ms | 6,395 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 5,933 ms | 6,042 ms | 6,054 ms |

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
- Tested SHA: 48c19c874e86272d4c4608da5c06cc62437e8c19
- Workflow ref: main
- Workflow SHA: 48c19c874e86272d4c4608da5c06cc62437e8c19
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

The complete Kova bundle remains in [Actions artifact 16658079982](https://github.com/openclaw/openclaw/actions/runs/49070926513/artifacts/16658079982); its checksum is published under the bundles directory.
