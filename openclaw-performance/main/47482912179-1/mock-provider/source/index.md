# OpenClaw Source Performance

Generated: 2026-12-05T05:36:32.310Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 8006.8ms | 8441.2ms | 6344.1ms | 7373.2ms | n/a | 669.9ms | 1087.8MB | 1.382 |
| skipChannels | gateway, skip channels | 8419.2ms | 8583.6ms | 6684.4ms | 7939.2ms | 8441.2ms | 689.9ms | 1072.9MB | 1.329 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 9741.7ms | 9897.9ms | 8119.1ms | 9296.5ms | 9845.7ms | 680.3ms | 1127.1MB | 1.236 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 10130.0ms | 10209.7ms | 8415.1ms | 9618.5ms | 10170.3ms | 680.2ms | 1127.5MB | 1.194 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 10141.1ms | 10385.4ms | 8419.6ms | 9622.9ms | n/a | 679.8ms | 1146.6MB | 1.195 |
| oneInternalHook | gateway, one configured internal hook | 8566.9ms | 8607.9ms | 6486.6ms | 7786.2ms | 8583.2ms | 679.6ms | 1095.0MB | 1.318 |
| allInternalHooks | gateway, all internal hooks | 8655.8ms | 8721.0ms | 6698.5ms | 7909.0ms | 8687.7ms | 680.9ms | 1091.6MB | 1.272 |
| fiftyPlugins | gateway, 50 manifest plugins | 10153.2ms | 10314.6ms | 8183.6ms | 9731.3ms | n/a | 697.2ms | 1150.9MB | 1.284 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 9827.7ms | 9997.3ms | 8463.9ms | 9363.8ms | 10029.3ms | 692.2ms | 1088.3MB | 1.225 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1064.6MB | 1087.8MB | +23.1MB (+2.2%) | +25.3MB (+8.8%) | stable |
| gateway boot | skipChannels | 1050.2MB | 1072.9MB | +22.7MB (+2.2%) | -19.5MB (-6.8%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1103.4MB | 1127.1MB | +23.8MB (+2.2%) | -5.7MB (-2.0%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1095.8MB | 1127.5MB | +31.6MB (+2.9%) | -2.3MB (-0.8%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1109.6MB | 1146.6MB | +37.0MB (+3.3%) | -0.3MB (-0.1%) | stable |
| gateway boot | oneInternalHook | 1061.7MB | 1095.0MB | +33.2MB (+3.1%) | -18.7MB (-6.6%) | stable |
| gateway boot | allInternalHooks | 1060.7MB | 1091.6MB | +30.9MB (+2.9%) | -16.9MB (-6.0%) | stable |
| gateway boot | fiftyPlugins | 1113.8MB | 1150.9MB | +37.2MB (+3.3%) | -27.1MB (-9.4%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1080.8MB | 1088.3MB | +7.5MB (+0.7%) | -2.4MB (-0.8%) | stable |
| cli | gatewayHealthJsonWarmState | 68.8MiB | 68.9MiB | +0.1MiB (+0.2%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.2MiB | 69.2MiB | 0.0MiB (0.0%) | n/a | stable |
| cli | configGetGatewayPort | 69.3MiB | 68.8MiB | -0.5MiB (-0.7%) | n/a | stable |
| mock hello | gateway RSS delta avg | 349.4MB | 462.2MB | +112.8MB (+32.3%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 47.1MB | 0.0MB | ok |
| all 184 bundled plugins | 553.3MB | 506.2MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 365.4MB | 318.3MB | ok |
| agentsapi | 359.2MB | 312.1MB | ok |
| knowledge | 355.7MB | 308.5MB | ok |
| active-memory | 342.3MB | 295.2MB | ok |
| workboard | 339.5MB | 292.4MB | ok |
| muse | 337.7MB | 290.6MB | ok |
| policy | 336.0MB | 288.9MB | ok |
| clickclack | 335.0MB | 287.9MB | ok |
| team-reports | 326.7MB | 279.6MB | ok |
| admin-http-rpc | 322.4MB | 275.3MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 8283.4ms | 8934.0ms |
| default | process.bootstrap | 4614.0ms | 5049.0ms |
| default | cli.main.gateway-run-bootstrap | 2497.6ms | 2808.3ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2497.6ms | 2808.3ms |
| default | cli.command.config-ready | 2495.2ms | 2806.1ms |
| skipChannels | cli.main.gateway-run-parse | 7727.9ms | 7953.5ms |
| skipChannels | process.bootstrap | 4830.3ms | 4934.5ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2575.0ms | 2713.5ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2575.0ms | 2713.5ms |
| skipChannels | cli.command.config-ready | 2572.4ms | 2711.3ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 9313.4ms | 9320.4ms |
| preparedRuntimeCatalogStall | process.bootstrap | 6417.7ms | 6499.1ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 4574.7ms | 4615.9ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 4574.7ms | 4615.9ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 4572.2ms | 4613.8ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 9584.6ms | 9733.1ms |
| preparedRuntimeScaleOne | process.bootstrap | 6825.7ms | 6882.1ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 4959.7ms | 5075.6ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 4959.7ms | 5075.6ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 4957.6ms | 5072.9ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 9710.9ms | 9883.4ms |
| preparedRuntimeScaleMany | process.bootstrap | 6573.6ms | 6907.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 4737.3ms | 5051.5ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 4737.3ms | 5051.5ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 4734.7ms | 5048.9ms |
| oneInternalHook | cli.main.gateway-run-parse | 7941.5ms | 7985.8ms |
| oneInternalHook | process.bootstrap | 4751.3ms | 4831.2ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2528.0ms | 2707.8ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2528.0ms | 2707.8ms |
| oneInternalHook | cli.command.config-ready | 2525.5ms | 2705.2ms |
| allInternalHooks | cli.main.gateway-run-parse | 8065.6ms | 8083.7ms |
| allInternalHooks | process.bootstrap | 4902.9ms | 4934.4ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2624.9ms | 2692.9ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2624.9ms | 2692.9ms |
| allInternalHooks | cli.command.config-ready | 2622.7ms | 2690.5ms |
| fiftyPlugins | cli.main.gateway-run-parse | 9816.7ms | 9825.1ms |
| fiftyPlugins | process.bootstrap | 6530.3ms | 6557.8ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 4605.4ms | 4743.6ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4605.4ms | 4743.6ms |
| fiftyPlugins | cli.command.config-ready | 4602.7ms | 4741.0ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 9235.1ms | 9392.1ms |
| fiftyStartupLazyPlugins | process.bootstrap | 6729.1ms | 6786.0ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 4892.0ms | 4958.2ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4892.0ms | 4958.2ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 4889.9ms | 4955.5ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 27242.0ms | 0.367 | 1803.5MB | 2313.8MB | 510.2MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 27214.0ms | 0.367 | 1802.9MB | 2241.3MB | 438.4MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 28820.0ms | 0.347 | 1804.2MB | 2242.2MB | 438.0MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1167.2ms | 1346.5ms | 68.9MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 979.5ms | 1068.9ms | 69.2MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1103.1ms | 1111.7ms | 68.8MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 46 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 557.5ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 442.1ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +29.6% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.2ms | 2.3ms | 1000 | 20 | 2.1ms | +8.8% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.6ms | +11.3% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.5ms | 0.7ms | 696 | 20 | 0.5ms | +29.6% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -2.3% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +0.5% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -2.8% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -15.1% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.6ms | -31.0% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | +35.5% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | +11.7% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.0ms | 4.4ms | 256 | 20 | 3.8ms | +13.3% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

