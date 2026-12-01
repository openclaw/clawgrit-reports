# OpenClaw Source Performance

Generated: 2026-12-01T05:41:56.300Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 7876.7ms | 8510.1ms | 6216.8ms | 7264.1ms | n/a | 677.0ms | 1066.9MB | 1.397 |
| skipChannels | gateway, skip channels | 7746.8ms | 7788.0ms | 6077.4ms | 7253.5ms | n/a | 656.8ms | 1061.7MB | 1.295 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 7704.9ms | 7758.5ms | 6044.7ms | 7193.0ms | 7747.8ms | 659.5ms | 1074.4MB | 1.305 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 7990.5ms | 8075.5ms | 6322.9ms | 7521.5ms | 7959.0ms | 676.5ms | 1067.3MB | 1.381 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 8047.9ms | 8114.7ms | 6211.2ms | 7449.8ms | n/a | 684.7ms | 1075.1MB | 1.373 |
| oneInternalHook | gateway, one configured internal hook | 8159.3ms | 8244.7ms | 6283.8ms | 7487.6ms | n/a | 679.7ms | 1062.6MB | 1.348 |
| allInternalHooks | gateway, all internal hooks | 8460.0ms | 8826.1ms | 6503.2ms | 7727.8ms | 8839.7ms | 673.0ms | 1069.7MB | 1.350 |
| fiftyPlugins | gateway, 50 manifest plugins | 8343.8ms | 8518.9ms | 6347.7ms | 7879.5ms | 8361.6ms | 675.1ms | 1050.3MB | 1.320 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7618.8ms | 7724.0ms | 6294.5ms | 7129.9ms | n/a | 674.1ms | 1042.6MB | 1.333 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1056.7MB | 1066.9MB | +10.2MB (+1.0%) | -5.0MB (-1.8%) | stable |
| gateway boot | skipChannels | 1053.7MB | 1061.7MB | +8.0MB (+0.8%) | 0.0MB (0.0%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1058.2MB | 1074.4MB | +16.2MB (+1.5%) | +0.2MB (+0.1%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1051.2MB | 1067.3MB | +16.0MB (+1.5%) | +0.4MB (+0.2%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1077.9MB | 1075.1MB | -2.8MB (-0.3%) | +0.5MB (+0.2%) | stable |
| gateway boot | oneInternalHook | 1064.3MB | 1062.6MB | -1.7MB (-0.2%) | -0.3MB (-0.1%) | stable |
| gateway boot | allInternalHooks | 1063.3MB | 1069.7MB | +6.4MB (+0.6%) | -0.7MB (-0.3%) | stable |
| gateway boot | fiftyPlugins | 1060.5MB | 1050.3MB | -10.1MB (-1.0%) | +0.8MB (+0.3%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1037.3MB | 1042.6MB | +5.4MB (+0.5%) | 0.0MB (0.0%) | stable |
| cli | gatewayHealthJsonWarmState | 68.7MiB | 69.1MiB | +0.4MiB (+0.6%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.0MiB | 69.0MiB | +0.0MiB (+0.0%) | n/a | stable |
| cli | configGetGatewayPort | 68.9MiB | 68.9MiB | +0.0MiB (+0.0%) | n/a | stable |
| mock hello | gateway RSS delta avg | 317.9MB | 255.9MB | -61.9MB (-19.5%) | n/a | improved |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 46.9MB | 0.0MB | ok |
| all 184 bundled plugins | 544.2MB | 497.3MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 338.7MB | 291.8MB | ok |
| agentsapi | 338.7MB | 291.8MB | ok |
| knowledge | 335.0MB | 288.1MB | ok |
| clickclack | 330.2MB | 283.3MB | ok |
| policy | 323.3MB | 276.4MB | ok |
| active-memory | 322.1MB | 275.2MB | ok |
| workboard | 320.9MB | 274.0MB | ok |
| opencode | 317.9MB | 271.1MB | ok |
| copilot | 309.8MB | 262.9MB | ok |
| telegram | 307.7MB | 260.8MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 8053.5ms | 8698.3ms |
| default | process.bootstrap | 4473.1ms | 5195.2ms |
| default | cli.main.gateway-run-bootstrap | 2280.2ms | 2551.8ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2280.2ms | 2551.8ms |
| default | cli.command.config-ready | 2278.4ms | 2549.9ms |
| skipChannels | cli.main.gateway-run-parse | 7666.7ms | 7928.0ms |
| skipChannels | process.bootstrap | 4408.5ms | 4442.7ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2246.6ms | 2288.3ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2246.6ms | 2288.3ms |
| skipChannels | cli.command.config-ready | 2244.7ms | 2286.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 7065.8ms | 7085.0ms |
| preparedRuntimeCatalogStall | process.bootstrap | 4403.4ms | 4409.3ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 2219.9ms | 2233.1ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 2219.9ms | 2233.1ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 2218.1ms | 2231.2ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7256.3ms | 7318.9ms |
| preparedRuntimeScaleOne | process.bootstrap | 4560.1ms | 4570.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 2272.6ms | 2294.4ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 2272.6ms | 2294.4ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 2270.7ms | 2292.2ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7374.5ms | 7455.3ms |
| preparedRuntimeScaleMany | process.bootstrap | 4513.8ms | 4555.7ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 2275.9ms | 2314.5ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 2275.9ms | 2314.5ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 2274.0ms | 2312.5ms |
| oneInternalHook | cli.main.gateway-run-parse | 7717.7ms | 8074.1ms |
| oneInternalHook | process.bootstrap | 4548.9ms | 4553.8ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2305.2ms | 2336.3ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2305.2ms | 2336.3ms |
| oneInternalHook | cli.command.config-ready | 2303.2ms | 2334.4ms |
| allInternalHooks | cli.main.gateway-run-parse | 7971.0ms | 8090.6ms |
| allInternalHooks | process.bootstrap | 4755.1ms | 5053.5ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2469.3ms | 2544.3ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2469.3ms | 2544.3ms |
| allInternalHooks | cli.command.config-ready | 2467.3ms | 2542.3ms |
| fiftyPlugins | cli.main.gateway-run-parse | 8034.1ms | 8119.4ms |
| fiftyPlugins | process.bootstrap | 4654.4ms | 4757.2ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 2269.1ms | 2299.3ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 2269.1ms | 2299.3ms |
| fiftyPlugins | cli.command.config-ready | 2267.2ms | 2297.4ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7482.3ms | 7539.3ms |
| fiftyStartupLazyPlugins | process.bootstrap | 4546.2ms | 4683.4ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 2288.0ms | 2393.0ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 2288.0ms | 2393.0ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 2286.1ms | 2391.0ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 25496.0ms | 0.392 | 1875.6MB | 2202.6MB | 327.0MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 26417.0ms | 0.265 | 1925.8MB | 2116.0MB | 190.2MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 25905.0ms | 0.386 | 1875.6MB | 2126.3MB | 250.7MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1568.5ms | 1570.5ms | 69.1MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1042.7ms | 1049.0ms | 69.0MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1191.3ms | 1243.0ms | 68.9MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 577.9ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 682.2ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -29.2% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.2ms | 2.2ms | 1000 | 20 | 2.9ms | -23.2% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.8ms | -23.6% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.5ms | 0.5ms | 696 | 20 | 1.3ms | -63.3% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.5ms | -62.9% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -33.1% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -29.5% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -29.8% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.6ms | -29.9% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.1ms | -40.3% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.3ms | -24.4% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.2ms | 4.4ms | 256 | 20 | 6.3ms | -29.5% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

