::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#graphnode .section}
[]{#class-graphnode}

# GraphNode

**Inherits:** :ref:\`GraphElement\<class_GraphElement\>\` **\<**
:ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A container with connection ports, representing a node in a
:ref:\`GraphEdit\<class_GraphEdit\>\`.

::: {#description .classref-introduction-group .section}
## Description

**GraphNode** allows to create nodes for a
:ref:\`GraphEdit\<class_GraphEdit\>\` graph with customizable content
based on its child controls. **GraphNode** is derived from
:ref:\`Container\<class_Container\>\` and it is responsible for placing
its children on screen. This works similar to
:ref:\`VBoxContainer\<class_VBoxContainer\>\`. Children, in turn,
provide **GraphNode** with so-called slots, each of which can have a
connection port on either side.

Each **GraphNode** slot is defined by its index and can provide the node
with up to two ports: one on the left, and one on the right. By
convention the left port is also referred to as the **input port** and
the right port is referred to as the **output port**. Each port can be
enabled and configured individually, using different type and color. The
type is an arbitrary value that you can define using your own
considerations. The parent :ref:\`GraphEdit\<class_GraphEdit\>\` will
receive this information on each connect and disconnect request.

Slots can be configured in the Inspector dock once you add at least one
child :ref:\`Control\<class_Control\>\`. The properties are grouped by
each slot\'s index in the \"Slot\" section.

**Note:** While GraphNode is set up using slots and slot indices,
connections are made between the ports which are enabled. Because of
that :ref:\`GraphEdit\<class_GraphEdit\>\` uses the port\'s index and
not the slot\'s index. You can use
:ref:\`get_input_port_slot()\<class_GraphNode_method_get_input_port_slot\>\`
and
:ref:\`get_output_port_slot()\<class_GraphNode_method_get_output_port_slot\>\`
to get the slot index from the port index.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------- ---------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`       focus_mode                                                                                           `3`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`bool\<class_bool\>\`                        :ref:\`ignore_invalid_connection_type\<class_GraphNode_property_ignore_invalid_connection_type\>\`   `false`{.docutils .literal}
  :ref:\`MouseFilter\<enum_Control_MouseFilter\>\`   mouse_filter                                                                                         `0`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_mouse_filter\>\`)
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`       :ref:\`slots_focus_mode\<class_GraphNode_property_slots_focus_mode\>\`                               `3`{.docutils .literal}
  :ref:\`String\<class_String\>\`                    :ref:\`title\<class_GraphNode_property_title\>\`                                                     `""`{.docutils .literal}
  -------------------------------------------------- ---------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                        :ref:\`_draw_port\<class_GraphNode_private_method__draw_port\>\`(slot_index: :ref:\`int\<class_int\>\`, position: :ref:\`Vector2i\<class_Vector2i\>\`, left: :ref:\`bool\<class_bool\>\`, color: :ref:\`Color\<class_Color\>\`) \|virtual\|
  \|void\|                                        :ref:\`clear_all_slots\<class_GraphNode_method_clear_all_slots\>\`()
  \|void\|                                        :ref:\`clear_slot\<class_GraphNode_method_clear_slot\>\`(slot_index: :ref:\`int\<class_int\>\`)
  :ref:\`Color\<class_Color\>\`                   :ref:\`get_input_port_color\<class_GraphNode_method_get_input_port_color\>\`(port_idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                       :ref:\`get_input_port_count\<class_GraphNode_method_get_input_port_count\>\`()
  :ref:\`Vector2\<class_Vector2\>\`               :ref:\`get_input_port_position\<class_GraphNode_method_get_input_port_position\>\`(port_idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                       :ref:\`get_input_port_slot\<class_GraphNode_method_get_input_port_slot\>\`(port_idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                       :ref:\`get_input_port_type\<class_GraphNode_method_get_input_port_type\>\`(port_idx: :ref:\`int\<class_int\>\`)
  :ref:\`Color\<class_Color\>\`                   :ref:\`get_output_port_color\<class_GraphNode_method_get_output_port_color\>\`(port_idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                       :ref:\`get_output_port_count\<class_GraphNode_method_get_output_port_count\>\`()
  :ref:\`Vector2\<class_Vector2\>\`               :ref:\`get_output_port_position\<class_GraphNode_method_get_output_port_position\>\`(port_idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                       :ref:\`get_output_port_slot\<class_GraphNode_method_get_output_port_slot\>\`(port_idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                       :ref:\`get_output_port_type\<class_GraphNode_method_get_output_port_type\>\`(port_idx: :ref:\`int\<class_int\>\`)
  :ref:\`Color\<class_Color\>\`                   :ref:\`get_slot_color_left\<class_GraphNode_method_get_slot_color_left\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                   :ref:\`get_slot_color_right\<class_GraphNode_method_get_slot_color_right\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`           :ref:\`get_slot_custom_icon_left\<class_GraphNode_method_get_slot_custom_icon_left\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`           :ref:\`get_slot_custom_icon_right\<class_GraphNode_method_get_slot_custom_icon_right\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`               :ref:\`get_slot_metadata_left\<class_GraphNode_method_get_slot_metadata_left\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`               :ref:\`get_slot_metadata_right\<class_GraphNode_method_get_slot_metadata_right\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                       :ref:\`get_slot_type_left\<class_GraphNode_method_get_slot_type_left\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                       :ref:\`get_slot_type_right\<class_GraphNode_method_get_slot_type_right\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`HBoxContainer\<class_HBoxContainer\>\`   :ref:\`get_titlebar_hbox\<class_GraphNode_method_get_titlebar_hbox\>\`()
  :ref:\`bool\<class_bool\>\`                     :ref:\`is_slot_draw_stylebox\<class_GraphNode_method_is_slot_draw_stylebox\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                     :ref:\`is_slot_enabled_left\<class_GraphNode_method_is_slot_enabled_left\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                     :ref:\`is_slot_enabled_right\<class_GraphNode_method_is_slot_enabled_right\>\`(slot_index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                        :ref:\`set_slot\<class_GraphNode_method_set_slot\>\`(slot_index: :ref:\`int\<class_int\>\`, enable_left_port: :ref:\`bool\<class_bool\>\`, type_left: :ref:\`int\<class_int\>\`, color_left: :ref:\`Color\<class_Color\>\`, enable_right_port: :ref:\`bool\<class_bool\>\`, type_right: :ref:\`int\<class_int\>\`, color_right: :ref:\`Color\<class_Color\>\`, custom_icon_left: :ref:\`Texture2D\<class_Texture2D\>\` = null, custom_icon_right: :ref:\`Texture2D\<class_Texture2D\>\` = null, draw_stylebox: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                        :ref:\`set_slot_color_left\<class_GraphNode_method_set_slot_color_left\>\`(slot_index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                        :ref:\`set_slot_color_right\<class_GraphNode_method_set_slot_color_right\>\`(slot_index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                        :ref:\`set_slot_custom_icon_left\<class_GraphNode_method_set_slot_custom_icon_left\>\`(slot_index: :ref:\`int\<class_int\>\`, custom_icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                        :ref:\`set_slot_custom_icon_right\<class_GraphNode_method_set_slot_custom_icon_right\>\`(slot_index: :ref:\`int\<class_int\>\`, custom_icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                        :ref:\`set_slot_draw_stylebox\<class_GraphNode_method_set_slot_draw_stylebox\>\`(slot_index: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                        :ref:\`set_slot_enabled_left\<class_GraphNode_method_set_slot_enabled_left\>\`(slot_index: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                        :ref:\`set_slot_enabled_right\<class_GraphNode_method_set_slot_enabled_right\>\`(slot_index: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                        :ref:\`set_slot_metadata_left\<class_GraphNode_method_set_slot_metadata_left\>\`(slot_index: :ref:\`int\<class_int\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                        :ref:\`set_slot_metadata_right\<class_GraphNode_method_set_slot_metadata_right\>\`(slot_index: :ref:\`int\<class_int\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                        :ref:\`set_slot_type_left\<class_GraphNode_method_set_slot_type_left\>\`(slot_index: :ref:\`int\<class_int\>\`, type: :ref:\`int\<class_int\>\`)
  \|void\|                                        :ref:\`set_slot_type_right\<class_GraphNode_method_set_slot_type_right\>\`(slot_index: :ref:\`int\<class_int\>\`, type: :ref:\`int\<class_int\>\`)
  ----------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ----------------------------------------------------------------------------- -----------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`resizer_color\<class_GraphNode_theme_color_resizer_color\>\`           `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`port_h_offset\<class_GraphNode_theme_constant_port_h_offset\>\`        `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`separation\<class_GraphNode_theme_constant_separation\>\`              `2`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`port\<class_GraphNode_theme_icon_port\>\`                               
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel\<class_GraphNode_theme_style_panel\>\`                            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel_focus\<class_GraphNode_theme_style_panel_focus\>\`                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel_selected\<class_GraphNode_theme_style_panel_selected\>\`          
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`slot\<class_GraphNode_theme_style_slot\>\`                              
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`slot_selected\<class_GraphNode_theme_style_slot_selected\>\`            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`titlebar\<class_GraphNode_theme_style_titlebar\>\`                      
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`titlebar_selected\<class_GraphNode_theme_style_titlebar_selected\>\`    
  --------------------------------------- ----------------------------------------------------------------------------- -----------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**slot_sizes_changed**()
:ref:\`🔗\<class_GraphNode_signal_slot_sizes_changed\>\`

Emitted when any slot\'s size might have changed.

------------------------------------------------------------------------

**slot_updated**(slot_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_signal_slot_updated\>\`

Emitted when any GraphNode\'s slot is updated.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **ignore_invalid_connection_type** =
`false`{.docutils .literal}
:ref:\`🔗\<class_GraphNode_property_ignore_invalid_connection_type\>\`

- \|void\| **set_ignore_invalid_connection_type**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_ignoring_valid_connection_type**()

If `true`{.docutils .literal}, you can connect ports with different
types, even if the connection was not explicitly allowed in the parent
:ref:\`GraphEdit\<class_GraphEdit\>\`.

------------------------------------------------------------------------

:ref:\`FocusMode\<enum_Control_FocusMode\>\` **slots_focus_mode** =
`3`{.docutils .literal}
:ref:\`🔗\<class_GraphNode_property_slots_focus_mode\>\`

- \|void\| **set_slots_focus_mode**(value:
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`)
- :ref:\`FocusMode\<enum_Control_FocusMode\>\`
  **get_slots_focus_mode**()

Determines how connection slots can be focused.

- If set to
  :ref:\`Control.FOCUS_CLICK\<class_Control_constant_FOCUS_CLICK\>\`,
  connections can only be made with the mouse.
- If set to
  :ref:\`Control.FOCUS_ALL\<class_Control_constant_FOCUS_ALL\>\`, slots
  can also be focused using the
  :ref:\`ProjectSettings.input/ui_up\<class_ProjectSettings_property_input/ui_up\>\`
  and
  :ref:\`ProjectSettings.input/ui_down\<class_ProjectSettings_property_input/ui_down\>\`
  and connected using
  :ref:\`ProjectSettings.input/ui_left\<class_ProjectSettings_property_input/ui_left\>\`
  and
  :ref:\`ProjectSettings.input/ui_right\<class_ProjectSettings_property_input/ui_right\>\`
  input actions.
- If set to
  :ref:\`Control.FOCUS_ACCESSIBILITY\<class_Control_constant_FOCUS_ACCESSIBILITY\>\`,
  slot input actions are only enabled when the screen reader is active.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **title** = `""`{.docutils .literal}
:ref:\`🔗\<class_GraphNode_property_title\>\`

- \|void\| **set_title**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_title**()

The text displayed in the GraphNode\'s title bar.
:::

------------------------------------------------------------------------

:::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_draw_port**(slot_index: :ref:\`int\<class_int\>\`,
position: :ref:\`Vector2i\<class_Vector2i\>\`, left:
:ref:\`bool\<class_bool\>\`, color: :ref:\`Color\<class_Color\>\`)
\|virtual\| :ref:\`🔗\<class_GraphNode_private_method__draw_port\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **clear_all_slots**()
:ref:\`🔗\<class_GraphNode_method_clear_all_slots\>\`

Disables all slots of the GraphNode. This will remove all input/output
ports from the GraphNode.

------------------------------------------------------------------------

\|void\| **clear_slot**(slot_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_clear_slot\>\`

Disables the slot with the given `slot_index`{.docutils .literal}. This
will remove the corresponding input and output port from the GraphNode.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_input_port_color**(port_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_get_input_port_color\>\`

Returns the :ref:\`Color\<class_Color\>\` of the input port with the
given `port_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_input_port_count**()
:ref:\`🔗\<class_GraphNode_method_get_input_port_count\>\`

Returns the number of slots with an enabled input port.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_input_port_position**(port_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_get_input_port_position\>\`

Returns the position of the input port with the given
`port_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_input_port_slot**(port_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_get_input_port_slot\>\`

Returns the corresponding slot index of the input port with the given
`port_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_input_port_type**(port_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_get_input_port_type\>\`

Returns the type of the input port with the given `port_idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_output_port_color**(port_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_get_output_port_color\>\`

Returns the :ref:\`Color\<class_Color\>\` of the output port with the
given `port_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_output_port_count**()
:ref:\`🔗\<class_GraphNode_method_get_output_port_count\>\`

Returns the number of slots with an enabled output port.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_output_port_position**(port_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_get_output_port_position\>\`

Returns the position of the output port with the given
`port_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_output_port_slot**(port_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_get_output_port_slot\>\`

Returns the corresponding slot index of the output port with the given
`port_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_output_port_type**(port_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_get_output_port_type\>\`

Returns the type of the output port with the given `port_idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_slot_color_left**(slot_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GraphNode_method_get_slot_color_left\>\`

Returns the left (input) :ref:\`Color\<class_Color\>\` of the slot with
the given `slot_index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_slot_color_right**(slot_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GraphNode_method_get_slot_color_right\>\`

Returns the right (output) :ref:\`Color\<class_Color\>\` of the slot
with the given `slot_index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\`
**get_slot_custom_icon_left**(slot_index: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_GraphNode_method_get_slot_custom_icon_left\>\`

Returns the left (input) custom :ref:\`Texture2D\<class_Texture2D\>\` of
the slot with the given `slot_index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\`
**get_slot_custom_icon_right**(slot_index: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_GraphNode_method_get_slot_custom_icon_right\>\`

Returns the right (output) custom :ref:\`Texture2D\<class_Texture2D\>\`
of the slot with the given `slot_index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_slot_metadata_left**(slot_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GraphNode_method_get_slot_metadata_left\>\`

Returns the left (input) metadata of the slot with the given
`slot_index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\`
**get_slot_metadata_right**(slot_index: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_GraphNode_method_get_slot_metadata_right\>\`

Returns the right (output) metadata of the slot with the given
`slot_index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_slot_type_left**(slot_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GraphNode_method_get_slot_type_left\>\`

Returns the left (input) type of the slot with the given
`slot_index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_slot_type_right**(slot_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GraphNode_method_get_slot_type_right\>\`

Returns the right (output) type of the slot with the given
`slot_index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`HBoxContainer\<class_HBoxContainer\>\` **get_titlebar_hbox**()
:ref:\`🔗\<class_GraphNode_method_get_titlebar_hbox\>\`

Returns the :ref:\`HBoxContainer\<class_HBoxContainer\>\` used for the
title bar, only containing a :ref:\`Label\<class_Label\>\` for
displaying the title by default. This can be used to add custom controls
to the title bar such as option or close buttons.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_slot_draw_stylebox**(slot_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GraphNode_method_is_slot_draw_stylebox\>\`

Returns `true`{.docutils .literal} if the background
:ref:\`StyleBox\<class_StyleBox\>\` of the slot with the given
`slot_index`{.docutils .literal} is drawn.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_slot_enabled_left**(slot_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GraphNode_method_is_slot_enabled_left\>\`

Returns `true`{.docutils .literal} if left (input) side of the slot with
the given `slot_index`{.docutils .literal} is enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_slot_enabled_right**(slot_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GraphNode_method_is_slot_enabled_right\>\`

Returns `true`{.docutils .literal} if right (output) side of the slot
with the given `slot_index`{.docutils .literal} is enabled.

------------------------------------------------------------------------

\|void\| **set_slot**(slot_index: :ref:\`int\<class_int\>\`,
enable_left_port: :ref:\`bool\<class_bool\>\`, type_left:
:ref:\`int\<class_int\>\`, color_left: :ref:\`Color\<class_Color\>\`,
enable_right_port: :ref:\`bool\<class_bool\>\`, type_right:
:ref:\`int\<class_int\>\`, color_right: :ref:\`Color\<class_Color\>\`,
custom_icon_left: :ref:\`Texture2D\<class_Texture2D\>\` = null,
custom_icon_right: :ref:\`Texture2D\<class_Texture2D\>\` = null,
draw_stylebox: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_GraphNode_method_set_slot\>\`

Sets properties of the slot with the given `slot_index`{.docutils
.literal}.

If `enable_left_port`{.docutils .literal}/`enable_right_port`{.docutils
.literal} is `true`{.docutils .literal}, a port will appear and the slot
will be able to be connected from this side.

With `type_left`{.docutils .literal}/`type_right`{.docutils .literal} an
arbitrary type can be assigned to each port. Two ports can be connected
if they share the same type, or if the connection between their types is
allowed in the parent :ref:\`GraphEdit\<class_GraphEdit\>\` (see
:ref:\`GraphEdit.add_valid_connection_type()\<class_GraphEdit_method_add_valid_connection_type\>\`).
Keep in mind that the :ref:\`GraphEdit\<class_GraphEdit\>\` has the
final say in accepting the connection. Type compatibility simply allows
the
:ref:\`GraphEdit.connection_request\<class_GraphEdit_signal_connection_request\>\`
signal to be emitted.

Ports can be further customized using `color_left`{.docutils
.literal}/`color_right`{.docutils .literal} and
`custom_icon_left`{.docutils .literal}/`custom_icon_right`{.docutils
.literal}. The color parameter adds a tint to the icon. The custom icon
can be used to override the default port dot.

Additionally, `draw_stylebox`{.docutils .literal} can be used to enable
or disable drawing of the background stylebox for each slot. See
:ref:\`slot\<class_GraphNode_theme_style_slot\>\`.

Individual properties can also be set using one of the
`set_slot_*`{.docutils .literal} methods.

**Note:** This method only sets properties of the slot. To create the
slot itself, add a :ref:\`Control\<class_Control\>\`-derived child to
the GraphNode.

------------------------------------------------------------------------

\|void\| **set_slot_color_left**(slot_index: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_color_left\>\`

Sets the :ref:\`Color\<class_Color\>\` of the left (input) side of the
slot with the given `slot_index`{.docutils .literal} to
`color`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_slot_color_right**(slot_index: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_color_right\>\`

Sets the :ref:\`Color\<class_Color\>\` of the right (output) side of the
slot with the given `slot_index`{.docutils .literal} to
`color`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_slot_custom_icon_left**(slot_index:
:ref:\`int\<class_int\>\`, custom_icon:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_custom_icon_left\>\`

Sets the custom :ref:\`Texture2D\<class_Texture2D\>\` of the left
(input) side of the slot with the given `slot_index`{.docutils .literal}
to `custom_icon`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_slot_custom_icon_right**(slot_index:
:ref:\`int\<class_int\>\`, custom_icon:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_custom_icon_right\>\`

Sets the custom :ref:\`Texture2D\<class_Texture2D\>\` of the right
(output) side of the slot with the given `slot_index`{.docutils
.literal} to `custom_icon`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_slot_draw_stylebox**(slot_index:
:ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_draw_stylebox\>\`

Toggles the background :ref:\`StyleBox\<class_StyleBox\>\` of the slot
with the given `slot_index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_slot_enabled_left**(slot_index:
:ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_enabled_left\>\`

Toggles the left (input) side of the slot with the given
`slot_index`{.docutils .literal}. If `enable`{.docutils .literal} is
`true`{.docutils .literal}, a port will appear on the left side and the
slot will be able to be connected from this side.

------------------------------------------------------------------------

\|void\| **set_slot_enabled_right**(slot_index:
:ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_enabled_right\>\`

Toggles the right (output) side of the slot with the given
`slot_index`{.docutils .literal}. If `enable`{.docutils .literal} is
`true`{.docutils .literal}, a port will appear on the right side and the
slot will be able to be connected from this side.

------------------------------------------------------------------------

\|void\| **set_slot_metadata_left**(slot_index:
:ref:\`int\<class_int\>\`, value: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_metadata_left\>\`

Sets the custom metadata for the left (input) side of the slot with the
given `slot_index`{.docutils .literal} to `value`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_slot_metadata_right**(slot_index:
:ref:\`int\<class_int\>\`, value: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_metadata_right\>\`

Sets the custom metadata for the right (output) side of the slot with
the given `slot_index`{.docutils .literal} to `value`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_slot_type_left**(slot_index: :ref:\`int\<class_int\>\`,
type: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_type_left\>\`

Sets the left (input) type of the slot with the given
`slot_index`{.docutils .literal} to `type`{.docutils .literal}. If the
value is negative, all connections will be disallowed to be created via
user inputs.

------------------------------------------------------------------------

\|void\| **set_slot_type_right**(slot_index: :ref:\`int\<class_int\>\`,
type: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphNode_method_set_slot_type_right\>\`

Sets the right (output) type of the slot with the given
`slot_index`{.docutils .literal} to `type`{.docutils .literal}. If the
value is negative, all connections will be disallowed to be created via
user inputs.
::::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **resizer_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_GraphNode_theme_color_resizer_color\>\`

The color modulation applied to the resizer icon.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **port_h_offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_GraphNode_theme_constant_port_h_offset\>\`

Horizontal offset for the ports.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **separation** = `2`{.docutils .literal}
:ref:\`🔗\<class_GraphNode_theme_constant_separation\>\`

The vertical distance between ports.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **port**
:ref:\`🔗\<class_GraphNode_theme_icon_port\>\`

The icon used for representing ports.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel**
:ref:\`🔗\<class_GraphNode_theme_style_panel\>\`

The default background for the slot area of the **GraphNode**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel_focus**
:ref:\`🔗\<class_GraphNode_theme_style_panel_focus\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **GraphNode** is
focused (when used with assistive apps).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel_selected**
:ref:\`🔗\<class_GraphNode_theme_style_panel_selected\>\`

The :ref:\`StyleBox\<class_StyleBox\>\` used for the slot area when
selected.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **slot**
:ref:\`🔗\<class_GraphNode_theme_style_slot\>\`

The :ref:\`StyleBox\<class_StyleBox\>\` used for each slot of the
**GraphNode**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **slot_selected**
:ref:\`🔗\<class_GraphNode_theme_style_slot_selected\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the slot is focused (when
used with assistive apps).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **titlebar**
:ref:\`🔗\<class_GraphNode_theme_style_titlebar\>\`

The :ref:\`StyleBox\<class_StyleBox\>\` used for the title bar of the
**GraphNode**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **titlebar_selected**
:ref:\`🔗\<class_GraphNode_theme_style_titlebar_selected\>\`

The :ref:\`StyleBox\<class_StyleBox\>\` used for the title bar of the
**GraphNode** when it is selected.
:::
::::::::::::
:::::::::::::
