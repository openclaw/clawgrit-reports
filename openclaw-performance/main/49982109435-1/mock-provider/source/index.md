# OpenClaw Source Performance

Generated: 2026-12-17T05:32:55.806Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6796.2ms | 6909.6ms | 5211.5ms | 6111.9ms | n/a | 544.5ms | 1136.9MB | 1.484 |
| skipChannels | gateway, skip channels | 6858.6ms | 6921.6ms | 5237.8ms | 6325.4ms | n/a | 557.0ms | 1110.1MB | 1.464 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 8107.5ms | 8111.2ms | 6535.2ms | 7614.5ms | n/a | 572.3ms | 1153.3MB | 1.363 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 8155.8ms | 8191.0ms | 6577.1ms | 7665.0ms | n/a | 563.2ms | 1151.4MB | 1.349 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 8347.3ms | 8430.1ms | 6653.8ms | 7770.7ms | n/a | 555.3ms | 1158.1MB | 1.320 |
| oneInternalHook | gateway, one configured internal hook | 7095.8ms | 7143.7ms | 5297.9ms | 6406.5ms | n/a | 549.8ms | 1123.5MB | 1.418 |
| allInternalHooks | gateway, all internal hooks | 7105.7ms | 7134.0ms | 5304.3ms | 6413.1ms | n/a | 572.6ms | 1129.8MB | 1.410 |
| fiftyPlugins | gateway, 50 manifest plugins | 8476.7ms | 8506.4ms | 6590.3ms | 7931.0ms | 8516.2ms | 548.8ms | 1179.1MB | 1.315 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7875.0ms | 7896.5ms | 6576.3ms | 7380.9ms | n/a | 563.3ms | 1128.8MB | 1.393 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1120.1MB | 1136.9MB | +16.8MB (+1.5%) | +10.3MB (+3.4%) | stable |
| gateway boot | skipChannels | 1107.1MB | 1110.1MB | +3.0MB (+0.3%) | +4.2MB (+1.4%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1163.5MB | 1153.3MB | -10.1MB (-0.9%) | -3.6MB (-1.1%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1175.5MB | 1151.4MB | -24.1MB (-2.1%) | +3.9MB (+1.3%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1195.7MB | 1158.1MB | -37.6MB (-3.1%) | -3.7MB (-1.1%) | stable |
| gateway boot | oneInternalHook | 1133.8MB | 1123.5MB | -10.4MB (-0.9%) | +4.0MB (+1.4%) | stable |
| gateway boot | allInternalHooks | 1125.5MB | 1129.8MB | +4.2MB (+0.4%) | +4.1MB (+1.4%) | stable |
| gateway boot | fiftyPlugins | 1193.8MB | 1179.1MB | -14.7MB (-1.2%) | +25.2MB (+8.4%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1135.8MB | 1128.8MB | -7.0MB (-0.6%) | +7.8MB (+2.5%) | stable |
| cli | gatewayHealthJsonWarmState | 69.2MiB | 69.5MiB | +0.4MiB (+0.5%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.4MiB | 69.2MiB | -0.2MiB (-0.3%) | n/a | stable |
| cli | configGetGatewayPort | 69.7MiB | 69.7MiB | +0.0MiB (+0.0%) | n/a | stable |
| mock hello | gateway RSS delta avg | 726.3MB | 371.6MB | -354.7MB (-48.8%) | n/a | improved |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 46.9MB | 0.0MB | ok |
| all 184 bundled plugins | 564.5MB | 517.6MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 372.0MB | 325.1MB | ok |
| knowledge | 368.5MB | 321.6MB | ok |
| agentsapi | 361.1MB | 314.2MB | ok |
| workboard | 356.4MB | 309.5MB | ok |
| policy | 352.0MB | 305.2MB | ok |
| active-memory | 348.2MB | 301.3MB | ok |
| team-reports | 342.8MB | 295.9MB | ok |
| beam | 341.7MB | 294.8MB | ok |
| admin-http-rpc | 336.1MB | 289.2MB | ok |
| muse | 334.8MB | 288.0MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 6742.6ms | 6987.3ms |
| default | process.bootstrap | 3954.4ms | 3998.7ms |
| default | cli.main.gateway-run-bootstrap | 1671.4ms | 1693.7ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1671.4ms | 1693.7ms |
| default | cli.command.config-ready | 1669.3ms | 1691.7ms |
| skipChannels | cli.main.gateway-run-parse | 6303.3ms | 6346.9ms |
| skipChannels | process.bootstrap | 3970.3ms | 3998.5ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1664.1ms | 1680.6ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1664.1ms | 1680.6ms |
| skipChannels | cli.command.config-ready | 1662.0ms | 1678.4ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 7489.5ms | 7524.7ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5293.3ms | 5316.6ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3260.5ms | 3267.7ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3260.5ms | 3267.7ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3258.4ms | 3265.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7589.8ms | 7605.5ms |
| preparedRuntimeScaleOne | process.bootstrap | 5317.2ms | 5353.0ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3261.3ms | 3266.2ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3261.3ms | 3266.2ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3259.1ms | 3263.8ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7771.0ms | 7868.7ms |
| preparedRuntimeScaleMany | process.bootstrap | 5412.0ms | 5424.0ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3372.4ms | 3387.4ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3372.4ms | 3387.4ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3370.4ms | 3385.2ms |
| oneInternalHook | cli.main.gateway-run-parse | 6518.3ms | 6563.2ms |
| oneInternalHook | process.bootstrap | 4003.1ms | 4017.5ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1691.7ms | 1695.0ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1691.7ms | 1695.0ms |
| oneInternalHook | cli.command.config-ready | 1689.6ms | 1692.9ms |
| allInternalHooks | cli.main.gateway-run-parse | 6490.7ms | 6526.1ms |
| allInternalHooks | process.bootstrap | 4011.1ms | 4052.6ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1681.5ms | 1705.0ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1681.5ms | 1705.0ms |
| allInternalHooks | cli.command.config-ready | 1679.4ms | 1703.0ms |
| fiftyPlugins | cli.main.gateway-run-parse | 8051.2ms | 8061.8ms |
| fiftyPlugins | process.bootstrap | 5361.4ms | 5467.7ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3342.1ms | 3420.3ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3342.1ms | 3420.3ms |
| fiftyPlugins | cli.command.config-ready | 3340.1ms | 3418.5ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7237.2ms | 7307.9ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5354.6ms | 5387.6ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3300.6ms | 3353.4ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3300.6ms | 3353.4ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3298.4ms | 3351.2ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 19781.0ms | 0.354 | 1813.6MB | 2198.9MB | 385.3MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 19694.0ms | 0.305 | 1788.4MB | 2187.1MB | 398.7MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 19627.0ms | 0.357 | 1870.2MB | 2201.2MB | 330.9MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1040.5ms | 1071.7ms | 69.5MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 842.9ms | 847.5ms | 69.2MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 967.7ms | 998.3ms | 69.7MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 458.2ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 644.8ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -37.8% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.0ms | 2.1ms | 1000 | 20 | 4.1ms | -49.5% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.8ms | -25.0% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.5ms | 696 | 20 | 0.7ms | -20.7% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -25.8% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -38.0% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | -21.5% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -24.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.5ms | 675 | 20 | 0.6ms | -18.4% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.1ms | -34.5% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.3ms | -32.6% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.4ms | 4.1ms | 256 | 20 | 6.5ms | -36.3% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

