# Common Combinations

**Existing integration** means the modules already connect in source. **Suggested workflow** means application glue is needed; these recipes are ideas, not verified end-to-end examples.

## Reliable game startup

**Existing integration:** [GameInitialization](https://github.com/LeGustaVinho/legendary-tools-common/wiki/GameInitialization) + [Maestro Task Orchestration](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Maestro-Task-Orchestration) + [Internet Connection Checks](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Internet-Connection-Checks) + [AsyncWait](https://github.com/LeGustaVinho/legendary-tools-common/wiki/AsyncWait) + [Maestro Graph Editor](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Maestro-Graph-Editor).

Initialization assets feed Maestro tasks; dependency and connectivity checks order startup, while the graph editor helps author the sequence.

## Configurable pooled actors

**Existing integration:** [Actor Lifecycle System](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Actor-Lifecycle-System) + [Configurable Actors](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Configurable-Actors) + [Poolable Actors](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Poolable-Actors) + [Actor Asset Loading](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Actor-Asset-Loading) + [Asset Provider and Loaders](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Asset-Provider-and-Loaders) + [Object Pooling](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Object-Pooling).

Actor variants carry config assets, resolve prefab loaders and create/release pooled bodies. Select the actor subclass that matches the desired lifecycle.

## Music and interface sounds

**Existing integration:** [Bragi Audio Hub](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Bragi-Audio-Hub) + [Audio Configs and Settings](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Audio-Configs-and-Settings) + [Audio Groups](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Audio-Groups) + [AudioHandler](https://github.com/LeGustaVinho/legendary-tools-common/wiki/AudioHandler) + [Jukebox Playlists](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Jukebox-Playlists) + [UIAudioTrigger](https://github.com/LeGustaVinho/legendary-tools-common/wiki/UIAudioTrigger).

Bragi manages handlers; authored configs/groups feed playlists and UI triggers. Handler completion advances Jukebox playback.

## Conditional live buffs

**Existing integration:** [Attribute Definitions and Instances V2](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Attribute-Definitions-and-Instances-V2) + [Attribute Entities and Scopes V2](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Attribute-Entities-and-Scopes-V2) + [Attribute Modifiers V2](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Attribute-Modifiers-V2) + [Expression-Based Modifier Conditions](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Expression-Based-Modifier-Conditions) + [Generic Expression Engine](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Generic-Expression-Engine) + [Expression Providers and Scopes](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Expression-Providers-and-Scopes).

V2 modifier sessions use expression-based eligibility and entity scope/variable adapters to keep reactive modifiers current.

## Reusable prefab lists

**Existing integration:** [ViewDataListBinder](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ViewDataListBinder) + [Binding Profiles and Contexts](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Binding-Profiles-and-Contexts) + [ViewDataBinder](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ViewDataBinder) + [ViewDataEventBinder](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ViewDataEventBinder) + [ScrollRect Viewport Utilities](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ScrollRect-Viewport-Utilities).

List items receive named contexts and runtime model injection before activation; child value/event binders can reuse profile definitions.

## Observable settings forms

**Existing integration:** [Observable Values](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Observable-Values) + [Reactive Component Bindings](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Reactive-Component-Bindings) + [Fluent Reactive Bindings](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Fluent-Reactive-Bindings) + [Reactive Binding Lifetime](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Reactive-Binding-Lifetime) + [Reactive Bindings Debugger](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Reactive-Bindings-Debugger).

Component binding adapters synchronize Observable values and UI; handles/anchors manage cleanup and the debugger displays registered bindings.

## Nearby world labels

**Existing integration:** [ProximityDetector](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ProximityDetector) + [Proximity UI](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Proximity-UI) + [UIFollowTransform](https://github.com/LeGustaVinho/legendary-tools-common/wiki/UIFollowTransform).

ProximityUi creates/removes follow-transform UI views as detectable objects enter or leave the trigger.

## Screen and modal navigation

**Existing integration:** [ScreenFlow Navigation](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ScreenFlow-Navigation) + [Screen Views and Controllers](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Screen-Views-and-Controllers) + [Popup Views and Controllers](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Popup-Views-and-Controllers) + [ScreenFlow UI Triggers and Back Rules](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ScreenFlow-UI-Triggers-and-Back-Rules) + [ScreenFlow Editor Setup](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ScreenFlow-Editor-Setup) + [Asset Provider and Loaders](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Asset-Provider-and-Loaders).

Flow configs, loaders, queued commands and popup policies coordinate authored view lifecycles and navigation history.

## Trusted offline progression

**Existing integration:** [Chronos Time and Offline Progress](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Chronos-Time-and-Offline-Progress) + [Chronos Time Providers](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Chronos-Time-Providers) + [Chronos Trusted State and Policies](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Chronos-Trusted-State-and-Policies) + [Persistence](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Persistence) + [Chronos Time Control Editor](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Chronos-Time-Control-Editor).

Chronos provider sync and signed persisted state establish time status; the time-control window helps test elapsed-time scenarios.

## Deterministic rollback world

**Existing integration:** [Fixed-Point Scalars](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Fixed-Point-Scalars) + [FixedRandom](https://github.com/LeGustaVinho/legendary-tools-common/wiki/FixedRandom) + [Fixed-Point Deterministic Adapters](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Fixed-Point-Deterministic-Adapters) + [Deterministic Sequence Collections](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Sequence-Collections) + [Deterministic State Registry](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-State-Registry) + [Deterministic Input History](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Input-History) + [Deterministic World History](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-World-History) + [Lockstep and Rollback Simulation](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Lockstep-and-Rollback-Simulation) + [Deterministic Event Ledger](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Event-Ledger).

Register deterministic state and RNG, freeze compatibility rules, then drive tick inputs and checkpoint retention. Keep presentation reactions behind event confirmation/retraction handling.

## Replayable network matches

**Existing integration:** [Lockstep and Rollback Simulation](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Lockstep-and-Rollback-Simulation) + [Deterministic Network Sessions](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Network-Sessions) + [Deterministic Raft Coordination](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Raft-Coordination) + [Deterministic Transport and Loopback Network](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Transport-and-Loopback-Network) + [Deterministic Replay Archive](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Replay-Archive) + [Canonical Checkpoints and Codecs](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Canonical-Checkpoints-and-Codecs).

Sessions coordinate inputs/commits and migration; canonical checkpoints and replay archives restore or inspect a match. Supply the real application transport.

## Focused AI coding context

**Existing integration:** [Roslyn Installer](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Roslyn-Installer) + [CSharp Type Index](https://github.com/LeGustaVinho/legendary-tools-common/wiki/CSharp-Type-Index) + [Source Dependency Scanner](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Source-Dependency-Scanner) + [CSharp Files Aggregator](https://github.com/LeGustaVinho/legendary-tools-common/wiki/CSharp-Files-Aggregator) + [CSharp Implementation Stripper](https://github.com/LeGustaVinho/legendary-tools-common/wiki/CSharp-Implementation-Stripper) + [AI Clipboard Pipeline](https://github.com/LeGustaVinho/legendary-tools-common/wiki/AI-Clipboard-Pipeline) + [Compilation Error Reports](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Compilation-Error-Reports) + [Manual Code Control](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Manual-Code-Control).

Type-index/dependency tooling expands aggregation inputs; transforms reduce output. Clipboard application and compile reports support the follow-up edit/compile cycle.

## Inventory screen

**Suggested workflow:** [Inventory](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Inventory) + [ViewDataListBinder](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ViewDataListBinder) + [ViewDataBinder](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ViewDataBinder) + [UI Drag and Drop](https://github.com/LeGustaVinho/legendary-tools-common/wiki/UI-Drag-and-Drop) + [ScreenFlow Navigation](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ScreenFlow-Navigation) + [UIAudioTrigger](https://github.com/LeGustaVinho/legendary-tools-common/wiki/UIAudioTrigger).

Project inventory quantities into item rows, bind labels and wire drag/drop commands back to inventory operations. Add application-specific item/slot rules and refresh triggers.

## Hex-grid pathfinding

**Suggested workflow:** [Hex Grid](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Hex-Grid) + [AStar Pathfinding](https://github.com/LeGustaVinho/legendary-tools-common/wiki/AStar-Pathfinding) + [Priority Queues](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Priority-Queues) + [MeshUtil](https://github.com/LeGustaVinho/legendary-tools-common/wiki/MeshUtil).

Use hex coordinates/layout for the board and implement IAStar neighbors/heuristic over its cells; generate board visuals with mesh helpers.

## Data-driven content pipeline

**Suggested workflow:** [Spreadsheet Importer](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Spreadsheet-Importer) + [Multi-Asset ScriptableObject Editor](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Multi-Asset-ScriptableObject-Editor) + [ScriptableObject Variants](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ScriptableObject-Variants) + [Config-to-Enum Weaver](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Config-to-Enum-Weaver) + [Config Name Constants Weaver](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Config-Name-Constants-Weaver).

Import tabular configs, compare them in the multi-asset editor, author variants where appropriate and regenerate identifiers for supported config listings.

## Large-world interaction UI

**Suggested workflow:** [Global Coordinates](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Global-Coordinates) + [Floating Origin](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Floating-Origin) + [Spatial Hash Scene Integration](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Spatial-Hash-Scene-Integration) + [ScreenToWorldInfo](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ScreenToWorldInfo) + [UIFollowTransform](https://github.com/LeGustaVinho/legendary-tools-common/wiki/UIFollowTransform).

Use global coordinates for persistent locations and local transforms for presentation; explicitly refresh spatial bounds after origin shifts and connect pointer/UI behavior.

## Asset cleanup investigation

**Suggested workflow:** [AssetGuidMapper](https://github.com/LeGustaVinho/legendary-tools-common/wiki/AssetGuidMapper) + [Reference Tracker](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Reference-Tracker) + [Missing Reference Scanner](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Missing-Reference-Scanner) + [Orphan Asset Scanner](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Orphan-Asset-Scanner) + [Asset Navigator](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Asset-Navigator).

Trace references, repair broken links and review orphan candidates with knowledge of dynamic loading before deciding what to remove.

## Performance investigation

**Suggested workflow:** [Domain Reload Analyzer](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Domain-Reload-Analyzer) + [Manual Code Control](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Manual-Code-Control) + [Rendering Performance Hub](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Rendering-Performance-Hub) + [Renderer Audit](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Renderer-Audit) + [UI Texture Size Optimizer](https://github.com/LeGustaVinho/legendary-tools-common/wiki/UI-Texture-Size-Optimizer) + [Binding Inspector and Diagnostics](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Binding-Inspector-and-Diagnostics).

Choose the analyzer for the observed bottleneck: code reload, rendering, UI texture imports or binding execution. Use findings to target changes.

## Recoverable component setup

**Suggested workflow:** [Serialized Snapshot Library](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Serialized-Snapshot-Library) + [Copy Serialized Values](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Copy-Serialized-Values) + [Reference Transfer](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Reference-Transfer) + [Reference Tracker](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Reference-Tracker).

Capture a reusable serialized setup, preview application and remap references to the target hierarchy; inspect reference results afterward.

## Bounded deterministic ECS-style data

**Suggested workflow:** [Deterministic SparseSet](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-SparseSet) + [Deterministic SlotMap](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-SlotMap) + [Deterministic Command Buffers](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-Command-Buffers) + [Deterministic State Registry](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Deterministic-State-Registry) + [Fixed-Point Unity Integration](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Fixed-Point-Unity-Integration).

Use application-owned entity IDs, dense components and ordered command merging, then register all logical state. Complete Native jobs before publishing checkpoints.

[Start here](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Home) · [Full catalog](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Feature-Catalog)

---

**Documentation snapshot:** 2026-10-11

**Tags:** `legendarytools/combinations`
