# QA source performance

Status: **pass**

Target: `705e1137e158f61c4f6d71420572fed61faff0ec` · harness: `705e1137e158f61c4f6d71420572fed61faff0ec` · repeat: 3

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

Generated: 2026-12-24T05:35:50.910Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6858.0ms | 6925.8ms | 5493.9ms | 6265.3ms | n/a | 72.5ms | 1078.9MB | 1.317 |
| skipChannels | gateway, skip channels | 6810.8ms | 6862.1ms | 5334.5ms | 6313.3ms | 6841.1ms | 71.4ms | 1060.4MB | 1.324 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 7852.9ms | 8126.7ms | 6412.0ms | 7504.7ms | n/a | 69.1ms | 1107.0MB | 1.275 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 7873.8ms | 8013.8ms | 6466.0ms | 7525.1ms | n/a | 69.7ms | 1111.2MB | 1.279 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 8144.6ms | 8196.1ms | 6538.9ms | 7626.5ms | 8158.7ms | 68.3ms | 1107.4MB | 1.351 |
| oneInternalHook | gateway, one configured internal hook | 6723.9ms | 6778.3ms | 5305.7ms | 6255.8ms | n/a | 71.9ms | 1062.6MB | 1.349 |
| allInternalHooks | gateway, all internal hooks | 6812.2ms | 6828.1ms | 5226.7ms | 6175.0ms | 6828.4ms | 70.2ms | 1066.1MB | 1.326 |
| fiftyPlugins | gateway, 50 manifest plugins | 8212.7ms | 8341.9ms | 6567.3ms | 7858.1ms | n/a | 70.9ms | 1166.0MB | 1.349 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7662.4ms | 7792.8ms | 6503.3ms | 7247.5ms | n/a | 67.5ms | 1088.9MB | 1.308 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1060.4MB | 1078.9MB | +18.5MB (+1.7%) | -26.4MB (-8.3%) | stable |
| gateway boot | skipChannels | 1062.4MB | 1060.4MB | -2.0MB (-0.2%) | +25.8MB (+9.8%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1103.5MB | 1107.0MB | +3.6MB (+0.3%) | +16.3MB (+5.3%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1097.5MB | 1111.2MB | +13.7MB (+1.2%) | +3.6MB (+1.2%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1129.8MB | 1107.4MB | -22.4MB (-2.0%) | -29.1MB (-9.2%) | stable |
| gateway boot | oneInternalHook | 1048.8MB | 1062.6MB | +13.8MB (+1.3%) | +29.7MB (+11.2%) | stable |
| gateway boot | allInternalHooks | 1051.5MB | 1066.1MB | +14.6MB (+1.4%) | +39.3MB (+14.5%) | stable |
| gateway boot | fiftyPlugins | 1145.2MB | 1166.0MB | +20.8MB (+1.8%) | +2.0MB (+0.6%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1077.1MB | 1088.9MB | +11.8MB (+1.1%) | +44.2MB (+15.4%) | stable |
| cli | gatewayHealthJsonWarmState | 206.3MiB | 206.5MiB | +0.2MiB (+0.1%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 206.8MiB | 205.9MiB | -0.9MiB (-0.4%) | n/a | stable |
| cli | configGetGatewayPort | 271.9MiB | 271.9MiB | -0.1MiB (-0.0%) | n/a | stable |
| mock hello | gateway RSS delta avg | 510.8MB | 466.5MB | -44.3MB (-8.7%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 44.9MB | 0.0MB | ok |
| all 185 bundled plugins | 560.9MB | 516.0MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| knowledge | 371.7MB | 326.8MB | ok |
| voice-call | 370.5MB | 325.6MB | ok |
| agentsapi | 367.7MB | 322.7MB | ok |
| admin-http-rpc | 353.4MB | 308.5MB | ok |
| muse | 350.7MB | 305.8MB | ok |
| team-reports | 348.2MB | 303.3MB | ok |
| active-memory | 347.1MB | 302.2MB | ok |
| workboard | 345.9MB | 301.0MB | ok |
| beam | 344.8MB | 299.9MB | ok |
| policy | 341.5MB | 296.6MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 6835.1ms | 6864.4ms |
| default | process.bootstrap | 4069.2ms | 4087.2ms |
| default | cli.main.gateway-run-bootstrap | 1737.4ms | 1749.0ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1737.4ms | 1749.0ms |
| default | cli.command.config-ready | 1735.1ms | 1746.6ms |
| skipChannels | cli.main.gateway-run-parse | 6298.5ms | 6754.9ms |
| skipChannels | process.bootstrap | 3950.3ms | 4095.0ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1669.3ms | 1833.8ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1669.3ms | 1833.8ms |
| skipChannels | cli.command.config-ready | 1666.9ms | 1831.9ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 7417.5ms | 7618.8ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5127.3ms | 5379.1ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3258.0ms | 3406.3ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3258.0ms | 3406.3ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3247.4ms | 3394.1ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7396.0ms | 7406.9ms |
| preparedRuntimeScaleOne | process.bootstrap | 5196.4ms | 5251.3ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3257.1ms | 3281.3ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3257.1ms | 3281.3ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3244.3ms | 3270.1ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7647.7ms | 7728.6ms |
| preparedRuntimeScaleMany | process.bootstrap | 5232.4ms | 5341.6ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3330.0ms | 3419.9ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3330.0ms | 3419.9ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3327.8ms | 3417.5ms |
| oneInternalHook | cli.main.gateway-run-parse | 6256.4ms | 6315.1ms |
| oneInternalHook | process.bootstrap | 3929.2ms | 3930.2ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1673.9ms | 1692.1ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1673.9ms | 1692.1ms |
| oneInternalHook | cli.command.config-ready | 1661.9ms | 1680.5ms |
| allInternalHooks | cli.main.gateway-run-parse | 6241.7ms | 6356.4ms |
| allInternalHooks | process.bootstrap | 3880.0ms | 3925.8ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1655.9ms | 1676.2ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1655.9ms | 1676.2ms |
| allInternalHooks | cli.command.config-ready | 1653.9ms | 1674.2ms |
| fiftyPlugins | cli.main.gateway-run-parse | 7885.7ms | 7951.0ms |
| fiftyPlugins | process.bootstrap | 5247.9ms | 5338.4ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3297.1ms | 3331.5ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3297.1ms | 3331.5ms |
| fiftyPlugins | cli.command.config-ready | 3294.7ms | 3329.5ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7175.3ms | 7277.2ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5242.1ms | 5248.0ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3312.9ms | 3315.3ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3312.9ms | 3315.3ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3310.5ms | 3313.4ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 20113.0ms | 0.348 | 1693.2MB | 2154.7MB | 461.5MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 19710.0ms | 0.355 | 1676.1MB | 2173.3MB | 497.2MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 19657.0ms | 0.356 | 1719.6MB | 2160.5MB | 440.9MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1001.9ms | 1002.7ms | 206.5MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 774.4ms | 800.2ms | 205.9MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 867.9ms | 898.4ms | 271.9MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 421.8ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 853.6ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -28.6% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 1.8ms | 1.9ms | 1000 | 20 | 2.2ms | -15.1% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.5ms | 0.5ms | 250 | 20 | 0.7ms | -18.2% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.4ms | 696 | 20 | 0.5ms | -11.0% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.1ms | 0.1ms | 100 | 20 | 0.2ms | -11.8% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -20.3% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.1ms | 100 | 20 | 0.2ms | -18.3% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.1ms | 0.1ms | 100 | 20 | 0.2ms | -18.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.3ms | 0.4ms | 675 | 20 | 0.4ms | -17.7% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | -30.8% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | -24.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 2.3ms | 3.1ms | 256 | 20 | 4.6ms | -33.7% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

