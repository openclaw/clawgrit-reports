# OpenClaw Source Performance

Generated: 2026-12-14T05:46:08.449Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 10429.0ms | 10454.7ms | 8107.1ms | 9439.0ms | n/a | 879.1ms | 1120.1MB | 1.351 |
| skipChannels | gateway, skip channels | 10419.8ms | 10480.8ms | 8025.2ms | 9633.2ms | n/a | 862.2ms | 1107.1MB | 1.350 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 12207.7ms | 12282.9ms | 9960.2ms | 11550.1ms | n/a | 857.2ms | 1163.5MB | 1.311 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 12253.2ms | 12527.0ms | 10022.6ms | 11541.9ms | n/a | 872.5ms | 1175.5MB | 1.277 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 12647.9ms | 12716.2ms | 10152.1ms | 11772.4ms | n/a | 875.1ms | 1195.7MB | 1.275 |
| oneInternalHook | gateway, one configured internal hook | 10597.9ms | 10746.8ms | 8050.0ms | 9629.2ms | n/a | 874.4ms | 1133.8MB | 1.415 |
| allInternalHooks | gateway, all internal hooks | 10613.2ms | 10690.5ms | 8030.4ms | 9610.8ms | n/a | 861.7ms | 1125.5MB | 1.413 |
| fiftyPlugins | gateway, 50 manifest plugins | 12837.3ms | 12854.6ms | 10097.4ms | 12071.6ms | n/a | 878.1ms | 1193.8MB | 1.253 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 12067.5ms | 12138.1ms | 10156.5ms | 11323.1ms | n/a | 871.3ms | 1135.8MB | 1.244 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1132.7MB | 1120.1MB | -12.5MB (-1.1%) | -2.2MB (-0.7%) | stable |
| gateway boot | skipChannels | 1107.6MB | 1107.1MB | -0.5MB (-0.0%) | -1.7MB (-0.6%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1151.0MB | 1163.5MB | +12.5MB (+1.1%) | -4.0MB (-1.2%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1157.7MB | 1175.5MB | +17.8MB (+1.5%) | +0.8MB (+0.3%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1174.0MB | 1195.7MB | +21.7MB (+1.8%) | +6.7MB (+2.1%) | stable |
| gateway boot | oneInternalHook | 1121.5MB | 1133.8MB | +12.3MB (+1.1%) | -1.3MB (-0.4%) | stable |
| gateway boot | allInternalHooks | 1139.3MB | 1125.5MB | -13.8MB (-1.2%) | +18.1MB (+6.5%) | stable |
| gateway boot | fiftyPlugins | 1191.9MB | 1193.8MB | +1.8MB (+0.2%) | -23.3MB (-7.2%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1132.6MB | 1135.8MB | +3.3MB (+0.3%) | -6.0MB (-1.9%) | stable |
| cli | gatewayHealthJsonWarmState | 69.4MiB | 69.2MiB | -0.3MiB (-0.4%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.7MiB | 69.4MiB | -0.3MiB (-0.4%) | n/a | stable |
| cli | configGetGatewayPort | 69.4MiB | 69.7MiB | +0.2MiB (+0.3%) | n/a | stable |
| mock hello | gateway RSS delta avg | 269.1MB | 726.3MB | +457.3MB (+170.0%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 47.0MB | 0.0MB | ok |
| all 184 bundled plugins | 576.4MB | 529.4MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 381.3MB | 334.3MB | ok |
| agentsapi | 361.0MB | 314.0MB | ok |
| knowledge | 357.3MB | 310.3MB | ok |
| active-memory | 348.7MB | 301.7MB | ok |
| workboard | 347.2MB | 300.2MB | ok |
| policy | 334.8MB | 287.9MB | ok |
| telegram | 329.0MB | 282.0MB | ok |
| team-reports | 327.8MB | 280.8MB | ok |
| muse | 323.9MB | 276.9MB | ok |
| beam | 320.9MB | 273.9MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 10528.5ms | 10641.6ms |
| default | process.bootstrap | 6086.7ms | 6090.9ms |
| default | cli.main.gateway-run-bootstrap | 2770.1ms | 2785.9ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2770.1ms | 2785.9ms |
| default | cli.command.config-ready | 2767.5ms | 2783.4ms |
| skipChannels | cli.main.gateway-run-parse | 9702.5ms | 9770.8ms |
| skipChannels | process.bootstrap | 6019.5ms | 6050.5ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2759.1ms | 2782.4ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2759.1ms | 2782.4ms |
| skipChannels | cli.command.config-ready | 2756.7ms | 2776.6ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 11621.1ms | 11669.2ms |
| preparedRuntimeCatalogStall | process.bootstrap | 8030.9ms | 8033.0ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 5152.0ms | 5190.6ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 5152.0ms | 5190.6ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 5149.0ms | 5187.7ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 11613.5ms | 11703.1ms |
| preparedRuntimeScaleOne | process.bootstrap | 8047.1ms | 8074.3ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 5159.5ms | 5189.5ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 5159.5ms | 5189.5ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 5156.3ms | 5186.7ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 11955.4ms | 12074.1ms |
| preparedRuntimeScaleMany | process.bootstrap | 8190.1ms | 8263.1ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 5275.6ms | 5340.5ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 5275.6ms | 5340.5ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 5272.5ms | 5337.4ms |
| oneInternalHook | cli.main.gateway-run-parse | 9792.5ms | 10161.7ms |
| oneInternalHook | process.bootstrap | 6047.7ms | 6050.7ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2755.8ms | 2768.0ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2755.8ms | 2768.0ms |
| oneInternalHook | cli.command.config-ready | 2752.9ms | 2765.2ms |
| allInternalHooks | cli.main.gateway-run-parse | 9903.5ms | 9984.8ms |
| allInternalHooks | process.bootstrap | 6009.7ms | 6043.5ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2726.9ms | 2771.6ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2726.9ms | 2771.6ms |
| allInternalHooks | cli.command.config-ready | 2723.9ms | 2768.8ms |
| fiftyPlugins | cli.main.gateway-run-parse | 12403.8ms | 12408.2ms |
| fiftyPlugins | process.bootstrap | 8177.1ms | 8177.7ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 5291.0ms | 5307.2ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5291.0ms | 5307.2ms |
| fiftyPlugins | cli.command.config-ready | 5288.1ms | 5304.8ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 11391.0ms | 11435.2ms |
| fiftyStartupLazyPlugins | process.bootstrap | 8192.3ms | 8194.2ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 5308.7ms | 5308.9ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5308.7ms | 5308.9ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 5306.0ms | 5306.2ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 32977.0ms | 0.425 | 1853.7MB | 2740.0MB | 886.3MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 33012.0ms | 0.454 | 1815.3MB | 2745.8MB | 930.5MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 33261.0ms | 0.241 | 1860.8MB | 2223.0MB | 362.2MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1736.6ms | 1805.7ms | 69.2MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1347.5ms | 1357.3ms | 69.4MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1416.3ms | 1438.3ms | 69.7MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 644.8ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 461.9ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +50.0% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.8ms | 4.1ms | 1000 | 20 | 2.1ms | +95.3% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.8ms | 0.8ms | 250 | 20 | 0.6ms | +40.1% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.6ms | 0.7ms | 696 | 20 | 0.4ms | +52.7% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +33.3% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.2ms | +41.4% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +37.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +32.6% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.6ms | 675 | 20 | 0.5ms | +15.4% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.1ms | 0.1ms | 64 | 20 | 0.0ms | +65.7% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.2ms | +46.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 4.0ms | 6.5ms | 256 | 20 | 4.3ms | +50.9% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

