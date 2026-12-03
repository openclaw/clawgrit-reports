# OpenClaw Source Performance

Generated: 2026-12-03T05:41:21.539Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 7913.6ms | 8288.6ms | 6387.9ms | 7269.1ms | n/a | 657.0ms | 1067.0MB | 1.277 |
| skipChannels | gateway, skip channels | 7971.0ms | 8123.9ms | 6414.2ms | 7457.2ms | n/a | 648.4ms | 1051.7MB | 1.281 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 9493.5ms | 9615.7ms | 7851.2ms | 8909.3ms | 9403.0ms | 645.4ms | 1097.2MB | 1.289 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 9242.1ms | 9520.5ms | 7728.2ms | 8777.6ms | 9509.8ms | 640.5ms | 1122.1MB | 1.299 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 9477.5ms | 9625.8ms | 7830.5ms | 8948.8ms | 9612.4ms | 629.1ms | 1110.6MB | 1.287 |
| oneInternalHook | gateway, one configured internal hook | 8021.2ms | 8073.3ms | 6331.4ms | 7388.7ms | n/a | 638.5ms | 1064.8MB | 1.378 |
| allInternalHooks | gateway, all internal hooks | 8340.7ms | 8553.8ms | 6419.8ms | 7515.1ms | 8438.4ms | 648.5ms | 1064.3MB | 1.346 |
| fiftyPlugins | gateway, 50 manifest plugins | 9610.9ms | 10067.6ms | 7812.0ms | 9199.9ms | 10081.3ms | 633.0ms | 1105.9MB | 1.259 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 9096.2ms | 9173.4ms | 7860.4ms | 8605.1ms | n/a | 636.5ms | 1045.6MB | 1.215 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1057.6MB | 1067.0MB | +9.4MB (+0.9%) | -31.5MB (-10.1%) | stable |
| gateway boot | skipChannels | 1032.3MB | 1051.7MB | +19.5MB (+1.9%) | +17.1MB (+6.5%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1079.8MB | 1097.2MB | +17.4MB (+1.6%) | +6.0MB (+2.2%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1090.3MB | 1122.1MB | +31.8MB (+2.9%) | +11.3MB (+4.2%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1101.4MB | 1110.6MB | +9.1MB (+0.8%) | +7.3MB (+2.4%) | stable |
| gateway boot | oneInternalHook | 1065.5MB | 1064.8MB | -0.7MB (-0.1%) | +26.3MB (+10.3%) | stable |
| gateway boot | allInternalHooks | 1056.5MB | 1064.3MB | +7.8MB (+0.7%) | +19.5MB (+7.5%) | stable |
| gateway boot | fiftyPlugins | 1085.1MB | 1105.9MB | +20.8MB (+1.9%) | +10.7MB (+3.9%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1066.5MB | 1045.6MB | -20.9MB (-2.0%) | -23.2MB (-8.4%) | stable |
| cli | gatewayHealthJsonWarmState | 69.0MiB | 69.1MiB | +0.0MiB (+0.1%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.0MiB | 69.3MiB | +0.3MiB (+0.5%) | n/a | stable |
| cli | configGetGatewayPort | 69.3MiB | 69.0MiB | -0.3MiB (-0.4%) | n/a | stable |
| mock hello | gateway RSS delta avg | 364.9MB | 345.0MB | -19.9MB (-5.5%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 46.9MB | 0.0MB | ok |
| all 184 bundled plugins | 543.5MB | 496.7MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 363.8MB | 316.9MB | ok |
| agentsapi | 356.5MB | 309.6MB | ok |
| knowledge | 353.9MB | 307.1MB | ok |
| workboard | 337.7MB | 290.8MB | ok |
| active-memory | 336.2MB | 289.3MB | ok |
| policy | 336.1MB | 289.3MB | ok |
| telegram | 328.4MB | 281.5MB | ok |
| team-reports | 324.8MB | 277.9MB | ok |
| admin-http-rpc | 319.4MB | 272.5MB | ok |
| beam | 318.9MB | 272.0MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 8101.3ms | 8316.4ms |
| default | process.bootstrap | 4655.3ms | 5004.8ms |
| default | cli.main.gateway-run-bootstrap | 2581.1ms | 2900.0ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2581.1ms | 2900.0ms |
| default | cli.command.config-ready | 2579.3ms | 2897.9ms |
| skipChannels | cli.main.gateway-run-parse | 7767.2ms | 7834.6ms |
| skipChannels | process.bootstrap | 4754.7ms | 4900.5ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2631.4ms | 2709.1ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2631.4ms | 2709.1ms |
| skipChannels | cli.command.config-ready | 2629.4ms | 2707.1ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 8918.1ms | 9088.3ms |
| preparedRuntimeCatalogStall | process.bootstrap | 6317.1ms | 6578.7ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 4498.2ms | 4788.2ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 4498.2ms | 4788.2ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 4495.2ms | 4786.1ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 8714.1ms | 8938.8ms |
| preparedRuntimeScaleOne | process.bootstrap | 6194.6ms | 6382.4ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 4415.2ms | 4562.8ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 4415.2ms | 4562.8ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 4412.2ms | 4560.8ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 8969.3ms | 9039.8ms |
| preparedRuntimeScaleMany | process.bootstrap | 6250.6ms | 6288.4ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 4499.3ms | 4526.2ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 4499.3ms | 4526.2ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 4497.2ms | 4523.0ms |
| oneInternalHook | cli.main.gateway-run-parse | 7696.6ms | 7818.7ms |
| oneInternalHook | process.bootstrap | 4637.8ms | 4662.9ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2571.3ms | 2585.7ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2571.3ms | 2585.7ms |
| oneInternalHook | cli.command.config-ready | 2568.2ms | 2583.6ms |
| allInternalHooks | cli.main.gateway-run-parse | 7738.6ms | 7952.8ms |
| allInternalHooks | process.bootstrap | 4793.4ms | 4948.4ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2710.5ms | 2857.3ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2710.5ms | 2857.3ms |
| allInternalHooks | cli.command.config-ready | 2708.4ms | 2854.2ms |
| fiftyPlugins | cli.main.gateway-run-parse | 9198.3ms | 9668.3ms |
| fiftyPlugins | process.bootstrap | 6288.5ms | 6617.2ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 4508.7ms | 4796.1ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4508.7ms | 4796.1ms |
| fiftyPlugins | cli.command.config-ready | 4506.7ms | 4793.1ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 8966.4ms | 8994.0ms |
| fiftyStartupLazyPlugins | process.bootstrap | 6274.0ms | 6367.8ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 4547.3ms | 4620.3ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4547.3ms | 4620.3ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 4544.0ms | 4617.2ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 26257.0ms | 0.305 | 1900.8MB | 2211.7MB | 310.9MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 25865.0ms | 0.309 | 1890.6MB | 2252.0MB | 361.4MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 26090.0ms | 0.307 | 1863.2MB | 2225.9MB | 362.7MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1202.1ms | 1229.2ms | 69.1MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 966.0ms | 970.2ms | 69.3MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1054.6ms | 1075.1ms | 69.0MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 563.4ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 430.3ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +32.0% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.2ms | 2.3ms | 1000 | 20 | 2.2ms | +1.7% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.6ms | +4.6% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.5ms | 0.5ms | 696 | 20 | 0.4ms | +8.4% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -5.1% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +15.2% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -0.6% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -3.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.5ms | -14.7% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | +32.3% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | +14.4% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.0ms | 4.4ms | 256 | 20 | 3.9ms | +13.1% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

