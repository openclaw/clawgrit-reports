# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261205-051838-061431
- Generated: 2026-12-05T05:42:16.726Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,434 MB | 1,447 MB | 1,449 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,434 MB | 1,447 MB | 1,449 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 190 % | 250 % | 256 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 132 ms | 140 ms | 141 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 829 MB | 839 MB | 840 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 181 % | 185 % | 186 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 7,583 ms | 7,663 ms | 7,672 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 7,082 ms | 7,205 ms | 7,219 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 7,609 ms | 7,687 ms | 7,696 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 7,245 ms | 7,321 ms | 7,329 ms |

## Violations

Found 4 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,449 | <= 1177 |
| evidence | resourceByRole.status-cli.maxCpuPercent | 1 | gateway-performance | many-bundled-plugins | {"lower":125.6,"upper":210.8} | <= 200 |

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
- Tested SHA: 73af4692a687c83e5d7ab6bd5a07267e7cbc356d
- Workflow ref: main
- Workflow SHA: 73af4692a687c83e5d7ab6bd5a07267e7cbc356d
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

The complete Kova bundle remains in [Actions artifact 15917429667](https://github.com/openclaw/openclaw/actions/runs/47482912179/artifacts/15917429667); its checksum is published under the bundles directory.
