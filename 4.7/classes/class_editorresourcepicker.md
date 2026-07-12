github_url
:   hide

# EditorResourcePicker {#class_EditorResourcePicker}

**Inherits:** [HBoxContainer](#class_HBoxContainer) **\<** [BoxContainer](#class_BoxContainer) **\<** [Container](#class_Container) **\<** [Control](#class_Control) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

**Inherited By:** [EditorScriptPicker](#class_EditorScriptPicker)

Godot editor\'s control for selecting [Resource](#class_Resource) type properties.

## Description

This [Control](#class_Control) node is used in the editor\'s Inspector dock to allow editing of [Resource](#class_Resource) type properties. It provides options for creating, loading, saving and converting resources. Can be used with [EditorInspectorPlugin](#class_EditorInspectorPlugin) to recreate the same behavior.

\*\*Note:\*\* This [Control](#class_Control) does not include any editor for the resource, as editing is controlled by the Inspector dock itself or sub-Inspectors.

## Properties

## Methods

------------------------------------------------------------------------

## Signals

::: {#class_EditorResourcePicker_signal_resource_changed}
:::

**resource_changed**(resource: [Resource](#class_Resource)) [🔗](#class_EditorResourcePicker_signal_resource_changed)

Emitted when the value of the edited resource was changed.

------------------------------------------------------------------------

::: {#class_EditorResourcePicker_signal_resource_selected}
:::

**resource_selected**(resource: [Resource](#class_Resource), inspect: [bool](#class_bool)) [🔗](#class_EditorResourcePicker_signal_resource_selected)

Emitted when the resource value was set and user clicked to edit it. When `inspect` is `true`, the signal was caused by the context menu \"Edit\" or \"Inspect\" option.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_EditorResourcePicker_property_base_type}
:::

[String](#class_String) **base_type** = `""` [🔗](#class_EditorResourcePicker_property_base_type)

- void (No return value.) **set_base_type**(value: [String](#class_String))
- [String](#class_String) **get_base_type**()

The base type of allowed resource types. Can be a comma-separated list of several options.

------------------------------------------------------------------------

::: {#class_EditorResourcePicker_property_editable}
:::

[bool](#class_bool) **editable** = `true` [🔗](#class_EditorResourcePicker_property_editable)

- void (No return value.) **set_editable**(value: [bool](#class_bool))
- [bool](#class_bool) **is_editable**()

If `true`, the value can be selected and edited.

------------------------------------------------------------------------

::: {#class_EditorResourcePicker_property_edited_resource}
:::

[Resource](#class_Resource) **edited_resource** [🔗](#class_EditorResourcePicker_property_edited_resource)

- void (No return value.) **set_edited_resource**(value: [Resource](#class_Resource))
- [Resource](#class_Resource) **get_edited_resource**()

The edited resource value.

------------------------------------------------------------------------

::: {#class_EditorResourcePicker_property_toggle_mode}
:::

[bool](#class_bool) **toggle_mode** = `false` [🔗](#class_EditorResourcePicker_property_toggle_mode)

- void (No return value.) **set_toggle_mode**(value: [bool](#class_bool))
- [bool](#class_bool) **is_toggle_mode**()

If `true`, the main button with the resource preview works in the toggle mode. Use [set_toggle_pressed()](#class_EditorResourcePicker_method_set_toggle_pressed) to manually set the state.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_EditorResourcePicker_private_method__handle_menu_selected}
:::

[bool](#class_bool) **\_handle_menu_selected**(id: [int](#class_int)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_EditorResourcePicker_private_method__handle_menu_selected)

This virtual method can be implemented to handle context menu items not handled by default. See [\_set_create_options()](#class_EditorResourcePicker_private_method__set_create_options).

------------------------------------------------------------------------

::: {#class_EditorResourcePicker_private_method__set_create_options}
:::

void (No return value.) **\_set_create_options**(menu_node: [Object](#class_Object)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_EditorResourcePicker_private_method__set_create_options)

This virtual method is called when updating the context menu of an [editable](#class_EditorResourcePicker_property_editable) **EditorResourcePicker**. Implement this method to override the \"New\" items section with your own options. `menu_node` is a reference to the [PopupMenu](#class_PopupMenu) node.

\*\*Note:\*\* Implement [\_handle_menu_selected()](#class_EditorResourcePicker_private_method__handle_menu_selected) to handle these custom items.

\*\*Note:\*\* Relevant built-in options (\"Load\", \"Copy\", \"Paste\", etc.) are automatically added to the `menu_node` afterwards, using their hard-coded IDs starting from `0`. Custom options need to use non-colliding IDs to be handled properly. Using `id = 100 + custom_option_index` is safe (this is what the default items in the \"New\" section use).

------------------------------------------------------------------------

::: {#class_EditorResourcePicker_method_get_allowed_types}
:::

[PackedStringArray](#class_PackedStringArray) **get_allowed_types**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_EditorResourcePicker_method_get_allowed_types)

Returns a list of all allowed types and subtypes corresponding to the [base_type](#class_EditorResourcePicker_property_base_type). If the [base_type](#class_EditorResourcePicker_property_base_type) is empty, an empty list is returned.

------------------------------------------------------------------------

::: {#class_EditorResourcePicker_method_set_toggle_pressed}
:::

void (No return value.) **set_toggle_pressed**(pressed: [bool](#class_bool)) [🔗](#class_EditorResourcePicker_method_set_toggle_pressed)

Sets the toggle mode state for the main button. Works only if [toggle_mode](#class_EditorResourcePicker_property_toggle_mode) is set to `true`.
