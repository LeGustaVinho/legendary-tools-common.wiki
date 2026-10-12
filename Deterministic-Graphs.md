# Deterministic Graphs

**Category:** [Deterministic Computing](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Deterministic-Computing) · **Kind:** Runtime

Mutable Managed and Native graph storage uses stable graph handles and deterministic topology operations.

**Common use:** Represent simulation networks and dependency relationships.

**Includes:** `DeterministicGraph`, `NativeDeterministicGraph`, `GraphNodeHandle`, `GraphEdgeHandle`.

**Related:** [Deterministic Graph Algorithms](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Graph-Algorithms) · [Frozen Deterministic Graphs](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Frozen-Deterministic-Graphs) · [Canonical Checkpoints and Codecs](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Canonical-Checkpoints-and-Codecs) · [Graphs V2](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Graphs-V2).

**Source:** `Core/DataStructure/Deterministic/Collections/Managed/DeterministicGraph.cs` (local snapshot; [published module](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/DataStructure/Deterministic/Collections/Managed)) · `Core/DataStructure/Deterministic/Collections/Native/NativeDeterministicGraph.cs` (local snapshot; [published module](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/DataStructure/Deterministic/Collections/Native)) · [Core/DataStructure/Deterministic/Collections/](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/DataStructure/Deterministic/Collections).

## Persistent Graph Versions

`PersistentDeterministicGraph` and `NativePersistentDeterministicGraph` publish immutable graph versions from an exclusive copy-on-write workspace. Version leases, configurable retention and batch mutation APIs keep previous states available while new versions are derived or selected.

**Common use:** Preserve graph history for branching simulations, rollback and readers that need a stable version. Combine with frozen graph views and deterministic collection snapshots.

**Source (local snapshot):** `Core/DataStructure/Deterministic/Collections/Managed/PersistentDeterministicGraph.cs` · `Core/DataStructure/Deterministic/Collections/Native/NativePersistentGraph.Generated.cs`. See the [published collections module](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/DataStructure/Deterministic/Collections).

## Graph Delta Transfers

`TryWriteDelta`, `TryValidateDelta` and `TryApplyDelta` exchange forward or reversible graph changes. The writer selects a patch or full checkpoint by encoded size; explicit codecs and baseline/target hashes validate the transfer.

**Common use:** Synchronize graph state or restore a previous version without always transferring a full snapshot. Combine with canonical checkpoints, field codecs and deterministic network sessions.

**Source (local snapshot):** `Core/DataStructure/Deterministic/Collections/GraphDeltaWire.cs` · `Core/DataStructure/Deterministic/Collections/Managed/GraphDeltaBindings.Generated.cs` · `Core/DataStructure/Deterministic/Collections/Native/GraphDeltaBindings.Generated.cs`. See the [published collections module](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/DataStructure/Deterministic/Collections).

[Category](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Deterministic-Computing) · [Full catalog](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Feature-Catalog) · [Common combinations](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Common-Combinations)

---

**Documentation snapshot:** 2026-10-11

**Search aliases:** `DeterministicGraph`, `NativeDeterministicGraph`, `GraphNodeHandle`, `GraphEdgeHandle`

**Tags:** `legendarytools/feature`, `legendarytools/deterministic-computing`
