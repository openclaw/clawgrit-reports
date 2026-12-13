# OpenClaw Source Performance

Generated: 2026-12-13T05:38:31.883Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6696.9ms | 6724.1ms | 5158.6ms | 6035.0ms | n/a | 545.8ms | 1132.7MB | 1.487 |
| skipChannels | gateway, skip channels | 6698.2ms | 6752.5ms | 5102.4ms | 6172.7ms | n/a | 542.5ms | 1107.6MB | 1.481 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 7836.4ms | 7855.4ms | 6319.9ms | 7356.9ms | n/a | 546.9ms | 1151.0MB | 1.279 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 7782.1ms | 7782.9ms | 6283.0ms | 7314.6ms | n/a | 540.6ms | 1157.7MB | 1.300 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 8043.8ms | 8316.6ms | 6415.7ms | 7495.3ms | 8335.7ms | 544.9ms | 1174.0MB | 1.371 |
| oneInternalHook | gateway, one configured internal hook | 6837.3ms | 6874.1ms | 5126.3ms | 6172.8ms | n/a | 546.5ms | 1121.5MB | 1.471 |
| allInternalHooks | gateway, all internal hooks | 6935.2ms | 6936.6ms | 5159.9ms | 6226.5ms | n/a | 542.5ms | 1139.3MB | 1.464 |
| fiftyPlugins | gateway, 50 manifest plugins | 8163.7ms | 8171.7ms | 6343.5ms | 7688.0ms | n/a | 539.2ms | 1191.9MB | 1.352 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7838.7ms | 7839.2ms | 6547.6ms | 7334.6ms | n/a | 566.1ms | 1132.6MB | 1.280 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1120.1MB | 1132.7MB | +12.6MB (+1.1%) | +6.5MB (+2.2%) | stable |
| gateway boot | skipChannels | 1116.4MB | 1107.6MB | -8.8MB (-0.8%) | +19.7MB (+7.1%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1173.3MB | 1151.0MB | -22.2MB (-1.9%) | +13.5MB (+4.4%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1161.0MB | 1157.7MB | -3.4MB (-0.3%) | +1.7MB (+0.6%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1165.3MB | 1174.0MB | +8.7MB (+0.7%) | +17.9MB (+6.0%) | stable |
| gateway boot | oneInternalHook | 1122.4MB | 1121.5MB | -0.9MB (-0.1%) | +19.9MB (+7.2%) | stable |
| gateway boot | allInternalHooks | 1098.1MB | 1139.3MB | +41.2MB (+3.8%) | +0.8MB (+0.3%) | stable |
| gateway boot | fiftyPlugins | 1177.9MB | 1191.9MB | +14.0MB (+1.2%) | +10.9MB (+3.5%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1123.5MB | 1132.6MB | +9.1MB (+0.8%) | -7.2MB (-2.2%) | stable |
| cli | gatewayHealthJsonWarmState | 69.2MiB | 69.4MiB | +0.2MiB (+0.3%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.2MiB | 69.7MiB | +0.4MiB (+0.6%) | n/a | stable |
| cli | configGetGatewayPort | 69.1MiB | 69.4MiB | +0.4MiB (+0.5%) | n/a | stable |
| mock hello | gateway RSS delta avg | 445.6MB | 269.1MB | -176.6MB (-39.6%) | n/a | improved |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 46.9MB | 0.0MB | ok |
| all 184 bundled plugins | 566.8MB | 519.9MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 381.6MB | 334.7MB | ok |
| agentsapi | 359.9MB | 313.0MB | ok |
| knowledge | 357.7MB | 310.8MB | ok |
| workboard | 349.6MB | 302.7MB | ok |
| active-memory | 348.2MB | 301.2MB | ok |
| policy | 338.6MB | 291.7MB | ok |
| muse | 332.3MB | 285.4MB | ok |
| telegram | 329.3MB | 282.4MB | ok |
| team-reports | 328.6MB | 281.7MB | ok |
| copilot | 328.5MB | 281.5MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 6650.8ms | 6732.0ms |
| default | process.bootstrap | 3741.9ms | 3760.2ms |
| default | cli.main.gateway-run-bootstrap | 1690.8ms | 1692.2ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1690.8ms | 1692.2ms |
| default | cli.command.config-ready | 1689.0ms | 1690.3ms |
| skipChannels | cli.main.gateway-run-parse | 6146.4ms | 6316.5ms |
| skipChannels | process.bootstrap | 3703.4ms | 3751.2ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1664.3ms | 1694.5ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1664.3ms | 1694.5ms |
| skipChannels | cli.command.config-ready | 1662.4ms | 1691.9ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 7312.5ms | 7418.8ms |
| preparedRuntimeCatalogStall | process.bootstrap | 4982.7ms | 5013.7ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3196.9ms | 3210.8ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3196.9ms | 3210.8ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3194.7ms | 3208.6ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7253.7ms | 7365.1ms |
| preparedRuntimeScaleOne | process.bootstrap | 4948.6ms | 4956.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3178.5ms | 3185.3ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3178.5ms | 3185.3ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3176.5ms | 3183.0ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7626.9ms | 7836.6ms |
| preparedRuntimeScaleMany | process.bootstrap | 5045.7ms | 5154.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3272.8ms | 3353.3ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3272.8ms | 3353.3ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3270.5ms | 3351.4ms |
| oneInternalHook | cli.main.gateway-run-parse | 6348.8ms | 6414.3ms |
| oneInternalHook | process.bootstrap | 3725.6ms | 3746.1ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1677.1ms | 1694.3ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1677.1ms | 1694.3ms |
| oneInternalHook | cli.command.config-ready | 1675.1ms | 1692.1ms |
| allInternalHooks | cli.main.gateway-run-parse | 6492.6ms | 6502.3ms |
| allInternalHooks | process.bootstrap | 3754.2ms | 3795.5ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1689.1ms | 1712.4ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1689.1ms | 1712.4ms |
| allInternalHooks | cli.command.config-ready | 1686.6ms | 1710.6ms |
| fiftyPlugins | cli.main.gateway-run-parse | 7906.8ms | 7913.2ms |
| fiftyPlugins | process.bootstrap | 5011.5ms | 5029.7ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3244.6ms | 3259.5ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3244.6ms | 3259.5ms |
| fiftyPlugins | cli.command.config-ready | 3242.4ms | 3257.7ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7373.8ms | 7377.7ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5172.0ms | 5186.2ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3341.5ms | 3365.5ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3341.5ms | 3365.5ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3339.7ms | 3362.9ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 21874.0ms | 0.411 | 1785.7MB | 2021.2MB | 235.6MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 21797.0ms | 0.413 | 1750.7MB | 2168.7MB | 418.0MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 22253.0ms | 0.360 | 1962.6MB | 2116.2MB | 153.6MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1044.6ms | 1047.1ms | 69.4MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 823.5ms | 842.7ms | 69.7MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 919.6ms | 924.0ms | 69.4MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 461.9ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 513.3ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -9.1% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.1ms | 2.1ms | 1000 | 20 | 2.3ms | -8.3% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.6ms | -9.2% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.4ms | 696 | 20 | 0.5ms | -6.0% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +4.7% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -8.3% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +1.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +4.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.5ms | 675 | 20 | 0.4ms | +19.8% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | -22.2% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | -9.4% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.4ms | 4.3ms | 256 | 20 | 4.3ms | +0.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

