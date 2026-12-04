# Manufacturing Lot Trace Workbench

Food manufacturing lot trace and inventory provenance. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8831/ in Chrome.

    python -m manufacturing_lot_trace_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a local lot provenance engine from conservation and exact flow bounds through linked work orders, uncertain measurements, and replayable recall scenarios. Build the bound solver and its witness checks in the project.

**Score.** Count wrong target bounds and invalid witness allocations against independent enumeration on small histories. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Trace a lot through a split and blend with exact bounds. Match both exact bounds on 300 exhaustive reference histories. For the worked blend, X has between one and four tagged grams. | 78 | [#1](https://github.com/jortega0033/manufacturing-lot-trace-workbench/issues/1) |
| 2 | Multiple marked sources. Forty coupled-source cases preserve each independent source total. | 85 | [#10](https://github.com/jortega0033/manufacturing-lot-trace-workbench/issues/10) |
| 3 | Ranged weights. Fifty logged tolerance cases match exhaustive extrema. | 87 | [#11](https://github.com/jortega0033/manufacturing-lot-trace-workbench/issues/11) |
| 4 | Incremental provenance. One hundred changed histories agree with a full rebuild. | 88 | [#12](https://github.com/jortega0033/manufacturing-lot-trace-workbench/issues/12) |
| 5 | Batch recall simulations. Sixty forked source scenarios replay with identical witness totals. | 89 | [#13](https://github.com/jortega0033/manufacturing-lot-trace-workbench/issues/13) |
| 6 | Large ledger verification. Twenty large ledger snapshots replay and audit every exported route. | 90 | [#14](https://github.com/jortega0033/manufacturing-lot-trace-workbench/issues/14) |

Phase 1 is estimated at 78 engineer hours. The full program is estimated at 517 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/manufacturing-lot-trace-workbench/issues/9). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
