# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261206-051853-54be94
- Generated: 2026-12-06T05:50:02.766Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 6
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,445 MB | 1,455 MB | 1,456 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,445 MB | 1,455 MB | 1,456 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 194 % | 247 % | 253 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 207 ms | 212 ms | 212 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 862 MB | 885 MB | 887 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 230 % | 234 % | 235 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 11,515 ms | 11,597 ms | 11,606 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 10,688 ms | 10,723 ms | 10,727 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 11,556 ms | 11,644 ms | 11,654 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 11,049 ms | 11,112 ms | 11,120 ms |

## Violations

Found 27 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | warmReadyMs | 3 | gateway-performance | many-bundled-plugins | 21,157 | <= 15000 |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,409 | <= 1177 |
| evidence | resourceByRole.status-cli.maxCpuPercent | 3 | gateway-performance | many-bundled-plugins | {"lower":123.1,"upper":226.3} | <= 200 |
| performance | eventLoopDelayMentions | 3 | gateway-performance | many-bundled-plugins | 1 | <= 0 |
| agent-latency | preProviderMs | 12 | agent-cold-warm-message | mock-openai-provider | 10,010 | <= 10000 |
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
- Tested SHA: 961a089f01ce514f77b2c6ab96ba8d6a1cb153d4
- Workflow ref: main
- Workflow SHA: 961a089f01ce514f77b2c6ab96ba8d6a1cb153d4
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

The complete Kova bundle remains in [Actions artifact 15972517759](https://github.com/openclaw/openclaw/actions/runs/47612188742/artifacts/15972517759); its checksum is published under the bundles directory.
