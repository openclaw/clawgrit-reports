# QA source performance

Status: **pass**

Target: `2578d6dcb41598566186339ebacddea13245c78e` · harness: `2578d6dcb41598566186339ebacddea13245c78e` · repeat: 3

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

Generated: 2026-12-25T05:36:44.558Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 7382.7ms | 7500.0ms | 5868.7ms | 6702.1ms | n/a | 74.9ms | 1080.8MB | 1.357 |
| skipChannels | gateway, skip channels | 7327.1ms | 7369.2ms | 5791.4ms | 6850.6ms | n/a | 74.4ms | 1064.4MB | 1.370 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 8580.2ms | 8658.8ms | 7063.5ms | 8174.7ms | n/a | 73.6ms | 1127.6MB | 1.284 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 8543.5ms | 8603.5ms | 7053.7ms | 8138.4ms | n/a | 72.1ms | 1109.6MB | 1.288 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 8829.1ms | 8908.0ms | 7166.9ms | 8353.0ms | n/a | 73.3ms | 1119.4MB | 1.359 |
| oneInternalHook | gateway, one configured internal hook | 7191.9ms | 7421.5ms | 5720.4ms | 6702.2ms | 7411.1ms | 74.8ms | 1077.6MB | 1.392 |
| allInternalHooks | gateway, all internal hooks | 7400.1ms | 7424.9ms | 5763.6ms | 6813.5ms | n/a | 75.3ms | 1070.9MB | 1.360 |
| fiftyPlugins | gateway, 50 manifest plugins | 8886.2ms | 8916.9ms | 7118.7ms | 8500.2ms | n/a | 72.7ms | 1147.2MB | 1.352 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 8485.4ms | 8574.5ms | 7184.3ms | 8007.7ms | 8585.0ms | 75.3ms | 1102.5MB | 1.308 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1078.9MB | 1080.8MB | +1.8MB (+0.2%) | +31.6MB (+10.9%) | stable |
| gateway boot | skipChannels | 1060.4MB | 1064.4MB | +4.0MB (+0.4%) | +1.0MB (+0.3%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1107.0MB | 1127.6MB | +20.6MB (+1.9%) | -16.3MB (-5.0%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1111.2MB | 1109.6MB | -1.5MB (-0.1%) | -0.9MB (-0.3%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1107.4MB | 1119.4MB | +11.9MB (+1.1%) | +46.5MB (+16.2%) | stable |
| gateway boot | oneInternalHook | 1062.6MB | 1077.6MB | +15.0MB (+1.4%) | +15.9MB (+5.4%) | stable |
| gateway boot | allInternalHooks | 1066.1MB | 1070.9MB | +4.8MB (+0.5%) | -17.9MB (-5.8%) | stable |
| gateway boot | fiftyPlugins | 1166.0MB | 1147.2MB | -18.8MB (-1.6%) | -19.5MB (-5.9%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1088.9MB | 1102.5MB | +13.7MB (+1.3%) | -39.0MB (-11.8%) | stable |
| cli | gatewayHealthJsonWarmState | 206.5MiB | 205.5MiB | -1.0MiB (-0.5%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 205.9MiB | 211.2MiB | +5.3MiB (+2.6%) | n/a | stable |
| cli | configGetGatewayPort | 271.9MiB | 271.3MiB | -0.6MiB (-0.2%) | n/a | stable |
| mock hello | gateway RSS delta avg | 466.5MB | 486.2MB | +19.6MB (+4.2%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.0MB | 0.0MB | ok |
| all 185 bundled plugins | 573.9MB | 528.9MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| knowledge | 374.5MB | 329.4MB | ok |
| voice-call | 374.1MB | 329.1MB | ok |
| agentsapi | 367.4MB | 322.4MB | ok |
| policy | 354.9MB | 309.8MB | ok |
| admin-http-rpc | 352.5MB | 307.4MB | ok |
| workboard | 346.2MB | 301.1MB | ok |
| team-reports | 345.7MB | 300.7MB | ok |
| active-memory | 345.5MB | 300.4MB | ok |
| beam | 344.6MB | 299.6MB | ok |
| muse | 341.5MB | 296.4MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 7483.0ms | 7585.2ms |
| default | process.bootstrap | 4359.6ms | 4416.2ms |
| default | cli.main.gateway-run-bootstrap | 1873.5ms | 1887.4ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1873.5ms | 1887.4ms |
| default | cli.command.config-ready | 1871.0ms | 1884.7ms |
| skipChannels | cli.main.gateway-run-parse | 6755.4ms | 6793.3ms |
| skipChannels | process.bootstrap | 4307.8ms | 4346.2ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1853.3ms | 1862.1ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1853.3ms | 1862.1ms |
| skipChannels | cli.command.config-ready | 1850.7ms | 1859.8ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 8042.1ms | 8081.8ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5650.7ms | 5657.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3536.5ms | 3546.5ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3536.5ms | 3546.5ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3533.7ms | 3536.8ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7927.3ms | 7996.6ms |
| preparedRuntimeScaleOne | process.bootstrap | 5659.6ms | 5687.1ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3556.4ms | 3588.8ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3556.4ms | 3588.8ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3546.5ms | 3578.7ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 8279.6ms | 8308.6ms |
| preparedRuntimeScaleMany | process.bootstrap | 5760.9ms | 5804.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3661.1ms | 3662.6ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3661.1ms | 3662.6ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3658.8ms | 3660.3ms |
| oneInternalHook | cli.main.gateway-run-parse | 6682.1ms | 6870.5ms |
| oneInternalHook | process.bootstrap | 4256.4ms | 4317.8ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1838.9ms | 1854.4ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1838.9ms | 1854.4ms |
| oneInternalHook | cli.command.config-ready | 1836.3ms | 1844.5ms |
| allInternalHooks | cli.main.gateway-run-parse | 6882.4ms | 6923.6ms |
| allInternalHooks | process.bootstrap | 4294.2ms | 4318.2ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1846.8ms | 1855.6ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1846.8ms | 1855.6ms |
| allInternalHooks | cli.command.config-ready | 1844.2ms | 1853.4ms |
| fiftyPlugins | cli.main.gateway-run-parse | 8447.8ms | 8582.6ms |
| fiftyPlugins | process.bootstrap | 5708.8ms | 5713.9ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3616.5ms | 3620.1ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3616.5ms | 3620.1ms |
| fiftyPlugins | cli.command.config-ready | 3614.4ms | 3617.9ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7865.6ms | 7944.8ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5758.5ms | 5775.0ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3659.6ms | 3659.7ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3659.6ms | 3659.7ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3657.3ms | 3657.6ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 20637.0ms | 0.388 | 1662.6MB | 2135.7MB | 473.1MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 20510.0ms | 0.390 | 1677.4MB | 2156.6MB | 479.1MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 20224.0ms | 0.396 | 1670.8MB | 2177.1MB | 506.3MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1030.3ms | 1191.4ms | 205.5MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 815.7ms | 878.5ms | 211.2MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 952.4ms | 966.3ms | 271.3MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 43 | 49 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 475.9ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 421.8ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +16.0% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.1ms | 2.2ms | 1000 | 20 | 1.9ms | +17.1% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.5ms | +10.2% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.5ms | 696 | 20 | 0.4ms | +8.1% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.1ms | +14.7% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +38.8% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.1ms | +21.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.1ms | +35.3% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.6ms | 675 | 20 | 0.4ms | +55.2% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | +29.6% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | +14.3% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.5ms | 4.5ms | 256 | 20 | 3.1ms | +47.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

