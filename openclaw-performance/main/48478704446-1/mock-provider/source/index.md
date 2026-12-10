# OpenClaw Source Performance

Generated: 2026-12-10T05:37:48.417Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6800.6ms | 6865.3ms | 5248.3ms | 6120.3ms | n/a | 551.3ms | 1109.0MB | 1.480 |
| skipChannels | gateway, skip channels | 6794.9ms | 6822.2ms | 5213.6ms | 6267.8ms | n/a | 550.5ms | 1096.9MB | 1.475 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 7950.3ms | 7966.5ms | 6463.0ms | 7495.6ms | n/a | 554.0ms | 1150.9MB | 1.386 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 7960.0ms | 7968.5ms | 6446.2ms | 7492.8ms | n/a | 564.4ms | 1143.5MB | 1.382 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 8312.3ms | 8347.1ms | 6630.1ms | 7744.3ms | n/a | 562.5ms | 1148.6MB | 1.334 |
| oneInternalHook | gateway, one configured internal hook | 6944.5ms | 6958.4ms | 5244.9ms | 6303.0ms | n/a | 564.9ms | 1105.8MB | 1.441 |
| allInternalHooks | gateway, all internal hooks | 6994.9ms | 7003.2ms | 5233.5ms | 6306.1ms | n/a | 568.6ms | 1110.4MB | 1.439 |
| fiftyPlugins | gateway, 50 manifest plugins | 8266.1ms | 8347.3ms | 6513.9ms | 7820.0ms | n/a | 551.1ms | 1159.2MB | 1.331 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7825.8ms | 7828.9ms | 6540.7ms | 7314.3ms | n/a | 563.5ms | 1109.1MB | 1.280 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1090.4MB | 1109.0MB | +18.6MB (+1.7%) | -1.7MB (-0.6%) | stable |
| gateway boot | skipChannels | 1081.1MB | 1096.9MB | +15.8MB (+1.5%) | +21.0MB (+7.9%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1131.5MB | 1150.9MB | +19.4MB (+1.7%) | -1.6MB (-0.5%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1134.2MB | 1143.5MB | +9.4MB (+0.8%) | +1.4MB (+0.5%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1127.9MB | 1148.6MB | +20.7MB (+1.8%) | +1.8MB (+0.6%) | stable |
| gateway boot | oneInternalHook | 1108.9MB | 1105.8MB | -3.1MB (-0.3%) | +2.3MB (+0.9%) | stable |
| gateway boot | allInternalHooks | 1094.0MB | 1110.4MB | +16.4MB (+1.5%) | +16.5MB (+6.2%) | stable |
| gateway boot | fiftyPlugins | 1144.5MB | 1159.2MB | +14.7MB (+1.3%) | +16.6MB (+5.8%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1100.2MB | 1109.1MB | +8.9MB (+0.8%) | +16.0MB (+5.6%) | stable |
| cli | gatewayHealthJsonWarmState | 69.4MiB | 69.1MiB | -0.4MiB (-0.6%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 68.9MiB | 69.3MiB | +0.4MiB (+0.6%) | n/a | stable |
| cli | configGetGatewayPort | 69.3MiB | 69.4MiB | +0.0MiB (+0.1%) | n/a | stable |
| mock hello | gateway RSS delta avg | 537.7MB | 479.8MB | -57.9MB (-10.8%) | n/a | improved |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 46.9MB | 0.0MB | ok |
| all 184 bundled plugins | 631.5MB | 584.6MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 379.8MB | 332.9MB | ok |
| agentsapi | 359.9MB | 313.0MB | ok |
| knowledge | 353.3MB | 306.5MB | ok |
| active-memory | 349.1MB | 302.3MB | ok |
| workboard | 342.3MB | 295.4MB | ok |
| muse | 335.1MB | 288.2MB | ok |
| policy | 333.8MB | 286.9MB | ok |
| team-reports | 328.1MB | 281.2MB | ok |
| opencode | 326.6MB | 279.7MB | ok |
| telegram | 325.3MB | 278.4MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 6862.8ms | 6963.6ms |
| default | process.bootstrap | 3792.0ms | 3853.7ms |
| default | cli.main.gateway-run-bootstrap | 1992.1ms | 2033.4ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1992.1ms | 2033.4ms |
| default | cli.command.config-ready | 1990.2ms | 2031.3ms |
| skipChannels | cli.main.gateway-run-parse | 6337.2ms | 6390.4ms |
| skipChannels | process.bootstrap | 3796.2ms | 3804.6ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2004.2ms | 2005.3ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2004.2ms | 2005.3ms |
| skipChannels | cli.command.config-ready | 2002.2ms | 2002.8ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 7422.1ms | 7517.2ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5095.7ms | 5103.7ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3556.4ms | 3558.0ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3556.4ms | 3558.0ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3554.2ms | 3556.0ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7512.0ms | 7541.9ms |
| preparedRuntimeScaleOne | process.bootstrap | 5085.2ms | 5122.8ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3556.1ms | 3557.9ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3556.1ms | 3557.9ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3553.7ms | 3555.9ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7739.0ms | 7909.6ms |
| preparedRuntimeScaleMany | process.bootstrap | 5231.3ms | 5246.6ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3685.1ms | 3695.9ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3685.1ms | 3695.9ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3683.0ms | 3693.8ms |
| oneInternalHook | cli.main.gateway-run-parse | 6370.5ms | 6504.0ms |
| oneInternalHook | process.bootstrap | 3817.2ms | 3819.8ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1999.5ms | 2015.1ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1999.5ms | 2015.1ms |
| oneInternalHook | cli.command.config-ready | 1997.6ms | 2013.0ms |
| allInternalHooks | cli.main.gateway-run-parse | 6529.8ms | 6541.3ms |
| allInternalHooks | process.bootstrap | 3818.1ms | 3818.5ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2008.1ms | 2014.4ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2008.1ms | 2014.4ms |
| allInternalHooks | cli.command.config-ready | 2006.1ms | 2012.0ms |
| fiftyPlugins | cli.main.gateway-run-parse | 7986.5ms | 8070.6ms |
| fiftyPlugins | process.bootstrap | 5153.4ms | 5176.7ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3630.7ms | 3646.0ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3630.7ms | 3646.0ms |
| fiftyPlugins | cli.command.config-ready | 3628.7ms | 3644.2ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7360.9ms | 7374.2ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5177.0ms | 5188.5ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3636.4ms | 3649.6ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3636.4ms | 3649.6ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3634.1ms | 3647.1ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 23122.0ms | 0.389 | 1694.8MB | 2181.5MB | 486.7MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 23250.0ms | 0.387 | 1701.4MB | 2229.3MB | 527.9MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 23035.0ms | 0.391 | 1718.0MB | 2142.8MB | 424.8MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1103.7ms | 1256.0ms | 69.1MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 863.8ms | 872.6ms | 69.3MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 934.0ms | 936.9ms | 69.4MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 468.9ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 635.4ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -35.6% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.1ms | 2.2ms | 1000 | 20 | 3.2ms | -31.3% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.9ms | -35.8% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.5ms | 696 | 20 | 0.8ms | -36.1% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.4ms | -52.9% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -34.6% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.3ms | -36.9% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -35.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.8ms | -44.7% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.1ms | -45.0% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.3ms | -32.5% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.4ms | 4.4ms | 256 | 20 | 8.4ms | -48.4% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

