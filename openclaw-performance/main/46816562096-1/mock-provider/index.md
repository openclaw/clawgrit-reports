# OpenClaw Performance Report

- Lane: mock-provider
- Run: kova-261202-052449-3bca86
- Generated: 2026-12-02T05:47:53.135Z
- Target: local-build:/home/runner/work/openclaw/openclaw
- Statuses: FAIL: 3, PASS: 3
- Repeat: 3

## Key metrics

| Scenario | State | Metric | Median | p95 | Max |
| --- | --- | --- | ---: | ---: | ---: |
| gateway-performance | many-bundled-plugins | Primary RSS | 1,417 MB | 1,505 MB | 1,515 MB |
| gateway-performance | many-bundled-plugins | Gateway RSS | 1,417 MB | 1,505 MB | 1,515 MB |
| gateway-performance | many-bundled-plugins | Max CPU | 250 % | 254 % | 254 % |
| gateway-performance | many-bundled-plugins | Event Loop Max | 143 ms | 153 ms | 154 ms |
| agent-cold-warm-message | mock-openai-provider | Primary RSS | 856 MB | 865 MB | 866 MB |
| agent-cold-warm-message | mock-openai-provider | Gateway RSS | 0 MB | 0 MB | 0 MB |
| agent-cold-warm-message | mock-openai-provider | Max CPU | 193 % | 194 % | 194 % |
| agent-cold-warm-message | mock-openai-provider | Agent Turn p95 | 7,178 ms | 7,221 ms | 7,226 ms |
| agent-cold-warm-message | mock-openai-provider | Cold Agent Turn | 6,657 ms | 6,703 ms | 6,708 ms |
| agent-cold-warm-message | mock-openai-provider | Warm Agent Turn | 7,205 ms | 7,248 ms | 7,253 ms |
| agent-cold-warm-message | mock-openai-provider | Pre-Provider p95 | 6,861 ms | 6,896 ms | 6,900 ms |

## Violations

Found 4 violations. Each row shows one example from the Kova report.

| Kind | Metric | Count | Example scenario | State | Actual | Expected |
| --- | --- | ---: | --- | --- | ---: | --- |
| threshold | peakRssMb | 3 | gateway-performance | many-bundled-plugins | 1,417 | <= 1177 |
| resource | resourceByRole.gateway-tree.peakRssMb | 1 | gateway-performance | many-bundled-plugins | 1,456 | <= 1440 |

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
- Tested SHA: 08a1e0af76b568decb53c68b6d82d880a986eab6
- Workflow ref: main
- Workflow SHA: 08a1e0af76b568decb53c68b6d82d880a986eab6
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

The complete Kova bundle remains in [Actions artifact 15574627164](https://github.com/openclaw/openclaw/actions/runs/46816562096/artifacts/15574627164); its checksum is published under the bundles directory.
