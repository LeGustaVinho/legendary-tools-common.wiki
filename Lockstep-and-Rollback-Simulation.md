# Lockstep and Rollback Simulation

**Category:** [Deterministic Computing](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Deterministic-Computing) · **Kind:** Runtime

A tick runner advances lockstep or predicted simulation, restores checkpoints, resimulates and confirms progress.

**Common use:** Build deterministic gameplay driven by normalized inputs.

**Includes:** `DeterministicSimulationRunner`, `CounterSimulation`, `NativeCounterSimulation`.

**Scope:** The simulation step is application-supplied. Tick coordination, history, replay and sessions run on the Managed host; Native kernels can execute in Burst.

**Related:** [Deterministic World History](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-World-History) · [Deterministic Input History](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Input-History) · [Deterministic Event Ledger](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Event-Ledger) · [Deterministic Command Buffers](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Command-Buffers) · [Deterministic Runtime Context](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Runtime-Context) · [Deterministic Replay Archive](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Replay-Archive) · [Deterministic Network Sessions](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Network-Sessions) · [Tests and Validation Harnesses](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Tests-and-Validation-Harnesses).

**Source:** [Core/DataStructure/Deterministic/Runtime/SimulationRunner.cs](https://github.com/LeGustaVinho/legendary-tools-common/blob/master/Core/DataStructure/Deterministic/Runtime/SimulationRunner.cs) · [Core/DataStructure/Deterministic/Runtime/Samples/](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/DataStructure/Deterministic/Runtime/Samples).

[Category](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Deterministic-Computing) · [Full catalog](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Feature-Catalog) · [Common combinations](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Common-Combinations)

---

**Documentation snapshot:** 2026-10-11

**Search aliases:** `DeterministicSimulationRunner`, `CounterSimulation`, `NativeCounterSimulation`

**Tags:** `legendarytools/feature`, `legendarytools/deterministic-computing`
