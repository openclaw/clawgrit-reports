# QA source performance

Status: **pass**

Target: `f82d502e4a5362568bf4cd733671b6931554fd46` · harness: `f82d502e4a5362568bf4cd733671b6931554fd46` · repeat: 3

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

Generated: 2026-12-30T05:44:46.025Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 11561.3ms | 11584.6ms | 9285.6ms | 10558.9ms | n/a | 114.9ms | 1081.9MB | 1.384 |
| skipChannels | gateway, skip channels | 11552.9ms | 11567.4ms | 9202.0ms | 10790.7ms | n/a | 114.6ms | 1071.6MB | 1.385 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 13655.6ms | 13809.8ms | 11274.4ms | 13066.3ms | n/a | 110.0ms | 1141.1MB | 1.249 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 13709.6ms | 13978.8ms | 11299.6ms | 13046.3ms | 14029.8ms | 115.1ms | 1140.0MB | 1.288 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 14218.1ms | 14481.3ms | 11576.2ms | 13391.1ms | n/a | 118.7ms | 1166.3MB | 1.271 |
| oneInternalHook | gateway, one configured internal hook | 11550.4ms | 11679.4ms | 9187.1ms | 10789.7ms | n/a | 113.0ms | 1070.5MB | 1.370 |
| allInternalHooks | gateway, all internal hooks | 11813.7ms | 11840.7ms | 9310.8ms | 10884.9ms | n/a | 114.3ms | 1088.3MB | 1.359 |
| fiftyPlugins | gateway, 50 manifest plugins | 14206.2ms | 14327.9ms | 11459.4ms | 13597.9ms | n/a | 115.1ms | 1191.2MB | 1.282 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 13537.7ms | 13702.6ms | 11575.1ms | 12769.7ms | n/a | 111.8ms | 1097.8MB | 1.271 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1090.7MB | 1081.9MB | -8.8MB (-0.8%) | +0.8MB (+0.2%) | stable |
| gateway boot | skipChannels | 1069.9MB | 1071.6MB | +1.8MB (+0.2%) | -0.6MB (-0.2%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1118.7MB | 1141.1MB | +22.3MB (+2.0%) | -37.5MB (-11.9%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1129.6MB | 1140.0MB | +10.4MB (+0.9%) | -18.9MB (-6.1%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1133.8MB | 1166.3MB | +32.6MB (+2.9%) | +0.6MB (+0.2%) | stable |
| gateway boot | oneInternalHook | 1075.4MB | 1070.5MB | -5.0MB (-0.5%) | +1.2MB (+0.4%) | stable |
| gateway boot | allInternalHooks | 1088.5MB | 1088.3MB | -0.2MB (-0.0%) | -2.0MB (-0.7%) | stable |
| gateway boot | fiftyPlugins | 1159.9MB | 1191.2MB | +31.3MB (+2.7%) | -0.9MB (-0.3%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1097.7MB | 1097.8MB | +0.1MB (+0.0%) | -0.7MB (-0.2%) | stable |
| cli | gatewayHealthJsonWarmState | 211.5MiB | 211.7MiB | +0.2MiB (+0.1%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 207.5MiB | 207.0MiB | -0.5MiB (-0.3%) | n/a | stable |
| cli | configGetGatewayPort | 272.1MiB | 272.9MiB | +0.8MiB (+0.3%) | n/a | stable |
| mock hello | gateway RSS delta avg | 416.1MB | 476.1MB | +60.0MB (+14.4%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.1MB | 0.0MB | ok |
| all 185 bundled plugins | 569.9MB | 524.8MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| knowledge | 372.3MB | 327.2MB | ok |
| agentsapi | 368.6MB | 323.5MB | ok |
| voice-call | 367.8MB | 322.7MB | ok |
| admin-http-rpc | 355.2MB | 310.1MB | ok |
| muse | 351.1MB | 306.0MB | ok |
| workboard | 348.2MB | 303.1MB | ok |
| active-memory | 347.6MB | 302.5MB | ok |
| beam | 346.3MB | 301.2MB | ok |
| team-reports | 345.6MB | 300.5MB | ok |
| policy | 343.7MB | 298.6MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 11341.2ms | 11510.3ms |
| default | process.bootstrap | 6961.6ms | 6964.2ms |
| default | cli.main.gateway-run-bootstrap | 2963.0ms | 2967.5ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2963.0ms | 2967.5ms |
| default | cli.command.config-ready | 2959.8ms | 2964.0ms |
| skipChannels | cli.main.gateway-run-parse | 10657.8ms | 10664.5ms |
| skipChannels | process.bootstrap | 6936.0ms | 6958.7ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2942.3ms | 2962.3ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2942.3ms | 2962.3ms |
| skipChannels | cli.command.config-ready | 2939.1ms | 2959.3ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 12903.4ms | 12990.0ms |
| preparedRuntimeCatalogStall | process.bootstrap | 9082.3ms | 9171.1ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 5632.7ms | 5658.9ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 5632.7ms | 5658.9ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 5629.3ms | 5655.8ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 12841.9ms | 12974.7ms |
| preparedRuntimeScaleOne | process.bootstrap | 9133.0ms | 9174.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 5664.6ms | 5671.1ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 5664.6ms | 5671.1ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 5661.2ms | 5667.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 13420.7ms | 13501.1ms |
| preparedRuntimeScaleMany | process.bootstrap | 9369.8ms | 9370.8ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 5839.8ms | 5851.1ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 5839.8ms | 5851.1ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 5835.8ms | 5847.6ms |
| oneInternalHook | cli.main.gateway-run-parse | 10629.4ms | 10762.9ms |
| oneInternalHook | process.bootstrap | 6916.0ms | 7008.5ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2928.7ms | 2964.2ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2928.7ms | 2964.2ms |
| oneInternalHook | cli.command.config-ready | 2925.6ms | 2961.5ms |
| allInternalHooks | cli.main.gateway-run-parse | 11008.9ms | 11019.7ms |
| allInternalHooks | process.bootstrap | 7008.4ms | 7012.6ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2974.4ms | 2985.3ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2974.4ms | 2985.3ms |
| allInternalHooks | cli.command.config-ready | 2971.3ms | 2982.0ms |
| fiftyPlugins | cli.main.gateway-run-parse | 13674.2ms | 13805.0ms |
| fiftyPlugins | process.bootstrap | 9286.7ms | 9315.1ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 5834.8ms | 5836.3ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5834.8ms | 5836.3ms |
| fiftyPlugins | cli.command.config-ready | 5830.9ms | 5833.1ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 12609.6ms | 12613.2ms |
| fiftyStartupLazyPlugins | process.bootstrap | 9340.4ms | 9379.8ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 5835.7ms | 5845.4ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5835.7ms | 5845.4ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 5832.1ms | 5842.6ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 31156.0ms | 0.353 | 1704.1MB | 2180.8MB | 476.7MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 30678.0ms | 0.587 | 1740.1MB | 2120.2MB | 380.1MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 30884.0ms | 0.583 | 1703.1MB | 2274.5MB | 571.4MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1708.0ms | 1864.3ms | 211.7MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1365.1ms | 1421.0ms | 207.0MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1547.2ms | 1553.9ms | 272.9MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 43 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 697.4ms |
| baseline | v2 | smoke | 3.53.4 | 43 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 428.3ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.1ms | 13 | 20 | 0.0ms | +107.7% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.8ms | 2.8ms | 1000 | 20 | 1.9ms | +49.7% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.8ms | 0.8ms | 250 | 20 | 0.5ms | +59.6% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.6ms | 0.7ms | 696 | 20 | 0.4ms | +75.9% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.1ms | +55.3% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.2ms | +85.6% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.1ms | +78.2% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.1ms | +81.8% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.6ms | 675 | 20 | 0.3ms | +81.0% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.1ms | 0.1ms | 64 | 20 | 0.0ms | +160.7% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.2ms | +74.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 4.0ms | 6.1ms | 256 | 20 | 3.4ms | +78.7% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

