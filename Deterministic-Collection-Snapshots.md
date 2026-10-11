# Deterministic Collection Snapshots

**Category:** [Deterministic Computing](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Deterministic-Computing) · **Kind:** Runtime

Bounded snapshot slots and leases capture/restore collections with full-copy or copy-on-write storage.

**Common use:** Rewind local collection state with explicit memory limits.

**Includes:** `BufferOptions`, `AllocationPolicy`, `SnapshotPolicy`, `TryCapture`, `TryRestore`, `ManagedStorage`, `NativeStorage`.

**Scope:** Managed and Native backends are explicit choices. Native owners must outlive jobs, views and snapshot leases.

**Related:** [Deterministic World History](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-World-History) · [Canonical Checkpoints and Codecs](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Canonical-Checkpoints-and-Codecs) · [Deterministic Sequence Collections](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Sequence-Collections) · [Deterministic SlotMap](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-SlotMap) · [Deterministic LinkedList](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-LinkedList).

**Source:** [Core/DataStructure/Deterministic/Collections/](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/DataStructure/Deterministic/Collections).

[Category](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Deterministic-Computing) · [Full catalog](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Feature-Catalog) · [Common combinations](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Common-Combinations)

---

**Documentation snapshot:** 2026-10-11

**Search aliases:** `BufferOptions`, `AllocationPolicy`, `SnapshotPolicy`, `TryCapture`, `TryRestore`, `ManagedStorage`, `NativeStorage`

**Tags:** `legendarytools/feature`, `legendarytools/deterministic-computing`
