# OpenClaw Source Performance

Generated: 2026-12-04T05:33:23.957Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6450.2ms | 6488.8ms | 5198.9ms | 5941.7ms | n/a | 532.6ms | 1064.6MB | 1.411 |
| skipChannels | gateway, skip channels | 6559.7ms | 6617.1ms | 5142.7ms | 6061.5ms | n/a | 525.7ms | 1050.2MB | 1.390 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 7700.7ms | 7750.0ms | 6328.9ms | 7274.2ms | 7719.2ms | 527.3ms | 1103.4MB | 1.304 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 7682.2ms | 7751.5ms | 6383.0ms | 7314.2ms | 7764.2ms | 536.2ms | 1095.8MB | 1.302 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 7848.6ms | 7894.7ms | 6418.9ms | 7395.6ms | n/a | 523.7ms | 1109.6MB | 1.277 |
| oneInternalHook | gateway, one configured internal hook | 6760.4ms | 6760.8ms | 5211.1ms | 6101.9ms | 6752.5ms | 532.1ms | 1061.7MB | 1.339 |
| allInternalHooks | gateway, all internal hooks | 6708.8ms | 6733.8ms | 5137.8ms | 6041.8ms | 6732.3ms | 529.6ms | 1060.7MB | 1.357 |
| fiftyPlugins | gateway, 50 manifest plugins | 7977.7ms | 8071.3ms | 6411.7ms | 7612.1ms | 8082.3ms | 531.2ms | 1113.8MB | 1.363 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7459.0ms | 7554.6ms | 6408.9ms | 7036.6ms | n/a | 532.0ms | 1080.8MB | 1.343 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1067.0MB | 1064.6MB | -2.3MB (-0.2%) | +5.0MB (+1.8%) | stable |
| gateway boot | skipChannels | 1051.7MB | 1050.2MB | -1.5MB (-0.1%) | +2.8MB (+1.0%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1097.2MB | 1103.4MB | +6.2MB (+0.6%) | +4.7MB (+1.7%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1122.1MB | 1095.8MB | -26.3MB (-2.3%) | +0.7MB (+0.2%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1110.6MB | 1109.6MB | -1.0MB (-0.1%) | -0.6MB (-0.2%) | stable |
| gateway boot | oneInternalHook | 1064.8MB | 1061.7MB | -3.0MB (-0.3%) | +2.1MB (+0.7%) | stable |
| gateway boot | allInternalHooks | 1064.3MB | 1060.7MB | -3.6MB (-0.3%) | +3.1MB (+1.1%) | stable |
| gateway boot | fiftyPlugins | 1105.9MB | 1113.8MB | +7.9MB (+0.7%) | +0.5MB (+0.2%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1045.6MB | 1080.8MB | +35.2MB (+3.4%) | +35.2MB (+13.9%) | stable |
| cli | gatewayHealthJsonWarmState | 69.1MiB | 68.8MiB | -0.3MiB (-0.4%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.3MiB | 69.2MiB | -0.1MiB (-0.2%) | n/a | stable |
| cli | configGetGatewayPort | 69.0MiB | 69.3MiB | +0.3MiB (+0.5%) | n/a | stable |
| mock hello | gateway RSS delta avg | 345.0MB | 349.4MB | +4.4MB (+1.3%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 47.0MB | 0.0MB | ok |
| all 183 bundled plugins | 549.9MB | 502.9MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 365.1MB | 318.2MB | ok |
| agentsapi | 358.3MB | 311.3MB | ok |
| knowledge | 352.9MB | 306.0MB | ok |
| active-memory | 342.3MB | 295.4MB | ok |
| workboard | 340.6MB | 293.6MB | ok |
| policy | 337.3MB | 290.3MB | ok |
| muse | 333.2MB | 286.2MB | ok |
| telegram | 328.2MB | 281.3MB | ok |
| team-reports | 325.2MB | 278.2MB | ok |
| opencode | 323.2MB | 276.2MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 6666.1ms | 6694.5ms |
| default | process.bootstrap | 3767.8ms | 3787.5ms |
| default | cli.main.gateway-run-bootstrap | 2078.9ms | 2094.0ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2078.9ms | 2094.0ms |
| default | cli.command.config-ready | 2076.9ms | 2092.1ms |
| skipChannels | cli.main.gateway-run-parse | 6354.5ms | 6398.2ms |
| skipChannels | process.bootstrap | 3771.0ms | 3802.0ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2071.5ms | 2093.4ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2071.5ms | 2093.4ms |
| skipChannels | cli.command.config-ready | 2069.5ms | 2091.6ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 7255.4ms | 7275.7ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5043.7ms | 5093.9ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3596.0ms | 3640.0ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3596.0ms | 3640.0ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3593.9ms | 3637.7ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7257.0ms | 7263.2ms |
| preparedRuntimeScaleOne | process.bootstrap | 5058.7ms | 5077.7ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3607.4ms | 3619.5ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3607.4ms | 3619.5ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3605.3ms | 3617.8ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7411.0ms | 7466.2ms |
| preparedRuntimeScaleMany | process.bootstrap | 5131.8ms | 5149.4ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3674.8ms | 3691.1ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3674.8ms | 3691.1ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3672.9ms | 3689.0ms |
| oneInternalHook | cli.main.gateway-run-parse | 6512.3ms | 6526.4ms |
| oneInternalHook | process.bootstrap | 3791.9ms | 3800.0ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2062.8ms | 2082.7ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2062.8ms | 2082.7ms |
| oneInternalHook | cli.command.config-ready | 2061.1ms | 2080.9ms |
| allInternalHooks | cli.main.gateway-run-parse | 6192.1ms | 6224.4ms |
| allInternalHooks | process.bootstrap | 3740.1ms | 3747.3ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2062.5ms | 2066.7ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2062.5ms | 2066.7ms |
| allInternalHooks | cli.command.config-ready | 2060.8ms | 2065.0ms |
| fiftyPlugins | cli.main.gateway-run-parse | 7690.8ms | 7765.0ms |
| fiftyPlugins | process.bootstrap | 5108.2ms | 5156.6ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3667.9ms | 3706.5ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3667.9ms | 3706.5ms |
| fiftyPlugins | cli.command.config-ready | 3665.8ms | 3704.6ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7310.3ms | 7322.2ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5105.1ms | 5122.6ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3663.1ms | 3682.4ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3663.1ms | 3682.4ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3661.3ms | 3680.6ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 22220.0ms | 0.405 | 1870.1MB | 2199.3MB | 329.1MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 21976.0ms | 0.364 | 1891.6MB | 2259.9MB | 368.3MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 21581.0ms | 0.324 | 1909.6MB | 2260.2MB | 350.7MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1064.8ms | 1107.9ms | 68.8MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 791.5ms | 792.4ms | 69.2MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 888.7ms | 892.2ms | 69.3MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 442.1ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 563.4ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -18.2% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.1ms | 2.1ms | 1000 | 20 | 2.3ms | -6.5% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.6ms | -9.2% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.5ms | 696 | 20 | 0.5ms | +13.7% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +4.1% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -9.2% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | +2.9% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +28.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.6ms | 675 | 20 | 0.4ms | +43.6% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | -24.4% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | -10.9% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.3ms | 3.8ms | 256 | 20 | 4.4ms | -12.3% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

