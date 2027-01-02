# QA source performance

Status: **pass**

Target: `e0b8aee7c1ac58baea0bc88a43dc8fc41bb14191` · harness: `e0b8aee7c1ac58baea0bc88a43dc8fc41bb14191` · repeat: 3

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

Generated: 2027-01-02T05:42:48.461Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 11133.4ms | 11159.3ms | 8974.2ms | 10181.3ms | n/a | 108.3ms | 1079.7MB | 1.350 |
| skipChannels | gateway, skip channels | 11247.0ms | 11257.8ms | 8952.1ms | 10529.9ms | n/a | 105.1ms | 1062.3MB | 1.338 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 13481.6ms | 13686.4ms | 10967.5ms | 12703.8ms | 13604.0ms | 104.9ms | 1181.1MB | 1.277 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 13254.0ms | 13283.5ms | 10935.3ms | 12679.7ms | n/a | 106.2ms | 1134.3MB | 1.287 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 13793.0ms | 13809.0ms | 11242.1ms | 13051.2ms | n/a | 111.8ms | 1158.9MB | 1.246 |
| oneInternalHook | gateway, one configured internal hook | 11263.6ms | 11443.5ms | 8970.8ms | 10501.4ms | 11464.4ms | 110.7ms | 1079.2MB | 1.335 |
| allInternalHooks | gateway, all internal hooks | 11365.2ms | 11414.7ms | 8959.0ms | 10481.1ms | n/a | 108.3ms | 1092.3MB | 1.321 |
| fiftyPlugins | gateway, 50 manifest plugins | 13907.3ms | 14032.2ms | 11205.1ms | 13270.4ms | n/a | 111.6ms | 1171.0MB | 1.283 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 13099.3ms | 13327.1ms | 11193.6ms | 12387.0ms | 13345.1ms | 107.6ms | 1101.3MB | 1.298 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1083.6MB | 1079.7MB | -3.8MB (-0.4%) | +32.2MB (+10.9%) | stable |
| gateway boot | skipChannels | 1076.7MB | 1062.3MB | -14.3MB (-1.3%) | +2.2MB (+0.7%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1149.9MB | 1181.1MB | +31.1MB (+2.7%) | +20.8MB (+7.1%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1141.1MB | 1134.3MB | -6.9MB (-0.6%) | +19.8MB (+6.7%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1157.9MB | 1158.9MB | +1.0MB (+0.1%) | -23.8MB (-7.4%) | stable |
| gateway boot | oneInternalHook | 1090.9MB | 1079.2MB | -11.7MB (-1.1%) | -3.2MB (-1.1%) | stable |
| gateway boot | allInternalHooks | 1089.5MB | 1092.3MB | +2.8MB (+0.3%) | +2.1MB (+0.7%) | stable |
| gateway boot | fiftyPlugins | 1168.0MB | 1171.0MB | +3.0MB (+0.3%) | +1.0MB (+0.3%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1097.0MB | 1101.3MB | +4.3MB (+0.4%) | +0.9MB (+0.3%) | stable |
| cli | gatewayHealthJsonWarmState | 212.0MiB | 211.2MiB | -0.7MiB (-0.4%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 207.6MiB | 210.9MiB | +3.2MiB (+1.5%) | n/a | stable |
| cli | configGetGatewayPort | 275.0MiB | 275.2MiB | +0.2MiB (+0.1%) | n/a | stable |
| mock hello | gateway RSS delta avg | 512.6MB | 648.6MB | +136.0MB (+26.5%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.3MB | 0.0MB | ok |
| all 185 bundled plugins | 576.2MB | 530.9MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| knowledge | 375.5MB | 330.2MB | ok |
| voice-call | 373.7MB | 328.5MB | ok |
| agentsapi | 367.4MB | 322.1MB | ok |
| muse | 367.1MB | 321.9MB | ok |
| admin-http-rpc | 358.7MB | 313.4MB | ok |
| policy | 357.0MB | 311.7MB | ok |
| telegram | 354.2MB | 308.9MB | ok |
| clickclack | 347.7MB | 302.5MB | ok |
| active-memory | 347.6MB | 302.4MB | ok |
| crabbox | 345.8MB | 300.5MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 11122.8ms | 11146.3ms |
| default | process.bootstrap | 6765.8ms | 6781.9ms |
| default | cli.main.gateway-run-bootstrap | 2871.3ms | 2889.5ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2871.3ms | 2889.5ms |
| default | cli.command.config-ready | 2868.2ms | 2886.5ms |
| skipChannels | cli.main.gateway-run-parse | 10174.3ms | 10349.9ms |
| skipChannels | process.bootstrap | 6773.5ms | 6826.9ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2882.4ms | 2891.6ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2882.4ms | 2891.6ms |
| skipChannels | cli.command.config-ready | 2879.3ms | 2888.3ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 12598.1ms | 12762.8ms |
| preparedRuntimeCatalogStall | process.bootstrap | 8848.9ms | 8893.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 5483.3ms | 5547.3ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 5483.3ms | 5547.3ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 5480.2ms | 5544.0ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 12396.6ms | 12445.3ms |
| preparedRuntimeScaleOne | process.bootstrap | 8844.6ms | 8847.7ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 5469.8ms | 5505.4ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 5469.8ms | 5505.4ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 5466.6ms | 5502.4ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 12980.2ms | 13078.4ms |
| preparedRuntimeScaleMany | process.bootstrap | 9063.5ms | 9093.9ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 5686.0ms | 5699.1ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 5686.0ms | 5699.1ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 5682.6ms | 5695.5ms |
| oneInternalHook | cli.main.gateway-run-parse | 10337.1ms | 10458.7ms |
| oneInternalHook | process.bootstrap | 6764.6ms | 6783.0ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2858.3ms | 2883.9ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2858.3ms | 2883.9ms |
| oneInternalHook | cli.command.config-ready | 2855.2ms | 2880.1ms |
| allInternalHooks | cli.main.gateway-run-parse | 10476.3ms | 10489.6ms |
| allInternalHooks | process.bootstrap | 6781.5ms | 6783.4ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2890.5ms | 2905.8ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2890.5ms | 2905.8ms |
| allInternalHooks | cli.command.config-ready | 2887.7ms | 2902.7ms |
| fiftyPlugins | cli.main.gateway-run-parse | 13241.2ms | 13289.0ms |
| fiftyPlugins | process.bootstrap | 9091.3ms | 9176.9ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 5682.6ms | 5750.8ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5682.6ms | 5750.8ms |
| fiftyPlugins | cli.command.config-ready | 5679.4ms | 5747.8ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 12209.4ms | 12238.9ms |
| fiftyStartupLazyPlugins | process.bootstrap | 9086.9ms | 9147.5ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 5670.1ms | 5774.6ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5670.1ms | 5774.6ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 5666.8ms | 5771.4ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 31020.0ms | 0.355 | 1705.3MB | 2238.7MB | 533.5MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 30839.0ms | 0.584 | 1695.4MB | 2632.5MB | 937.1MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 30883.0ms | 0.389 | 1691.7MB | 2166.9MB | 475.2MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1827.0ms | 2054.7ms | 211.2MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1342.6ms | 1550.2ms | 210.9MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1541.6ms | 1548.2ms | 275.2MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 673.9ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 690.6ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | 0.0% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.8ms | 3.0ms | 1000 | 20 | 4.9ms | -39.2% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.8ms | 0.8ms | 250 | 20 | 0.9ms | -7.1% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.6ms | 0.7ms | 696 | 20 | 0.7ms | +0.9% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -3.2% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.3ms | 0.0% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -0.8% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -0.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.6ms | 675 | 20 | 0.6ms | -1.3% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.1ms | 0.1ms | 64 | 20 | 0.1ms | +13.3% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.3ms | -3.6% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 4.0ms | 5.7ms | 256 | 20 | 6.4ms | -11.1% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

