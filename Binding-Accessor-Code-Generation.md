# Binding Accessor Code Generation

**Category:** [Binding and Scripting](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Binding-and-Scripting) · **Kind:** Editor

Editor/build scanning generates member accessors and eligible typed direct plans, with reflection fallback for unsupported paths.

**Common use:** Reduce reflective calls in player builds and IL2CPP binding workloads.

**Includes:** `BindingAccessorCodeGenerator`, `BindingGeneratedAccessorRegistry`, `BindingGeneratedDirectPlanRegistry`.

**Scope:** Generated accessors cover supported public paths. If generation changes source during a build, Unity must compile it before the build is started again.

**Related:** [Binding Backends and Execution](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Binding-Backends-and-Execution) · [ViewDataBinder](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ViewDataBinder).

**Source:** [Core/ViewDataBinder/Editor/CodeGeneration/](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/ViewDataBinder/Editor/CodeGeneration) · [Core/ViewDataBinder/Runtime/Backends/](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/ViewDataBinder/Runtime/Backends) · [Core/ViewDataBinder/Runtime/Backends/BindingReflectionAccessorFactory.cs](https://github.com/LeGustaVinho/legendary-tools-common/blob/master/Core/ViewDataBinder/Runtime/Backends/BindingReflectionAccessorFactory.cs).

[Category](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Binding-and-Scripting) · [Full catalog](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Feature-Catalog) · [Common combinations](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Common-Combinations)

---

**Documentation snapshot:** 2026-10-11

**Search aliases:** `BindingAccessorCodeGenerator`, `BindingGeneratedAccessorRegistry`, `BindingGeneratedDirectPlanRegistry`

**Tags:** `legendarytools/feature`, `legendarytools/binding-and-scripting`
