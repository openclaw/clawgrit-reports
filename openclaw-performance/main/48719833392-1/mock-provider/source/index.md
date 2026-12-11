# OpenClaw Source Performance

Generated: 2026-12-11T05:36:13.810Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6845.2ms | 6863.8ms | 5294.5ms | 6192.8ms | n/a | 562.7ms | 1105.1MB | 1.463 |
| skipChannels | gateway, skip channels | 6840.1ms | 6917.2ms | 5247.1ms | 6340.5ms | n/a | 563.9ms | 1098.7MB | 1.465 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 7972.2ms | 8009.2ms | 6464.7ms | 7507.6ms | n/a | 561.2ms | 1137.4MB | 1.380 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 7926.9ms | 7971.0ms | 6408.1ms | 7476.6ms | n/a | 563.0ms | 1134.6MB | 1.390 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 8295.0ms | 8321.8ms | 6548.0ms | 7652.5ms | 8320.3ms | 555.4ms | 1153.4MB | 1.327 |
| oneInternalHook | gateway, one configured internal hook | 6957.5ms | 6959.3ms | 5240.0ms | 6319.6ms | n/a | 559.4ms | 1111.7MB | 1.441 |
| allInternalHooks | gateway, all internal hooks | 6933.4ms | 6936.7ms | 5210.1ms | 6267.0ms | n/a | 557.5ms | 1103.6MB | 1.442 |
| fiftyPlugins | gateway, 50 manifest plugins | 8328.0ms | 8352.1ms | 6537.3ms | 7855.5ms | n/a | 555.0ms | 1155.1MB | 1.322 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7872.0ms | 7900.9ms | 6574.7ms | 7374.4ms | n/a | 566.5ms | 1113.5MB | 1.392 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1109.0MB | 1105.1MB | -3.9MB (-0.4%) | -5.2MB (-1.9%) | stable |
| gateway boot | skipChannels | 1096.9MB | 1098.7MB | +1.9MB (+0.2%) | -4.2MB (-1.5%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1150.9MB | 1137.4MB | -13.4MB (-1.2%) | +1.2MB (+0.4%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1143.5MB | 1134.6MB | -8.9MB (-0.8%) | +0.5MB (+0.2%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1148.6MB | 1153.4MB | +4.8MB (+0.4%) | +0.5MB (+0.2%) | stable |
| gateway boot | oneInternalHook | 1105.8MB | 1111.7MB | +5.9MB (+0.5%) | +17.0MB (+6.4%) | stable |
| gateway boot | allInternalHooks | 1110.4MB | 1103.6MB | -6.8MB (-0.6%) | +0.4MB (+0.1%) | stable |
| gateway boot | fiftyPlugins | 1159.2MB | 1155.1MB | -4.1MB (-0.4%) | +0.5MB (+0.2%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1109.1MB | 1113.5MB | +4.3MB (+0.4%) | -13.2MB (-4.4%) | stable |
| cli | gatewayHealthJsonWarmState | 69.1MiB | 69.3MiB | +0.3MiB (+0.4%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.3MiB | 69.3MiB | +0.0MiB (+0.1%) | n/a | stable |
| cli | configGetGatewayPort | 69.4MiB | 69.6MiB | +0.2MiB (+0.3%) | n/a | stable |
| mock hello | gateway RSS delta avg | 479.8MB | 472.8MB | -7.0MB (-1.5%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 46.9MB | 0.0MB | ok |
| all 184 bundled plugins | 558.4MB | 511.5MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 381.1MB | 334.1MB | ok |
| knowledge | 365.8MB | 318.9MB | ok |
| agentsapi | 359.9MB | 313.0MB | ok |
| active-memory | 348.5MB | 301.6MB | ok |
| workboard | 347.4MB | 300.5MB | ok |
| policy | 337.3MB | 290.4MB | ok |
| opencode | 335.5MB | 288.6MB | ok |
| copilot | 335.1MB | 288.2MB | ok |
| muse | 334.8MB | 287.9MB | ok |
| clickclack | 330.7MB | 283.8MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 7011.2ms | 7034.4ms |
| default | process.bootstrap | 3865.4ms | 3902.7ms |
| default | cli.main.gateway-run-bootstrap | 2027.8ms | 2048.3ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2027.8ms | 2048.3ms |
| default | cli.command.config-ready | 2025.8ms | 2045.9ms |
| skipChannels | cli.main.gateway-run-parse | 6386.2ms | 6459.8ms |
| skipChannels | process.bootstrap | 3852.4ms | 3853.8ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2023.7ms | 2050.7ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2023.7ms | 2050.7ms |
| skipChannels | cli.command.config-ready | 2021.6ms | 2048.8ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 7436.4ms | 7568.2ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5096.6ms | 5137.8ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3549.8ms | 3576.0ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3549.8ms | 3576.0ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3547.7ms | 3573.9ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7384.7ms | 7526.7ms |
| preparedRuntimeScaleOne | process.bootstrap | 5050.9ms | 5093.0ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3518.3ms | 3542.1ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3518.3ms | 3542.1ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3515.9ms | 3539.6ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7834.5ms | 7860.4ms |
| preparedRuntimeScaleMany | process.bootstrap | 5181.8ms | 5199.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3641.3ms | 3652.0ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3641.3ms | 3652.0ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3639.1ms | 3650.2ms |
| oneInternalHook | cli.main.gateway-run-parse | 6390.7ms | 6529.1ms |
| oneInternalHook | process.bootstrap | 3836.3ms | 3843.8ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2013.1ms | 2019.3ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2013.1ms | 2019.3ms |
| oneInternalHook | cli.command.config-ready | 2011.1ms | 2017.4ms |
| allInternalHooks | cli.main.gateway-run-parse | 6380.1ms | 6480.7ms |
| allInternalHooks | process.bootstrap | 3797.2ms | 3807.4ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1989.4ms | 2006.1ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1989.4ms | 2006.1ms |
| allInternalHooks | cli.command.config-ready | 1987.1ms | 2004.2ms |
| fiftyPlugins | cli.main.gateway-run-parse | 8068.5ms | 8070.5ms |
| fiftyPlugins | process.bootstrap | 5173.9ms | 5174.4ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3638.5ms | 3641.2ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3638.5ms | 3641.2ms |
| fiftyPlugins | cli.command.config-ready | 3636.4ms | 3639.2ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7409.7ms | 7428.7ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5219.9ms | 5221.6ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3655.2ms | 3683.6ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3655.2ms | 3683.6ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3653.2ms | 3681.3ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 23045.0ms | 0.391 | 1713.1MB | 2190.1MB | 477.0MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 22412.0ms | 0.402 | 1698.1MB | 2183.5MB | 485.4MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 22450.0ms | 0.401 | 1734.5MB | 2190.4MB | 455.9MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1100.2ms | 1144.6ms | 69.3MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 859.5ms | 860.7ms | 69.3MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 928.9ms | 930.7ms | 69.6MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 490.2ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 468.9ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.1ms | 13 | 20 | 0.0ms | +89.7% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.1ms | 2.2ms | 1000 | 20 | 2.2ms | -1.4% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.6ms | +2.1% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.5ms | 696 | 20 | 0.5ms | -3.4% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -2.3% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -1.4% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +4.7% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +0.6% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.5ms | 675 | 20 | 0.4ms | +29.8% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | +6.1% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | -4.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.4ms | 4.3ms | 256 | 20 | 4.4ms | -0.7% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

