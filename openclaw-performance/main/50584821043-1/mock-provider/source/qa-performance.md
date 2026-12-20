# QA source performance

Status: **pass**

Target: `c367357bbc14fb2fa3a8936026aa60114062de19` · harness: `c367357bbc14fb2fa3a8936026aa60114062de19` · repeat: 3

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

Generated: 2026-12-20T05:38:21.609Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 8412.9ms | 8748.5ms | 6668.8ms | 7757.2ms | 8761.5ms | 83.4ms | 1028.5MB | 1.435 |
| skipChannels | gateway, skip channels | 8525.1ms | 8672.9ms | 6656.3ms | 8012.3ms | n/a | 85.0ms | 1064.5MB | 1.408 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 10056.8ms | 10201.2ms | 8154.1ms | 9476.1ms | 10069.2ms | 85.2ms | 1106.8MB | 1.215 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 10109.5ms | 10193.5ms | 8345.0ms | 9699.5ms | n/a | 85.3ms | 1101.2MB | 1.286 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 10363.4ms | 10621.3ms | 8429.4ms | 9835.7ms | 10634.6ms | 84.9ms | 1119.0MB | 1.258 |
| oneInternalHook | gateway, one configured internal hook | 8817.0ms | 8929.5ms | 6912.4ms | 8270.5ms | n/a | 86.6ms | 1071.1MB | 1.384 |
| allInternalHooks | gateway, all internal hooks | 8555.6ms | 8622.8ms | 6613.2ms | 7975.2ms | n/a | 83.2ms | 1072.3MB | 1.392 |
| fiftyPlugins | gateway, 50 manifest plugins | 10339.2ms | 10373.7ms | 8262.3ms | 9883.5ms | n/a | 85.8ms | 1138.0MB | 1.265 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 9911.3ms | 10529.5ms | 8461.5ms | 9460.4ms | 10542.3ms | 83.9ms | 1111.2MB | 1.250 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1091.1MB | 1028.5MB | -62.6MB (-5.7%) | -47.6MB (-15.3%) | stable |
| gateway boot | skipChannels | 1074.5MB | 1064.5MB | -9.9MB (-0.9%) | +41.3MB (+16.8%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1138.8MB | 1106.8MB | -31.9MB (-2.8%) | -3.4MB (-1.1%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1118.6MB | 1101.2MB | -17.4MB (-1.6%) | -11.3MB (-3.6%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1152.3MB | 1119.0MB | -33.3MB (-2.9%) | +1.1MB (+0.3%) | stable |
| gateway boot | oneInternalHook | 1064.5MB | 1071.1MB | +6.6MB (+0.6%) | +8.2MB (+2.9%) | stable |
| gateway boot | allInternalHooks | 1072.0MB | 1072.3MB | +0.3MB (+0.0%) | +38.6MB (+15.5%) | stable |
| gateway boot | fiftyPlugins | 1171.3MB | 1138.0MB | -33.3MB (-2.8%) | -33.7MB (-11.0%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1100.4MB | 1111.2MB | +10.9MB (+1.0%) | +16.0MB (+5.2%) | stable |
| cli | gatewayHealthJsonWarmState | 205.3MiB | 206.3MiB | +1.0MiB (+0.5%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 205.2MiB | 206.0MiB | +0.8MiB (+0.4%) | n/a | stable |
| cli | configGetGatewayPort | 270.6MiB | 270.7MiB | +0.1MiB (+0.0%) | n/a | stable |
| mock hello | gateway RSS delta avg | 868.1MB | 418.6MB | -449.5MB (-51.8%) | n/a | improved |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.0MB | 0.0MB | ok |
| all 184 bundled plugins | 598.1MB | 553.1MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 371.4MB | 326.4MB | ok |
| knowledge | 370.4MB | 325.5MB | ok |
| agentsapi | 361.7MB | 316.7MB | ok |
| policy | 351.4MB | 306.4MB | ok |
| team-reports | 348.7MB | 303.7MB | ok |
| active-memory | 342.3MB | 297.3MB | ok |
| muse | 341.4MB | 296.4MB | ok |
| crabbox | 339.9MB | 294.9MB | ok |
| beam | 339.0MB | 294.0MB | ok |
| admin-http-rpc | 336.7MB | 291.7MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 8544.7ms | 8798.3ms |
| default | process.bootstrap | 4998.4ms | 5111.3ms |
| default | cli.main.gateway-run-bootstrap | 2151.4ms | 2207.2ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2151.4ms | 2207.2ms |
| default | cli.command.config-ready | 2148.4ms | 2204.1ms |
| skipChannels | cli.main.gateway-run-parse | 7855.8ms | 7884.9ms |
| skipChannels | process.bootstrap | 5043.1ms | 5132.5ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2171.7ms | 2188.5ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2171.7ms | 2188.5ms |
| skipChannels | cli.command.config-ready | 2169.0ms | 2185.9ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 9488.6ms | 9575.4ms |
| preparedRuntimeCatalogStall | process.bootstrap | 6636.9ms | 6915.7ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 4072.6ms | 4448.1ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 4072.6ms | 4448.1ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 4069.8ms | 4446.0ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 9334.2ms | 9419.0ms |
| preparedRuntimeScaleOne | process.bootstrap | 6717.0ms | 6749.6ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 4125.0ms | 4159.6ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 4125.0ms | 4159.6ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 4122.4ms | 4156.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 9746.6ms | 9865.7ms |
| preparedRuntimeScaleMany | process.bootstrap | 6821.5ms | 6929.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 4277.7ms | 4362.1ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 4277.7ms | 4362.1ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 4274.7ms | 4359.5ms |
| oneInternalHook | cli.main.gateway-run-parse | 8028.5ms | 8267.5ms |
| oneInternalHook | process.bootstrap | 5253.0ms | 5351.0ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2211.8ms | 2368.4ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2211.8ms | 2368.4ms |
| oneInternalHook | cli.command.config-ready | 2209.5ms | 2366.1ms |
| allInternalHooks | cli.main.gateway-run-parse | 7783.9ms | 7833.2ms |
| allInternalHooks | process.bootstrap | 4974.7ms | 5029.9ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2132.0ms | 2169.1ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2132.0ms | 2169.1ms |
| allInternalHooks | cli.command.config-ready | 2129.7ms | 2166.5ms |
| fiftyPlugins | cli.main.gateway-run-parse | 9865.4ms | 9874.4ms |
| fiftyPlugins | process.bootstrap | 6700.9ms | 6764.8ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 4215.2ms | 4253.3ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4215.2ms | 4253.3ms |
| fiftyPlugins | cli.command.config-ready | 4212.7ms | 4250.9ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 9143.0ms | 9727.6ms |
| fiftyStartupLazyPlugins | process.bootstrap | 6941.4ms | 7365.0ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 4444.5ms | 4634.9ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4444.5ms | 4634.9ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 4441.5ms | 4631.6ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 23853.0ms | 0.377 | 1701.5MB | 2098.9MB | 397.4MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 23587.0ms | 0.339 | 1680.8MB | 2097.2MB | 416.4MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 23473.0ms | 0.341 | 1670.2MB | 2112.3MB | 442.1MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1183.2ms | 1197.9ms | 206.3MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1032.5ms | 1049.0ms | 206.0MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1130.4ms | 1158.3ms | 270.7MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 552.0ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 657.2ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.1ms | -49.2% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.2ms | 2.6ms | 1000 | 20 | 2.9ms | -8.3% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.7ms | 250 | 20 | 0.8ms | -16.1% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.5ms | 0.5ms | 696 | 20 | 0.7ms | -23.3% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -33.5% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -27.7% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -29.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -27.8% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.6ms | -29.7% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.1ms | -32.8% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.4ms | 256 | 20 | 0.3ms | +22.6% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.0ms | 3.6ms | 256 | 20 | 6.4ms | -44.4% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

