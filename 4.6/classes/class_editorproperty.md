:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#editorproperty .section}
[]{#class-editorproperty}

# EditorProperty

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Custom control for editing properties that can be added to the
:ref:\`EditorInspector\<class_EditorInspector\>\`.

::: {#description .classref-introduction-group .section}
## Description

A custom control for editing properties that can be added to the
:ref:\`EditorInspector\<class_EditorInspector\>\`. It is added via
:ref:\`EditorInspectorPlugin\<class_EditorInspectorPlugin\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------- ----------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                    :ref:\`checkable\<class_EditorProperty_property_checkable\>\`                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                    :ref:\`checked\<class_EditorProperty_property_checked\>\`                     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                    :ref:\`deletable\<class_EditorProperty_property_deletable\>\`                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                    :ref:\`draw_background\<class_EditorProperty_property_draw_background\>\`     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                    :ref:\`draw_label\<class_EditorProperty_property_draw_label\>\`               `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                    :ref:\`draw_warning\<class_EditorProperty_property_draw_warning\>\`           `false`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`   focus_mode                                                                    `3`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`bool\<class_bool\>\`                    :ref:\`keying\<class_EditorProperty_property_keying\>\`                       `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                :ref:\`label\<class_EditorProperty_property_label\>\`                         `""`{.docutils .literal}
  :ref:\`float\<class_float\>\`                  :ref:\`name_split_ratio\<class_EditorProperty_property_name_split_ratio\>\`   `0.5`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                    :ref:\`read_only\<class_EditorProperty_property_read_only\>\`                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                    :ref:\`selectable\<class_EditorProperty_property_selectable\>\`               `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                    :ref:\`use_folding\<class_EditorProperty_property_use_folding\>\`             `false`{.docutils .literal}
  ---------------------------------------------- ----------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                  :ref:\`_set_read_only\<class_EditorProperty_private_method__set_read_only\>\`(read_only: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                  :ref:\`_update_property\<class_EditorProperty_private_method__update_property\>\`() \|virtual\|
  \|void\|                                  :ref:\`add_focusable\<class_EditorProperty_method_add_focusable\>\`(control: :ref:\`Control\<class_Control\>\`)
  \|void\|                                  :ref:\`deselect\<class_EditorProperty_method_deselect\>\`()
  \|void\|                                  :ref:\`emit_changed\<class_EditorProperty_method_emit_changed\>\`(property: :ref:\`StringName\<class_StringName\>\`, value: :ref:\`Variant\<class_Variant\>\`, field: :ref:\`StringName\<class_StringName\>\` = &\"\", changing: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Object\<class_Object\>\`           :ref:\`get_edited_object\<class_EditorProperty_method_get_edited_object\>\`()
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_edited_property\<class_EditorProperty_method_get_edited_property\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_selected\<class_EditorProperty_method_is_selected\>\`() \|const\|
  \|void\|                                  :ref:\`select\<class_EditorProperty_method_select\>\`(focusable: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                  :ref:\`set_bottom_editor\<class_EditorProperty_method_set_bottom_editor\>\`(editor: :ref:\`Control\<class_Control\>\`)
  \|void\|                                  :ref:\`set_label_reference\<class_EditorProperty_method_set_label_reference\>\`(control: :ref:\`Control\<class_Control\>\`)
  \|void\|                                  :ref:\`set_object_and_property\<class_EditorProperty_method_set_object_and_property\>\`(object: :ref:\`Object\<class_Object\>\`, property: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                  :ref:\`update_property\<class_EditorProperty_method_update_property\>\`()
  ----------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**multiple_properties_changed**(properties:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`, value:
:ref:\`Array\<class_Array\>\`)
:ref:\`🔗\<class_EditorProperty_signal_multiple_properties_changed\>\`

Emit it if you want multiple properties modified at the same time. Do
not use if added via
:ref:\`EditorInspectorPlugin._parse_property()\<class_EditorInspectorPlugin_private_method__parse_property\>\`.

------------------------------------------------------------------------

**object_id_selected**(property:
:ref:\`StringName\<class_StringName\>\`, id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_EditorProperty_signal_object_id_selected\>\`

Used by sub-inspectors. Emit it if what was selected was an Object ID.

------------------------------------------------------------------------

**property_can_revert_changed**(property:
:ref:\`StringName\<class_StringName\>\`, can_revert:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorProperty_signal_property_can_revert_changed\>\`

Emitted when the revertability (i.e., whether it has a non-default value
and thus is displayed with a revert icon) of a property has changed.

------------------------------------------------------------------------

**property_changed**(property: :ref:\`StringName\<class_StringName\>\`,
value: :ref:\`Variant\<class_Variant\>\`, field:
:ref:\`StringName\<class_StringName\>\`, changing:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorProperty_signal_property_changed\>\`

Do not emit this manually, use the
:ref:\`emit_changed()\<class_EditorProperty_method_emit_changed\>\`
method instead.

------------------------------------------------------------------------

**property_checked**(property: :ref:\`StringName\<class_StringName\>\`,
checked: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorProperty_signal_property_checked\>\`

Emitted when a property was checked. Used internally.

------------------------------------------------------------------------

**property_deleted**(property: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_EditorProperty_signal_property_deleted\>\`

Emitted when a property was deleted. Used internally.

------------------------------------------------------------------------

**property_favorited**(property:
:ref:\`StringName\<class_StringName\>\`, favorited:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorProperty_signal_property_favorited\>\`

Emit it if you want to mark a property as favorited, making it appear at
the top of the inspector.

------------------------------------------------------------------------

**property_keyed**(property: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_EditorProperty_signal_property_keyed\>\`

Emit it if you want to add this value as an animation key (check for
keying being enabled first).

------------------------------------------------------------------------

**property_keyed_with_value**(property:
:ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_EditorProperty_signal_property_keyed_with_value\>\`

Emit it if you want to key a property with a single value.

------------------------------------------------------------------------

**property_overridden**()
:ref:\`🔗\<class_EditorProperty_signal_property_overridden\>\`

Emitted when a setting override for the current project is requested.

------------------------------------------------------------------------

**property_pinned**(property: :ref:\`StringName\<class_StringName\>\`,
pinned: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorProperty_signal_property_pinned\>\`

Emit it if you want to mark (or unmark) the value of a property for
being saved regardless of being equal to the default value.

The default value is the one the property will get when the node is just
instantiated and can come from an ancestor scene in the
inheritance/instantiation chain, a script or a builtin class.

------------------------------------------------------------------------

**resource_selected**(path: :ref:\`String\<class_String\>\`, resource:
:ref:\`Resource\<class_Resource\>\`)
:ref:\`🔗\<class_EditorProperty_signal_resource_selected\>\`

If you want a sub-resource to be edited, emit this signal with the
resource.

------------------------------------------------------------------------

**selected**(path: :ref:\`String\<class_String\>\`, focusable_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_EditorProperty_signal_selected\>\`

Emitted when selected. Used internally.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **checkable** = `false`{.docutils .literal}
:ref:\`🔗\<class_EditorProperty_property_checkable\>\`

- \|void\| **set_checkable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_checkable**()

Used by the inspector, set to `true`{.docutils .literal} when the
property is checkable.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **checked** = `false`{.docutils .literal}
:ref:\`🔗\<class_EditorProperty_property_checked\>\`

- \|void\| **set_checked**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_checked**()

Used by the inspector, set to `true`{.docutils .literal} when the
property is checked.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **deletable** = `false`{.docutils .literal}
:ref:\`🔗\<class_EditorProperty_property_deletable\>\`

- \|void\| **set_deletable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_deletable**()

Used by the inspector, set to `true`{.docutils .literal} when the
property can be deleted by the user.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **draw_background** = `true`{.docutils
.literal} :ref:\`🔗\<class_EditorProperty_property_draw_background\>\`

- \|void\| **set_draw_background**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_draw_background**()

Used by the inspector, set to `true`{.docutils .literal} when the
property background is drawn.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **draw_label** = `true`{.docutils .literal}
:ref:\`🔗\<class_EditorProperty_property_draw_label\>\`

- \|void\| **set_draw_label**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_draw_label**()

Used by the inspector, set to `true`{.docutils .literal} when the
property label is drawn.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **draw_warning** = `false`{.docutils
.literal} :ref:\`🔗\<class_EditorProperty_property_draw_warning\>\`

- \|void\| **set_draw_warning**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_draw_warning**()

Used by the inspector, set to `true`{.docutils .literal} when the
property is drawn with the editor theme\'s warning color. This is used
for editable children\'s properties.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **keying** = `false`{.docutils .literal}
:ref:\`🔗\<class_EditorProperty_property_keying\>\`

- \|void\| **set_keying**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_keying**()

Used by the inspector, set to `true`{.docutils .literal} when the
property can add keys for animation.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **label** = `""`{.docutils .literal}
:ref:\`🔗\<class_EditorProperty_property_label\>\`

- \|void\| **set_label**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_label**()

Set this property to change the label (if you want to show one).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **name_split_ratio** = `0.5`{.docutils
.literal} :ref:\`🔗\<class_EditorProperty_property_name_split_ratio\>\`

- \|void\| **set_name_split_ratio**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_name_split_ratio**()

Space distribution ratio between the label and the editing field.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **read_only** = `false`{.docutils .literal}
:ref:\`🔗\<class_EditorProperty_property_read_only\>\`

- \|void\| **set_read_only**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_read_only**()

Used by the inspector, set to `true`{.docutils .literal} when the
property is read-only.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **selectable** = `true`{.docutils .literal}
:ref:\`🔗\<class_EditorProperty_property_selectable\>\`

- \|void\| **set_selectable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_selectable**()

Used by the inspector, set to `true`{.docutils .literal} when the
property is selectable.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_folding** = `false`{.docutils
.literal} :ref:\`🔗\<class_EditorProperty_property_use_folding\>\`

- \|void\| **set_use_folding**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_folding**()

Used by the inspector, set to `true`{.docutils .literal} when the
property is using folding.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_set_read_only**(read_only: :ref:\`bool\<class_bool\>\`)
\|virtual\|
:ref:\`🔗\<class_EditorProperty_private_method__set_read_only\>\`

Called when the read-only status of the property is changed. It may be
used to change custom controls into a read-only or modifiable state.

------------------------------------------------------------------------

\|void\| **_update_property**() \|virtual\|
:ref:\`🔗\<class_EditorProperty_private_method__update_property\>\`

When this virtual function is called, you must update your editor.

------------------------------------------------------------------------

\|void\| **add_focusable**(control: :ref:\`Control\<class_Control\>\`)
:ref:\`🔗\<class_EditorProperty_method_add_focusable\>\`

If any of the controls added can gain keyboard focus, add it here. This
ensures that focus will be restored if the inspector is refreshed.

------------------------------------------------------------------------

\|void\| **deselect**()
:ref:\`🔗\<class_EditorProperty_method_deselect\>\`

Draw property as not selected. Used by the inspector.

------------------------------------------------------------------------

\|void\| **emit_changed**(property:
:ref:\`StringName\<class_StringName\>\`, value:
:ref:\`Variant\<class_Variant\>\`, field:
:ref:\`StringName\<class_StringName\>\` = &\"\", changing:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_EditorProperty_method_emit_changed\>\`

If one or several properties have changed, this must be called.
`field`{.docutils .literal} is used in case your editor can modify
fields separately (as an example, Vector3.x). The `changing`{.docutils
.literal} argument avoids the editor requesting this property to be
refreshed (leave as `false`{.docutils .literal} if unsure).

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_edited_object**()
:ref:\`🔗\<class_EditorProperty_method_get_edited_object\>\`

Returns the edited object.

**Note:** This method could return `null`{.docutils .literal} if the
editor has not yet been associated with a property. However, in
:ref:\`_update_property()\<class_EditorProperty_private_method__update_property\>\`
and
:ref:\`_set_read_only()\<class_EditorProperty_private_method__set_read_only\>\`,
this value is *guaranteed* to be non-`null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_edited_property**()
\|const\| :ref:\`🔗\<class_EditorProperty_method_get_edited_property\>\`

Returns the edited property. If your editor is for a single property
(added via
:ref:\`EditorInspectorPlugin._parse_property()\<class_EditorInspectorPlugin_private_method__parse_property\>\`),
then this will return the property.

**Note:** This method could return `null`{.docutils .literal} if the
editor has not yet been associated with a property. However, in
:ref:\`_update_property()\<class_EditorProperty_private_method__update_property\>\`
and
:ref:\`_set_read_only()\<class_EditorProperty_private_method__set_read_only\>\`,
this value is *guaranteed* to be non-`null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_selected**() \|const\|
:ref:\`🔗\<class_EditorProperty_method_is_selected\>\`

Returns `true`{.docutils .literal} if property is drawn as selected.
Used by the inspector.

------------------------------------------------------------------------

\|void\| **select**(focusable: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_EditorProperty_method_select\>\`

Draw property as selected. Used by the inspector.

------------------------------------------------------------------------

\|void\| **set_bottom_editor**(editor:
:ref:\`Control\<class_Control\>\`)
:ref:\`🔗\<class_EditorProperty_method_set_bottom_editor\>\`

Puts the `editor`{.docutils .literal} control below the property label.
The control must be previously added using
:ref:\`Node.add_child()\<class_Node_method_add_child\>\`.

------------------------------------------------------------------------

\|void\| **set_label_reference**(control:
:ref:\`Control\<class_Control\>\`)
:ref:\`🔗\<class_EditorProperty_method_set_label_reference\>\`

Used by the inspector, set to a control that will be used as a reference
to calculate the size of the label.

------------------------------------------------------------------------

\|void\| **set_object_and_property**(object:
:ref:\`Object\<class_Object\>\`, property:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_EditorProperty_method_set_object_and_property\>\`

Assigns object and property to edit.

------------------------------------------------------------------------

\|void\| **update_property**()
:ref:\`🔗\<class_EditorProperty_method_update_property\>\`

Forces a refresh of the property display.
:::
:::::::::
::::::::::
