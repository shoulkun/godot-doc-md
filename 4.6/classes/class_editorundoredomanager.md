::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#editorundoredomanager .section}
[]{#class-editorundoredomanager}

# EditorUndoRedoManager

**Inherits:** :ref:\`Object\<class_Object\>\`

Manages undo history of scenes opened in the editor.

::: {#description .classref-introduction-group .section}
## Description

**EditorUndoRedoManager** is a manager for
:ref:\`UndoRedo\<class_UndoRedo\>\` objects associated with edited
scenes. Each scene has its own undo history and
**EditorUndoRedoManager** ensures that each action performed in the
editor gets associated with a proper scene. For actions not related to
scenes (:ref:\`ProjectSettings\<class_ProjectSettings\>\` edits,
external resources, etc.), a separate global history is used.

The usage is mostly the same as :ref:\`UndoRedo\<class_UndoRedo\>\`. You
create and commit actions and the manager automatically decides
under-the-hood what scenes it belongs to. The scene is deduced based on
the first operation in an action, using the object from the operation.
The rules are as follows:

- If the object is a :ref:\`Node\<class_Node\>\`, use the currently
  edited scene;
- If the object is a built-in resource, use the scene from its path;
- If the object is external resource or anything else, use global
  history.

This guessing can sometimes yield false results, so you can provide a
custom context object when creating an action.

**EditorUndoRedoManager** is intended to be used by Godot editor
plugins. You can obtain it using
:ref:\`EditorPlugin.get_undo_redo()\<class_EditorPlugin_method_get_undo_redo\>\`.
For non-editor uses or plugins that don\'t need to integrate with the
editor\'s undo history, use :ref:\`UndoRedo\<class_UndoRedo\>\` instead.

The manager\'s API is mostly the same as in
:ref:\`UndoRedo\<class_UndoRedo\>\`, so you can refer to its
documentation for more examples. The main difference is that
**EditorUndoRedoManager** uses object + method name for actions, instead
of :ref:\`Callable\<class_Callable\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                              :ref:\`add_do_method\<class_EditorUndoRedoManager_method_add_do_method\>\`(object: :ref:\`Object\<class_Object\>\`, method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  \|void\|                              :ref:\`add_do_property\<class_EditorUndoRedoManager_method_add_do_property\>\`(object: :ref:\`Object\<class_Object\>\`, property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                              :ref:\`add_do_reference\<class_EditorUndoRedoManager_method_add_do_reference\>\`(object: :ref:\`Object\<class_Object\>\`)
  \|void\|                              :ref:\`add_undo_method\<class_EditorUndoRedoManager_method_add_undo_method\>\`(object: :ref:\`Object\<class_Object\>\`, method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  \|void\|                              :ref:\`add_undo_property\<class_EditorUndoRedoManager_method_add_undo_property\>\`(object: :ref:\`Object\<class_Object\>\`, property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                              :ref:\`add_undo_reference\<class_EditorUndoRedoManager_method_add_undo_reference\>\`(object: :ref:\`Object\<class_Object\>\`)
  \|void\|                              :ref:\`clear_history\<class_EditorUndoRedoManager_method_clear_history\>\`(id: :ref:\`int\<class_int\>\` = -99, increase_version: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                              :ref:\`commit_action\<class_EditorUndoRedoManager_method_commit_action\>\`(execute: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                              :ref:\`create_action\<class_EditorUndoRedoManager_method_create_action\>\`(name: :ref:\`String\<class_String\>\`, merge_mode: :ref:\`MergeMode\<enum_UndoRedo_MergeMode\>\` = 0, custom_context: :ref:\`Object\<class_Object\>\` = null, backward_undo_ops: :ref:\`bool\<class_bool\>\` = false, mark_unsaved: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                              :ref:\`force_fixed_history\<class_EditorUndoRedoManager_method_force_fixed_history\>\`()
  :ref:\`UndoRedo\<class_UndoRedo\>\`   :ref:\`get_history_undo_redo\<class_EditorUndoRedoManager_method_get_history_undo_redo\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_object_history_id\<class_EditorUndoRedoManager_method_get_object_history_id\>\`(object: :ref:\`Object\<class_Object\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`is_committing_action\<class_EditorUndoRedoManager_method_is_committing_action\>\`() \|const\|
  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**history_changed**()
:ref:\`🔗\<class_EditorUndoRedoManager_signal_history_changed\>\`

Emitted when the list of actions in any history has changed, either when
an action is committed or a history is cleared.

------------------------------------------------------------------------

**version_changed**()
:ref:\`🔗\<class_EditorUndoRedoManager_signal_version_changed\>\`

Emitted when the version of any history has changed as a result of undo
or redo call.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **SpecialHistory**:
:ref:\`🔗\<enum_EditorUndoRedoManager_SpecialHistory\>\`

:ref:\`SpecialHistory\<enum_EditorUndoRedoManager_SpecialHistory\>\`
**GLOBAL_HISTORY** = `0`{.docutils .literal}

Global history not associated with any scene, but with external
resources etc.

:ref:\`SpecialHistory\<enum_EditorUndoRedoManager_SpecialHistory\>\`
**REMOTE_HISTORY** = [`-9`{.docutils .literal}](.pre)

History associated with remote inspector. Used when live editing a
running project.

:ref:\`SpecialHistory\<enum_EditorUndoRedoManager_SpecialHistory\>\`
**INVALID_HISTORY** = [`-99`{.docutils .literal}](.pre)

Invalid \"null\" history. It\'s a special value, not associated with any
object.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_do_method**(object: :ref:\`Object\<class_Object\>\`,
method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_EditorUndoRedoManager_method_add_do_method\>\`

Register a method that will be called when the action is committed (i.e.
the \"do\" action).

If this is the first operation, the `object`{.docutils .literal} will be
used to deduce target undo history.

------------------------------------------------------------------------

\|void\| **add_do_property**(object: :ref:\`Object\<class_Object\>\`,
property: :ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_EditorUndoRedoManager_method_add_do_property\>\`

Register a property value change for \"do\".

If this is the first operation, the `object`{.docutils .literal} will be
used to deduce target undo history.

------------------------------------------------------------------------

\|void\| **add_do_reference**(object: :ref:\`Object\<class_Object\>\`)
:ref:\`🔗\<class_EditorUndoRedoManager_method_add_do_reference\>\`

Register a reference for \"do\" that will be erased if the \"do\"
history is lost. This is useful mostly for new nodes created for the
\"do\" call. Do not use for resources.

------------------------------------------------------------------------

\|void\| **add_undo_method**(object: :ref:\`Object\<class_Object\>\`,
method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_EditorUndoRedoManager_method_add_undo_method\>\`

Register a method that will be called when the action is undone (i.e.
the \"undo\" action).

If this is the first operation, the `object`{.docutils .literal} will be
used to deduce target undo history.

------------------------------------------------------------------------

\|void\| **add_undo_property**(object: :ref:\`Object\<class_Object\>\`,
property: :ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_EditorUndoRedoManager_method_add_undo_property\>\`

Register a property value change for \"undo\".

If this is the first operation, the `object`{.docutils .literal} will be
used to deduce target undo history.

------------------------------------------------------------------------

\|void\| **add_undo_reference**(object: :ref:\`Object\<class_Object\>\`)
:ref:\`🔗\<class_EditorUndoRedoManager_method_add_undo_reference\>\`

Register a reference for \"undo\" that will be erased if the \"undo\"
history is lost. This is useful mostly for nodes removed with the \"do\"
call (not the \"undo\" call!).

------------------------------------------------------------------------

\|void\| **clear_history**(id: :ref:\`int\<class_int\>\` = -99,
increase_version: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_EditorUndoRedoManager_method_clear_history\>\`

Clears the given undo history. You can clear history for a specific
scene, global history, or for all histories at once (except
:ref:\`REMOTE_HISTORY\<class_EditorUndoRedoManager_constant_REMOTE_HISTORY\>\`)
if `id`{.docutils .literal} is
:ref:\`INVALID_HISTORY\<class_EditorUndoRedoManager_constant_INVALID_HISTORY\>\`.

If `increase_version`{.docutils .literal} is `true`{.docutils .literal},
the undo history version will be increased, marking it as unsaved.
Useful for operations that modify the scene, but don\'t support undo.

``` literal-block

var scene_root = EditorInterface.get_edited_scene_root()
var undo_redo = EditorInterface.get_editor_undo_redo()
undo_redo.clear_history(undo_redo.get_object_history_id(scene_root))
```

**Note:** If you want to mark an edited scene as unsaved without
clearing its history, use
:ref:\`EditorInterface.mark_scene_as_unsaved()\<class_EditorInterface_method_mark_scene_as_unsaved\>\`
instead.

------------------------------------------------------------------------

\|void\| **commit_action**(execute: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_EditorUndoRedoManager_method_commit_action\>\`

Commits the action. If `execute`{.docutils .literal} is `true`{.docutils
.literal} (default), all \"do\" methods/properties are called/set when
this function is called.

------------------------------------------------------------------------

\|void\| **create_action**(name: :ref:\`String\<class_String\>\`,
merge_mode: :ref:\`MergeMode\<enum_UndoRedo_MergeMode\>\` = 0,
custom_context: :ref:\`Object\<class_Object\>\` = null,
backward_undo_ops: :ref:\`bool\<class_bool\>\` = false, mark_unsaved:
:ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_EditorUndoRedoManager_method_create_action\>\`

Create a new action. After this is called, do all your calls to
:ref:\`add_do_method()\<class_EditorUndoRedoManager_method_add_do_method\>\`,
:ref:\`add_undo_method()\<class_EditorUndoRedoManager_method_add_undo_method\>\`,
:ref:\`add_do_property()\<class_EditorUndoRedoManager_method_add_do_property\>\`,
and
:ref:\`add_undo_property()\<class_EditorUndoRedoManager_method_add_undo_property\>\`,
then commit the action with
:ref:\`commit_action()\<class_EditorUndoRedoManager_method_commit_action\>\`.

The way actions are merged is dictated by the `merge_mode`{.docutils
.literal} argument.

If `custom_context`{.docutils .literal} object is provided, it will be
used for deducing target history (instead of using the first operation).

The way undo operation are ordered in actions is dictated by
`backward_undo_ops`{.docutils .literal}. When
`backward_undo_ops`{.docutils .literal} is `false`{.docutils .literal}
undo option are ordered in the same order they were added. Which means
the first operation to be added will be the first to be undone.

If `mark_unsaved`{.docutils .literal} is `false`{.docutils .literal},
the action will not mark the history as unsaved. This is useful for
example for actions that change a selection, or a setting that will be
saved automatically. Otherwise, this should be left to `true`{.docutils
.literal} if the action requires saving by the user or if it can cause
data loss when left unsaved.

------------------------------------------------------------------------

\|void\| **force_fixed_history**()
:ref:\`🔗\<class_EditorUndoRedoManager_method_force_fixed_history\>\`

Forces the next operation (e.g.
:ref:\`add_do_method()\<class_EditorUndoRedoManager_method_add_do_method\>\`)
to use the action\'s history rather than guessing it from the object.
This is sometimes needed when a history can\'t be correctly determined,
like for a nested resource that doesn\'t have a path yet.

This method should only be used when absolutely necessary, otherwise it
might cause invalid history state. For most of complex cases, the
`custom_context`{.docutils .literal} parameter of
:ref:\`create_action()\<class_EditorUndoRedoManager_method_create_action\>\`
is sufficient.

------------------------------------------------------------------------

:ref:\`UndoRedo\<class_UndoRedo\>\` **get_history_undo_redo**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_EditorUndoRedoManager_method_get_history_undo_redo\>\`

Returns the :ref:\`UndoRedo\<class_UndoRedo\>\` object associated with
the given history `id`{.docutils .literal}.

`id`{.docutils .literal} above `0`{.docutils .literal} are mapped to the
opened scene tabs (but it doesn\'t match their order). `id`{.docutils
.literal} of `0`{.docutils .literal} or lower have special meaning (see
:ref:\`SpecialHistory\<enum_EditorUndoRedoManager_SpecialHistory\>\`).

Best used with
:ref:\`get_object_history_id()\<class_EditorUndoRedoManager_method_get_object_history_id\>\`.
This method is only provided in case you need some more advanced methods
of :ref:\`UndoRedo\<class_UndoRedo\>\` (but keep in mind that directly
operating on the :ref:\`UndoRedo\<class_UndoRedo\>\` object might affect
editor\'s stability).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_object_history_id**(object:
:ref:\`Object\<class_Object\>\`) \|const\|
:ref:\`🔗\<class_EditorUndoRedoManager_method_get_object_history_id\>\`

Returns the history ID deduced from the given `object`{.docutils
.literal}. It can be used with
:ref:\`get_history_undo_redo()\<class_EditorUndoRedoManager_method_get_history_undo_redo\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_committing_action**() \|const\|
:ref:\`🔗\<class_EditorUndoRedoManager_method_is_committing_action\>\`

Returns `true`{.docutils .literal} if the **EditorUndoRedoManager** is
currently committing the action, i.e. running its \"do\" method or
property change (see
:ref:\`commit_action()\<class_EditorUndoRedoManager_method_commit_action\>\`).
:::
::::::::
:::::::::
