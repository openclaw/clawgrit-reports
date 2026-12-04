# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261204-052009-e07b41
- Generated: 2026-12-04T05:42:52.460Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,414 MB | 1,584 MB | 1,603 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,414 MB | 1,584 MB | 1,603 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 208 % | 230 % | 233 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 119 ms | 133 ms | 135 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 865 MB | 867 MB | 867 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 178 % | 186 % | 187 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 6,364 ms | 6,408 ms | 6,413 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 5,852 ms | 6,015 ms | 6,033 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 6,395 ms | 6,429 ms | 6,433 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 6,019 ms | 6,088 ms | 6,096 ms |

## Violations

Found 5 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,603 | <= 1177 |
| resource | resourceByRole.gateway-tree.peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,479 | <= 1440 |
| evidence | resourceByRole.status-cli.maxCpuPercent | 1 | gateway-performance | many-bundled-plugins | {"lower":151.6,"upper":204.9} | <= 200 |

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
- Tested SHA: 36b35b4938df1d30bd176572740892586c4a520b
- Workflow ref: main
- Workflow SHA: 36b35b4938df1d30bd176572740892586c4a520b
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

The complete Kova bundle remains in [Actions artifact 15813621280](https://github.com/openclaw/openclaw/actions/runs/47272684992/artifacts/15813621280); its checksum is published under the bundles directory.
