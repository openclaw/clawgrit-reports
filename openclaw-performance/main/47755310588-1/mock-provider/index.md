# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261207-052115-38c905
- Generated: 2026-12-07T05:52:56.857Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 6
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,357 MB | 1,371 MB | 1,372 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,357 MB | 1,371 MB | 1,372 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 244 % | 253 % | 254 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 203 ms | 207 ms | 207 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 858 MB | 895 MB | 899 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 221 % | 233 % | 234 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 11,566 ms | 11,746 ms | 11,766 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 10,848 ms | 10,898 ms | 10,903 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 11,618 ms | 11,792 ms | 11,811 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 11,061 ms | 11,247 ms | 11,268 ms |

## Violations

Found 27 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | warmReadyMs | 3 | gateway-performance | many-bundled-plugins | 21,430 | <= 15000 |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,350 | <= 1177 |
| evidence | resourceByRole.status-cli.maxCpuPercent | 2 | gateway-performance | many-bundled-plugins | {"lower":162.4,"upper":212.4} | <= 200 |
| performance | eventLoopDelayMentions | 3 | gateway-performance | many-bundled-plugins | 1 | <= 0 |
| resource | resourceByRole.status-cli.maxCpuPercent | 1 | gateway-performance | many-bundled-plugins | 253 | <= 200 |
| agent-latency | preProviderMs | 12 | agent-cold-warm-message | mock-openai-provider | 10,339 | <= 10000 |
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
- Tested SHA: 22c9153d85f95c059c7f82c65ba2226b4f3ce88b
- Workflow ref: main
- Workflow SHA: 22c9153d85f95c059c7f82c65ba2226b4f3ce88b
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

The complete Kova bundle remains in [Actions artifact 16033003837](https://github.com/openclaw/openclaw/actions/runs/47755310588/artifacts/16033003837); its checksum is published under the bundles directory.
