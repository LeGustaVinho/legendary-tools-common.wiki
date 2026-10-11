# ViewDataEventBinder

**Category:** [Binding and Scripting](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Binding-and-Scripting) · **Kind:** Runtime + Editor

Polls source changes, evaluates AND/OR comparison clauses and invokes UnityEvents or public Task-returning methods.

**Common use:** Trigger behavior when model conditions change.

**Includes:** `ViewDataEventBinder`, `ViewDataEventBinding`, `EventBindingCondition`, `EventBindingConditionClause`, `EventBindingAction`.

**Scope:** Task actions accept public non-generic methods returning Task, not Task<T>. Disabling a binding does not cancel its underlying Task.

**Related:** [ViewDataBinder](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ViewDataBinder) · [AsyncWait](https://github.com/LeGustaVinho/legendary-tools-common/wiki/AsyncWait) · [Binding Profiles and Contexts](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Binding-Profiles-and-Contexts) · [Binding Conditions and Recovery Policies](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Binding-Conditions-and-Recovery-Policies) · [ScriptableObject Events](https://github.com/LeGustaVinho/legendary-tools-common/wiki/ScriptableObject-Events) · [Binding Inspector and Diagnostics](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Binding-Inspector-and-Diagnostics).

**Source:** [Core/ViewDataBinder/Runtime/Events/](https://github.com/LeGustaVinho/legendary-tools-common/tree/master/Core/ViewDataBinder/Runtime/Events) · [Core/ViewDataBinder/Runtime/Execution/TaskMethodBindingUtility.cs](https://github.com/LeGustaVinho/legendary-tools-common/blob/master/Core/ViewDataBinder/Runtime/Execution/TaskMethodBindingUtility.cs) · [Core/ViewDataBinder/Runtime/Execution/BindingTaskObserver.cs](https://github.com/LeGustaVinho/legendary-tools-common/blob/master/Core/ViewDataBinder/Runtime/Execution/BindingTaskObserver.cs) · [Core/ViewDataBinder/Editor/Inspectors/ViewDataEventBinderEditor.cs](https://github.com/LeGustaVinho/legendary-tools-common/blob/master/Core/ViewDataBinder/Editor/Inspectors/ViewDataEventBinderEditor.cs).

[Category](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Category-Binding-and-Scripting) · [Full catalog](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Feature-Catalog) · [Common combinations](https://github.com/LeGustaVinho/legendary-tools-common/wiki/Common-Combinations)

---

**Documentation snapshot:** 2026-10-11

**Search aliases:** `ViewDataEventBinding`, `EventBindingCondition`, `EventBindingConditionClause`, `EventBindingAction`

**Tags:** `legendarytools/feature`, `legendarytools/binding-and-scripting`
