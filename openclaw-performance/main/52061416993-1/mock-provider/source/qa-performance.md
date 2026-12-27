# QA source performance

Status: **pass**

Target: `5cfccf5714e44deed56ebe9d9decbb71955db383` · harness: `5cfccf5714e44deed56ebe9d9decbb71955db383` · repeat: 3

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

Generated: 2026-12-27T05:36:13.626Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 7347.9ms | 7379.6ms | 5845.8ms | 6688.1ms | n/a | 73.1ms | 1084.3MB | 1.376 |
| skipChannels | gateway, skip channels | 7432.9ms | 7443.2ms | 5864.8ms | 6944.9ms | n/a | 75.0ms | 1069.8MB | 1.349 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 8871.6ms | 8946.8ms | 7321.8ms | 8476.3ms | n/a | 76.7ms | 1122.6MB | 1.353 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 8829.6ms | 8861.1ms | 7250.9ms | 8416.9ms | n/a | 72.6ms | 1132.6MB | 1.359 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 9196.6ms | 9229.9ms | 7352.9ms | 8607.5ms | 9210.5ms | 75.0ms | 1124.7MB | 1.313 |
| oneInternalHook | gateway, one configured internal hook | 7483.8ms | 7503.3ms | 5870.8ms | 6965.2ms | n/a | 74.6ms | 1062.8MB | 1.348 |
| allInternalHooks | gateway, all internal hooks | 7693.2ms | 7723.6ms | 5929.6ms | 6997.5ms | 7694.7ms | 75.1ms | 1083.3MB | 1.440 |
| fiftyPlugins | gateway, 50 manifest plugins | 9246.1ms | 9294.2ms | 7408.3ms | 8829.7ms | n/a | 75.9ms | 1140.1MB | 1.301 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 8741.5ms | 8804.2ms | 7401.2ms | 8210.8ms | 8814.6ms | 76.6ms | 1083.5MB | 1.373 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1083.3MB | 1084.3MB | +1.0MB (+0.1%) | -33.1MB (-10.3%) | stable |
| gateway boot | skipChannels | 1065.7MB | 1069.8MB | +4.1MB (+0.4%) | +0.8MB (+0.3%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1124.2MB | 1122.6MB | -1.6MB (-0.1%) | -19.9MB (-6.4%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1131.1MB | 1132.6MB | +1.5MB (+0.1%) | -18.3MB (-5.9%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1140.0MB | 1124.7MB | -15.3MB (-1.3%) | +2.1MB (+0.7%) | stable |
| gateway boot | oneInternalHook | 1064.7MB | 1062.8MB | -1.9MB (-0.2%) | -15.0MB (-4.8%) | stable |
| gateway boot | allInternalHooks | 1073.9MB | 1083.3MB | +9.5MB (+0.9%) | +3.4MB (+1.2%) | stable |
| gateway boot | fiftyPlugins | 1135.3MB | 1140.1MB | +4.8MB (+0.4%) | +2.0MB (+0.6%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1099.7MB | 1083.5MB | -16.2MB (-1.5%) | +2.3MB (+0.7%) | stable |
| cli | gatewayHealthJsonWarmState | 206.4MiB | 206.9MiB | +0.5MiB (+0.2%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 205.1MiB | 205.1MiB | -0.0MiB (-0.0%) | n/a | stable |
| cli | configGetGatewayPort | 272.2MiB | 272.4MiB | +0.2MiB (+0.1%) | n/a | stable |
| mock hello | gateway RSS delta avg | 426.8MB | 488.7MB | +61.9MB (+14.5%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.0MB | 0.0MB | ok |
| all 185 bundled plugins | 572.9MB | 527.9MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 373.4MB | 328.3MB | ok |
| knowledge | 371.9MB | 326.9MB | ok |
| agentsapi | 368.3MB | 323.3MB | ok |
| admin-http-rpc | 353.5MB | 308.5MB | ok |
| muse | 353.4MB | 308.4MB | ok |
| crabbox | 350.7MB | 305.7MB | ok |
| team-reports | 347.3MB | 302.3MB | ok |
| workboard | 347.0MB | 302.0MB | ok |
| active-memory | 347.0MB | 302.0MB | ok |
| beam | 346.5MB | 301.5MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 7443.0ms | 7469.4ms |
| default | process.bootstrap | 4352.4ms | 4364.1ms |
| default | cli.main.gateway-run-bootstrap | 1877.9ms | 1881.7ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1877.9ms | 1881.7ms |
| default | cli.command.config-ready | 1866.1ms | 1871.6ms |
| skipChannels | cli.main.gateway-run-parse | 6803.2ms | 6816.2ms |
| skipChannels | process.bootstrap | 4360.1ms | 4378.3ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1879.9ms | 1889.3ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1879.9ms | 1889.3ms |
| skipChannels | cli.command.config-ready | 1868.2ms | 1879.3ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 8240.6ms | 8305.8ms |
| preparedRuntimeCatalogStall | process.bootstrap | 5868.0ms | 5871.2ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 3674.0ms | 3687.4ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 3674.0ms | 3687.4ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 3671.7ms | 3676.6ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 8329.3ms | 8336.1ms |
| preparedRuntimeScaleOne | process.bootstrap | 5780.4ms | 5793.2ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 3605.8ms | 3625.7ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 3605.8ms | 3625.7ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 3603.6ms | 3623.6ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 8620.7ms | 8637.9ms |
| preparedRuntimeScaleMany | process.bootstrap | 5899.8ms | 5917.1ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 3741.6ms | 3742.4ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 3741.6ms | 3742.4ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 3739.1ms | 3740.5ms |
| oneInternalHook | cli.main.gateway-run-parse | 6856.7ms | 6976.3ms |
| oneInternalHook | process.bootstrap | 4371.5ms | 4399.5ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1884.7ms | 1894.3ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1884.7ms | 1894.3ms |
| oneInternalHook | cli.command.config-ready | 1873.7ms | 1881.4ms |
| allInternalHooks | cli.main.gateway-run-parse | 7110.6ms | 7134.0ms |
| allInternalHooks | process.bootstrap | 4404.3ms | 4425.7ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1888.6ms | 1935.0ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1888.6ms | 1935.0ms |
| allInternalHooks | cli.command.config-ready | 1875.8ms | 1923.6ms |
| fiftyPlugins | cli.main.gateway-run-parse | 8802.2ms | 8853.5ms |
| fiftyPlugins | process.bootstrap | 5926.4ms | 5987.3ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 3751.8ms | 3762.1ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3751.8ms | 3762.1ms |
| fiftyPlugins | cli.command.config-ready | 3745.4ms | 3751.0ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 8165.2ms | 8223.1ms |
| fiftyStartupLazyPlugins | process.bootstrap | 5928.1ms | 5929.4ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 3747.0ms | 3756.8ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 3747.0ms | 3756.8ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 3734.1ms | 3743.8ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 20223.0ms | 0.396 | 1662.7MB | 2170.3MB | 507.6MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 20257.0ms | 0.395 | 1686.5MB | 2180.6MB | 494.1MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 20193.0ms | 0.396 | 1697.4MB | 2161.8MB | 464.4MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 937.8ms | 1072.9ms | 206.9MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 817.8ms | 834.1ms | 205.1MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 940.9ms | 1012.6ms | 272.4MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 43 | 49 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 467.0ms |
| baseline | v2 | smoke | 3.53.4 | 43 | 49 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 546.2ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | -22.9% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.1ms | 2.1ms | 1000 | 20 | 2.2ms | -4.7% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.6ms | 0.7ms | 250 | 20 | 0.6ms | +3.8% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.4ms | 696 | 20 | 0.5ms | -10.2% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -7.4% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -4.2% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | +7.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | +2.3% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.5ms | -19.4% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | -26.8% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | -9.2% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.4ms | 4.4ms | 256 | 20 | 4.8ms | -8.0% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

