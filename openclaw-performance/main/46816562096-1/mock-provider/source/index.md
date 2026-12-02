# OpenClaw Source Performance

Generated: 2026-12-02T05:38:16.125Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6170.4ms | 6213.4ms | 4948.1ms | 5672.2ms | n/a | 513.4ms | 1057.6MB | 1.448 |
| skipChannels | gateway, skip channels | 6322.4ms | 6328.4ms | 4920.9ms | 5796.1ms | 6341.1ms | 518.5ms | 1032.3MB | 1.424 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 7256.7ms | 7267.4ms | 6020.6ms | 6911.3ms | n/a | 518.0ms | 1079.8MB | 1.242 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 7293.2ms | 7341.6ms | 6042.2ms | 6932.4ms | n/a | 508.2ms | 1090.3MB | 1.239 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 7619.3ms | 7622.5ms | 6110.4ms | 7070.9ms | n/a | 522.4ms | 1101.4MB | 1.338 |
| oneInternalHook | gateway, one configured internal hook | 6330.7ms | 6418.9ms | 4928.5ms | 5797.9ms | 6435.0ms | 508.6ms | 1065.5MB | 1.431 |
| allInternalHooks | gateway, all internal hooks | 6333.7ms | 6402.3ms | 4901.5ms | 5774.5ms | n/a | 507.4ms | 1056.5MB | 1.428 |
| fiftyPlugins | gateway, 50 manifest plugins | 7596.6ms | 7665.9ms | 6088.7ms | 7254.9ms | n/a | 512.5ms | 1085.1MB | 1.317 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7144.0ms | 7257.7ms | 6141.8ms | 6751.8ms | n/a | 515.7ms | 1066.5MB | 1.269 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1066.9MB | 1057.6MB | -9.4MB (-0.9%) | +40.2MB (+14.7%) | stable |
| gateway boot | skipChannels | 1061.7MB | 1032.3MB | -29.4MB (-2.8%) | -8.6MB (-3.1%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1074.4MB | 1079.8MB | +5.4MB (+0.5%) | +20.1MB (+7.8%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1067.3MB | 1090.3MB | +23.0MB (+2.2%) | +14.7MB (+5.7%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1075.1MB | 1101.4MB | +26.4MB (+2.5%) | +62.1MB (+26.3%) | stable |
| gateway boot | oneInternalHook | 1062.6MB | 1065.5MB | +2.9MB (+0.3%) | -17.6MB (-6.4%) | stable |
| gateway boot | allInternalHooks | 1069.7MB | 1056.5MB | -13.3MB (-1.2%) | -13.1MB (-4.8%) | stable |
| gateway boot | fiftyPlugins | 1050.3MB | 1085.1MB | +34.8MB (+3.3%) | +2.2MB (+0.8%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1042.6MB | 1066.5MB | +23.9MB (+2.3%) | +3.1MB (+1.1%) | stable |
| cli | gatewayHealthJsonWarmState | 69.1MiB | 69.0MiB | -0.1MiB (-0.1%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.0MiB | 69.0MiB | -0.0MiB (-0.1%) | n/a | stable |
| cli | configGetGatewayPort | 68.9MiB | 69.3MiB | +0.4MiB (+0.6%) | n/a | stable |
| mock hello | gateway RSS delta avg | 255.9MB | 364.9MB | +109.0MB (+42.6%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 47.1MB | 0.0MB | ok |
| all 184 bundled plugins | 544.0MB | 496.9MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 339.2MB | 292.1MB | ok |
| agentsapi | 337.7MB | 290.6MB | ok |
| knowledge | 337.6MB | 290.4MB | ok |
| active-memory | 324.4MB | 277.3MB | ok |
| workboard | 322.2MB | 275.1MB | ok |
| policy | 319.6MB | 272.5MB | ok |
| opencode | 318.9MB | 271.8MB | ok |
| clickclack | 314.9MB | 267.8MB | ok |
| copilot | 313.4MB | 266.3MB | ok |
| muse | 312.1MB | 265.0MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 6310.9ms | 6383.6ms |
| default | process.bootstrap | 3573.3ms | 3582.2ms |
| default | cli.main.gateway-run-bootstrap | 1916.6ms | 1918.0ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1916.6ms | 1918.0ms |
| default | cli.command.config-ready | 1914.0ms | 1916.2ms |
| skipChannels | cli.main.gateway-run-parse | 6094.0ms | 6099.8ms |
| skipChannels | process.bootstrap | 3551.8ms | 3563.3ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1897.7ms | 1907.2ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1897.7ms | 1907.2ms |
| skipChannels | cli.command.config-ready | 1896.0ms | 1905.1ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 6751.9ms | 6862.6ms |
| preparedRuntimeCatalogStall | process.bootstrap | 4781.4ms | 4783.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3353.9ms | 3360.3ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3353.9ms | 3360.3ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3352.1ms | 3358.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 6858.2ms | 6930.9ms |
| preparedRuntimeScaleOne | process.bootstrap | 4763.2ms | 4813.3ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3337.7ms | 3390.3ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3337.7ms | 3390.3ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3335.0ms | 3388.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7091.4ms | 7150.7ms |
| preparedRuntimeScaleMany | process.bootstrap | 4858.5ms | 4872.4ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3414.7ms | 3443.8ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3414.7ms | 3443.8ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3411.9ms | 3441.8ms |
| oneInternalHook | cli.main.gateway-run-parse | 6170.7ms | 6229.0ms |
| oneInternalHook | process.bootstrap | 3536.5ms | 3569.3ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1871.4ms | 1917.0ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1871.4ms | 1917.0ms |
| oneInternalHook | cli.command.config-ready | 1868.7ms | 1915.1ms |
| allInternalHooks | cli.main.gateway-run-parse | 5811.5ms | 5864.4ms |
| allInternalHooks | process.bootstrap | 3517.4ms | 3594.2ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1872.0ms | 1906.1ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1872.0ms | 1906.1ms |
| allInternalHooks | cli.command.config-ready | 1869.5ms | 1904.1ms |
| fiftyPlugins | cli.main.gateway-run-parse | 7212.9ms | 7368.5ms |
| fiftyPlugins | process.bootstrap | 4858.7ms | 4863.2ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3428.9ms | 3453.5ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3428.9ms | 3453.5ms |
| fiftyPlugins | cli.command.config-ready | 3426.2ms | 3451.7ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7009.8ms | 7043.3ms |
| fiftyStartupLazyPlugins | process.bootstrap | 4859.4ms | 4924.0ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3440.2ms | 3501.3ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3440.2ms | 3501.3ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3437.6ms | 3499.7ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 21350.0ms | 0.281 | 1840.8MB | 2218.0MB | 377.2MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 21317.0ms | 0.328 | 1882.2MB | 2205.5MB | 323.3MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 21365.0ms | 0.281 | 1857.4MB | 2251.7MB | 394.2MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 966.2ms | 1132.6ms | 69.0MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 773.6ms | 778.1ms | 69.0MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 865.4ms | 866.5ms | 69.3MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 430.3ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 577.9ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -26.5% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.0ms | 2.2ms | 1000 | 20 | 2.2ms | +1.3% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.5ms | 0.6ms | 250 | 20 | 0.6ms | -3.8% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.4ms | 696 | 20 | 0.5ms | -8.3% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +2.9% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -5.7% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | 0.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | +3.5% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.5ms | 675 | 20 | 0.4ms | +17.3% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | -16.2% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | -12.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.3ms | 3.9ms | 256 | 20 | 4.4ms | -12.1% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

