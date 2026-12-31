# QA source performance

Status: **pass**

Target: `05a9cf4f2fd3f613692eb3cf1ef717946f6f0e23` · harness: `05a9cf4f2fd3f613692eb3cf1ef717946f6f0e23` · repeat: 3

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

Generated: 2026-12-31T05:53:15.704Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 11390.2ms | 11587.2ms | 9126.6ms | 10414.1ms | 11605.8ms | 115.1ms | 1091.1MB | 1.330 |
| skipChannels | gateway, skip channels | 11283.3ms | 11396.8ms | 8929.5ms | 10521.5ms | 11252.2ms | 113.3ms | 1085.5MB | 1.335 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 13265.5ms | 13384.2ms | 10904.5ms | 12606.5ms | n/a | 108.3ms | 1143.8MB | 1.282 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 13325.1ms | 13393.8ms | 11010.1ms | 12726.4ms | n/a | 109.7ms | 1123.9MB | 1.276 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 13708.4ms | 14033.1ms | 11224.5ms | 12980.4ms | 14000.3ms | 109.7ms | 1181.8MB | 1.283 |
| oneInternalHook | gateway, one configured internal hook | 11194.6ms | 11390.7ms | 8933.3ms | 10446.3ms | n/a | 111.6ms | 1066.6MB | 1.347 |
| allInternalHooks | gateway, all internal hooks | 11349.3ms | 11462.3ms | 8872.7ms | 10413.7ms | 11420.8ms | 106.9ms | 1081.7MB | 1.334 |
| fiftyPlugins | gateway, 50 manifest plugins | 13832.9ms | 13991.2ms | 11109.5ms | 13154.4ms | 14025.0ms | 108.2ms | 1180.5MB | 1.287 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 13272.2ms | 13294.6ms | 11314.1ms | 12475.9ms | 13309.4ms | 111.3ms | 1099.2MB | 1.291 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1081.9MB | 1091.1MB | +9.3MB (+0.9%) | -30.7MB (-9.4%) | stable |
| gateway boot | skipChannels | 1071.6MB | 1085.5MB | +13.9MB (+1.3%) | +9.1MB (+3.1%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1141.1MB | 1143.8MB | +2.8MB (+0.2%) | +36.0MB (+12.9%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1140.0MB | 1123.9MB | -16.1MB (-1.4%) | +24.5MB (+8.5%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1166.3MB | 1181.8MB | +15.4MB (+1.3%) | +1.2MB (+0.4%) | stable |
| gateway boot | oneInternalHook | 1070.5MB | 1066.6MB | -3.9MB (-0.4%) | +5.9MB (+2.0%) | stable |
| gateway boot | allInternalHooks | 1088.3MB | 1081.7MB | -6.6MB (-0.6%) | +18.5MB (+6.3%) | stable |
| gateway boot | fiftyPlugins | 1191.2MB | 1180.5MB | -10.7MB (-0.9%) | +3.9MB (+1.2%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1097.8MB | 1099.2MB | +1.4MB (+0.1%) | +3.8MB (+1.2%) | stable |
| cli | gatewayHealthJsonWarmState | 211.7MiB | 205.9MiB | -5.8MiB (-2.7%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 207.0MiB | 206.5MiB | -0.4MiB (-0.2%) | n/a | stable |
| cli | configGetGatewayPort | 272.9MiB | 274.5MiB | +1.6MiB (+0.6%) | n/a | stable |
| mock hello | gateway RSS delta avg | 476.1MB | 786.8MB | +310.8MB (+65.3%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.0MB | 0.0MB | ok |
| all 185 bundled plugins | 569.5MB | 524.5MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| knowledge | 374.3MB | 329.3MB | ok |
| voice-call | 371.3MB | 326.4MB | ok |
| agentsapi | 368.9MB | 323.9MB | ok |
| policy | 356.2MB | 311.2MB | ok |
| admin-http-rpc | 354.2MB | 309.3MB | ok |
| workboard | 351.1MB | 306.1MB | ok |
| muse | 349.5MB | 304.6MB | ok |
| active-memory | 347.5MB | 302.5MB | ok |
| beam | 347.5MB | 302.5MB | ok |
| team-reports | 346.8MB | 301.8MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 11373.6ms | 11383.5ms |
| default | process.bootstrap | 6928.9ms | 6947.0ms |
| default | cli.main.gateway-run-bootstrap | 2931.0ms | 2932.9ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2931.0ms | 2932.9ms |
| default | cli.command.config-ready | 2928.5ms | 2929.8ms |
| skipChannels | cli.main.gateway-run-parse | 10292.8ms | 10375.3ms |
| skipChannels | process.bootstrap | 6782.8ms | 6975.7ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2880.9ms | 2971.9ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2880.9ms | 2971.9ms |
| skipChannels | cli.command.config-ready | 2877.8ms | 2968.3ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 12430.6ms | 12564.5ms |
| preparedRuntimeCatalogStall | process.bootstrap | 8860.2ms | 8905.0ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 5493.4ms | 5511.2ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 5493.4ms | 5511.2ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 5490.3ms | 5508.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 12513.4ms | 12522.5ms |
| preparedRuntimeScaleOne | process.bootstrap | 8936.5ms | 8965.0ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 5510.3ms | 5570.1ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 5510.3ms | 5570.1ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 5507.6ms | 5567.2ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 12855.2ms | 13177.7ms |
| preparedRuntimeScaleMany | process.bootstrap | 9100.3ms | 9197.0ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 5664.2ms | 5809.8ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 5664.2ms | 5809.8ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 5660.6ms | 5806.6ms |
| oneInternalHook | cli.main.gateway-run-parse | 10302.4ms | 10302.8ms |
| oneInternalHook | process.bootstrap | 6795.7ms | 6878.7ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2905.5ms | 2915.9ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2905.5ms | 2915.9ms |
| oneInternalHook | cli.command.config-ready | 2902.5ms | 2912.9ms |
| allInternalHooks | cli.main.gateway-run-parse | 10409.6ms | 10435.9ms |
| allInternalHooks | process.bootstrap | 6716.3ms | 6827.1ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2879.0ms | 2880.5ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2879.0ms | 2880.5ms |
| allInternalHooks | cli.command.config-ready | 2876.1ms | 2877.5ms |
| fiftyPlugins | cli.main.gateway-run-parse | 13270.0ms | 13315.1ms |
| fiftyPlugins | process.bootstrap | 9052.2ms | 9124.2ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 5651.3ms | 5705.2ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5651.3ms | 5705.2ms |
| fiftyPlugins | cli.command.config-ready | 5648.2ms | 5702.0ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 12223.2ms | 12344.4ms |
| fiftyStartupLazyPlugins | process.bootstrap | 9181.8ms | 9250.4ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 5710.4ms | 5802.0ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5710.4ms | 5802.0ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 5707.1ms | 5798.7ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 29911.0ms | 0.568 | 1687.1MB | 2669.6MB | 982.4MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 29544.0ms | 0.575 | 1711.3MB | 2607.7MB | 896.4MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 30546.0ms | 0.360 | 1690.5MB | 2172.2MB | 481.7MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1756.5ms | 1783.1ms | 205.9MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1331.0ms | 1496.2ms | 206.5MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1560.3ms | 1566.0ms | 274.5MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 709.5ms |
| baseline | v2 | smoke | 3.53.4 | 43 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 697.4ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.1ms | -9.3% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.8ms | 3.0ms | 1000 | 20 | 2.8ms | +7.0% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.8ms | 0.8ms | 250 | 20 | 0.8ms | +1.7% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.7ms | 0.7ms | 696 | 20 | 0.7ms | +2.7% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.3ms | 100 | 20 | 0.2ms | +12.4% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.3ms | +3.4% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +4.6% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.3ms | 100 | 20 | 0.2ms | +4.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.7ms | 675 | 20 | 0.6ms | +5.2% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.1ms | 0.1ms | 64 | 20 | 0.1ms | +30.1% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.3ms | +2.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 5.3ms | 8.8ms | 256 | 20 | 6.1ms | +44.4% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

