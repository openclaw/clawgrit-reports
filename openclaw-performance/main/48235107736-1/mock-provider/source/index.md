# OpenClaw Source Performance

Generated: 2026-12-09T05:43:06.332Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 9818.3ms | 9868.7ms | 7821.3ms | 9128.5ms | n/a | 860.7ms | 1098.7MB | 1.327 |
| skipChannels | gateway, skip channels | 9782.6ms | 9942.8ms | 7686.3ms | 9199.8ms | n/a | 848.0ms | 1086.4MB | 1.408 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 11543.2ms | 11565.5ms | 9517.5ms | 11021.9ms | n/a | 844.6ms | 1137.2MB | 1.299 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 11602.9ms | 11756.2ms | 9630.2ms | 11094.5ms | n/a | 849.9ms | 1136.0MB | 1.294 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 12282.3ms | 12355.9ms | 10054.4ms | 11609.7ms | n/a | 878.1ms | 1131.4MB | 1.303 |
| oneInternalHook | gateway, one configured internal hook | 10237.3ms | 10375.5ms | 7964.1ms | 9490.3ms | n/a | 878.6ms | 1107.4MB | 1.372 |
| allInternalHooks | gateway, all internal hooks | 10245.8ms | 10416.1ms | 7941.0ms | 9445.7ms | n/a | 865.2ms | 1097.7MB | 1.373 |
| fiftyPlugins | gateway, 50 manifest plugins | 12053.8ms | 12209.2ms | 9653.5ms | 11567.5ms | n/a | 854.4ms | 1155.2MB | 1.261 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 11333.5ms | 11361.5ms | 9740.1ms | 10802.7ms | n/a | 846.7ms | 1095.1MB | 1.236 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1090.4MB | 1098.7MB | +8.3MB (+0.8%) | -2.0MB (-0.7%) | stable |
| gateway boot | skipChannels | 1081.1MB | 1086.4MB | +5.4MB (+0.5%) | +16.5MB (+6.2%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1131.5MB | 1137.2MB | +5.8MB (+0.5%) | -0.9MB (-0.3%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1134.2MB | 1136.0MB | +1.8MB (+0.2%) | +1.3MB (+0.4%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1127.9MB | 1131.4MB | +3.4MB (+0.3%) | +1.8MB (+0.6%) | stable |
| gateway boot | oneInternalHook | 1108.9MB | 1107.4MB | -1.5MB (-0.1%) | +4.7MB (+1.8%) | stable |
| gateway boot | allInternalHooks | 1094.0MB | 1097.7MB | +3.6MB (+0.3%) | -0.7MB (-0.3%) | stable |
| gateway boot | fiftyPlugins | 1144.5MB | 1155.2MB | +10.7MB (+0.9%) | +4.0MB (+1.4%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1100.2MB | 1095.1MB | -5.1MB (-0.5%) | +15.9MB (+5.6%) | stable |
| cli | gatewayHealthJsonWarmState | 69.4MiB | 69.4MiB | -0.1MiB (-0.1%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 68.9MiB | 69.3MiB | +0.4MiB (+0.6%) | n/a | stable |
| cli | configGetGatewayPort | 69.3MiB | 69.1MiB | -0.3MiB (-0.4%) | n/a | stable |
| mock hello | gateway RSS delta avg | 537.7MB | 921.6MB | +383.9MB (+71.4%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 47.0MB | 0.0MB | ok |
| all 184 bundled plugins | 557.4MB | 510.4MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 378.1MB | 331.1MB | ok |
| agentsapi | 360.7MB | 313.6MB | ok |
| workboard | 357.4MB | 310.3MB | ok |
| knowledge | 353.3MB | 306.2MB | ok |
| active-memory | 348.2MB | 301.2MB | ok |
| clickclack | 334.4MB | 287.4MB | ok |
| policy | 333.2MB | 286.2MB | ok |
| muse | 329.6MB | 282.5MB | ok |
| team-reports | 328.2MB | 281.2MB | ok |
| opencode | 326.2MB | 279.1MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 9899.6ms | 10257.3ms |
| default | process.bootstrap | 5785.1ms | 5856.4ms |
| default | cli.main.gateway-run-bootstrap | 3060.4ms | 3106.3ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 3060.4ms | 3106.3ms |
| default | cli.command.config-ready | 3057.1ms | 3103.8ms |
| skipChannels | cli.main.gateway-run-parse | 9103.9ms | 9237.9ms |
| skipChannels | process.bootstrap | 5707.5ms | 5863.0ms |
| skipChannels | cli.main.gateway-run-bootstrap | 3032.7ms | 3115.1ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 3032.7ms | 3115.1ms |
| skipChannels | cli.command.config-ready | 3030.2ms | 3112.4ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 10891.6ms | 10938.7ms |
| preparedRuntimeCatalogStall | process.bootstrap | 7611.8ms | 7650.9ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 5288.3ms | 5297.3ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 5288.3ms | 5297.3ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 5286.0ms | 5294.7ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 10957.5ms | 11011.9ms |
| preparedRuntimeScaleOne | process.bootstrap | 7712.2ms | 7791.1ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 5366.8ms | 5411.8ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 5366.8ms | 5411.8ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 5364.1ms | 5409.1ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 11402.4ms | 11690.5ms |
| preparedRuntimeScaleMany | process.bootstrap | 8037.2ms | 8077.6ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 5640.5ms | 5671.3ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 5640.5ms | 5671.3ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 5637.7ms | 5668.1ms |
| oneInternalHook | cli.main.gateway-run-parse | 9549.6ms | 9693.5ms |
| oneInternalHook | process.bootstrap | 5868.0ms | 5874.5ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 3114.8ms | 3127.0ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 3114.8ms | 3127.0ms |
| oneInternalHook | cli.command.config-ready | 3111.3ms | 3124.2ms |
| allInternalHooks | cli.main.gateway-run-parse | 9592.3ms | 9740.0ms |
| allInternalHooks | process.bootstrap | 5815.9ms | 5877.0ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 3078.8ms | 3168.1ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 3078.8ms | 3168.1ms |
| allInternalHooks | cli.command.config-ready | 3075.9ms | 3165.5ms |
| fiftyPlugins | cli.main.gateway-run-parse | 11610.6ms | 11768.2ms |
| fiftyPlugins | process.bootstrap | 7730.4ms | 7935.4ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 5430.4ms | 5566.5ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5430.4ms | 5566.5ms |
| fiftyPlugins | cli.command.config-ready | 5428.0ms | 5563.9ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 10545.0ms | 10632.2ms |
| fiftyStartupLazyPlugins | process.bootstrap | 7776.1ms | 7805.4ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 5464.9ms | 5511.1ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5464.9ms | 5511.1ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 5462.3ms | 5508.0ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 30918.0ms | 0.517 | 1747.1MB | 2603.8MB | 856.6MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 30465.0ms | 0.525 | 1672.3MB | 2662.9MB | 990.6MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 30425.0ms | 0.559 | 1699.5MB | 2617.1MB | 917.6MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1575.6ms | 1779.8ms | 69.4MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1270.4ms | 1281.4ms | 69.3MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1436.0ms | 1452.0ms | 69.1MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 615.5ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 635.4ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -8.9% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.7ms | 2.8ms | 1000 | 20 | 3.2ms | -12.6% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.8ms | 0.8ms | 250 | 20 | 0.9ms | -13.3% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.6ms | 0.6ms | 696 | 20 | 0.8ms | -21.5% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.3ms | 100 | 20 | 0.4ms | -29.2% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.3ms | -15.1% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -16.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -17.6% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.7ms | 675 | 20 | 0.8ms | -11.2% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.1ms | 64 | 20 | 0.1ms | +13.3% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.3ms | -2.8% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 4.0ms | 5.5ms | 256 | 20 | 8.4ms | -35.0% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

