::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#undoredo .section}
[]{#class-undoredo}

# UndoRedo

**Inherits:** :ref:\`Object\<class_Object\>\`

Provides a high-level interface for implementing undo and redo
operations.

::: {#description .classref-introduction-group .section}
## Description

UndoRedo works by registering methods and property changes inside
\"actions\". You can create an action, then provide ways to do and undo
this action using function calls and property changes, then commit the
action.

When an action is committed, all of the `do_*`{.docutils .literal}
methods will run. If the :ref:\`undo()\<class_UndoRedo_method_undo\>\`
method is used, the `undo_*`{.docutils .literal} methods will run. If
the :ref:\`redo()\<class_UndoRedo_method_redo\>\` method is used, once
again, all of the `do_*`{.docutils .literal} methods will run.

Here\'s an example on how to add an action:

Before calling any of the `add_(un)do_*`{.docutils .literal} methods,
you need to first call
:ref:\`create_action()\<class_UndoRedo_method_create_action\>\`.
Afterwards you need to call
:ref:\`commit_action()\<class_UndoRedo_method_commit_action\>\`.

If you don\'t need to register a method, you can leave
:ref:\`add_do_method()\<class_UndoRedo_method_add_do_method\>\` and
:ref:\`add_undo_method()\<class_UndoRedo_method_add_undo_method\>\` out;
the same goes for properties. You can also register more than one
method/property.

If you are making an :ref:\`EditorPlugin\<class_EditorPlugin\>\` and
want to integrate into the editor\'s undo history, use
:ref:\`EditorUndoRedoManager\<class_EditorUndoRedoManager\>\` instead.

If you are registering multiple properties/method which depend on one
another, be aware that by default undo operation are called in the same
order they have been added. Therefore instead of grouping do operation
with their undo operations it is better to group do on one side and undo
on the other as shown below.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- --------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`max_steps\<class_UndoRedo_property_max_steps\>\`   `0`{.docutils .literal}
  --------------------------- --------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                          :ref:\`add_do_method\<class_UndoRedo_method_add_do_method\>\`(callable: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                          :ref:\`add_do_property\<class_UndoRedo_method_add_do_property\>\`(object: :ref:\`Object\<class_Object\>\`, property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                          :ref:\`add_do_reference\<class_UndoRedo_method_add_do_reference\>\`(object: :ref:\`Object\<class_Object\>\`)
  \|void\|                          :ref:\`add_undo_method\<class_UndoRedo_method_add_undo_method\>\`(callable: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                          :ref:\`add_undo_property\<class_UndoRedo_method_add_undo_property\>\`(object: :ref:\`Object\<class_Object\>\`, property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                          :ref:\`add_undo_reference\<class_UndoRedo_method_add_undo_reference\>\`(object: :ref:\`Object\<class_Object\>\`)
  \|void\|                          :ref:\`clear_history\<class_UndoRedo_method_clear_history\>\`(increase_version: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                          :ref:\`commit_action\<class_UndoRedo_method_commit_action\>\`(execute: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                          :ref:\`create_action\<class_UndoRedo_method_create_action\>\`(name: :ref:\`String\<class_String\>\`, merge_mode: :ref:\`MergeMode\<enum_UndoRedo_MergeMode\>\` = 0, backward_undo_ops: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                          :ref:\`end_force_keep_in_merge_ends\<class_UndoRedo_method_end_force_keep_in_merge_ends\>\`()
  :ref:\`String\<class_String\>\`   :ref:\`get_action_name\<class_UndoRedo_method_get_action_name\>\`(id: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`         :ref:\`get_current_action\<class_UndoRedo_method_get_current_action\>\`()
  :ref:\`String\<class_String\>\`   :ref:\`get_current_action_name\<class_UndoRedo_method_get_current_action_name\>\`() \|const\|
  :ref:\`int\<class_int\>\`         :ref:\`get_history_count\<class_UndoRedo_method_get_history_count\>\`()
  :ref:\`int\<class_int\>\`         :ref:\`get_version\<class_UndoRedo_method_get_version\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`       :ref:\`has_redo\<class_UndoRedo_method_has_redo\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`       :ref:\`has_undo\<class_UndoRedo_method_has_undo\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`       :ref:\`is_committing_action\<class_UndoRedo_method_is_committing_action\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`       :ref:\`redo\<class_UndoRedo_method_redo\>\`()
  \|void\|                          :ref:\`start_force_keep_in_merge_ends\<class_UndoRedo_method_start_force_keep_in_merge_ends\>\`()
  :ref:\`bool\<class_bool\>\`       :ref:\`undo\<class_UndoRedo_method_undo\>\`()
  --------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**version_changed**()
:ref:\`🔗\<class_UndoRedo_signal_version_changed\>\`

Called when :ref:\`undo()\<class_UndoRedo_method_undo\>\` or
:ref:\`redo()\<class_UndoRedo_method_redo\>\` was called.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **MergeMode**: :ref:\`🔗\<enum_UndoRedo_MergeMode\>\`

:ref:\`MergeMode\<enum_UndoRedo_MergeMode\>\` **MERGE_DISABLE** =
`0`{.docutils .literal}

Makes \"do\"/\"undo\" operations stay in separate actions.

:ref:\`MergeMode\<enum_UndoRedo_MergeMode\>\` **MERGE_ENDS** =
`1`{.docutils .literal}

Merges this action with the previous one if they have the same name.
Keeps only the first action\'s \"undo\" operations and the last
action\'s \"do\" operations. Useful for sequential changes to a single
value.

:ref:\`MergeMode\<enum_UndoRedo_MergeMode\>\` **MERGE_ALL** =
`2`{.docutils .literal}

Merges this action with the previous one if they have the same name.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **max_steps** = `0`{.docutils .literal}
:ref:\`🔗\<class_UndoRedo_property_max_steps\>\`

- \|void\| **set_max_steps**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_steps**()

The maximum number of steps that can be stored in the undo/redo history.
If the number of stored steps exceeds this limit, older steps are
removed from history and can no longer be reached by calling
:ref:\`undo()\<class_UndoRedo_method_undo\>\`. A value of `0`{.docutils
.literal} or lower means no limit.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_do_method**(callable:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_UndoRedo_method_add_do_method\>\`

Register a :ref:\`Callable\<class_Callable\>\` that will be called when
the action is committed.

------------------------------------------------------------------------

\|void\| **add_do_property**(object: :ref:\`Object\<class_Object\>\`,
property: :ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_UndoRedo_method_add_do_property\>\`

Register a `property`{.docutils .literal} that would change its value to
`value`{.docutils .literal} when the action is committed.

------------------------------------------------------------------------

\|void\| **add_do_reference**(object: :ref:\`Object\<class_Object\>\`)
:ref:\`🔗\<class_UndoRedo_method_add_do_reference\>\`

Register a reference to an object that will be erased if the \"do\"
history is deleted. This is useful for objects added by the \"do\"
action and removed by the \"undo\" action.

When the \"do\" history is deleted, if the object is a
:ref:\`RefCounted\<class_RefCounted\>\`, it will be unreferenced.
Otherwise, it will be freed. Do not use for resources.

``` literal-block

var node = Node2D.new()
undo_redo.create_action("Add node")
undo_redo.add_do_method(add_child.bind(node))
undo_redo.add_do_reference(node)
undo_redo.add_undo_method(remove_child.bind(node))
undo_redo.commit_action()
```

------------------------------------------------------------------------

\|void\| **add_undo_method**(callable:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_UndoRedo_method_add_undo_method\>\`

Register a :ref:\`Callable\<class_Callable\>\` that will be called when
the action is undone.

------------------------------------------------------------------------

\|void\| **add_undo_property**(object: :ref:\`Object\<class_Object\>\`,
property: :ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_UndoRedo_method_add_undo_property\>\`

Register a `property`{.docutils .literal} that would change its value to
`value`{.docutils .literal} when the action is undone.

------------------------------------------------------------------------

\|void\| **add_undo_reference**(object: :ref:\`Object\<class_Object\>\`)
:ref:\`🔗\<class_UndoRedo_method_add_undo_reference\>\`

Register a reference to an object that will be erased if the \"undo\"
history is deleted. This is useful for objects added by the \"undo\"
action and removed by the \"do\" action.

When the \"undo\" history is deleted, if the object is a
:ref:\`RefCounted\<class_RefCounted\>\`, it will be unreferenced.
Otherwise, it will be freed. Do not use for resources.

``` literal-block

var node = $Node2D
undo_redo.create_action("Remove node")
undo_redo.add_do_method(remove_child.bind(node))
undo_redo.add_undo_method(add_child.bind(node))
undo_redo.add_undo_reference(node)
undo_redo.commit_action()
```

------------------------------------------------------------------------

\|void\| **clear_history**(increase_version: :ref:\`bool\<class_bool\>\`
= true) :ref:\`🔗\<class_UndoRedo_method_clear_history\>\`

Clear the undo/redo history and associated references.

Passing `false`{.docutils .literal} to `increase_version`{.docutils
.literal} will prevent the version number from increasing when the
history is cleared.

------------------------------------------------------------------------

\|void\| **commit_action**(execute: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_UndoRedo_method_commit_action\>\`

Commit the action. If `execute`{.docutils .literal} is `true`{.docutils
.literal} (which it is by default), all \"do\" methods/properties are
called/set when this function is called.

------------------------------------------------------------------------

\|void\| **create_action**(name: :ref:\`String\<class_String\>\`,
merge_mode: :ref:\`MergeMode\<enum_UndoRedo_MergeMode\>\` = 0,
backward_undo_ops: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_UndoRedo_method_create_action\>\`

Create a new action. After this is called, do all your calls to
:ref:\`add_do_method()\<class_UndoRedo_method_add_do_method\>\`,
:ref:\`add_undo_method()\<class_UndoRedo_method_add_undo_method\>\`,
:ref:\`add_do_property()\<class_UndoRedo_method_add_do_property\>\`, and
:ref:\`add_undo_property()\<class_UndoRedo_method_add_undo_property\>\`,
then commit the action with
:ref:\`commit_action()\<class_UndoRedo_method_commit_action\>\`.

The way actions are merged is dictated by `merge_mode`{.docutils
.literal}.

The way undo operation are ordered in actions is dictated by
`backward_undo_ops`{.docutils .literal}. When
`backward_undo_ops`{.docutils .literal} is `false`{.docutils .literal}
undo option are ordered in the same order they were added. Which means
the first operation to be added will be the first to be undone.

------------------------------------------------------------------------

\|void\| **end_force_keep_in_merge_ends**()
:ref:\`🔗\<class_UndoRedo_method_end_force_keep_in_merge_ends\>\`

Stops marking operations as to be processed even if the action gets
merged with another in the
:ref:\`MERGE_ENDS\<class_UndoRedo_constant_MERGE_ENDS\>\` mode. See
:ref:\`start_force_keep_in_merge_ends()\<class_UndoRedo_method_start_force_keep_in_merge_ends\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_action_name**(id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_UndoRedo_method_get_action_name\>\`

Gets the action name from its index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_current_action**()
:ref:\`🔗\<class_UndoRedo_method_get_current_action\>\`

Gets the index of the current action.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_current_action_name**() \|const\|
:ref:\`🔗\<class_UndoRedo_method_get_current_action_name\>\`

Gets the name of the current action, equivalent to
[`get_action_name(get_current_action())`{.docutils .literal}](.pre).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_history_count**()
:ref:\`🔗\<class_UndoRedo_method_get_history_count\>\`

Returns how many elements are in the history.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_version**() \|const\|
:ref:\`🔗\<class_UndoRedo_method_get_version\>\`

Gets the version. Every time a new action is committed, the
**UndoRedo**\'s version number is increased automatically.

This is useful mostly to check if something changed from a saved
version.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_redo**() \|const\|
:ref:\`🔗\<class_UndoRedo_method_has_redo\>\`

Returns `true`{.docutils .literal} if a \"redo\" action is available.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_undo**() \|const\|
:ref:\`🔗\<class_UndoRedo_method_has_undo\>\`

Returns `true`{.docutils .literal} if an \"undo\" action is available.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_committing_action**() \|const\|
:ref:\`🔗\<class_UndoRedo_method_is_committing_action\>\`

Returns `true`{.docutils .literal} if the **UndoRedo** is currently
committing the action, i.e. running its \"do\" method or property change
(see :ref:\`commit_action()\<class_UndoRedo_method_commit_action\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **redo**()
:ref:\`🔗\<class_UndoRedo_method_redo\>\`

Redo the last action.

------------------------------------------------------------------------

\|void\| **start_force_keep_in_merge_ends**()
:ref:\`🔗\<class_UndoRedo_method_start_force_keep_in_merge_ends\>\`

Marks the next \"do\" and \"undo\" operations to be processed even if
the action gets merged with another in the
:ref:\`MERGE_ENDS\<class_UndoRedo_constant_MERGE_ENDS\>\` mode. Return
to normal operation using
:ref:\`end_force_keep_in_merge_ends()\<class_UndoRedo_method_end_force_keep_in_merge_ends\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **undo**()
:ref:\`🔗\<class_UndoRedo_method_undo\>\`

Undo the last action.
:::
::::::::::
:::::::::::
