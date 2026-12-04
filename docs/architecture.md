# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `manufacturing_lot_trace_workbench/server.py` | LT-01 | Loopback entry point and static resource allowlist. |
| `manufacturing_lot_trace_workbench/ledger.py` | LT-01 | Define lot movements and conservation. |
| `manufacturing_lot_trace_workbench/circulation.py` | LT-02 | Build bounded integer circulation. |
| `manufacturing_lot_trace_workbench/bounds.py` | LT-03 | Calculate bounds and witnesses. |
| `manufacturing_lot_trace_workbench/oracle.py` | LT-04 | Compare with exhaustive ledgers. |
| `manufacturing_lot_trace_workbench/browser.py` | LT-05 | Build trace and witness views. |
| `manufacturing_lot_trace_workbench/verification.py` | LT-06 | Connect replay and offline export. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
