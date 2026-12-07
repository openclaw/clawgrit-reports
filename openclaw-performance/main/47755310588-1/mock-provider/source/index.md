# OpenClaw Source Performance

Generated: 2026-12-07T05:41:31.006Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 9352.7ms | 9402.2ms | 7412.7ms | 8600.8ms | n/a | 794.7ms | 1090.4MB | 1.397 |
| skipChannels | gateway, skip channels | 9469.7ms | 9612.4ms | 7380.9ms | 8838.9ms | 9631.0ms | 798.3ms | 1081.1MB | 1.386 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 11123.4ms | 11176.8ms | 9145.1ms | 10603.3ms | n/a | 776.8ms | 1131.5MB | 1.264 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 11075.2ms | 11130.4ms | 9109.7ms | 10559.3ms | n/a | 800.7ms | 1134.2MB | 1.270 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 11494.2ms | 11498.0ms | 9308.6ms | 10786.0ms | n/a | 796.5ms | 1127.9MB | 1.311 |
| oneInternalHook | gateway, one configured internal hook | 9593.2ms | 9631.0ms | 7373.2ms | 8844.3ms | n/a | 805.3ms | 1108.9MB | 1.368 |
| allInternalHooks | gateway, all internal hooks | 9615.9ms | 9761.0ms | 7376.1ms | 8850.3ms | n/a | 800.6ms | 1094.0MB | 1.355 |
| fiftyPlugins | gateway, 50 manifest plugins | 11542.1ms | 11703.7ms | 9234.5ms | 11016.6ms | 11717.9ms | 797.6ms | 1144.5MB | 1.304 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 10843.2ms | 10868.1ms | 9247.2ms | 10303.2ms | n/a | 802.8ms | 1100.2MB | 1.299 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1092.4MB | 1090.4MB | -2.0MB (-0.2%) | +12.1MB (+4.5%) | stable |
| gateway boot | skipChannels | 1077.7MB | 1081.1MB | +3.4MB (+0.3%) | +2.3MB (+0.9%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1119.8MB | 1131.5MB | +11.7MB (+1.0%) | +3.9MB (+1.3%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1125.7MB | 1134.2MB | +8.5MB (+0.8%) | +1.7MB (+0.6%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1147.0MB | 1127.9MB | -19.1MB (-1.7%) | +0.6MB (+0.2%) | stable |
| gateway boot | oneInternalHook | 1096.9MB | 1108.9MB | +12.0MB (+1.1%) | -4.0MB (-1.5%) | stable |
| gateway boot | allInternalHooks | 1099.2MB | 1094.0MB | -5.2MB (-0.5%) | -3.2MB (-1.2%) | stable |
| gateway boot | fiftyPlugins | 1160.7MB | 1144.5MB | -16.2MB (-1.4%) | -1.0MB (-0.4%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1102.5MB | 1100.2MB | -2.2MB (-0.2%) | +3.6MB (+1.3%) | stable |
| cli | gatewayHealthJsonWarmState | 69.2MiB | 69.4MiB | +0.2MiB (+0.3%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.1MiB | 68.9MiB | -0.2MiB (-0.3%) | n/a | stable |
| cli | configGetGatewayPort | 69.1MiB | 69.3MiB | +0.3MiB (+0.4%) | n/a | stable |
| mock hello | gateway RSS delta avg | 507.0MB | 537.7MB | +30.7MB (+6.0%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 47.0MB | 0.0MB | ok |
| all 184 bundled plugins | 552.3MB | 505.3MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 371.0MB | 324.0MB | ok |
| agentsapi | 357.6MB | 310.7MB | ok |
| knowledge | 353.2MB | 306.2MB | ok |
| workboard | 347.2MB | 300.2MB | ok |
| active-memory | 346.5MB | 299.5MB | ok |
| policy | 337.6MB | 290.6MB | ok |
| muse | 330.6MB | 283.7MB | ok |
| team-reports | 326.4MB | 279.5MB | ok |
| opencode | 324.0MB | 277.0MB | ok |
| telegram | 321.7MB | 274.8MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 9618.1ms | 9774.7ms |
| default | process.bootstrap | 5432.9ms | 5451.4ms |
| default | cli.main.gateway-run-bootstrap | 2863.8ms | 2902.9ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2863.8ms | 2902.9ms |
| default | cli.command.config-ready | 2860.4ms | 2899.9ms |
| skipChannels | cli.main.gateway-run-parse | 8743.2ms | 8827.8ms |
| skipChannels | process.bootstrap | 5418.1ms | 5421.9ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2859.6ms | 2866.2ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2859.6ms | 2866.2ms |
| skipChannels | cli.command.config-ready | 2857.0ms | 2863.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 10542.0ms | 10611.4ms |
| preparedRuntimeCatalogStall | process.bootstrap | 7272.5ms | 7287.3ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 5087.6ms | 5093.6ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 5087.6ms | 5093.6ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 5084.7ms | 5090.3ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 10342.6ms | 10488.1ms |
| preparedRuntimeScaleOne | process.bootstrap | 7234.3ms | 7322.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 5035.6ms | 5091.5ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 5035.6ms | 5091.5ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 5032.5ms | 5088.6ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 10841.9ms | 10865.5ms |
| preparedRuntimeScaleMany | process.bootstrap | 7434.8ms | 7460.3ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 5235.6ms | 5266.7ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 5235.6ms | 5266.7ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 5232.8ms | 5263.9ms |
| oneInternalHook | cli.main.gateway-run-parse | 8885.4ms | 8960.3ms |
| oneInternalHook | process.bootstrap | 5426.6ms | 5440.9ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2857.5ms | 2909.8ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2857.5ms | 2909.8ms |
| oneInternalHook | cli.command.config-ready | 2854.6ms | 2905.9ms |
| allInternalHooks | cli.main.gateway-run-parse | 8849.7ms | 9022.5ms |
| allInternalHooks | process.bootstrap | 5419.9ms | 5460.7ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2861.3ms | 2873.8ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2861.3ms | 2873.8ms |
| allInternalHooks | cli.command.config-ready | 2858.8ms | 2870.9ms |
| fiftyPlugins | cli.main.gateway-run-parse | 11008.4ms | 11146.8ms |
| fiftyPlugins | process.bootstrap | 7385.0ms | 7391.0ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 5192.0ms | 5194.6ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5192.0ms | 5194.6ms |
| fiftyPlugins | cli.command.config-ready | 5188.9ms | 5191.3ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 10055.1ms | 10076.1ms |
| fiftyStartupLazyPlugins | process.bootstrap | 7365.9ms | 7406.4ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 5164.1ms | 5209.8ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5164.1ms | 5209.8ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 5161.7ms | 5206.7ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 31277.0ms | 0.544 | 1801.1MB | 2575.9MB | 774.9MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 30966.0ms | 0.291 | 1891.6MB | 2303.4MB | 411.8MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 30974.0ms | 0.291 | 1889.6MB | 2316.0MB | 426.5MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1655.2ms | 1686.3ms | 69.4MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1172.5ms | 1187.0ms | 68.9MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1275.1ms | 1281.7ms | 69.3MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 635.4ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 475.7ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +50.0% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 3.1ms | 3.2ms | 1000 | 20 | 2.2ms | +46.3% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.9ms | 0.9ms | 250 | 20 | 0.6ms | +61.1% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.8ms | 0.8ms | 696 | 20 | 0.7ms | +8.7% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.3ms | 0.4ms | 100 | 20 | 0.2ms | +74.8% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.2ms | +59.8% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.3ms | 100 | 20 | 0.2ms | +23.5% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.3ms | 100 | 20 | 0.2ms | +22.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.7ms | 0.8ms | 675 | 20 | 0.4ms | +90.4% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.1ms | 0.1ms | 64 | 20 | 0.0ms | +87.5% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.2ms | +45.4% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.5ms | 8.4ms | 256 | 20 | 4.0ms | +111.5% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

