# OpenClaw Source Performance

Generated: 2026-12-06T05:32:41.644Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6386.6ms | 6839.4ms | 5018.5ms | 5851.3ms | 6832.3ms | 530.2ms | 1092.4MB | 1.418 |
| skipChannels | gateway, skip channels | 6523.3ms | 6778.9ms | 4994.8ms | 6004.0ms | n/a | 525.0ms | 1077.7MB | 1.400 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 7772.9ms | 7875.1ms | 6292.6ms | 7411.6ms | n/a | 587.0ms | 1119.8MB | 1.320 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 7635.4ms | 7850.4ms | 6247.4ms | 7265.7ms | 7859.6ms | 522.5ms | 1125.7MB | 1.324 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 7802.5ms | 8100.0ms | 6169.5ms | 7199.0ms | 7777.3ms | 516.1ms | 1147.0MB | 1.309 |
| oneInternalHook | gateway, one configured internal hook | 6613.0ms | 6712.0ms | 4962.8ms | 5987.7ms | n/a | 524.9ms | 1096.9MB | 1.384 |
| allInternalHooks | gateway, all internal hooks | 6507.4ms | 6561.6ms | 4955.1ms | 5945.3ms | n/a | 517.1ms | 1099.2MB | 1.383 |
| fiftyPlugins | gateway, 50 manifest plugins | 8052.8ms | 8104.7ms | 6206.2ms | 7515.6ms | 8040.7ms | 516.6ms | 1160.7MB | 1.257 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7513.0ms | 7586.9ms | 6273.8ms | 7013.3ms | 7459.5ms | 526.0ms | 1102.5MB | 1.343 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1064.6MB | 1092.4MB | +27.8MB (+2.6%) | -16.8MB (-5.9%) | stable |
| gateway boot | skipChannels | 1050.2MB | 1077.7MB | +27.5MB (+2.6%) | -20.8MB (-7.3%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1103.4MB | 1119.8MB | +16.4MB (+1.5%) | +6.2MB (+2.2%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1095.8MB | 1125.7MB | +29.9MB (+2.7%) | +10.0MB (+3.5%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1109.6MB | 1147.0MB | +37.5MB (+3.4%) | 0.0MB (0.0%) | stable |
| gateway boot | oneInternalHook | 1061.7MB | 1096.9MB | +35.1MB (+3.3%) | -16.1MB (-5.7%) | stable |
| gateway boot | allInternalHooks | 1060.7MB | 1099.2MB | +38.5MB (+3.6%) | -12.9MB (-4.6%) | stable |
| gateway boot | fiftyPlugins | 1113.8MB | 1160.7MB | +46.9MB (+4.2%) | -3.0MB (-1.0%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1080.8MB | 1102.5MB | +21.7MB (+2.0%) | -7.8MB (-2.7%) | stable |
| cli | gatewayHealthJsonWarmState | 68.8MiB | 69.2MiB | +0.4MiB (+0.6%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.2MiB | 69.1MiB | -0.1MiB (-0.1%) | n/a | stable |
| cli | configGetGatewayPort | 69.3MiB | 69.1MiB | -0.3MiB (-0.4%) | n/a | stable |
| mock hello | gateway RSS delta avg | 349.4MB | 507.0MB | +157.6MB (+45.1%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 47.0MB | 0.0MB | ok |
| all 184 bundled plugins | 554.6MB | 507.6MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 372.5MB | 325.5MB | ok |
| agentsapi | 358.3MB | 311.3MB | ok |
| knowledge | 355.9MB | 308.9MB | ok |
| active-memory | 346.9MB | 299.9MB | ok |
| workboard | 345.6MB | 298.7MB | ok |
| muse | 337.5MB | 290.5MB | ok |
| policy | 336.7MB | 289.7MB | ok |
| clickclack | 336.6MB | 289.6MB | ok |
| telegram | 330.2MB | 283.3MB | ok |
| opencode | 327.4MB | 280.4MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 6588.8ms | 6795.6ms |
| default | process.bootstrap | 3669.5ms | 3989.4ms |
| default | cli.main.gateway-run-bootstrap | 1929.8ms | 2135.2ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1929.8ms | 2135.2ms |
| default | cli.command.config-ready | 1927.6ms | 2132.6ms |
| skipChannels | cli.main.gateway-run-parse | 6037.8ms | 6244.5ms |
| skipChannels | process.bootstrap | 3632.0ms | 3867.1ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1930.7ms | 2019.0ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1930.7ms | 2019.0ms |
| skipChannels | cli.command.config-ready | 1928.4ms | 2016.8ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 7175.1ms | 7257.7ms |
| preparedRuntimeCatalogStall | process.bootstrap | 4995.8ms | 5233.6ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3454.2ms | 3668.5ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3454.2ms | 3668.5ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3451.7ms | 3666.2ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7246.0ms | 7375.4ms |
| preparedRuntimeScaleOne | process.bootstrap | 4947.2ms | 5131.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3476.5ms | 3651.5ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3476.5ms | 3651.5ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3474.2ms | 3649.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7344.4ms | 7703.4ms |
| preparedRuntimeScaleMany | process.bootstrap | 4910.0ms | 5058.7ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3468.1ms | 3508.7ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3468.1ms | 3508.7ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3465.8ms | 3506.4ms |
| oneInternalHook | cli.main.gateway-run-parse | 6136.3ms | 6204.3ms |
| oneInternalHook | process.bootstrap | 3651.4ms | 3861.6ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1913.0ms | 2052.9ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1913.0ms | 2052.9ms |
| oneInternalHook | cli.command.config-ready | 1910.5ms | 2050.6ms |
| allInternalHooks | cli.main.gateway-run-parse | 6085.4ms | 6112.1ms |
| allInternalHooks | process.bootstrap | 3614.6ms | 3641.5ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1921.5ms | 1930.1ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1921.5ms | 1930.1ms |
| allInternalHooks | cli.command.config-ready | 1919.2ms | 1927.9ms |
| fiftyPlugins | cli.main.gateway-run-parse | 7838.2ms | 7917.8ms |
| fiftyPlugins | process.bootstrap | 4931.2ms | 5130.5ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3472.5ms | 3580.9ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3472.5ms | 3580.9ms |
| fiftyPlugins | cli.command.config-ready | 3470.1ms | 3575.1ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7032.0ms | 7035.6ms |
| fiftyStartupLazyPlugins | process.bootstrap | 4988.0ms | 5044.4ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3499.1ms | 3521.5ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3499.1ms | 3521.5ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3496.4ms | 3519.0ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 22567.0ms | 0.354 | 1754.8MB | 2272.4MB | 517.6MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 22367.0ms | 0.402 | 1744.3MB | 2249.1MB | 504.8MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 22266.0ms | 0.404 | 1745.3MB | 2244.0MB | 498.7MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1130.0ms | 1204.5ms | 69.2MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 771.6ms | 775.1ms | 69.1MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 843.1ms | 849.4ms | 69.1MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 47 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 475.7ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 442.1ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +11.1% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.0ms | 2.2ms | 1000 | 20 | 2.1ms | +3.0% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.5ms | 0.6ms | 250 | 20 | 0.6ms | -1.7% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.7ms | 696 | 20 | 0.5ms | +36.9% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | +19.3% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -3.9% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | +23.3% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | -1.8% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.6ms | -37.5% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | +3.2% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | +2.3% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.0ms | 4.0ms | 256 | 20 | 3.8ms | +3.9% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

