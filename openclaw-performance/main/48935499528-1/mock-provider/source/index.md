# OpenClaw Source Performance

Generated: 2026-12-12T05:39:22.593Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 7604.0ms | 7727.3ms | 5909.3ms | 6895.3ms | n/a | 659.1ms | 1120.1MB | 1.424 |
| skipChannels | gateway, skip channels | 7692.6ms | 7736.9ms | 5912.1ms | 7098.0ms | n/a | 655.4ms | 1116.4MB | 1.434 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 9107.7ms | 9164.2ms | 7371.4ms | 8511.3ms | 9163.0ms | 654.4ms | 1173.3MB | 1.309 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 8993.2ms | 9032.6ms | 7321.2ms | 8460.6ms | n/a | 652.6ms | 1161.0MB | 1.224 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 9270.1ms | 9327.5ms | 7464.0ms | 8628.0ms | n/a | 658.3ms | 1165.3MB | 1.298 |
| oneInternalHook | gateway, one configured internal hook | 8198.0ms | 8510.2ms | 6260.0ms | 7426.4ms | n/a | 655.6ms | 1122.4MB | 1.412 |
| allInternalHooks | gateway, all internal hooks | 7877.3ms | 7918.3ms | 5925.9ms | 7126.9ms | n/a | 654.0ms | 1098.1MB | 1.406 |
| fiftyPlugins | gateway, 50 manifest plugins | 9491.9ms | 9504.8ms | 7490.6ms | 8965.6ms | n/a | 659.2ms | 1177.9MB | 1.264 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 8940.2ms | 8958.6ms | 7486.3ms | 8374.2ms | n/a | 656.1ms | 1123.5MB | 1.235 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1105.1MB | 1120.1MB | +15.0MB (+1.4%) | +22.4MB (+8.1%) | stable |
| gateway boot | skipChannels | 1098.7MB | 1116.4MB | +17.7MB (+1.6%) | -6.7MB (-2.4%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1137.4MB | 1173.3MB | +35.8MB (+3.1%) | +9.1MB (+3.1%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1134.6MB | 1161.0MB | +26.4MB (+2.3%) | +8.4MB (+2.8%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1153.4MB | 1165.3MB | +11.9MB (+1.0%) | -7.9MB (-2.6%) | stable |
| gateway boot | oneInternalHook | 1111.7MB | 1122.4MB | +10.8MB (+1.0%) | -7.4MB (-2.6%) | stable |
| gateway boot | allInternalHooks | 1103.6MB | 1098.1MB | -5.5MB (-0.5%) | -7.8MB (-2.8%) | stable |
| gateway boot | fiftyPlugins | 1155.1MB | 1177.9MB | +22.8MB (+2.0%) | +9.9MB (+3.3%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1113.5MB | 1123.5MB | +10.0MB (+0.9%) | +33.0MB (+11.5%) | stable |
| cli | gatewayHealthJsonWarmState | 69.3MiB | 69.2MiB | -0.1MiB (-0.2%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.3MiB | 69.2MiB | -0.1MiB (-0.1%) | n/a | stable |
| cli | configGetGatewayPort | 69.6MiB | 69.1MiB | -0.6MiB (-0.8%) | n/a | stable |
| mock hello | gateway RSS delta avg | 472.8MB | 445.6MB | -27.1MB (-5.7%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 47.0MB | 0.0MB | ok |
| all 184 bundled plugins | 566.9MB | 519.9MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 373.7MB | 326.7MB | ok |
| agentsapi | 362.2MB | 315.3MB | ok |
| knowledge | 355.8MB | 308.9MB | ok |
| active-memory | 348.8MB | 301.8MB | ok |
| workboard | 345.4MB | 298.4MB | ok |
| muse | 337.9MB | 290.9MB | ok |
| policy | 335.2MB | 288.2MB | ok |
| copilot | 329.4MB | 282.4MB | ok |
| telegram | 328.6MB | 281.6MB | ok |
| team-reports | 326.8MB | 279.8MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 7637.8ms | 7741.2ms |
| default | process.bootstrap | 4381.2ms | 4430.7ms |
| default | cli.main.gateway-run-bootstrap | 1997.4ms | 2015.1ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1997.4ms | 2015.1ms |
| default | cli.command.config-ready | 1995.5ms | 2012.5ms |
| skipChannels | cli.main.gateway-run-parse | 7070.0ms | 7110.2ms |
| skipChannels | process.bootstrap | 4384.2ms | 4388.7ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2005.7ms | 2011.9ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2005.7ms | 2011.9ms |
| skipChannels | cli.command.config-ready | 2003.4ms | 2009.8ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 8587.7ms | 8591.6ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5881.8ms | 5885.7ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3773.4ms | 3789.6ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3773.4ms | 3789.6ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3771.5ms | 3787.3ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 8507.6ms | 8549.6ms |
| preparedRuntimeScaleOne | process.bootstrap | 5841.9ms | 5847.4ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3755.5ms | 3768.0ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3755.5ms | 3768.0ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3753.4ms | 3766.0ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 8723.5ms | 8776.8ms |
| preparedRuntimeScaleMany | process.bootstrap | 5962.1ms | 5967.2ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3858.5ms | 3875.5ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3858.5ms | 3875.5ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3856.2ms | 3873.5ms |
| oneInternalHook | cli.main.gateway-run-parse | 7623.3ms | 7960.0ms |
| oneInternalHook | process.bootstrap | 4361.8ms | 4412.2ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2002.7ms | 2017.3ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2002.7ms | 2017.3ms |
| oneInternalHook | cli.command.config-ready | 2000.8ms | 2015.3ms |
| allInternalHooks | cli.main.gateway-run-parse | 7214.7ms | 7395.6ms |
| allInternalHooks | process.bootstrap | 4369.8ms | 4434.7ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2001.9ms | 2005.6ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2001.9ms | 2005.6ms |
| allInternalHooks | cli.command.config-ready | 2000.0ms | 2003.6ms |
| fiftyPlugins | cli.main.gateway-run-parse | 9132.3ms | 9138.0ms |
| fiftyPlugins | process.bootstrap | 5990.5ms | 6023.7ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3870.8ms | 3898.8ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3870.8ms | 3898.8ms |
| fiftyPlugins | cli.command.config-ready | 3869.0ms | 3896.7ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 8370.6ms | 8387.9ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5997.4ms | 6001.0ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3884.5ms | 3896.6ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3884.5ms | 3896.6ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3882.6ms | 3894.6ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 25421.0ms | 0.393 | 1697.0MB | 2105.1MB | 408.0MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 25128.0ms | 0.398 | 1692.0MB | 2143.5MB | 451.4MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 24840.0ms | 0.322 | 1695.3MB | 2172.7MB | 477.4MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1277.3ms | 1314.6ms | 69.2MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1007.1ms | 1013.4ms | 69.2MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1078.7ms | 1091.1ms | 69.1MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 513.3ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 490.2ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.1ms | -40.0% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.2ms | 2.3ms | 1000 | 20 | 2.2ms | +4.9% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.6ms | +6.4% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.5ms | 0.5ms | 696 | 20 | 0.5ms | -3.7% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +1.8% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +11.7% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -3.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +2.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.5ms | -18.5% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | +28.6% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | +14.1% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 2.9ms | 4.3ms | 256 | 20 | 4.3ms | -1.0% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

