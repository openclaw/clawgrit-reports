# QA source performance

Status: **pass**

Target: `64df1d10ee0473e8c816c57a07c6049feb2d5196` · harness: `64df1d10ee0473e8c816c57a07c6049feb2d5196` · repeat: 3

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

Generated: 2026-12-26T05:39:22.147Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 8841.9ms | 8887.1ms | 7155.9ms | 8130.7ms | n/a | 87.5ms | 1083.3MB | 1.408 |
| skipChannels | gateway, skip channels | 8994.6ms | 9205.8ms | 7027.5ms | 8249.9ms | 8962.2ms | 85.8ms | 1065.7MB | 1.345 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 10601.2ms | 10690.4ms | 8756.0ms | 10095.5ms | 10569.7ms | 89.2ms | 1124.2MB | 1.310 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 10614.3ms | 11067.1ms | 8805.9ms | 10152.3ms | 11081.2ms | 86.2ms | 1131.1MB | 1.245 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 11199.3ms | 11430.9ms | 9132.7ms | 10554.6ms | 11419.6ms | 92.1ms | 1140.0MB | 1.258 |
| oneInternalHook | gateway, one configured internal hook | 9154.3ms | 9294.6ms | 7237.2ms | 8474.1ms | 9309.4ms | 91.8ms | 1064.7MB | 1.399 |
| allInternalHooks | gateway, all internal hooks | 9332.5ms | 9552.0ms | 7327.9ms | 8595.8ms | n/a | 88.7ms | 1073.9MB | 1.361 |
| fiftyPlugins | gateway, 50 manifest plugins | 10648.7ms | 10680.1ms | 8633.2ms | 10210.9ms | n/a | 87.3ms | 1135.3MB | 1.236 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 10560.9ms | 10687.4ms | 9082.9ms | 9960.4ms | 10672.5ms | 87.9ms | 1099.7MB | 1.261 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1080.8MB | 1083.3MB | +2.5MB (+0.2%) | +1.1MB (+0.3%) | stable |
| gateway boot | skipChannels | 1064.4MB | 1065.7MB | +1.3MB (+0.1%) | +2.5MB (+0.9%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1127.6MB | 1124.2MB | -3.4MB (-0.3%) | +1.0MB (+0.3%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1109.6MB | 1131.1MB | +21.4MB (+1.9%) | +0.9MB (+0.3%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1119.4MB | 1140.0MB | +20.6MB (+1.8%) | -16.4MB (-4.9%) | stable |
| gateway boot | oneInternalHook | 1077.6MB | 1064.7MB | -12.9MB (-1.2%) | 0.0MB (0.0%) | stable |
| gateway boot | allInternalHooks | 1070.9MB | 1073.9MB | +2.9MB (+0.3%) | +0.1MB (+0.0%) | stable |
| gateway boot | fiftyPlugins | 1147.2MB | 1135.3MB | -11.8MB (-1.0%) | -0.1MB (-0.0%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1102.5MB | 1099.7MB | -2.8MB (-0.3%) | +22.0MB (+7.5%) | stable |
| cli | gatewayHealthJsonWarmState | 205.5MiB | 206.4MiB | +0.9MiB (+0.4%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 211.2MiB | 205.1MiB | -6.1MiB (-2.9%) | n/a | stable |
| cli | configGetGatewayPort | 271.3MiB | 272.2MiB | +0.9MiB (+0.3%) | n/a | stable |
| mock hello | gateway RSS delta avg | 486.2MB | 426.8MB | -59.4MB (-12.2%) | n/a | improved |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 44.9MB | 0.0MB | ok |
| all 185 bundled plugins | 573.9MB | 529.0MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 373.3MB | 328.4MB | ok |
| knowledge | 372.7MB | 327.8MB | ok |
| agentsapi | 369.4MB | 324.5MB | ok |
| team-reports | 357.6MB | 312.7MB | ok |
| admin-http-rpc | 354.2MB | 309.3MB | ok |
| policy | 353.2MB | 308.3MB | ok |
| beam | 347.7MB | 302.8MB | ok |
| workboard | 347.5MB | 302.6MB | ok |
| active-memory | 345.7MB | 300.8MB | ok |
| crabbox | 342.7MB | 297.8MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 8707.5ms | 8759.6ms |
| default | process.bootstrap | 5349.2ms | 5476.4ms |
| default | cli.main.gateway-run-bootstrap | 2260.5ms | 2337.2ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2260.5ms | 2337.2ms |
| default | cli.command.config-ready | 2257.5ms | 2325.6ms |
| skipChannels | cli.main.gateway-run-parse | 8261.9ms | 8421.9ms |
| skipChannels | process.bootstrap | 5272.0ms | 5442.3ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2304.1ms | 2336.7ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2304.1ms | 2336.7ms |
| skipChannels | cli.command.config-ready | 2292.9ms | 2333.6ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 9843.2ms | 9850.3ms |
| preparedRuntimeCatalogStall | process.bootstrap | 7044.3ms | 7059.3ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 4341.0ms | 4449.4ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 4341.0ms | 4449.4ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 4338.4ms | 4437.3ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 9875.3ms | 10347.4ms |
| preparedRuntimeScaleOne | process.bootstrap | 7046.8ms | 7210.7ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 4291.4ms | 4517.8ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 4291.4ms | 4517.8ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 4280.4ms | 4515.5ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 10608.9ms | 10844.6ms |
| preparedRuntimeScaleMany | process.bootstrap | 7368.6ms | 7437.0ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 4593.7ms | 4735.2ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 4593.7ms | 4735.2ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 4591.3ms | 4732.8ms |
| oneInternalHook | cli.main.gateway-run-parse | 8465.8ms | 8472.6ms |
| oneInternalHook | process.bootstrap | 5366.7ms | 5423.2ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2281.6ms | 2304.4ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2281.6ms | 2304.4ms |
| oneInternalHook | cli.command.config-ready | 2270.1ms | 2292.3ms |
| allInternalHooks | cli.main.gateway-run-parse | 8619.2ms | 8878.4ms |
| allInternalHooks | process.bootstrap | 5404.7ms | 5676.7ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2320.5ms | 2477.6ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2320.5ms | 2477.6ms |
| allInternalHooks | cli.command.config-ready | 2308.4ms | 2465.6ms |
| fiftyPlugins | cli.main.gateway-run-parse | 10123.8ms | 10244.3ms |
| fiftyPlugins | process.bootstrap | 6894.0ms | 6967.9ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 4340.0ms | 4405.0ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4340.0ms | 4405.0ms |
| fiftyPlugins | cli.command.config-ready | 4337.5ms | 4402.4ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 9735.7ms | 9883.7ms |
| fiftyStartupLazyPlugins | process.bootstrap | 7211.0ms | 7302.8ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 4499.2ms | 4678.8ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 4499.2ms | 4678.8ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 4487.5ms | 4676.1ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 24540.0ms | 0.367 | 1664.5MB | 2027.3MB | 362.8MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 23877.0ms | 0.335 | 1663.8MB | 2129.1MB | 465.4MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 24255.0ms | 0.330 | 1687.7MB | 2140.0MB | 452.3MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1246.8ms | 1284.1ms | 206.4MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1059.8ms | 1081.8ms | 205.1MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1178.9ms | 1189.5ms | 272.2MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 43 | 49 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 546.2ms |
| baseline | v2 | smoke | 3.53.4 | 43 | 49 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 475.9ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +20.7% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.2ms | 2.2ms | 1000 | 20 | 2.2ms | +2.9% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.6ms | 250 | 20 | 0.6ms | +6.2% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.5ms | 0.5ms | 696 | 20 | 0.5ms | +8.4% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +18.0% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -6.6% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +3.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -7.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.5ms | 675 | 20 | 0.6ms | -6.9% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | +17.1% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | +15.4% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.0ms | 4.8ms | 256 | 20 | 4.5ms | +5.3% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

