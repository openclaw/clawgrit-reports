# QA source performance

Status: **pass**

Target: `956f60bc86bce3cc7dd1e753c5732be2167934b4` · harness: `956f60bc86bce3cc7dd1e753c5732be2167934b4` · repeat: 3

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

Generated: 2027-01-01T05:45:33.659Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 10848.4ms | 10923.7ms | 8710.8ms | 9884.7ms | 10945.3ms | 104.2ms | 1083.6MB | 1.387 |
| skipChannels | gateway, skip channels | 10892.9ms | 10929.8ms | 8664.1ms | 10208.5ms | n/a | 101.7ms | 1076.7MB | 1.377 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 12911.9ms | 13058.3ms | 10670.3ms | 12327.2ms | n/a | 102.3ms | 1149.9MB | 1.240 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 12945.5ms | 13053.8ms | 10759.3ms | 12358.1ms | n/a | 107.4ms | 1141.1MB | 1.245 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 13613.3ms | 13618.8ms | 11139.3ms | 12851.5ms | n/a | 107.0ms | 1157.9MB | 1.254 |
| oneInternalHook | gateway, one configured internal hook | 11104.7ms | 11143.0ms | 8711.2ms | 10196.4ms | 11086.0ms | 104.2ms | 1090.9MB | 1.359 |
| allInternalHooks | gateway, all internal hooks | 10957.8ms | 10981.2ms | 8651.9ms | 10087.3ms | n/a | 103.0ms | 1089.5MB | 1.372 |
| fiftyPlugins | gateway, 50 manifest plugins | 13356.9ms | 13457.0ms | 10807.3ms | 12785.0ms | n/a | 106.6ms | 1168.0MB | 1.279 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 12687.0ms | 12936.4ms | 10857.3ms | 12010.0ms | 12955.5ms | 102.9ms | 1097.0MB | 1.262 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1091.1MB | 1083.6MB | -7.6MB (-0.7%) | -0.6MB (-0.2%) | stable |
| gateway boot | skipChannels | 1085.5MB | 1076.7MB | -8.9MB (-0.8%) | -6.3MB (-2.1%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1143.8MB | 1149.9MB | +6.1MB (+0.5%) | -20.9MB (-6.7%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1123.9MB | 1141.1MB | +17.3MB (+1.5%) | -18.8MB (-6.0%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1181.8MB | 1157.9MB | -23.9MB (-2.0%) | -0.9MB (-0.3%) | stable |
| gateway boot | oneInternalHook | 1066.6MB | 1090.9MB | +24.3MB (+2.3%) | +0.5MB (+0.2%) | stable |
| gateway boot | allInternalHooks | 1081.7MB | 1089.5MB | +7.8MB (+0.7%) | -15.7MB (-5.0%) | stable |
| gateway boot | fiftyPlugins | 1180.5MB | 1168.0MB | -12.6MB (-1.1%) | +0.1MB (+0.0%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1099.2MB | 1097.0MB | -2.1MB (-0.2%) | +0.1MB (+0.0%) | stable |
| cli | gatewayHealthJsonWarmState | 205.9MiB | 212.0MiB | +6.1MiB (+3.0%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 206.5MiB | 207.6MiB | +1.1MiB (+0.5%) | n/a | stable |
| cli | configGetGatewayPort | 274.5MiB | 275.0MiB | +0.4MiB (+0.2%) | n/a | stable |
| mock hello | gateway RSS delta avg | 786.8MB | 512.6MB | -274.3MB (-34.9%) | n/a | improved |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.1MB | 0.0MB | ok |
| all 185 bundled plugins | 576.8MB | 531.7MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 377.9MB | 332.8MB | ok |
| agentsapi | 371.8MB | 326.7MB | ok |
| knowledge | 371.5MB | 326.4MB | ok |
| muse | 367.0MB | 321.9MB | ok |
| policy | 356.3MB | 311.2MB | ok |
| admin-http-rpc | 353.5MB | 308.4MB | ok |
| workboard | 352.1MB | 307.0MB | ok |
| active-memory | 348.6MB | 303.5MB | ok |
| beam | 345.6MB | 300.5MB | ok |
| team-reports | 344.4MB | 299.3MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 10826.1ms | 10843.5ms |
| default | process.bootstrap | 6621.1ms | 6625.4ms |
| default | cli.main.gateway-run-bootstrap | 2817.2ms | 2820.3ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2817.2ms | 2820.3ms |
| default | cli.command.config-ready | 2814.2ms | 2817.4ms |
| skipChannels | cli.main.gateway-run-parse | 10030.3ms | 10052.7ms |
| skipChannels | process.bootstrap | 6554.8ms | 6563.8ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2788.4ms | 2796.5ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2788.4ms | 2796.5ms |
| skipChannels | cli.command.config-ready | 2785.6ms | 2793.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 12080.1ms | 12150.9ms |
| preparedRuntimeCatalogStall | process.bootstrap | 8627.9ms | 8631.2ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 5350.9ms | 5371.0ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 5350.9ms | 5371.0ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 5347.7ms | 5367.9ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 12205.3ms | 12258.2ms |
| preparedRuntimeScaleOne | process.bootstrap | 8702.6ms | 8732.3ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 5390.4ms | 5421.3ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 5390.4ms | 5421.3ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 5387.2ms | 5418.2ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 12810.3ms | 12816.2ms |
| preparedRuntimeScaleMany | process.bootstrap | 9021.0ms | 9041.2ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 5650.7ms | 5683.2ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 5650.7ms | 5683.2ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 5647.3ms | 5679.9ms |
| oneInternalHook | cli.main.gateway-run-parse | 10099.1ms | 10112.8ms |
| oneInternalHook | process.bootstrap | 6645.6ms | 6677.8ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2834.3ms | 2854.4ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2834.3ms | 2854.4ms |
| oneInternalHook | cli.command.config-ready | 2831.3ms | 2851.1ms |
| allInternalHooks | cli.main.gateway-run-parse | 10065.3ms | 10065.8ms |
| allInternalHooks | process.bootstrap | 6559.5ms | 6567.7ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2785.5ms | 2806.3ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2785.5ms | 2806.3ms |
| allInternalHooks | cli.command.config-ready | 2782.4ms | 2803.4ms |
| fiftyPlugins | cli.main.gateway-run-parse | 12644.3ms | 12849.1ms |
| fiftyPlugins | process.bootstrap | 8778.2ms | 8850.9ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 5506.5ms | 5532.9ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5506.5ms | 5532.9ms |
| fiftyPlugins | cli.command.config-ready | 5503.3ms | 5529.7ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 11800.3ms | 11900.1ms |
| fiftyStartupLazyPlugins | process.bootstrap | 8833.8ms | 8858.3ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 5548.8ms | 5565.4ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5548.8ms | 5565.4ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 5545.7ms | 5561.8ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 30743.0ms | 0.390 | 1703.2MB | 2183.8MB | 480.6MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 30172.0ms | 0.398 | 1701.2MB | 2195.7MB | 494.5MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 29849.0ms | 0.402 | 1691.2MB | 2253.7MB | 562.5MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1771.7ms | 2156.3ms | 212.0MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1305.0ms | 1319.4ms | 207.6MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1494.4ms | 1508.2ms | 275.0MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 690.6ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 709.5ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -12.2% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.8ms | 4.9ms | 1000 | 20 | 3.0ms | +60.2% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.9ms | 0.9ms | 250 | 20 | 0.8ms | +6.1% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.6ms | 0.7ms | 696 | 20 | 0.7ms | -8.3% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -5.0% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.3ms | -4.2% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -1.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.3ms | -4.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.6ms | 675 | 20 | 0.7ms | -4.0% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.1ms | 0.1ms | 64 | 20 | 0.1ms | -36.8% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.3ms | -0.3% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 4.1ms | 6.4ms | 256 | 20 | 8.8ms | -27.3% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

