# QA source performance

Status: **pass**

Target: `fdeee9999c46a13a2956bc9bdad1b21ccce1a9a5` · harness: `fdeee9999c46a13a2956bc9bdad1b21ccce1a9a5` · repeat: 3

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

Generated: 2026-12-19T05:41:10.782Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 10781.5ms | 10807.5ms | 8492.0ms | 9901.3ms | 10798.6ms | 102.4ms | 1091.1MB | 1.395 |
| skipChannels | gateway, skip channels | 10895.0ms | 11036.4ms | 8492.0ms | 10179.2ms | 11067.4ms | 105.0ms | 1074.5MB | 1.377 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 12698.3ms | 12920.6ms | 10451.4ms | 12138.9ms | n/a | 103.1ms | 1138.8MB | 1.267 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 12641.5ms | 12681.0ms | 10377.5ms | 12112.7ms | n/a | 103.1ms | 1118.6MB | 1.272 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 12978.5ms | 13045.8ms | 10544.6ms | 12303.1ms | n/a | 101.3ms | 1152.3MB | 1.241 |
| oneInternalHook | gateway, one configured internal hook | 10865.6ms | 11111.6ms | 8456.2ms | 10206.0ms | 11127.3ms | 102.6ms | 1064.5MB | 1.381 |
| allInternalHooks | gateway, all internal hooks | 10976.4ms | 11036.1ms | 8479.0ms | 10219.3ms | n/a | 103.0ms | 1072.0MB | 1.372 |
| fiftyPlugins | gateway, 50 manifest plugins | 13375.3ms | 13377.1ms | 10534.5ms | 12580.5ms | n/a | 105.1ms | 1171.3MB | 1.271 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 12631.1ms | 12692.0ms | 10580.4ms | 11876.2ms | 12645.9ms | 103.4ms | 1100.4MB | 1.272 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1088.9MB | 1091.1MB | +2.2MB (+0.2%) | -6.9MB (-2.2%) | stable |
| gateway boot | skipChannels | 1084.3MB | 1074.5MB | -9.9MB (-0.9%) | -36.7MB (-13.0%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1124.9MB | 1138.8MB | +13.9MB (+1.2%) | +15.8MB (+5.2%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1115.0MB | 1118.6MB | +3.6MB (+0.3%) | +19.0MB (+6.4%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1121.9MB | 1152.3MB | +30.3MB (+2.7%) | -1.0MB (-0.3%) | stable |
| gateway boot | oneInternalHook | 1087.3MB | 1064.5MB | -22.8MB (-2.1%) | -24.4MB (-8.0%) | stable |
| gateway boot | allInternalHooks | 1094.7MB | 1072.0MB | -22.7MB (-2.1%) | -33.8MB (-12.0%) | stable |
| gateway boot | fiftyPlugins | 1136.0MB | 1171.3MB | +35.3MB (+3.1%) | -15.5MB (-4.8%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1088.6MB | 1100.4MB | +11.8MB (+1.1%) | -11.4MB (-3.6%) | stable |
| cli | gatewayHealthJsonWarmState | 206.5MiB | 205.3MiB | -1.2MiB (-0.6%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 204.8MiB | 205.2MiB | +0.4MiB (+0.2%) | n/a | stable |
| cli | configGetGatewayPort | 270.5MiB | 270.6MiB | +0.1MiB (+0.0%) | n/a | stable |
| mock hello | gateway RSS delta avg | 627.5MB | 868.1MB | +240.7MB (+38.4%) | n/a | watch |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 45.0MB | 0.0MB | ok |
| all 184 bundled plugins | 561.0MB | 516.0MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 370.9MB | 325.9MB | ok |
| knowledge | 370.2MB | 325.2MB | ok |
| agentsapi | 359.4MB | 314.4MB | ok |
| team-reports | 347.8MB | 302.8MB | ok |
| muse | 345.0MB | 300.0MB | ok |
| workboard | 341.5MB | 296.5MB | ok |
| active-memory | 341.3MB | 296.3MB | ok |
| policy | 338.0MB | 293.0MB | ok |
| beam | 336.8MB | 291.8MB | ok |
| admin-http-rpc | 335.9MB | 290.9MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 10943.1ms | 10994.1ms |
| default | process.bootstrap | 6483.2ms | 6488.3ms |
| default | cli.main.gateway-run-bootstrap | 2734.2ms | 2807.8ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 2734.2ms | 2807.8ms |
| default | cli.command.config-ready | 2730.6ms | 2804.0ms |
| skipChannels | cli.main.gateway-run-parse | 9922.4ms | 10018.7ms |
| skipChannels | process.bootstrap | 6452.7ms | 6510.2ms |
| skipChannels | cli.main.gateway-run-bootstrap | 2761.4ms | 2804.6ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 2761.4ms | 2804.6ms |
| skipChannels | cli.command.config-ready | 2758.4ms | 2801.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 11919.5ms | 11998.2ms |
| preparedRuntimeCatalogStall | process.bootstrap | 8468.7ms | 8517.5ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 5270.6ms | 5301.0ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 5270.6ms | 5301.0ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 5267.3ms | 5297.7ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 11770.4ms | 11909.4ms |
| preparedRuntimeScaleOne | process.bootstrap | 8424.1ms | 8475.6ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 5243.2ms | 5264.6ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 5243.2ms | 5264.6ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 5239.9ms | 5260.7ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 12193.3ms | 12220.8ms |
| preparedRuntimeScaleMany | process.bootstrap | 8594.8ms | 8631.1ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 5412.6ms | 5415.1ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 5412.6ms | 5415.1ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 5408.9ms | 5411.5ms |
| oneInternalHook | cli.main.gateway-run-parse | 10021.3ms | 10116.5ms |
| oneInternalHook | process.bootstrap | 6444.6ms | 6478.2ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 2763.5ms | 2768.6ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 2763.5ms | 2768.6ms |
| oneInternalHook | cli.command.config-ready | 2759.7ms | 2764.9ms |
| allInternalHooks | cli.main.gateway-run-parse | 10112.9ms | 10173.9ms |
| allInternalHooks | process.bootstrap | 6452.5ms | 6474.3ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 2777.9ms | 2779.0ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 2777.9ms | 2779.0ms |
| allInternalHooks | cli.command.config-ready | 2774.0ms | 2775.9ms |
| fiftyPlugins | cli.main.gateway-run-parse | 12653.5ms | 12688.9ms |
| fiftyPlugins | process.bootstrap | 8615.7ms | 8636.6ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 5387.0ms | 5405.6ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5387.0ms | 5405.6ms |
| fiftyPlugins | cli.command.config-ready | 5384.0ms | 5401.8ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 11622.3ms | 11711.7ms |
| fiftyStartupLazyPlugins | process.bootstrap | 8628.5ms | 8649.7ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 5401.7ms | 5440.3ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 5401.7ms | 5440.3ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 5398.0ms | 5437.2ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 29714.0ms | 0.572 | 1708.8MB | 2612.6MB | 903.8MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 29603.0ms | 0.574 | 1709.9MB | 2612.1MB | 902.1MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 30247.0ms | 0.562 | 1818.9MB | 2617.4MB | 798.4MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1649.7ms | 1859.0ms | 205.3MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 1262.5ms | 1285.3ms | 205.2MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 1441.0ms | 1449.6ms | 270.6MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 657.2ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 48 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 678.7ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.1ms | 0.1ms | 13 | 20 | 0.1ms | +22.0% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.8ms | 2.9ms | 1000 | 20 | 2.9ms | -1.0% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.8ms | 0.8ms | 250 | 20 | 0.8ms | -1.5% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.6ms | 0.7ms | 696 | 20 | 0.7ms | -2.9% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.3ms | 100 | 20 | 0.2ms | +5.3% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.3ms | 0.3ms | 100 | 20 | 0.3ms | +1.4% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -0.4% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -0.8% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.6ms | 0.6ms | 675 | 20 | 0.7ms | -4.3% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.1ms | 0.1ms | 64 | 20 | 0.1ms | -6.2% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.3ms | 0.3ms | 256 | 20 | 0.3ms | +0.9% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 4.0ms | 6.4ms | 256 | 20 | 5.5ms | +17.7% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

