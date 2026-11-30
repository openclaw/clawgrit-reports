# OpenClaw Source Performance

Generated: 2026-11-30T05:42:18.446Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 9973.9ms | 10092.2ms | 7911.6ms | 9225.3ms | n/a | 905.1ms | 1056.7MB | 1.307 |
| skipChannels | gateway, skip channels | 10214.2ms | 10239.8ms | 7981.6ms | 9561.5ms | n/a | 871.4ms | 1053.7MB | 1.381 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 10238.3ms | 10596.8ms | 8049.8ms | 9655.9ms | n/a | 874.4ms | 1058.2MB | 1.282 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 10153.3ms | 10280.0ms | 7962.2ms | 9580.4ms | n/a | 873.5ms | 1051.2MB | 1.298 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 10552.0ms | 10665.6ms | 8136.0ms | 9782.4ms | n/a | 883.4ms | 1077.9MB | 1.340 |
| oneInternalHook | gateway, one configured internal hook | 10462.3ms | 10491.6ms | 8042.8ms | 9637.2ms | n/a | 869.9ms | 1064.3MB | 1.339 |
| allInternalHooks | gateway, all internal hooks | 10349.0ms | 10439.0ms | 7944.0ms | 9476.2ms | n/a | 877.6ms | 1063.3MB | 1.360 |
| fiftyPlugins | gateway, 50 manifest plugins | 10512.6ms | 10578.8ms | 7990.9ms | 9970.2ms | n/a | 856.0ms | 1060.5MB | 1.337 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 9636.8ms | 9660.3ms | 7928.8ms | 9018.1ms | n/a | 871.4ms | 1037.3MB | 1.359 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1016.0MB | 1056.7MB | +40.7MB (+4.0%) | +28.5MB (+11.4%) | stable |
| gateway boot | skipChannels | 1022.0MB | 1053.7MB | +31.7MB (+3.1%) | -2.0MB (-0.7%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1018.5MB | 1058.2MB | +39.7MB (+3.9%) | +23.3MB (+10.0%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1009.5MB | 1051.2MB | +41.7MB (+4.1%) | +27.5MB (+12.0%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1057.2MB | 1077.9MB | +20.7MB (+2.0%) | +1.6MB (+0.7%) | stable |
| gateway boot | oneInternalHook | 1056.4MB | 1064.3MB | +7.9MB (+0.7%) | -1.9MB (-0.7%) | stable |
| gateway boot | allInternalHooks | 991.3MB | 1063.3MB | +72.0MB (+7.3%) | +40.7MB (+17.5%) | stable |
| gateway boot | fiftyPlugins | 1062.9MB | 1060.5MB | -2.4MB (-0.2%) | -1.9MB (-0.7%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1034.9MB | 1037.3MB | +2.3MB (+0.2%) | +13.9MB (+5.4%) | stable |
| cli | gatewayHealthJsonWarmState | 69.3MiB | 68.7MiB | -0.6MiB (-0.8%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.0MiB | 69.0MiB | +0.0MiB (+0.0%) | n/a | stable |
| cli | configGetGatewayPort | 69.1MiB | 68.9MiB | -0.3MiB (-0.4%) | n/a | stable |
| mock hello | gateway RSS delta avg | 226.8MB | 317.9MB | +91.1MB (+40.2%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 47.0MB | 0.0MB | ok |
| all 184 bundled plugins | 542.9MB | 495.9MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 338.4MB | 291.4MB | ok |
| knowledge | 336.9MB | 289.8MB | ok |
| agentsapi | 335.8MB | 288.8MB | ok |
| policy | 324.6MB | 277.5MB | ok |
| active-memory | 319.0MB | 271.9MB | ok |
| opencode | 317.4MB | 270.3MB | ok |
| clickclack | 314.9MB | 267.9MB | ok |
| workboard | 314.3MB | 267.3MB | ok |
| copilot | 310.3MB | 263.2MB | ok |
| telegram | 309.7MB | 262.6MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 10100.9ms | 10181.9ms |
| default | process.bootstrap | 5786.5ms | 5882.1ms |
| default | cli.main.gateway-run-bootstrap | 2931.0ms | 2997.4ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2931.0ms | 2997.4ms |
| default | cli.command.config-ready | 2928.7ms | 2994.9ms |
| skipChannels | cli.main.gateway-run-parse | 9980.6ms | 10004.4ms |
| skipChannels | process.bootstrap | 5859.5ms | 5914.5ms |
| skipChannels | cli.main.gateway-run-bootstrap | 3003.2ms | 3019.9ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 3003.2ms | 3019.9ms |
| skipChannels | cli.command.config-ready | 3000.2ms | 3017.1ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 9403.2ms | 9774.4ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5888.5ms | 5985.0ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 2977.5ms | 2981.2ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 2977.5ms | 2981.2ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 2974.6ms | 2978.7ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 9312.1ms | 9414.4ms |
| preparedRuntimeScaleOne | process.bootstrap | 5824.3ms | 5928.7ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 2976.3ms | 2992.8ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 2976.3ms | 2992.8ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 2973.3ms | 2990.0ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 9679.5ms | 9797.6ms |
| preparedRuntimeScaleMany | process.bootstrap | 5951.9ms | 6006.0ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3072.1ms | 3088.7ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3072.1ms | 3088.7ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3069.5ms | 3086.0ms |
| oneInternalHook | cli.main.gateway-run-parse | 10101.4ms | 10270.6ms |
| oneInternalHook | process.bootstrap | 5872.0ms | 5880.4ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2975.4ms | 3004.0ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2975.4ms | 3004.0ms |
| oneInternalHook | cli.command.config-ready | 2972.8ms | 3001.5ms |
| allInternalHooks | cli.main.gateway-run-parse | 9447.0ms | 9568.1ms |
| allInternalHooks | process.bootstrap | 5771.8ms | 5850.4ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2947.7ms | 2959.9ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2947.7ms | 2959.9ms |
| allInternalHooks | cli.command.config-ready | 2945.3ms | 2957.5ms |
| fiftyPlugins | cli.main.gateway-run-parse | 9891.2ms | 10008.4ms |
| fiftyPlugins | process.bootstrap | 5837.4ms | 5906.7ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3003.9ms | 3028.7ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3003.9ms | 3028.7ms |
| fiftyPlugins | cli.command.config-ready | 3001.5ms | 3026.1ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 9621.0ms | 9694.3ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5802.9ms | 5827.6ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 2985.2ms | 2992.6ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 2985.2ms | 2992.6ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 2982.9ms | 2990.3ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 31257.0ms | 0.320 | 1849.3MB | 2204.1MB | 354.8MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 31093.0ms | 0.354 | 1875.1MB | 2186.3MB | 311.1MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 31126.0ms | 0.321 | 1888.1MB | 2175.7MB | 287.6MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1545.9ms | 1937.2ms | 68.7MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1233.6ms | 1237.1ms | 69.0MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1511.4ms | 1511.7ms | 68.9MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 682.2ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 462.2ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +65.5% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.8ms | 2.9ms | 1000 | 20 | 2.1ms | +35.0% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.8ms | 0.8ms | 250 | 20 | 0.6ms | +41.1% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 1.1ms | 1.3ms | 696 | 20 | 0.5ms | +184.0% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.4ms | 0.5ms | 100 | 20 | 0.2ms | +166.3% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.2ms | +52.4% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +41.9% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +41.5% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.6ms | 675 | 20 | 0.4ms | +51.0% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.1ms | 0.1ms | 64 | 20 | 0.0ms | +87.9% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.2ms | +49.3% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 4.1ms | 6.3ms | 256 | 20 | 4.4ms | +43.0% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

