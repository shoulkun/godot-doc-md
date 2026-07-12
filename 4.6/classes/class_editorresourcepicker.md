:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#editorresourcepicker .section}
[]{#class-editorresourcepicker}

# EditorResourcePicker

**Inherits:** :ref:\`HBoxContainer\<class_HBoxContainer\>\` **\<**
:ref:\`BoxContainer\<class_BoxContainer\>\` **\<**
:ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`EditorScriptPicker\<class_EditorScriptPicker\>\`

Godot editor\'s control for selecting
:ref:\`Resource\<class_Resource\>\` type properties.

::: {#description .classref-introduction-group .section}
## Description

This :ref:\`Control\<class_Control\>\` node is used in the editor\'s
Inspector dock to allow editing of :ref:\`Resource\<class_Resource\>\`
type properties. It provides options for creating, loading, saving and
converting resources. Can be used with
:ref:\`EditorInspectorPlugin\<class_EditorInspectorPlugin\>\` to
recreate the same behavior.

**Note:** This :ref:\`Control\<class_Control\>\` does not include any
editor for the resource, as editing is controlled by the Inspector dock
itself or sub-Inspectors.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- --------------------------------------------------------------------------------- -----------------------------
  :ref:\`String\<class_String\>\`       :ref:\`base_type\<class_EditorResourcePicker_property_base_type\>\`               `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`           :ref:\`editable\<class_EditorResourcePicker_property_editable\>\`                 `true`{.docutils .literal}
  :ref:\`Resource\<class_Resource\>\`   :ref:\`edited_resource\<class_EditorResourcePicker_property_edited_resource\>\`    
  :ref:\`bool\<class_bool\>\`           :ref:\`toggle_mode\<class_EditorResourcePicker_property_toggle_mode\>\`           `false`{.docutils .literal}
  ------------------------------------- --------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                             :ref:\`_handle_menu_selected\<class_EditorResourcePicker_private_method__handle_menu_selected\>\`(id: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                :ref:\`_set_create_options\<class_EditorResourcePicker_private_method__set_create_options\>\`(menu_node: :ref:\`Object\<class_Object\>\`) \|virtual\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`get_allowed_types\<class_EditorResourcePicker_method_get_allowed_types\>\`() \|const\|
  \|void\|                                                :ref:\`set_toggle_pressed\<class_EditorResourcePicker_method_set_toggle_pressed\>\`(pressed: :ref:\`bool\<class_bool\>\`)
  ------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**resource_changed**(resource: :ref:\`Resource\<class_Resource\>\`)
:ref:\`🔗\<class_EditorResourcePicker_signal_resource_changed\>\`

Emitted when the value of the edited resource was changed.

------------------------------------------------------------------------

**resource_selected**(resource: :ref:\`Resource\<class_Resource\>\`,
inspect: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorResourcePicker_signal_resource_selected\>\`

Emitted when the resource value was set and user clicked to edit it.
When `inspect`{.docutils .literal} is `true`{.docutils .literal}, the
signal was caused by the context menu \"Edit\" or \"Inspect\" option.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **base_type** = `""`{.docutils .literal}
:ref:\`🔗\<class_EditorResourcePicker_property_base_type\>\`

- \|void\| **set_base_type**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_base_type**()

The base type of allowed resource types. Can be a comma-separated list
of several options.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editable** = `true`{.docutils .literal}
:ref:\`🔗\<class_EditorResourcePicker_property_editable\>\`

- \|void\| **set_editable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editable**()

If `true`{.docutils .literal}, the value can be selected and edited.

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\` **edited_resource**
:ref:\`🔗\<class_EditorResourcePicker_property_edited_resource\>\`

- \|void\| **set_edited_resource**(value:
  :ref:\`Resource\<class_Resource\>\`)
- :ref:\`Resource\<class_Resource\>\` **get_edited_resource**()

The edited resource value.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **toggle_mode** = `false`{.docutils
.literal} :ref:\`🔗\<class_EditorResourcePicker_property_toggle_mode\>\`

- \|void\| **set_toggle_mode**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_toggle_mode**()

If `true`{.docutils .literal}, the main button with the resource preview
works in the toggle mode. Use
:ref:\`set_toggle_pressed()\<class_EditorResourcePicker_method_set_toggle_pressed\>\`
to manually set the state.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_handle_menu_selected**(id:
:ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_EditorResourcePicker_private_method__handle_menu_selected\>\`

This virtual method can be implemented to handle context menu items not
handled by default. See
:ref:\`_set_create_options()\<class_EditorResourcePicker_private_method__set_create_options\>\`.

------------------------------------------------------------------------

\|void\| **_set_create_options**(menu_node:
:ref:\`Object\<class_Object\>\`) \|virtual\|
:ref:\`🔗\<class_EditorResourcePicker_private_method__set_create_options\>\`

This virtual method is called when updating the context menu of
**EditorResourcePicker**. Implement this method to override the \"New
\...\" items with your own options. `menu_node`{.docutils .literal} is a
reference to the :ref:\`PopupMenu\<class_PopupMenu\>\` node.

**Note:** Implement
:ref:\`_handle_menu_selected()\<class_EditorResourcePicker_private_method__handle_menu_selected\>\`
to handle these custom items.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_allowed_types**() \|const\|
:ref:\`🔗\<class_EditorResourcePicker_method_get_allowed_types\>\`

Returns a list of all allowed types and subtypes corresponding to the
:ref:\`base_type\<class_EditorResourcePicker_property_base_type\>\`. If
the :ref:\`base_type\<class_EditorResourcePicker_property_base_type\>\`
is empty, an empty list is returned.

------------------------------------------------------------------------

\|void\| **set_toggle_pressed**(pressed: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorResourcePicker_method_set_toggle_pressed\>\`

Sets the toggle mode state for the main button. Works only if
:ref:\`toggle_mode\<class_EditorResourcePicker_property_toggle_mode\>\`
is set to `true`{.docutils .literal}.
:::
:::::::::
::::::::::
