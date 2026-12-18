# QA source performance

Status: **fail**

Target: `43999e7ac28e7768fc2829b28b3a17497313ed69` · harness: `43999e7ac28e7768fc2829b28b3a17497313ed69` · repeat: 3

Source probes are advisory diagnostics, not acceptance baselines for the performance pack.

Raw measurements retain their workload owner's schema and units. Historical measurements are not relabeled or mixed into this QA record.

| Probe | Status | Raw evidence |
| --- | --- | --- |
| gateway-cpu | pass | `gateway-cpu/gateway-startup-bench.json`, `gateway-cpu/summary.json` |
| extension-memory | pass | `extension-memory.json` |
| mock-hello-1 | pass | `mock-hello/run-001/qa-suite-summary.json` |
| mock-hello-2 | pass | `mock-hello/run-002/qa-suite-summary.json` |
| mock-hello-3 | pass | `mock-hello/run-003/qa-suite-summary.json` |
| cli-startup | pass | `cli-startup.json` |
| sqlite-perf-smoke | pass | `sqlite-perf-smoke.json` |
| source-summary | fail | `source-details.md` |

- source-summary: source-summary failed (1): Incompatible CLI execution modes: native vs transport. Collect both reports with the same execution mode; transport startup is part of the measurement. 

The workflow artifact contains raw samples and probe logs; the native JSON report includes the raw result records.
