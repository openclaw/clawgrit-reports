# OpenClaw Source Performance

Generated: 2026-11-29T05:32:09.113Z

## Gateway Boot

| case | name | readyz p50 | readyz p95 | healthz p50 | http listen p50 | gateway ready p50 | first output p50 | RSS p95 | CPU core p95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| default | gateway default | 6573.7ms | 6617.5ms | 5172.5ms | 6033.8ms | n/a | 539.2ms | 1016.0MB | 1.369 |
| skipChannels | gateway, skip channels | 6707.3ms | 6725.3ms | 5192.5ms | 6197.3ms | n/a | 543.0ms | 1022.0MB | 1.487 |
| preparedRuntimeCatalogStall | gateway, prepared runtime with CPU-stalling live catalog | 6716.4ms | 6830.4ms | 5244.6ms | 6304.0ms | 6846.4ms | 548.8ms | 1018.5MB | 1.357 |
| preparedRuntimeScaleOne | gateway, prepared runtime scale with one agent | 6645.5ms | 6697.5ms | 5167.0ms | 6231.4ms | n/a | 540.9ms | 1009.5MB | 1.355 |
| preparedRuntimeScaleMany | gateway, prepared runtime scale with 11 shared-workspace agents and one distinct | 6779.2ms | 6829.7ms | 5147.0ms | 6186.8ms | 6821.8ms | 539.3ms | 1057.2MB | 1.346 |
| oneInternalHook | gateway, one configured internal hook | 6761.6ms | 6800.1ms | 5161.4ms | 6160.9ms | n/a | 538.8ms | 1056.4MB | 1.479 |
| allInternalHooks | gateway, all internal hooks | 6731.8ms | 6738.2ms | 5079.5ms | 6100.1ms | n/a | 531.2ms | 991.3MB | 1.363 |
| fiftyPlugins | gateway, 50 manifest plugins | 6845.3ms | 6931.9ms | 5124.1ms | 6451.0ms | 6945.3ms | 525.7ms | 1062.9MB | 1.468 |
| fiftyStartupLazyPlugins | gateway, 50 startup-lazy manifest plugins | 6308.2ms | 6482.2ms | 5179.9ms | 5895.5ms | 6494.8ms | 535.5ms | 1034.9MB | 1.428 |

## Memory Trend

Compared with the latest published mock-provider source probe for this tested ref.

| surface | case | baseline RSS p95 | current RSS p95 | RSS delta | heap delta | state |
| --- | --- | --- | --- | --- | --- | --- |
| gateway boot | default | 1043.4MB | 1016.0MB | -27.5MB (-2.6%) | -21.6MB (-8.0%) | stable |
| gateway boot | skipChannels | 1014.0MB | 1022.0MB | +8.0MB (+0.8%) | +2.7MB (+1.0%) | stable |
| gateway boot | preparedRuntimeCatalogStall | 1035.7MB | 1018.5MB | -17.2MB (-1.7%) | -36.0MB (-13.4%) | stable |
| gateway boot | preparedRuntimeScaleOne | 1022.6MB | 1009.5MB | -13.1MB (-1.3%) | -40.1MB (-14.9%) | stable |
| gateway boot | preparedRuntimeScaleMany | 1054.0MB | 1057.2MB | +3.2MB (+0.3%) | +0.4MB (+0.2%) | stable |
| gateway boot | oneInternalHook | 1039.4MB | 1056.4MB | +17.0MB (+1.6%) | +0.8MB (+0.3%) | stable |
| gateway boot | allInternalHooks | 1033.0MB | 991.3MB | -41.7MB (-4.0%) | -40.3MB (-14.7%) | stable |
| gateway boot | fiftyPlugins | 1056.4MB | 1062.9MB | +6.5MB (+0.6%) | +45.4MB (+19.7%) | stable |
| gateway boot | fiftyStartupLazyPlugins | 1032.6MB | 1034.9MB | +2.3MB (+0.2%) | -14.8MB (-5.4%) | stable |
| cli | gatewayHealthJsonWarmState | 69.3MiB | 69.3MiB | -0.0MiB (-0.0%) | n/a | stable |
| cli | gatewayHealthJsonFreshState | 69.2MiB | 69.0MiB | -0.2MiB (-0.3%) | n/a | stable |
| cli | configGetGatewayPort | 69.0MiB | 69.1MiB | +0.2MiB (+0.2%) | n/a | stable |
| mock hello | gateway RSS delta avg | 247.1MB | 226.8MB | -20.3MB (-8.2%) | n/a | stable |

## Bundled Plugin Import Memory

Per-plugin rows are isolated cold imports and are not additive. The combined row measures all selected bundled-plugin entrypoints in one process.

| measurement | max RSS | delta from empty process | status |
| --- | --- | --- | --- |
| empty Node process | 46.9MB | 0.0MB | ok |
| all 184 bundled plugins | 543.5MB | 496.6MB | ok |

| plugin | isolated max RSS | isolated delta from empty process | status |
| --- | --- | --- | --- |
| voice-call | 340.2MB | 293.3MB | ok |
| knowledge | 337.1MB | 290.2MB | ok |
| agentsapi | 335.7MB | 288.8MB | ok |
| workboard | 322.1MB | 275.2MB | ok |
| telegram | 321.4MB | 274.6MB | ok |
| active-memory | 321.4MB | 274.5MB | ok |
| policy | 320.9MB | 274.0MB | ok |
| opencode | 318.4MB | 271.5MB | ok |
| team-reports | 318.1MB | 271.3MB | ok |
| clickclack | 314.8MB | 267.9MB | ok |

## Startup Hotspots

| case | phase | p50 | p95 |
| --- | --- | --- | --- |
| default | cli.main.gateway-run-parse | 6777.4ms | 6808.2ms |
| default | process.bootstrap | 3652.1ms | 3667.0ms |
| default | cli.main.gateway-run-bootstrap | 1824.3ms | 1830.5ms |
| default | process.bootstrap.cli.main.gateway-run-bootstrap | 1824.3ms | 1830.5ms |
| default | cli.command.config-ready | 1821.7ms | 1827.4ms |
| skipChannels | cli.main.gateway-run-parse | 6584.9ms | 6585.9ms |
| skipChannels | process.bootstrap | 3638.4ms | 3732.7ms |
| skipChannels | cli.main.gateway-run-bootstrap | 1836.5ms | 1873.9ms |
| skipChannels | process.bootstrap.cli.main.gateway-run-bootstrap | 1836.5ms | 1873.9ms |
| skipChannels | cli.command.config-ready | 1833.8ms | 1872.0ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-parse | 6089.9ms | 6288.0ms |
| preparedRuntimeCatalogStall | process.bootstrap | 3694.7ms | 3704.3ms |
| preparedRuntimeCatalogStall | cli.main.gateway-run-bootstrap | 1832.8ms | 1839.2ms |
| preparedRuntimeCatalogStall | process.bootstrap.cli.main.gateway-run-bootstrap | 1832.8ms | 1839.2ms |
| preparedRuntimeCatalogStall | cli.command.config-ready | 1830.1ms | 1836.5ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-parse | 6034.4ms | 6096.5ms |
| preparedRuntimeScaleOne | process.bootstrap | 3639.5ms | 3655.4ms |
| preparedRuntimeScaleOne | cli.main.gateway-run-bootstrap | 1825.2ms | 1845.8ms |
| preparedRuntimeScaleOne | process.bootstrap.cli.main.gateway-run-bootstrap | 1825.2ms | 1845.8ms |
| preparedRuntimeScaleOne | cli.command.config-ready | 1822.5ms | 1842.8ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-parse | 6270.1ms | 6289.6ms |
| preparedRuntimeScaleMany | process.bootstrap | 3623.4ms | 3691.2ms |
| preparedRuntimeScaleMany | cli.main.gateway-run-bootstrap | 1808.4ms | 1856.1ms |
| preparedRuntimeScaleMany | process.bootstrap.cli.main.gateway-run-bootstrap | 1808.4ms | 1856.1ms |
| preparedRuntimeScaleMany | cli.command.config-ready | 1805.6ms | 1854.1ms |
| oneInternalHook | cli.main.gateway-run-parse | 6543.3ms | 6687.7ms |
| oneInternalHook | process.bootstrap | 3645.7ms | 3701.8ms |
| oneInternalHook | cli.main.gateway-run-bootstrap | 1847.7ms | 1858.1ms |
| oneInternalHook | process.bootstrap.cli.main.gateway-run-bootstrap | 1847.7ms | 1858.1ms |
| oneInternalHook | cli.command.config-ready | 1845.1ms | 1856.0ms |
| allInternalHooks | cli.main.gateway-run-parse | 6103.0ms | 6122.6ms |
| allInternalHooks | process.bootstrap | 3599.9ms | 3633.0ms |
| allInternalHooks | cli.main.gateway-run-bootstrap | 1789.6ms | 1824.7ms |
| allInternalHooks | process.bootstrap.cli.main.gateway-run-bootstrap | 1789.6ms | 1824.7ms |
| allInternalHooks | cli.command.config-ready | 1786.8ms | 1822.2ms |
| fiftyPlugins | cli.main.gateway-run-parse | 6493.5ms | 6556.3ms |
| fiftyPlugins | process.bootstrap | 3610.1ms | 3647.3ms |
| fiftyPlugins | cli.main.gateway-run-bootstrap | 1825.2ms | 1849.0ms |
| fiftyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 1825.2ms | 1849.0ms |
| fiftyPlugins | cli.command.config-ready | 1822.6ms | 1847.3ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-parse | 6376.3ms | 6438.8ms |
| fiftyStartupLazyPlugins | process.bootstrap | 3654.8ms | 3737.7ms |
| fiftyStartupLazyPlugins | cli.main.gateway-run-bootstrap | 1848.0ms | 1886.9ms |
| fiftyStartupLazyPlugins | process.bootstrap.cli.main.gateway-run-bootstrap | 1848.0ms | 1886.9ms |
| fiftyStartupLazyPlugins | cli.command.config-ready | 1845.3ms | 1885.0ms |

## Fake Model Hello Loops

| run | status | pass | wall | gateway CPU core | RSS start | RSS end | RSS delta | model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| run-001 | pass | 1/1 | 21201.0ms | 0.377 | 1959.4MB | 2190.6MB | 231.2MB | mock-openai/gpt-5.6-luna |
| run-002 | pass | 1/1 | 20855.0ms | 0.336 | 1799.6MB | 2011.1MB | 211.5MB | mock-openai/gpt-5.6-luna |
| run-003 | pass | 1/1 | 20962.0ms | 0.429 | 1811.8MB | 2049.5MB | 237.7MB | mock-openai/gpt-5.6-luna |

## CLI Against Booted Gateway

RSS metric: legacy-last-marker; values are MiB.

| case | command | duration p50 | duration p95 | RSS p95 | exits |
| --- | --- | --- | --- | --- | --- |
| gatewayHealthJsonWarmState | gateway health --json (warm state) | 1093.5ms | 1102.3ms | 69.3MiB | code:0 x3 |
| gatewayHealthJsonFreshState | gateway health --json (fresh state) | 783.6ms | 869.6ms | 69.0MiB | code:0 x3 |
| configGetGatewayPort | config get gateway.port | 957.3ms | 1025.5ms | 69.1MiB | code:0 x3 |

## SQLite State Smoke

| run | format | profile | SQLite | state schema | agent schema | state rows | agent rows | integrity | WAL before | WAL after | total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| current | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 462.2ms |
| baseline | v2 | smoke | 3.53.4 | 42 | 45 | 4100 | 1000 | ok | 3.3MB | 0.0MB | 461.1ms |

| scenario | database | rows | runs | p50 | p95 | baseline rows | baseline runs | baseline p95 | delta | plan/index |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cron.store.load | state | 13 | 20 | 0.0ms | 0.0ms | 13 | 20 | 0.0ms | +3.6% | indexes: idx_cron_jobs_store_order; full scans: none; temp sorts: none |
| task-runs.cron.list | state | 1000 | 20 | 2.1ms | 2.1ms | 1000 | 20 | 2.1ms | +0.4% | indexes: idx_task_runs_cron_runtime_order; full scans: none; temp sorts: none |
| task-runs.cron-source.list | state | 250 | 20 | 0.5ms | 0.6ms | 250 | 20 | 0.6ms | -8.1% | indexes: idx_task_runs_cron_source_order; full scans: none; temp sorts: none |
| delivery.pending.load | state | 696 | 20 | 0.4ms | 0.5ms | 696 | 20 | 0.4ms | +0.7% | indexes: idx_delivery_queue_pending; full scans: none; temp sorts: none |
| ingress.pending.first-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -2.2% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.seek-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -6.8% | indexes: idx_channel_ingress_pending; full scans: none; temp sorts: none |
| ingress.pending.id-page | state | 100 | 20 | 0.2ms | 0.2ms | 100 | 20 | 0.2ms | -3.9% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| ingress.pending.id-seek-page | state | 100 | 20 | 0.1ms | 0.2ms | 100 | 20 | 0.2ms | -5.0% | indexes: sqlite_autoindex_channel_ingress_events_1; full scans: none; temp sorts: none |
| plugin-state.namespace.live | state | 675 | 20 | 0.4ms | 0.4ms | 675 | 20 | 0.5ms | -21.4% | indexes: idx_plugin_state_listing; full scans: none; temp sorts: none |
| agent-cache.plugin-model-catalog.list | agent | 64 | 20 | 0.0ms | 0.0ms | 64 | 20 | 0.0ms | 0.0% | indexes: sqlite_autoindex_cache_entries_1; full scans: none; temp sorts: none |
| transcript.tail.metadata | agent | 256 | 20 | 0.2ms | 0.2ms | 256 | 20 | 0.2ms | -0.9% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |
| transcript.tail.payload | agent | 256 | 20 | 3.4ms | 4.4ms | 256 | 20 | 4.2ms | +3.5% | indexes: idx_agent_transcript_active_messages, sqlite_autoindex_transcript_events_1; full scans: none; temp sorts: none |

## Observations

No data.

