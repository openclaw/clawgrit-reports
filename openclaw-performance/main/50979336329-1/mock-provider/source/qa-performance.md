# QA source performance

Status: **pass**

Target: `2cf102d83d52b250e5144879ffe7c2e44ede46d2` · harness: `2cf102d83d52b250e5144879ffe7c2e44ede46d2` · repeat: 3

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

Generated: 2026-12-22T05:43:16.287Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 9386.8ms | 9395.4ms | 7503.1ms | 8572.9ms | n/a | 94.0ms | 1044.6MB | 1.390 |
| skipChannels | gateway, skip channels | 9505.3ms | 9510.5ms | 7507.5ms | 8895.0ms | n/a | 96.1ms | 1014.2MB | 1.378 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 11235.2ms | 11289.7ms | 9256.9ms | 10769.3ms | n/a | 93.4ms | 1107.4MB | 1.335 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 11278.0ms | 11398.7ms | 9237.1ms | 10749.7ms | 11424.1ms | 93.5ms | 1089.8MB | 1.338 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 11705.2ms | 11707.9ms | 9381.2ms | 10945.9ms | 11717.8ms | 94.8ms | 1113.8MB | 1.297 |
| oneInternalHook | gateway, one configured internal hook | 9450.7ms | 9611.6ms | 7449.0ms | 8816.5ms | 9623.4ms | 97.4ms | 1037.6MB | 1.377 |
| allInternalHooks | gateway, all internal hooks | 9587.6ms | 9598.9ms | 7463.7ms | 8875.7ms | n/a | 91.6ms | 1039.2MB | 1.460 |
| fiftyPlugins | gateway, 50 manifest plugins | 11600.2ms | 11710.1ms | 9307.4ms | 11109.9ms | 11720.8ms | 94.2ms | 1123.2MB | 1.297 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 11060.7ms | 11109.0ms | 9293.2ms | 10353.5ms | 11095.2ms | 94.6ms | 1061.2MB | 1.356 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1080.8MB | 1044.6MB | -36.2MB (-3.4%) | -14.2MB (-4.5%) | stable |
| gateway boot | skipChannels | 1070.2MB | 1014.2MB | -56.0MB (-5.2%) | -32.2MB (-11.5%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1114.0MB | 1107.4MB | -6.6MB (-0.6%) | +12.7MB (+4.1%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1126.4MB | 1089.8MB | -36.6MB (-3.2%) | +13.7MB (+4.4%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1111.2MB | 1113.8MB | +2.6MB (+0.2%) | -43.8MB (-13.7%) | stable |
| gateway boot | oneInternalHook | 1062.9MB | 1037.6MB | -25.3MB (-2.4%) | +0.7MB (+0.3%) | stable |
| gateway boot | allInternalHooks | 1077.3MB | 1039.2MB | -38.0MB (-3.5%) | 0.0MB (0.0%) | stable |
| gateway boot | fiftyPlugins | 1149.5MB | 1123.2MB | -26.3MB (-2.3%) | -0.4MB (-0.1%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1086.3MB | 1061.2MB | -25.2MB (-2.3%) | -7.2MB (-2.3%) | stable |
| cli | gatewayHealthJsonWarmState | 205.9MiB | 205.9MiB | -0.0MiB (-0.0%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 205.5MiB | 205.4MiB | -0.1MiB (-0.0%) | n/a | stable |
| cli | configGetGatewayPort | 271.3MiB | 271.1MiB | -0.2MiB (-0.1%) | n/a | stable |
| mock hello | gateway RSS delta avg | 456.8MB | 435.4MB | -21.4MB (-4.7%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.0MB | 0.0MB | ok |
| all 184 bundled plugins | 595.2MB | 550.2MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 370.6MB | 325.7MB | ok |
| knowledge | 370.4MB | 325.4MB | ok |
| agentsapi | 363.8MB | 318.8MB | ok |
| team-reports | 348.2MB | 303.3MB | ok |
| muse | 347.5MB | 302.5MB | ok |
| active-memory | 345.7MB | 300.7MB | ok |
| crabbox | 341.9MB | 296.9MB | ok |
| beam | 337.4MB | 292.4MB | ok |
| policy | 337.3MB | 292.3MB | ok |
| admin-http-rpc | 336.8MB | 291.8MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 9352.5ms | 9566.6ms |
| default | process.bootstrap | 5646.2ms | 5663.1ms |
| default | cli.main.gateway-run-bootstrap | 2344.5ms | 2357.9ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2344.5ms | 2357.9ms |
| default | cli.command.config-ready | 2340.9ms | 2355.0ms |
| skipChannels | cli.main.gateway-run-parse | 8824.1ms | 9174.8ms |
| skipChannels | process.bootstrap | 5637.1ms | 5664.4ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2346.6ms | 2356.1ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2346.6ms | 2356.1ms |
| skipChannels | cli.command.config-ready | 2343.4ms | 2353.4ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 10545.9ms | 10600.3ms |
| preparedRuntimeCatalogStall | process.bootstrap | 7482.8ms | 7547.9ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 4714.0ms | 4728.7ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 4714.0ms | 4728.7ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 4711.3ms | 4725.8ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 10442.5ms | 10602.2ms |
| preparedRuntimeScaleOne | process.bootstrap | 7494.9ms | 7505.1ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 4706.8ms | 4719.9ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 4706.8ms | 4719.9ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 4704.2ms | 4717.1ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 10917.3ms | 10929.2ms |
| preparedRuntimeScaleMany | process.bootstrap | 7586.4ms | 7602.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 4805.9ms | 4829.6ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 4805.9ms | 4829.6ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 4802.5ms | 4826.5ms |
| oneInternalHook | cli.main.gateway-run-parse | 8757.9ms | 8862.3ms |
| oneInternalHook | process.bootstrap | 5630.9ms | 5636.9ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2383.8ms | 2411.6ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2383.8ms | 2411.6ms |
| oneInternalHook | cli.command.config-ready | 2380.5ms | 2408.5ms |
| allInternalHooks | cli.main.gateway-run-parse | 8770.2ms | 8778.1ms |
| allInternalHooks | process.bootstrap | 5603.2ms | 5628.2ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2377.7ms | 2394.7ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2377.7ms | 2394.7ms |
| allInternalHooks | cli.command.config-ready | 2374.8ms | 2391.4ms |
| fiftyPlugins | cli.main.gateway-run-parse | 11021.6ms | 11157.1ms |
| fiftyPlugins | process.bootstrap | 7543.8ms | 7567.7ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 4780.4ms | 4805.9ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4780.4ms | 4805.9ms |
| fiftyPlugins | cli.command.config-ready | 4777.6ms | 4803.2ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 10246.4ms | 10283.6ms |
| fiftyStartupLazyPlugins | process.bootstrap | 7544.2ms | 7544.7ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 4786.6ms | 4794.6ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4786.6ms | 4794.6ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 4783.7ms | 4791.8ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 27160.0ms | 0.368 | 1717.2MB | 2128.4MB | 411.2MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 27060.0ms | 0.333 | 1724.6MB | 2211.4MB | 486.9MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 26781.0ms | 0.373 | 1717.0MB | 2125.2MB | 408.2MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1391.4ms | 1504.4ms | 205.9MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1083.0ms | 1194.7ms | 205.4MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1219.5ms | 1260.4ms | 271.1MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 696.8ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 476.0ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.1ms | 0.1ms | 13 | 20 | 0.0ms | +109.1% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 3.0ms | 3.1ms | 1000 | 20 | 2.2ms | +41.2% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.8ms | 0.9ms | 250 | 20 | 0.6ms | +46.3% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.6ms | 0.7ms | 696 | 20 | 0.5ms | +59.3% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +20.5% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.3ms | 100 | 20 | 0.2ms | +34.4% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +10.8% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +29.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.6ms | 675 | 20 | 0.5ms | +13.4% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | +13.9% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.2ms | +41.4% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.8ms | 4.4ms | 256 | 20 | 4.2ms | +4.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

