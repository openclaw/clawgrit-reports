# QA source performance

Status: **pass**

Target: `7f5bba4ba4906492998f3e04a11414ba80768631` · harness: `7f5bba4ba4906492998f3e04a11414ba80768631` · repeat: 3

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

Generated: 2026-12-21T05:38:19.244Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 7276.0ms | 7452.2ms | 5696.0ms | 6664.7ms | n/a | 72.3ms | 1080.8MB | 1.376 |
| skipChannels | gateway, skip channels | 7512.7ms | 7520.6ms | 5786.3ms | 7040.2ms | n/a | 75.8ms | 1070.2MB | 1.463 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 8701.6ms | 8713.1ms | 7069.8ms | 8314.9ms | n/a | 73.2ms | 1114.0MB | 1.275 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 8806.0ms | 8896.6ms | 7156.3ms | 8399.5ms | 8884.2ms | 73.9ms | 1126.4MB | 1.363 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 8950.4ms | 9022.0ms | 7201.9ms | 8476.4ms | n/a | 72.7ms | 1111.2MB | 1.344 |
| oneInternalHook | gateway, one configured internal hook | 7518.3ms | 7527.2ms | 5814.4ms | 7015.3ms | n/a | 74.1ms | 1062.9MB | 1.331 |
| allInternalHooks | gateway, all internal hooks | 7511.3ms | 7535.4ms | 5732.6ms | 6980.1ms | n/a | 74.5ms | 1077.3MB | 1.335 |
| fiftyPlugins | gateway, 50 manifest plugins | 9027.7ms | 9039.2ms | 7171.2ms | 8652.2ms | n/a | 73.6ms | 1149.5MB | 1.335 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 8587.5ms | 8597.6ms | 7173.8ms | 8173.2ms | n/a | 71.2ms | 1086.3MB | 1.285 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1028.5MB | 1080.8MB | +52.3MB (+5.1%) | +48.9MB (+18.5%) | stable |
| gateway boot | skipChannels | 1064.5MB | 1070.2MB | +5.6MB (+0.5%) | -7.1MB (-2.5%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1106.8MB | 1114.0MB | +7.1MB (+0.6%) | -6.6MB (-2.1%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1101.2MB | 1126.4MB | +25.2MB (+2.3%) | +1.5MB (+0.5%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1119.0MB | 1111.2MB | -7.8MB (-0.7%) | -4.6MB (-1.4%) | stable |
| gateway boot | oneInternalHook | 1071.1MB | 1062.9MB | -8.2MB (-0.8%) | -7.1MB (-2.5%) | stable |
| gateway boot | allInternalHooks | 1072.3MB | 1077.3MB | +5.0MB (+0.5%) | +2.2MB (+0.8%) | stable |
| gateway boot | fiftyPlugins | 1138.0MB | 1149.5MB | +11.5MB (+1.0%) | +40.9MB (+15.1%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1111.2MB | 1086.3MB | -24.9MB (-2.2%) | -7.5MB (-2.3%) | stable |
| cli | gatewayHealthJsonWarmState | 206.3MiB | 205.9MiB | -0.4MiB (-0.2%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 206.0MiB | 205.5MiB | -0.5MiB (-0.3%) | n/a | stable |
| cli | configGetGatewayPort | 270.7MiB | 271.3MiB | +0.6MiB (+0.2%) | n/a | stable |
| mock hello | gateway RSS delta avg | 418.6MB | 456.8MB | +38.2MB (+9.1%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.0MB | 0.0MB | ok |
| all 184 bundled plugins | 575.6MB | 530.6MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 371.6MB | 326.6MB | ok |
| knowledge | 371.2MB | 326.2MB | ok |
| agentsapi | 365.7MB | 320.6MB | ok |
| policy | 359.4MB | 314.4MB | ok |
| beam | 351.7MB | 306.7MB | ok |
| muse | 349.2MB | 304.2MB | ok |
| team-reports | 348.2MB | 303.1MB | ok |
| active-memory | 344.8MB | 299.8MB | ok |
| crabbox | 341.2MB | 296.2MB | ok |
| admin-http-rpc | 336.2MB | 291.2MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 7241.4ms | 7356.8ms |
| default | process.bootstrap | 4290.4ms | 4326.9ms |
| default | cli.main.gateway-run-bootstrap | 1868.5ms | 1880.7ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1868.5ms | 1880.7ms |
| default | cli.command.config-ready | 1866.0ms | 1878.6ms |
| skipChannels | cli.main.gateway-run-parse | 6904.0ms | 7025.2ms |
| skipChannels | process.bootstrap | 4309.6ms | 4316.1ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1878.5ms | 1890.6ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1878.5ms | 1890.6ms |
| skipChannels | cli.command.config-ready | 1876.4ms | 1888.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 8097.9ms | 8181.6ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5685.2ms | 5695.0ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3576.8ms | 3599.9ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3576.8ms | 3599.9ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3573.7ms | 3597.6ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 8269.8ms | 8329.3ms |
| preparedRuntimeScaleOne | process.bootstrap | 5767.6ms | 5768.0ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3629.3ms | 3633.5ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3629.3ms | 3633.5ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3626.9ms | 3631.1ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 8346.5ms | 8378.1ms |
| preparedRuntimeScaleMany | process.bootstrap | 5794.0ms | 5842.1ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3721.2ms | 3724.5ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3721.2ms | 3724.5ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3719.0ms | 3721.9ms |
| oneInternalHook | cli.main.gateway-run-parse | 6994.4ms | 7012.8ms |
| oneInternalHook | process.bootstrap | 4360.7ms | 4363.0ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1894.1ms | 1906.0ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1894.1ms | 1906.0ms |
| oneInternalHook | cli.command.config-ready | 1892.0ms | 1903.8ms |
| allInternalHooks | cli.main.gateway-run-parse | 6994.0ms | 6999.6ms |
| allInternalHooks | process.bootstrap | 4284.4ms | 4335.0ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1864.9ms | 1890.5ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1864.9ms | 1890.5ms |
| allInternalHooks | cli.command.config-ready | 1862.6ms | 1887.9ms |
| fiftyPlugins | cli.main.gateway-run-parse | 8568.9ms | 8676.2ms |
| fiftyPlugins | process.bootstrap | 5790.8ms | 5796.4ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3694.4ms | 3702.7ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3694.4ms | 3702.7ms |
| fiftyPlugins | cli.command.config-ready | 3692.4ms | 3700.4ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7938.9ms | 7957.4ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5797.0ms | 5832.8ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3725.7ms | 3728.2ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3725.7ms | 3728.2ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3723.0ms | 3725.8ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 20808.0ms | 0.384 | 1648.3MB | 2132.7MB | 484.4MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 20413.0ms | 0.392 | 1663.6MB | 2091.6MB | 428.1MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 20399.0ms | 0.392 | 1658.1MB | 2116.2MB | 458.1MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1116.3ms | 1231.5ms | 205.9MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 790.9ms | 821.2ms | 205.5MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 963.1ms | 1042.0ms | 271.3MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 476.0ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 552.0ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +6.5% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.1ms | 2.2ms | 1000 | 20 | 2.6ms | -17.9% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.7ms | -16.1% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.5ms | 696 | 20 | 0.5ms | -11.8% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +9.8% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -11.7% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | +18.6% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +3.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.5ms | 675 | 20 | 0.4ms | +22.7% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | -12.2% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.4ms | -45.0% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.4ms | 4.2ms | 256 | 20 | 3.6ms | +18.7% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

