# QA source performance

Status: **pass**

Target: `352b66386237161ad9fc27faa8b690b46f8f0a96` · harness: `352b66386237161ad9fc27faa8b690b46f8f0a96` · repeat: 3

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
| source-summary | pass | `source-details.md` |


The workflow artifact contains raw samples and probe logs; the native JSON report includes the raw result records.
# OpenClaw Source Performance

Generated: 2026-12-23T05:39:30.819Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 8139.8ms | 8320.3ms | 6594.3ms | 7480.2ms | n/a | 83.0ms | 1060.4MB | 1.358 |
| skipChannels | gateway, skip channels | 8366.2ms | 8418.4ms | 6596.7ms | 7689.3ms | 8380.9ms | 80.9ms | 1062.4MB | 1.318 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 9767.5ms | 9858.0ms | 8073.9ms | 9345.8ms | n/a | 82.5ms | 1103.5MB | 1.229 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 9808.7ms | 9873.3ms | 8066.6ms | 9322.5ms | 9899.5ms | 84.3ms | 1097.5MB | 1.229 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 10066.9ms | 10292.1ms | 8251.1ms | 9535.8ms | 10282.8ms | 82.8ms | 1129.8MB | 1.299 |
| oneInternalHook | gateway, one configured internal hook | 8374.6ms | 8388.4ms | 6567.7ms | 7660.3ms | 8347.2ms | 82.6ms | 1048.8MB | 1.325 |
| allInternalHooks | gateway, all internal hooks | 8339.2ms | 8460.5ms | 6542.0ms | 7647.3ms | n/a | 79.5ms | 1051.5MB | 1.344 |
| fiftyPlugins | gateway, 50 manifest plugins | 10217.0ms | 10240.8ms | 8159.1ms | 9678.4ms | 10229.4ms | 83.4ms | 1145.2MB | 1.281 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 9597.1ms | 9676.8ms | 8196.5ms | 9054.1ms | 9702.0ms | 84.8ms | 1077.1MB | 1.252 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1044.6MB | 1060.4MB | +15.8MB (+1.5%) | +17.2MB (+5.8%) | stable |
| gateway boot | skipChannels | 1014.2MB | 1062.4MB | +48.3MB (+4.8%) | +16.1MB (+6.5%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1107.4MB | 1103.5MB | -3.9MB (-0.4%) | -10.4MB (-3.2%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1089.8MB | 1097.5MB | +7.7MB (+0.7%) | -14.1MB (-4.4%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1113.8MB | 1129.8MB | +16.0MB (+1.4%) | +40.0MB (+14.4%) | stable |
| gateway boot | oneInternalHook | 1037.6MB | 1048.8MB | +11.2MB (+1.1%) | -16.1MB (-5.7%) | stable |
| gateway boot | allInternalHooks | 1039.2MB | 1051.5MB | +12.2MB (+1.2%) | -18.8MB (-6.5%) | stable |
| gateway boot | fiftyPlugins | 1123.2MB | 1145.2MB | +22.0MB (+2.0%) | +18.6MB (+6.0%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1061.2MB | 1077.1MB | +15.9MB (+1.5%) | -20.5MB (-6.7%) | stable |
| cli | gatewayHealthJsonWarmState | 205.9MiB | 206.3MiB | +0.4MiB (+0.2%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 205.4MiB | 206.8MiB | +1.4MiB (+0.7%) | n/a | stable |
| cli | configGetGatewayPort | 271.1MiB | 271.9MiB | +0.8MiB (+0.3%) | n/a | stable |
| mock hello | gateway RSS delta avg | 435.4MB | 510.8MB | +75.4MB (+17.3%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.0MB | 0.0MB | ok |
| all 185 bundled plugins | 560.2MB | 515.1MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| knowledge | 372.1MB | 327.1MB | ok |
| voice-call | 371.6MB | 326.6MB | ok |
| agentsapi | 366.6MB | 321.6MB | ok |
| policy | 353.3MB | 308.3MB | ok |
| muse | 349.3MB | 304.2MB | ok |
| crabbox | 347.6MB | 302.5MB | ok |
| workboard | 345.7MB | 300.7MB | ok |
| team-reports | 345.6MB | 300.6MB | ok |
| active-memory | 345.5MB | 300.5MB | ok |
| beam | 344.4MB | 299.4MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 8299.5ms | 8301.3ms |
| default | process.bootstrap | 4969.3ms | 5081.7ms |
| default | cli.main.gateway-run-bootstrap | 2086.1ms | 2130.9ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2086.1ms | 2130.9ms |
| default | cli.command.config-ready | 2083.2ms | 2128.7ms |
| skipChannels | cli.main.gateway-run-parse | 7661.9ms | 7709.9ms |
| skipChannels | process.bootstrap | 4931.1ms | 4947.4ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2102.2ms | 2109.4ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2102.2ms | 2109.4ms |
| skipChannels | cli.command.config-ready | 2099.2ms | 2106.4ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 9106.0ms | 9162.9ms |
| preparedRuntimeCatalogStall | process.bootstrap | 6527.5ms | 6532.2ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 4060.6ms | 4060.9ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 4060.6ms | 4060.9ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 4049.4ms | 4057.8ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 9147.3ms | 9195.6ms |
| preparedRuntimeScaleOne | process.bootstrap | 6543.5ms | 6550.1ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 4060.6ms | 4088.2ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 4060.6ms | 4088.2ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 4049.7ms | 4077.4ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 9436.3ms | 9639.5ms |
| preparedRuntimeScaleMany | process.bootstrap | 6641.6ms | 6690.2ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 4179.2ms | 4205.3ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 4179.2ms | 4205.3ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 4176.7ms | 4203.0ms |
| oneInternalHook | cli.main.gateway-run-parse | 7660.0ms | 7725.1ms |
| oneInternalHook | process.bootstrap | 4950.4ms | 5002.3ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2100.2ms | 2106.1ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2100.2ms | 2106.1ms |
| oneInternalHook | cli.command.config-ready | 2097.9ms | 2103.1ms |
| allInternalHooks | cli.main.gateway-run-parse | 7703.8ms | 7708.3ms |
| allInternalHooks | process.bootstrap | 4935.7ms | 5001.2ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2101.9ms | 2108.3ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2101.9ms | 2108.3ms |
| allInternalHooks | cli.command.config-ready | 2099.2ms | 2105.5ms |
| fiftyPlugins | cli.main.gateway-run-parse | 9734.7ms | 9738.4ms |
| fiftyPlugins | process.bootstrap | 6572.4ms | 6641.0ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 4147.6ms | 4203.6ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4147.6ms | 4203.6ms |
| fiftyPlugins | cli.command.config-ready | 4145.2ms | 4200.8ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 8948.0ms | 8967.3ms |
| fiftyStartupLazyPlugins | process.bootstrap | 6600.7ms | 6657.1ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 4141.5ms | 4153.4ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4141.5ms | 4153.4ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 4130.7ms | 4151.0ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 23582.0ms | 0.339 | 1689.2MB | 2066.0MB | 376.7MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 24155.0ms | 0.331 | 1692.0MB | 2224.2MB | 532.2MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 24323.0ms | 0.493 | 1689.0MB | 2312.6MB | 623.6MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1180.8ms | 1213.4ms | 206.3MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 968.0ms | 1006.1ms | 206.8MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1136.1ms | 1158.4ms | 271.9MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 853.6ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 696.8ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.1ms | -49.3% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.1ms | 2.2ms | 1000 | 20 | 3.1ms | -28.6% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.7ms | 250 | 20 | 0.9ms | -22.5% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.5ms | 0.5ms | 696 | 20 | 0.7ms | -34.2% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -25.8% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -18.5% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -25.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -27.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.6ms | -28.6% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | -4.9% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.3ms | -21.1% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.0ms | 4.6ms | 256 | 20 | 4.4ms | +4.8% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

