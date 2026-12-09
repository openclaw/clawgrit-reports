# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261209-052203-99e353
- Generated: 2026-12-09T05:51:09.508Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 6
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,428 MB | 1,460 MB | 1,463 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,428 MB | 1,460 MB | 1,463 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 180 % | 257 % | 266 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 198 ms | 199 ms | 199 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 846 MB | 851 MB | 851 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 188 % | 220 % | 223 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 10,629 ms | 10,666 ms | 10,670 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 9,811 ms | 10,010 ms | 10,032 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 10,660 ms | 10,710 ms | 10,715 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 10,227 ms | 10,248 ms | 10,251 ms |

## Violations

Found 16 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | warmReadyMs | 3 | gateway-performance | many-bundled-plugins | 19,238 | <= 15000 |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,400 | <= 1177 |
| evidence | resourceByRole.status-cli.maxCpuPercent | 1 | gateway-performance | many-bundled-plugins | {"lower":127.9,"upper":208.2} | <= 200 |
| agent-latency | preProviderMs | 6 | agent-cold-warm-message | mock-openai-provider | 10,176 | <= 10000 |
| agent-latency | agentLatencyDiagnosis | 3 | agent-cold-warm-message | mock-openai-provider | pre-provider-stall | no cold pre-provider stall |

## Records

| Scenario | State | Status | Failure |
| --- | --- | --- | --- |
| gateway-performance | many-bundled-plugins | FAIL |  |
| gateway-performance | many-bundled-plugins | FAIL |  |
| gateway-performance | many-bundled-plugins | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |
| agent-cold-warm-message | mock-openai-provider | FAIL |  |

## Test scope

- Repository: openclaw/openclaw
- Tested ref: main
- Tested SHA: 5e3cd9f4ede728cac99371ea24f797ef040d38fe
- Workflow ref: main
- Workflow SHA: 5e3cd9f4ede728cac99371ea24f797ef040d38fe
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

The complete Kova bundle remains in [Actions artifact 16252969836](https://github.com/openclaw/openclaw/actions/runs/48235107736/artifacts/16252969836); its checksum is published under the bundles directory.
