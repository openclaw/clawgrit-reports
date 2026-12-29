# QA source performance

Status: **pass**

Target: `c21db19c0c9e695f5d3846760aee3dfd69a9f5b6` · harness: `c21db19c0c9e695f5d3846760aee3dfd69a9f5b6` · repeat: 3

Source probes are advisory diagnostics, not acceptance baselines for the performance pack.

Raw measurements retain their workload owner's schema and units. Historical measurements are not relabeled or mixed into this QA record.

| Probe | Status | Raw evidence |
| --- | --- | --- |
| gateway-cpu | pass | `gateway-cpu/gateway-startup-bench.json`, `gateway-cpu/summary.json` |
| extension-memory | pass | `extension-memory.json` |
| mock-hello-1 | pass | `mock-hello/run-001/qa-suite-summary.json` |
| mock-hello-2 | pass | `mock-hello/run-002/qa-suite-summary.json` |
| mock-hello-3 | pass | `mock-hello/run-003/qa-suite-summary.json` |
| cli-startup | pass | `cli-startup.json` |
| sqlite-perf-smoke | pass | `sqlite-perf-smoke.json` |
| source-summary | pass | `source-details.md` |


The workflow artifact contains raw samples and probe logs; the native JSON report includes the raw result records.
# OpenClaw Source Performance

Generated: 2026-12-29T05:43:15.359Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6805.3ms | 6880.5ms | 5424.5ms | 6233.2ms | n/a | 69.6ms | 1090.7MB | 1.330 |
| skipChannels | gateway, skip channels | 6677.5ms | 6968.4ms | 5327.4ms | 6278.7ms | n/a | 71.1ms | 1069.9MB | 1.386 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 7645.1ms | 7827.5ms | 6314.1ms | 7330.5ms | n/a | 70.4ms | 1118.7MB | 1.320 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 7912.2ms | 7954.2ms | 6532.5ms | 7572.2ms | 7927.6ms | 73.3ms | 1129.6MB | 1.265 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 8148.8ms | 8179.3ms | 6581.9ms | 7708.1ms | n/a | 70.6ms | 1133.8MB | 1.345 |
| oneInternalHook | gateway, one configured internal hook | 6451.7ms | 6469.9ms | 5100.8ms | 6018.1ms | n/a | 68.0ms | 1075.4MB | 1.410 |
| allInternalHooks | gateway, all internal hooks | 6704.8ms | 6737.6ms | 5213.5ms | 6185.5ms | n/a | 70.6ms | 1088.5MB | 1.361 |
| fiftyPlugins | gateway, 50 manifest plugins | 8020.9ms | 8137.2ms | 6459.8ms | 7699.4ms | n/a | 68.2ms | 1159.9MB | 1.352 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 7858.9ms | 7911.0ms | 6634.0ms | 7392.7ms | n/a | 70.6ms | 1097.7MB | 1.310 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1074.2MB | 1090.7MB | +16.5MB (+1.5%) | +34.6MB (+11.9%) | stable |
| gateway boot | skipChannels | 1072.7MB | 1069.9MB | -2.8MB (-0.3%) | +1.6MB (+0.5%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1133.9MB | 1118.7MB | -15.2MB (-1.3%) | +5.9MB (+1.9%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1150.7MB | 1129.6MB | -21.1MB (-1.8%) | -4.7MB (-1.5%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1155.1MB | 1133.8MB | -21.3MB (-1.8%) | +0.6MB (+0.2%) | stable |
| gateway boot | oneInternalHook | 1064.7MB | 1075.4MB | +10.7MB (+1.0%) | +1.6MB (+0.5%) | stable |
| gateway boot | allInternalHooks | 1126.3MB | 1088.5MB | -37.9MB (-3.4%) | +1.9MB (+0.6%) | stable |
| gateway boot | fiftyPlugins | 1166.4MB | 1159.9MB | -6.5MB (-0.6%) | +0.8MB (+0.3%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1098.8MB | 1097.7MB | -1.0MB (-0.1%) | +0.8MB (+0.3%) | stable |
| cli | gatewayHealthJsonWarmState | 206.4MiB | 211.5MiB | +5.1MiB (+2.5%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 204.9MiB | 207.5MiB | +2.5MiB (+1.2%) | n/a | stable |
| cli | configGetGatewayPort | 272.8MiB | 272.1MiB | -0.7MiB (-0.3%) | n/a | stable |
| mock hello | gateway RSS delta avg | 740.9MB | 416.1MB | -324.8MB (-43.8%) | n/a | improved |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.0MB | 0.0MB | ok |
| all 185 bundled plugins | 572.8MB | 527.8MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| knowledge | 374.7MB | 329.7MB | ok |
| voice-call | 373.1MB | 328.1MB | ok |
| agentsapi | 367.0MB | 322.0MB | ok |
| admin-http-rpc | 355.0MB | 310.0MB | ok |
| crabbox | 351.4MB | 306.5MB | ok |
| muse | 351.1MB | 306.1MB | ok |
| workboard | 349.0MB | 304.0MB | ok |
| team-reports | 347.8MB | 302.8MB | ok |
| active-memory | 347.5MB | 302.5MB | ok |
| beam | 346.8MB | 301.8MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 6854.9ms | 6967.6ms |
| default | process.bootstrap | 3989.1ms | 4065.8ms |
| default | cli.main.gateway-run-bootstrap | 1681.5ms | 1727.1ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1681.5ms | 1727.1ms |
| default | cli.command.config-ready | 1667.9ms | 1725.2ms |
| skipChannels | cli.main.gateway-run-parse | 6069.9ms | 6511.6ms |
| skipChannels | process.bootstrap | 3950.9ms | 4068.3ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1707.2ms | 1775.5ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1707.2ms | 1775.5ms |
| skipChannels | cli.command.config-ready | 1696.3ms | 1764.8ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 7096.4ms | 7167.6ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5011.9ms | 5106.4ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3104.6ms | 3117.8ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3104.6ms | 3117.8ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3102.7ms | 3116.0ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 7378.2ms | 7434.4ms |
| preparedRuntimeScaleOne | process.bootstrap | 5180.7ms | 5203.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3239.9ms | 3258.7ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3239.9ms | 3258.7ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3237.9ms | 3256.9ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 7619.8ms | 7697.4ms |
| preparedRuntimeScaleMany | process.bootstrap | 5265.9ms | 5289.0ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3334.5ms | 3342.6ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3334.5ms | 3342.6ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3332.3ms | 3340.9ms |
| oneInternalHook | cli.main.gateway-run-parse | 5963.3ms | 5966.2ms |
| oneInternalHook | process.bootstrap | 3770.1ms | 3811.5ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1618.9ms | 1644.2ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1618.9ms | 1644.2ms |
| oneInternalHook | cli.command.config-ready | 1617.1ms | 1634.1ms |
| allInternalHooks | cli.main.gateway-run-parse | 6189.1ms | 6289.0ms |
| allInternalHooks | process.bootstrap | 3867.7ms | 3965.8ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1661.2ms | 1698.9ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1661.2ms | 1698.9ms |
| allInternalHooks | cli.command.config-ready | 1651.1ms | 1688.8ms |
| fiftyPlugins | cli.main.gateway-run-parse | 7698.4ms | 7801.9ms |
| fiftyPlugins | process.bootstrap | 5170.8ms | 5178.2ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3244.3ms | 3281.4ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3244.3ms | 3281.4ms |
| fiftyPlugins | cli.command.config-ready | 3242.5ms | 3279.5ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 7411.2ms | 7420.7ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5301.9ms | 5428.6ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3340.4ms | 3424.3ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3340.4ms | 3424.3ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3326.9ms | 3411.3ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 18506.0ms | 0.270 | 1904.4MB | 2173.7MB | 269.3MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 18760.0ms | 0.373 | 1661.6MB | 2145.4MB | 483.8MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 18791.0ms | 0.373 | 1659.6MB | 2154.9MB | 495.3MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 904.5ms | 966.5ms | 211.5MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 765.1ms | 777.0ms | 207.5MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 872.8ms | 935.8ms | 272.1MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 43 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 428.3ms |
| baseline | v2 | smoke | 3.53.4 | 43 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 674.7ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -40.9% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 1.8ms | 1.9ms | 1000 | 20 | 2.9ms | -34.1% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.5ms | 0.5ms | 250 | 20 | 0.8ms | -36.7% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.4ms | 696 | 20 | 0.7ms | -41.0% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.1ms | 0.1ms | 100 | 20 | 0.2ms | -35.9% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -45.2% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.1ms | 100 | 20 | 0.2ms | -43.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.1ms | 0.1ms | 100 | 20 | 0.2ms | -43.6% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.3ms | 0.3ms | 675 | 20 | 0.6ms | -46.1% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.1ms | -61.1% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.4ms | -48.9% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 2.2ms | 3.4ms | 256 | 20 | 5.9ms | -42.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

