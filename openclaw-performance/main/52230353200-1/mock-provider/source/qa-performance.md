# QA source performance

Status: **pass**

Target: `985ae28da6290304e93aea19ba7c237532967b7c` · harness: `985ae28da6290304e93aea19ba7c237532967b7c` · repeat: 3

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

Generated: 2026-12-28T05:46:30.941Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 11263.8ms | 11338.7ms | 8983.4ms | 10224.6ms | n/a | 111.6ms | 1074.2MB | 1.411 |
| skipChannels | gateway, skip channels | 11642.9ms | 11841.1ms | 9169.8ms | 10806.2ms | 11876.2ms | 110.0ms | 1072.7MB | 1.351 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 13509.9ms | 13570.4ms | 11073.8ms | 12754.1ms | 13593.3ms | 107.5ms | 1133.9MB | 1.265 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 13558.8ms | 13573.3ms | 11181.8ms | 12908.0ms | n/a | 108.3ms | 1150.7MB | 1.275 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 13898.9ms | 14187.1ms | 11341.6ms | 13181.1ms | n/a | 107.3ms | 1155.1MB | 1.269 |
| oneInternalHook | gateway, one configured internal hook | 11423.5ms | 11623.7ms | 9047.8ms | 10609.4ms | n/a | 111.4ms | 1064.7MB | 1.376 |
| allInternalHooks | gateway, all internal hooks | 11649.7ms | 11763.3ms | 9004.1ms | 10567.6ms | 11780.8ms | 108.1ms | 1126.3MB | 1.373 |
| fiftyPlugins | gateway, 50 manifest plugins | 13891.6ms | 14176.8ms | 11240.6ms | 13316.7ms | n/a | 109.9ms | 1166.4MB | 1.270 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 13266.9ms | 13441.8ms | 11312.0ms | 12514.5ms | 13372.6ms | 106.8ms | 1098.8MB | 1.286 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1084.3MB | 1074.2MB | -10.1MB (-0.9%) | +0.8MB (+0.3%) | stable |
| gateway boot | skipChannels | 1069.8MB | 1072.7MB | +2.9MB (+0.3%) | 0.0MB (0.0%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1122.6MB | 1133.9MB | +11.3MB (+1.0%) | +18.4MB (+6.3%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1132.6MB | 1150.7MB | +18.1MB (+1.6%) | +20.5MB (+7.0%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1124.7MB | 1155.1MB | +30.3MB (+2.7%) | -0.2MB (-0.1%) | stable |
| gateway boot | oneInternalHook | 1062.8MB | 1064.7MB | +1.9MB (+0.2%) | -1.2MB (-0.4%) | stable |
| gateway boot | allInternalHooks | 1083.3MB | 1126.3MB | +43.0MB (+4.0%) | -0.2MB (-0.1%) | stable |
| gateway boot | fiftyPlugins | 1140.1MB | 1166.4MB | +26.3MB (+2.3%) | +0.9MB (+0.3%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1083.5MB | 1098.8MB | +15.2MB (+1.4%) | -0.6MB (-0.2%) | stable |
| cli | gatewayHealthJsonWarmState | 206.9MiB | 206.4MiB | -0.6MiB (-0.3%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 205.1MiB | 204.9MiB | -0.1MiB (-0.1%) | n/a | stable |
| cli | configGetGatewayPort | 272.4MiB | 272.8MiB | +0.4MiB (+0.1%) | n/a | stable |
| mock hello | gateway RSS delta avg | 488.7MB | 740.9MB | +252.2MB (+51.6%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.2MB | 0.0MB | ok |
| all 185 bundled plugins | 568.9MB | 523.6MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 373.3MB | 328.0MB | ok |
| knowledge | 371.4MB | 326.2MB | ok |
| agentsapi | 370.3MB | 325.1MB | ok |
| crabbox | 349.9MB | 304.7MB | ok |
| admin-http-rpc | 349.7MB | 304.4MB | ok |
| workboard | 348.9MB | 303.7MB | ok |
| active-memory | 348.5MB | 303.3MB | ok |
| team-reports | 346.5MB | 301.2MB | ok |
| beam | 344.7MB | 299.4MB | ok |
| policy | 342.3MB | 297.1MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 11319.7ms | 11334.9ms |
| default | process.bootstrap | 6802.4ms | 6859.8ms |
| default | cli.main.gateway-run-bootstrap | 2907.6ms | 2917.0ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2907.6ms | 2917.0ms |
| default | cli.command.config-ready | 2904.5ms | 2914.0ms |
| skipChannels | cli.main.gateway-run-parse | 10746.7ms | 10854.5ms |
| skipChannels | process.bootstrap | 6794.4ms | 6800.9ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2903.8ms | 2912.4ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2903.8ms | 2912.4ms |
| skipChannels | cli.command.config-ready | 2891.5ms | 2909.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 12639.2ms | 12756.6ms |
| preparedRuntimeCatalogStall | process.bootstrap | 8902.6ms | 8966.6ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 5492.4ms | 5516.6ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 5492.4ms | 5516.6ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 5489.6ms | 5513.0ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 12840.5ms | 12905.9ms |
| preparedRuntimeScaleOne | process.bootstrap | 9079.4ms | 9147.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 5634.3ms | 5698.9ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 5634.3ms | 5698.9ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 5630.9ms | 5695.6ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 13089.2ms | 13132.7ms |
| preparedRuntimeScaleMany | process.bootstrap | 9162.3ms | 9408.8ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 5729.8ms | 5922.7ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 5729.8ms | 5922.7ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 5726.5ms | 5916.8ms |
| oneInternalHook | cli.main.gateway-run-parse | 10548.7ms | 10708.7ms |
| oneInternalHook | process.bootstrap | 6854.2ms | 7044.4ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2940.1ms | 3024.6ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2940.1ms | 3024.6ms |
| oneInternalHook | cli.command.config-ready | 2926.8ms | 3021.6ms |
| allInternalHooks | cli.main.gateway-run-parse | 10696.5ms | 10869.0ms |
| allInternalHooks | process.bootstrap | 6791.0ms | 6891.4ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2899.9ms | 2949.1ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2899.9ms | 2949.1ms |
| allInternalHooks | cli.command.config-ready | 2896.7ms | 2945.5ms |
| fiftyPlugins | cli.main.gateway-run-parse | 13186.8ms | 13583.4ms |
| fiftyPlugins | process.bootstrap | 9129.7ms | 9154.6ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 5734.7ms | 5767.8ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5734.7ms | 5767.8ms |
| fiftyPlugins | cli.command.config-ready | 5731.7ms | 5755.7ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 12363.2ms | 12390.4ms |
| fiftyStartupLazyPlugins | process.bootstrap | 9205.6ms | 9255.7ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 5792.0ms | 5848.7ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5792.0ms | 5848.7ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 5788.5ms | 5845.6ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 30994.0ms | 0.355 | 1732.2MB | 2205.9MB | 473.8MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 30183.0ms | 0.563 | 1706.8MB | 2607.0MB | 900.3MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 30279.0ms | 0.561 | 1762.5MB | 2611.1MB | 848.6MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1665.0ms | 1940.6ms | 206.4MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1346.8ms | 1514.6ms | 204.9MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1511.9ms | 1550.0ms | 272.8MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 43 | 50 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 674.7ms |
| baseline | v2 | smoke | 3.53.4 | 43 | 49 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 467.0ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +63.0% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.8ms | 2.9ms | 1000 | 20 | 2.1ms | +34.2% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.8ms | 0.8ms | 250 | 20 | 0.7ms | +23.4% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.6ms | 0.7ms | 696 | 20 | 0.4ms | +51.6% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +24.5% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.2ms | +42.4% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +27.7% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | +31.5% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.6ms | 675 | 20 | 0.4ms | +52.4% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.1ms | 0.1ms | 64 | 20 | 0.0ms | +140.0% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.4ms | 256 | 20 | 0.2ms | +67.0% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 4.1ms | 5.9ms | 256 | 20 | 4.4ms | +34.7% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

