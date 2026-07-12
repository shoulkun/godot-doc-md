:::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::: {#graphedit .section}
[]{#class-graphedit}

# GraphEdit

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

An editor for graph-like structures, using
:ref:\`GraphNode\<class_GraphNode\>\`s.

::: {#description .classref-introduction-group .section}
## Description

**GraphEdit** provides tools for creation, manipulation, and display of
various graphs. Its main purpose in the engine is to power the visual
programming systems, such as visual shaders, but it is also available
for use in user projects.

**GraphEdit** by itself is only an empty container, representing an
infinite grid where :ref:\`GraphNode\<class_GraphNode\>\`s can be
placed. Each :ref:\`GraphNode\<class_GraphNode\>\` represents a node in
the graph, a single unit of data in the connected scheme. **GraphEdit**,
in turn, helps to control various interactions with nodes and between
nodes. When the user attempts to connect, disconnect, or delete a
:ref:\`GraphNode\<class_GraphNode\>\`, a signal is emitted in the
**GraphEdit**, but no action is taken by default. It is the
responsibility of the programmer utilizing this control to implement the
necessary logic to determine how each request should be handled.

**Performance:** It is greatly advised to enable low-processor usage
mode (see
:ref:\`OS.low_processor_usage_mode\<class_OS_property_low_processor_usage_mode\>\`)
when using GraphEdits.

**Note:** Keep in mind that
:ref:\`Node.get_children()\<class_Node_method_get_children\>\` will also
return the connection layer node named `_connection_layer`{.docutils
.literal} due to technical limitations. This behavior may change in
future releases.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                                clip_contents                                                                                    `true`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_clip_contents\>\`)
  :ref:\`bool\<class_bool\>\`                                                :ref:\`connection_lines_antialiased\<class_GraphEdit_property_connection_lines_antialiased\>\`   `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                              :ref:\`connection_lines_curvature\<class_GraphEdit_property_connection_lines_curvature\>\`       `0.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                              :ref:\`connection_lines_thickness\<class_GraphEdit_property_connection_lines_thickness\>\`       `4.0`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`connections\<class_GraphEdit_property_connections\>\`                                     `[]`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`                               focus_mode                                                                                       `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`GridPattern\<enum_GraphEdit_GridPattern\>\`                         :ref:\`grid_pattern\<class_GraphEdit_property_grid_pattern\>\`                                   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`minimap_enabled\<class_GraphEdit_property_minimap_enabled\>\`                             `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                              :ref:\`minimap_opacity\<class_GraphEdit_property_minimap_opacity\>\`                             `0.65`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`minimap_size\<class_GraphEdit_property_minimap_size\>\`                                   `Vector2(240, 160)`{.docutils .literal}
  :ref:\`PanningScheme\<enum_GraphEdit_PanningScheme\>\`                     :ref:\`panning_scheme\<class_GraphEdit_property_panning_scheme\>\`                               `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`right_disconnects\<class_GraphEdit_property_right_disconnects\>\`                         `false`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`scroll_offset\<class_GraphEdit_property_scroll_offset\>\`                                 `Vector2(0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`show_arrange_button\<class_GraphEdit_property_show_arrange_button\>\`                     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`show_grid\<class_GraphEdit_property_show_grid\>\`                                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`show_grid_buttons\<class_GraphEdit_property_show_grid_buttons\>\`                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`show_menu\<class_GraphEdit_property_show_menu\>\`                                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`show_minimap_button\<class_GraphEdit_property_show_minimap_button\>\`                     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`show_zoom_buttons\<class_GraphEdit_property_show_zoom_buttons\>\`                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`show_zoom_label\<class_GraphEdit_property_show_zoom_label\>\`                             `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                  :ref:\`snapping_distance\<class_GraphEdit_property_snapping_distance\>\`                         `20`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                :ref:\`snapping_enabled\<class_GraphEdit_property_snapping_enabled\>\`                           `true`{.docutils .literal}
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`type_names\<class_GraphEdit_property_type_names\>\`                                       `{}`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                              :ref:\`zoom\<class_GraphEdit_property_zoom\>\`                                                   `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                              :ref:\`zoom_max\<class_GraphEdit_property_zoom_max\>\`                                           `2.0736003`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                              :ref:\`zoom_min\<class_GraphEdit_property_zoom_min\>\`                                           `0.23256795`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                              :ref:\`zoom_step\<class_GraphEdit_property_zoom_step\>\`                                         `1.2`{.docutils .literal}
  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`                    :ref:\`_get_connection_line\<class_GraphEdit_private_method__get_connection_line\>\`(from_position: :ref:\`Vector2\<class_Vector2\>\`, to_position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_is_in_input_hotzone\<class_GraphEdit_private_method__is_in_input_hotzone\>\`(in_node: :ref:\`Object\<class_Object\>\`, in_port: :ref:\`int\<class_int\>\`, mouse_position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_is_in_output_hotzone\<class_GraphEdit_private_method__is_in_output_hotzone\>\`(in_node: :ref:\`Object\<class_Object\>\`, in_port: :ref:\`int\<class_int\>\`, mouse_position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_is_node_hover_valid\<class_GraphEdit_private_method__is_node_hover_valid\>\`(from_node: :ref:\`StringName\<class_StringName\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`StringName\<class_StringName\>\`, to_port: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`add_valid_connection_type\<class_GraphEdit_method_add_valid_connection_type\>\`(from_type: :ref:\`int\<class_int\>\`, to_type: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`add_valid_left_disconnect_type\<class_GraphEdit_method_add_valid_left_disconnect_type\>\`(type: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`add_valid_right_disconnect_type\<class_GraphEdit_method_add_valid_right_disconnect_type\>\`(type: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`arrange_nodes\<class_GraphEdit_method_arrange_nodes\>\`()
  \|void\|                                                                   :ref:\`attach_graph_element_to_frame\<class_GraphEdit_method_attach_graph_element_to_frame\>\`(element: :ref:\`StringName\<class_StringName\>\`, frame: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                   :ref:\`clear_connections\<class_GraphEdit_method_clear_connections\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`connect_node\<class_GraphEdit_method_connect_node\>\`(from_node: :ref:\`StringName\<class_StringName\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`StringName\<class_StringName\>\`, to_port: :ref:\`int\<class_int\>\`, keep_alive: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                   :ref:\`detach_graph_element_from_frame\<class_GraphEdit_method_detach_graph_element_from_frame\>\`(element: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                   :ref:\`disconnect_node\<class_GraphEdit_method_disconnect_node\>\`(from_node: :ref:\`StringName\<class_StringName\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`StringName\<class_StringName\>\`, to_port: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`force_connection_drag_end\<class_GraphEdit_method_force_connection_drag_end\>\`()
  :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]   :ref:\`get_attached_nodes_of_frame\<class_GraphEdit_method_get_attached_nodes_of_frame\>\`(frame: :ref:\`StringName\<class_StringName\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`get_closest_connection_at_point\<class_GraphEdit_method_get_closest_connection_at_point\>\`(point: :ref:\`Vector2\<class_Vector2\>\`, max_distance: :ref:\`float\<class_float\>\` = 4.0) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_connection_count\<class_GraphEdit_method_get_connection_count\>\`(from_node: :ref:\`StringName\<class_StringName\>\`, from_port: :ref:\`int\<class_int\>\`)
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`                    :ref:\`get_connection_line\<class_GraphEdit_method_get_connection_line\>\`(from_node: :ref:\`Vector2\<class_Vector2\>\`, to_node: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_connection_list_from_node\<class_GraphEdit_method_get_connection_list_from_node\>\`(node: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_connections_intersecting_with_rect\<class_GraphEdit_method_get_connections_intersecting_with_rect\>\`(rect: :ref:\`Rect2\<class_Rect2\>\`) \|const\|
  :ref:\`GraphFrame\<class_GraphFrame\>\`                                    :ref:\`get_element_frame\<class_GraphEdit_method_get_element_frame\>\`(element: :ref:\`StringName\<class_StringName\>\`)
  :ref:\`HBoxContainer\<class_HBoxContainer\>\`                              :ref:\`get_menu_hbox\<class_GraphEdit_method_get_menu_hbox\>\`()
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_node_connected\<class_GraphEdit_method_is_node_connected\>\`(from_node: :ref:\`StringName\<class_StringName\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`StringName\<class_StringName\>\`, to_port: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_valid_connection_type\<class_GraphEdit_method_is_valid_connection_type\>\`(from_type: :ref:\`int\<class_int\>\`, to_type: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                   :ref:\`remove_valid_connection_type\<class_GraphEdit_method_remove_valid_connection_type\>\`(from_type: :ref:\`int\<class_int\>\`, to_type: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`remove_valid_left_disconnect_type\<class_GraphEdit_method_remove_valid_left_disconnect_type\>\`(type: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`remove_valid_right_disconnect_type\<class_GraphEdit_method_remove_valid_right_disconnect_type\>\`(type: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`set_connection_activity\<class_GraphEdit_method_set_connection_activity\>\`(from_node: :ref:\`StringName\<class_StringName\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`StringName\<class_StringName\>\`, to_port: :ref:\`int\<class_int\>\`, amount: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`set_selected\<class_GraphEdit_method_set_selected\>\`(node: :ref:\`Node\<class_Node\>\`)
  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- --------------------------------------------------------------------------------------------------------------- -------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`activity\<class_GraphEdit_theme_color_activity\>\`                                                       `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`connection_hover_tint_color\<class_GraphEdit_theme_color_connection_hover_tint_color\>\`                 `Color(0, 0, 0, 0.3)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`connection_rim_color\<class_GraphEdit_theme_color_connection_rim_color\>\`                               `Color(0.1, 0.1, 0.1, 0.6)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`connection_valid_target_tint_color\<class_GraphEdit_theme_color_connection_valid_target_tint_color\>\`   `Color(1, 1, 1, 0.4)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`grid_major\<class_GraphEdit_theme_color_grid_major\>\`                                                   `Color(1, 1, 1, 0.2)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`grid_minor\<class_GraphEdit_theme_color_grid_minor\>\`                                                   `Color(1, 1, 1, 0.05)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`selection_fill\<class_GraphEdit_theme_color_selection_fill\>\`                                           `Color(1, 1, 1, 0.3)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`selection_stroke\<class_GraphEdit_theme_color_selection_stroke\>\`                                       `Color(1, 1, 1, 0.8)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`connection_hover_thickness\<class_GraphEdit_theme_constant_connection_hover_thickness\>\`                `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`port_hotzone_inner_extent\<class_GraphEdit_theme_constant_port_hotzone_inner_extent\>\`                  `22`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`port_hotzone_outer_extent\<class_GraphEdit_theme_constant_port_hotzone_outer_extent\>\`                  `26`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`grid_toggle\<class_GraphEdit_theme_icon_grid_toggle\>\`                                                   
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`layout\<class_GraphEdit_theme_icon_layout\>\`                                                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`minimap_toggle\<class_GraphEdit_theme_icon_minimap_toggle\>\`                                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`snapping_toggle\<class_GraphEdit_theme_icon_snapping_toggle\>\`                                           
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`zoom_in\<class_GraphEdit_theme_icon_zoom_in\>\`                                                           
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`zoom_out\<class_GraphEdit_theme_icon_zoom_out\>\`                                                         
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`zoom_reset\<class_GraphEdit_theme_icon_zoom_reset\>\`                                                     
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`menu_panel\<class_GraphEdit_theme_style_menu_panel\>\`                                                    
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel\<class_GraphEdit_theme_style_panel\>\`                                                              
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel_focus\<class_GraphEdit_theme_style_panel_focus\>\`                                                  
  --------------------------------------- --------------------------------------------------------------------------------------------------------------- -------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**begin_node_move**()
:ref:\`🔗\<class_GraphEdit_signal_begin_node_move\>\`

Emitted at the beginning of a
:ref:\`GraphElement\<class_GraphElement\>\`\'s movement.

------------------------------------------------------------------------

**connection_drag_ended**()
:ref:\`🔗\<class_GraphEdit_signal_connection_drag_ended\>\`

Emitted at the end of a connection drag.

------------------------------------------------------------------------

**connection_drag_started**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`, is_output: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_GraphEdit_signal_connection_drag_started\>\`

Emitted at the beginning of a connection drag.

------------------------------------------------------------------------

**connection_from_empty**(to_node:
:ref:\`StringName\<class_StringName\>\`, to_port:
:ref:\`int\<class_int\>\`, release_position:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_GraphEdit_signal_connection_from_empty\>\`

Emitted when user drags a connection from an input port into the empty
space of the graph.

------------------------------------------------------------------------

**connection_request**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`, to_node:
:ref:\`StringName\<class_StringName\>\`, to_port:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_signal_connection_request\>\`

Emitted to the GraphEdit when the connection between the
`from_port`{.docutils .literal} of the `from_node`{.docutils .literal}
:ref:\`GraphNode\<class_GraphNode\>\` and the `to_port`{.docutils
.literal} of the `to_node`{.docutils .literal}
:ref:\`GraphNode\<class_GraphNode\>\` is attempted to be created.

------------------------------------------------------------------------

**connection_to_empty**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`, release_position:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_GraphEdit_signal_connection_to_empty\>\`

Emitted when user drags a connection from an output port into the empty
space of the graph.

------------------------------------------------------------------------

**copy_nodes_request**()
:ref:\`🔗\<class_GraphEdit_signal_copy_nodes_request\>\`

Emitted when this **GraphEdit** captures a `ui_copy`{.docutils .literal}
action (:kbd:\`Ctrl + C\` by default). In general, this signal indicates
that the selected :ref:\`GraphElement\<class_GraphElement\>\`s should be
copied.

------------------------------------------------------------------------

**cut_nodes_request**()
:ref:\`🔗\<class_GraphEdit_signal_cut_nodes_request\>\`

Emitted when this **GraphEdit** captures a `ui_cut`{.docutils .literal}
action (:kbd:\`Ctrl + X\` by default). In general, this signal indicates
that the selected :ref:\`GraphElement\<class_GraphElement\>\`s should be
cut.

------------------------------------------------------------------------

**delete_nodes_request**(nodes:
:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\])
:ref:\`🔗\<class_GraphEdit_signal_delete_nodes_request\>\`

Emitted when this **GraphEdit** captures a `ui_graph_delete`{.docutils
.literal} action (:kbd:\`Delete\` by default).

`nodes`{.docutils .literal} is an array of node names that should be
removed. These usually include all selected nodes.

------------------------------------------------------------------------

**disconnection_request**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`, to_node:
:ref:\`StringName\<class_StringName\>\`, to_port:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_signal_disconnection_request\>\`

Emitted to the GraphEdit when the connection between
`from_port`{.docutils .literal} of `from_node`{.docutils .literal}
:ref:\`GraphNode\<class_GraphNode\>\` and `to_port`{.docutils .literal}
of `to_node`{.docutils .literal} :ref:\`GraphNode\<class_GraphNode\>\`
is attempted to be removed.

------------------------------------------------------------------------

**duplicate_nodes_request**()
:ref:\`🔗\<class_GraphEdit_signal_duplicate_nodes_request\>\`

Emitted when this **GraphEdit** captures a
`ui_graph_duplicate`{.docutils .literal} action (:kbd:\`Ctrl + D\` by
default). In general, this signal indicates that the selected
:ref:\`GraphElement\<class_GraphElement\>\`s should be duplicated.

------------------------------------------------------------------------

**end_node_move**() :ref:\`🔗\<class_GraphEdit_signal_end_node_move\>\`

Emitted at the end of a :ref:\`GraphElement\<class_GraphElement\>\`\'s
movement.

------------------------------------------------------------------------

**frame_rect_changed**(frame: :ref:\`GraphFrame\<class_GraphFrame\>\`,
new_rect: :ref:\`Rect2\<class_Rect2\>\`)
:ref:\`🔗\<class_GraphEdit_signal_frame_rect_changed\>\`

Emitted when the :ref:\`GraphFrame\<class_GraphFrame\>\`
`frame`{.docutils .literal} is resized to `new_rect`{.docutils
.literal}.

------------------------------------------------------------------------

**graph_elements_linked_to_frame_request**(elements:
:ref:\`Array\<class_Array\>\`, frame:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_GraphEdit_signal_graph_elements_linked_to_frame_request\>\`

Emitted when one or more :ref:\`GraphElement\<class_GraphElement\>\`s
are dropped onto the :ref:\`GraphFrame\<class_GraphFrame\>\` named
`frame`{.docutils .literal}, when they were not previously attached to
any other one.

`elements`{.docutils .literal} is an array of
:ref:\`GraphElement\<class_GraphElement\>\`s to be attached.

------------------------------------------------------------------------

**node_deselected**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_GraphEdit_signal_node_deselected\>\`

Emitted when the given :ref:\`GraphElement\<class_GraphElement\>\` node
is deselected.

------------------------------------------------------------------------

**node_selected**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_GraphEdit_signal_node_selected\>\`

Emitted when the given :ref:\`GraphElement\<class_GraphElement\>\` node
is selected.

------------------------------------------------------------------------

**paste_nodes_request**()
:ref:\`🔗\<class_GraphEdit_signal_paste_nodes_request\>\`

Emitted when this **GraphEdit** captures a `ui_paste`{.docutils
.literal} action (:kbd:\`Ctrl + V\` by default). In general, this signal
indicates that previously copied
:ref:\`GraphElement\<class_GraphElement\>\`s should be pasted.

------------------------------------------------------------------------

**popup_request**(at_position: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_GraphEdit_signal_popup_request\>\`

Emitted when a popup is requested. Happens on right-clicking in the
GraphEdit. `at_position`{.docutils .literal} is the position of the
mouse pointer when the signal is sent.

------------------------------------------------------------------------

**scroll_offset_changed**(offset: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_GraphEdit_signal_scroll_offset_changed\>\`

Emitted when the scroll offset is changed by the user. It will not be
emitted when changed in code.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PanningScheme**: :ref:\`🔗\<enum_GraphEdit_PanningScheme\>\`

:ref:\`PanningScheme\<enum_GraphEdit_PanningScheme\>\` **SCROLL_ZOOMS**
= `0`{.docutils .literal}

:kbd:\`Mouse Wheel\` will zoom, :kbd:\`Ctrl + Mouse Wheel\` will move
the view.

:ref:\`PanningScheme\<enum_GraphEdit_PanningScheme\>\` **SCROLL_PANS** =
`1`{.docutils .literal}

:kbd:\`Mouse Wheel\` will move the view, :kbd:\`Ctrl + Mouse Wheel\`
will zoom.

------------------------------------------------------------------------

enum **GridPattern**: :ref:\`🔗\<enum_GraphEdit_GridPattern\>\`

:ref:\`GridPattern\<enum_GraphEdit_GridPattern\>\`
**GRID_PATTERN_LINES** = `0`{.docutils .literal}

Draw the grid using solid lines.

:ref:\`GridPattern\<enum_GraphEdit_GridPattern\>\` **GRID_PATTERN_DOTS**
= `1`{.docutils .literal}

Draw the grid using dots.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **connection_lines_antialiased** =
`true`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_connection_lines_antialiased\>\`

- \|void\| **set_connection_lines_antialiased**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_connection_lines_antialiased**()

If `true`{.docutils .literal}, the lines between nodes will use
antialiasing.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **connection_lines_curvature** =
`0.5`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_connection_lines_curvature\>\`

- \|void\| **set_connection_lines_curvature**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_connection_lines_curvature**()

The curvature of the lines between the nodes. 0 results in straight
lines.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **connection_lines_thickness** =
`4.0`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_connection_lines_thickness\>\`

- \|void\| **set_connection_lines_thickness**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_connection_lines_thickness**()

The thickness of the lines between the nodes.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**connections** = `[]`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_connections\>\`

- \|void\| **set_connections**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
  **get_connection_list**()

The connections between :ref:\`GraphNode\<class_GraphNode\>\`s.

A connection is represented as a :ref:\`Dictionary\<class_Dictionary\>\`
in the form of:

``` literal-block

{
    from_node: StringName,
    from_port: int,
    to_node: StringName,
    to_port: int,
    keep_alive: bool
}
```

Connections with `keep_alive`{.docutils .literal} set to
`false`{.docutils .literal} may be deleted automatically if invalid
during a redraw.

------------------------------------------------------------------------

:ref:\`GridPattern\<enum_GraphEdit_GridPattern\>\` **grid_pattern** =
`0`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_grid_pattern\>\`

- \|void\| **set_grid_pattern**(value:
  :ref:\`GridPattern\<enum_GraphEdit_GridPattern\>\`)
- :ref:\`GridPattern\<enum_GraphEdit_GridPattern\>\`
  **get_grid_pattern**()

The pattern used for drawing the grid.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **minimap_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_minimap_enabled\>\`

- \|void\| **set_minimap_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_minimap_enabled**()

If `true`{.docutils .literal}, the minimap is visible.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **minimap_opacity** = `0.65`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_minimap_opacity\>\`

- \|void\| **set_minimap_opacity**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_minimap_opacity**()

The opacity of the minimap rectangle.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **minimap_size** =
`Vector2(240, 160)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_minimap_size\>\`

- \|void\| **set_minimap_size**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_minimap_size**()

The size of the minimap rectangle. The map itself is based on the size
of the grid area and is scaled to fit this rectangle.

------------------------------------------------------------------------

:ref:\`PanningScheme\<enum_GraphEdit_PanningScheme\>\`
**panning_scheme** = `0`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_panning_scheme\>\`

- \|void\| **set_panning_scheme**(value:
  :ref:\`PanningScheme\<enum_GraphEdit_PanningScheme\>\`)
- :ref:\`PanningScheme\<enum_GraphEdit_PanningScheme\>\`
  **get_panning_scheme**()

Defines the control scheme for panning with mouse wheel.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **right_disconnects** = `false`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_right_disconnects\>\`

- \|void\| **set_right_disconnects**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_right_disconnects_enabled**()

If `true`{.docutils .literal}, enables disconnection of existing
connections in the GraphEdit by dragging the right end.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **scroll_offset** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_scroll_offset\>\`

- \|void\| **set_scroll_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_scroll_offset**()

The scroll offset.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_arrange_button** = `true`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_show_arrange_button\>\`

- \|void\| **set_show_arrange_button**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_showing_arrange_button**()

If `true`{.docutils .literal}, the button to automatically arrange graph
nodes is visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_grid** = `true`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_show_grid\>\`

- \|void\| **set_show_grid**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_showing_grid**()

If `true`{.docutils .literal}, the grid is visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_grid_buttons** = `true`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_show_grid_buttons\>\`

- \|void\| **set_show_grid_buttons**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_showing_grid_buttons**()

If `true`{.docutils .literal}, buttons that allow to configure grid and
snapping options are visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_menu** = `true`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_show_menu\>\`

- \|void\| **set_show_menu**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_showing_menu**()

If `true`{.docutils .literal}, the menu toolbar is visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_minimap_button** = `true`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_show_minimap_button\>\`

- \|void\| **set_show_minimap_button**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_showing_minimap_button**()

If `true`{.docutils .literal}, the button to toggle the minimap is
visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_zoom_buttons** = `true`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_show_zoom_buttons\>\`

- \|void\| **set_show_zoom_buttons**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_showing_zoom_buttons**()

If `true`{.docutils .literal}, buttons that allow to change and reset
the zoom level are visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_zoom_label** = `false`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_show_zoom_label\>\`

- \|void\| **set_show_zoom_label**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_showing_zoom_label**()

If `true`{.docutils .literal}, the label with the current zoom level is
visible. The zoom level is displayed in percents.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **snapping_distance** = `20`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_snapping_distance\>\`

- \|void\| **set_snapping_distance**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_snapping_distance**()

The snapping distance in pixels, also determines the grid line distance.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **snapping_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_snapping_enabled\>\`

- \|void\| **set_snapping_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_snapping_enabled**()

If `true`{.docutils .literal}, enables snapping.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **type_names** = `{}`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_type_names\>\`

- \|void\| **set_type_names**(value:
  :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\` **get_type_names**()

:ref:\`Dictionary\<class_Dictionary\>\` of human-readable port type
names.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **zoom** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_zoom\>\`

- \|void\| **set_zoom**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_zoom**()

The current zoom value.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **zoom_max** = `2.0736003`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_zoom_max\>\`

- \|void\| **set_zoom_max**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_zoom_max**()

The upper zoom limit.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **zoom_min** = `0.23256795`{.docutils
.literal} :ref:\`🔗\<class_GraphEdit_property_zoom_min\>\`

- \|void\| **set_zoom_min**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_zoom_min**()

The lower zoom limit.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **zoom_step** = `1.2`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_property_zoom_step\>\`

- \|void\| **set_zoom_step**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_zoom_step**()

The step of each zoom level.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**_get_connection_line**(from_position:
:ref:\`Vector2\<class_Vector2\>\`, to_position:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_GraphEdit_private_method__get_connection_line\>\`

Virtual method which can be overridden to customize how connections are
drawn.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_in_input_hotzone**(in_node:
:ref:\`Object\<class_Object\>\`, in_port: :ref:\`int\<class_int\>\`,
mouse_position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\|
:ref:\`🔗\<class_GraphEdit_private_method__is_in_input_hotzone\>\`

Returns whether the `mouse_position`{.docutils .literal} is in the input
hot zone.

By default, a hot zone is a :ref:\`Rect2\<class_Rect2\>\` positioned
such that its center is at `in_node`{.docutils
.literal}.:ref:\`GraphNode.get_input_port_position()\<class_GraphNode_method_get_input_port_position\>\`(`in_port`{.docutils
.literal}) (For output\'s case, call
:ref:\`GraphNode.get_output_port_position()\<class_GraphNode_method_get_output_port_position\>\`
instead). The hot zone\'s width is twice the Theme Property
`port_grab_distance_horizontal`{.docutils .literal}, and its height is
twice the `port_grab_distance_vertical`{.docutils .literal}.

Below is a sample code to help get started:

``` literal-block

func _is_in_input_hotzone(in_node, in_port, mouse_position):
    var port_size = Vector2(get_theme_constant("port_grab_distance_horizontal"), get_theme_constant("port_grab_distance_vertical"))
    var port_pos = in_node.get_position() + in_node.get_input_port_position(in_port) - port_size / 2
    var rect = Rect2(port_pos, port_size)

    return rect.has_point(mouse_position)
```

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_in_output_hotzone**(in_node:
:ref:\`Object\<class_Object\>\`, in_port: :ref:\`int\<class_int\>\`,
mouse_position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\|
:ref:\`🔗\<class_GraphEdit_private_method__is_in_output_hotzone\>\`

Returns whether the `mouse_position`{.docutils .literal} is in the
output hot zone. For more information on hot zones, see
:ref:\`_is_in_input_hotzone()\<class_GraphEdit_private_method__is_in_input_hotzone\>\`.

Below is a sample code to help get started:

``` literal-block

func _is_in_output_hotzone(in_node, in_port, mouse_position):
    var port_size = Vector2(get_theme_constant("port_grab_distance_horizontal"), get_theme_constant("port_grab_distance_vertical"))
    var port_pos = in_node.get_position() + in_node.get_output_port_position(in_port) - port_size / 2
    var rect = Rect2(port_pos, port_size)

    return rect.has_point(mouse_position)
```

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_node_hover_valid**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`, to_node:
:ref:\`StringName\<class_StringName\>\`, to_port:
:ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_GraphEdit_private_method__is_node_hover_valid\>\`

This virtual method can be used to insert additional error detection
while the user is dragging a connection over a valid port.

Return `true`{.docutils .literal} if the connection is indeed valid or
return `false`{.docutils .literal} if the connection is impossible. If
the connection is impossible, no snapping to the port and thus no
connection request to that port will happen.

In this example a connection to same node is suppressed:

------------------------------------------------------------------------

\|void\| **add_valid_connection_type**(from_type:
:ref:\`int\<class_int\>\`, to_type: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_method_add_valid_connection_type\>\`

Allows the connection between two different port types. The port type is
defined individually for the left and the right port of each slot with
the :ref:\`GraphNode.set_slot()\<class_GraphNode_method_set_slot\>\`
method.

See also
:ref:\`is_valid_connection_type()\<class_GraphEdit_method_is_valid_connection_type\>\`
and
:ref:\`remove_valid_connection_type()\<class_GraphEdit_method_remove_valid_connection_type\>\`.

------------------------------------------------------------------------

\|void\| **add_valid_left_disconnect_type**(type:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_method_add_valid_left_disconnect_type\>\`

Allows to disconnect nodes when dragging from the left port of the
:ref:\`GraphNode\<class_GraphNode\>\`\'s slot if it has the specified
type. See also
:ref:\`remove_valid_left_disconnect_type()\<class_GraphEdit_method_remove_valid_left_disconnect_type\>\`.

------------------------------------------------------------------------

\|void\| **add_valid_right_disconnect_type**(type:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_method_add_valid_right_disconnect_type\>\`

Allows to disconnect nodes when dragging from the right port of the
:ref:\`GraphNode\<class_GraphNode\>\`\'s slot if it has the specified
type. See also
:ref:\`remove_valid_right_disconnect_type()\<class_GraphEdit_method_remove_valid_right_disconnect_type\>\`.

------------------------------------------------------------------------

\|void\| **arrange_nodes**()
:ref:\`🔗\<class_GraphEdit_method_arrange_nodes\>\`

Rearranges selected nodes in a layout with minimum crossings between
connections and uniform horizontal and vertical gap between nodes.

------------------------------------------------------------------------

\|void\| **attach_graph_element_to_frame**(element:
:ref:\`StringName\<class_StringName\>\`, frame:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_GraphEdit_method_attach_graph_element_to_frame\>\`

Attaches the `element`{.docutils .literal}
:ref:\`GraphElement\<class_GraphElement\>\` to the `frame`{.docutils
.literal} :ref:\`GraphFrame\<class_GraphFrame\>\`.

------------------------------------------------------------------------

\|void\| **clear_connections**()
:ref:\`🔗\<class_GraphEdit_method_clear_connections\>\`

Removes all connections between nodes.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **connect_node**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`, to_node:
:ref:\`StringName\<class_StringName\>\`, to_port:
:ref:\`int\<class_int\>\`, keep_alive: :ref:\`bool\<class_bool\>\` =
false) :ref:\`🔗\<class_GraphEdit_method_connect_node\>\`

Create a connection between the `from_port`{.docutils .literal} of the
`from_node`{.docutils .literal} :ref:\`GraphNode\<class_GraphNode\>\`
and the `to_port`{.docutils .literal} of the `to_node`{.docutils
.literal} :ref:\`GraphNode\<class_GraphNode\>\`. If the connection
already exists, no connection is created.

Connections with `keep_alive`{.docutils .literal} set to
`false`{.docutils .literal} may be deleted automatically if invalid
during a redraw.

------------------------------------------------------------------------

\|void\| **detach_graph_element_from_frame**(element:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_GraphEdit_method_detach_graph_element_from_frame\>\`

Detaches the `element`{.docutils .literal}
:ref:\`GraphElement\<class_GraphElement\>\` from the
:ref:\`GraphFrame\<class_GraphFrame\>\` it is currently attached to.

------------------------------------------------------------------------

\|void\| **disconnect_node**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`, to_node:
:ref:\`StringName\<class_StringName\>\`, to_port:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_method_disconnect_node\>\`

Removes the connection between the `from_port`{.docutils .literal} of
the `from_node`{.docutils .literal}
:ref:\`GraphNode\<class_GraphNode\>\` and the `to_port`{.docutils
.literal} of the `to_node`{.docutils .literal}
:ref:\`GraphNode\<class_GraphNode\>\`. If the connection does not exist,
no connection is removed.

------------------------------------------------------------------------

\|void\| **force_connection_drag_end**()
:ref:\`🔗\<class_GraphEdit_method_force_connection_drag_end\>\`

Ends the creation of the current connection. In other words, if you are
dragging a connection you can use this method to abort the process and
remove the line that followed your cursor.

This is best used together with
:ref:\`connection_drag_started\<class_GraphEdit_signal_connection_drag_started\>\`
and
:ref:\`connection_drag_ended\<class_GraphEdit_signal_connection_drag_ended\>\`
to add custom behavior like node addition through shortcuts.

**Note:** This method suppresses any other connection request signals
apart from
:ref:\`connection_drag_ended\<class_GraphEdit_signal_connection_drag_ended\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
**get_attached_nodes_of_frame**(frame:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_GraphEdit_method_get_attached_nodes_of_frame\>\`

Returns an array of node names that are attached to the
:ref:\`GraphFrame\<class_GraphFrame\>\` with the given name.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_closest_connection_at_point**(point:
:ref:\`Vector2\<class_Vector2\>\`, max_distance:
:ref:\`float\<class_float\>\` = 4.0) \|const\|
:ref:\`🔗\<class_GraphEdit_method_get_closest_connection_at_point\>\`

Returns the closest connection to the given point in screen space. If no
connection is found within `max_distance`{.docutils .literal} pixels, an
empty :ref:\`Dictionary\<class_Dictionary\>\` is returned.

A connection is represented as a :ref:\`Dictionary\<class_Dictionary\>\`
in the form of:

``` literal-block

{
    from_node: StringName,
    from_port: int,
    to_node: StringName,
    to_port: int,
    keep_alive: bool
}
```

For example, getting a connection at a given mouse position can be
achieved like this:

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_connection_count**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_method_get_connection_count\>\`

Returns the number of connections from `from_port`{.docutils .literal}
of `from_node`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_connection_line**(from_node: :ref:\`Vector2\<class_Vector2\>\`,
to_node: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_GraphEdit_method_get_connection_line\>\`

Returns the points which would make up a connection between
`from_node`{.docutils .literal} and `to_node`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_connection_list_from_node**(node:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_GraphEdit_method_get_connection_list_from_node\>\`

Returns an :ref:\`Array\<class_Array\>\` containing a list of all
connections for `node`{.docutils .literal}.

A connection is represented as a :ref:\`Dictionary\<class_Dictionary\>\`
in the form of:

``` literal-block

{
    from_node: StringName,
    from_port: int,
    to_node: StringName,
    to_port: int,
    keep_alive: bool
}
```

**Example:** Get all connections on a specific port:

``` literal-block

func get_connection_list_from_port(node, port):
    var connections = get_connection_list_from_node(node)
    var result = []
    for connection in connections:
        var dict = {}
        if connection["from_node"] == node and connection["from_port"] == port:
            dict["node"] = connection["to_node"]
            dict["port"] = connection["to_port"]
            dict["type"] = "left"
            result.push_back(dict)
        elif connection["to_node"] == node and connection["to_port"] == port:
            dict["node"] = connection["from_node"]
            dict["port"] = connection["from_port"]
            dict["type"] = "right"
            result.push_back(dict)
    return result
```

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_connections_intersecting_with_rect**(rect:
:ref:\`Rect2\<class_Rect2\>\`) \|const\|
:ref:\`🔗\<class_GraphEdit_method_get_connections_intersecting_with_rect\>\`

Returns an :ref:\`Array\<class_Array\>\` containing the list of
connections that intersect with the given :ref:\`Rect2\<class_Rect2\>\`.

A connection is represented as a :ref:\`Dictionary\<class_Dictionary\>\`
in the form of:

``` literal-block

{
    from_node: StringName,
    from_port: int,
    to_node: StringName,
    to_port: int,
    keep_alive: bool
}
```

------------------------------------------------------------------------

:ref:\`GraphFrame\<class_GraphFrame\>\` **get_element_frame**(element:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_GraphEdit_method_get_element_frame\>\`

Returns the :ref:\`GraphFrame\<class_GraphFrame\>\` that contains the
:ref:\`GraphElement\<class_GraphElement\>\` with the given name.

------------------------------------------------------------------------

:ref:\`HBoxContainer\<class_HBoxContainer\>\` **get_menu_hbox**()
:ref:\`🔗\<class_GraphEdit_method_get_menu_hbox\>\`

Gets the :ref:\`HBoxContainer\<class_HBoxContainer\>\` that contains the
zooming and grid snap controls in the top left of the graph. You can use
this method to reposition the toolbar or to add your own custom controls
to it.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\`
property.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_node_connected**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`, to_node:
:ref:\`StringName\<class_StringName\>\`, to_port:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_method_is_node_connected\>\`

Returns `true`{.docutils .literal} if the `from_port`{.docutils
.literal} of the `from_node`{.docutils .literal}
:ref:\`GraphNode\<class_GraphNode\>\` is connected to the
`to_port`{.docutils .literal} of the `to_node`{.docutils .literal}
:ref:\`GraphNode\<class_GraphNode\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_valid_connection_type**(from_type:
:ref:\`int\<class_int\>\`, to_type: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GraphEdit_method_is_valid_connection_type\>\`

Returns whether it\'s possible to make a connection between two
different port types. The port type is defined individually for the left
and the right port of each slot with the
:ref:\`GraphNode.set_slot()\<class_GraphNode_method_set_slot\>\` method.

See also
:ref:\`add_valid_connection_type()\<class_GraphEdit_method_add_valid_connection_type\>\`
and
:ref:\`remove_valid_connection_type()\<class_GraphEdit_method_remove_valid_connection_type\>\`.

------------------------------------------------------------------------

\|void\| **remove_valid_connection_type**(from_type:
:ref:\`int\<class_int\>\`, to_type: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_method_remove_valid_connection_type\>\`

Disallows the connection between two different port types previously
allowed by
:ref:\`add_valid_connection_type()\<class_GraphEdit_method_add_valid_connection_type\>\`.
The port type is defined individually for the left and the right port of
each slot with the
:ref:\`GraphNode.set_slot()\<class_GraphNode_method_set_slot\>\` method.

See also
:ref:\`is_valid_connection_type()\<class_GraphEdit_method_is_valid_connection_type\>\`.

------------------------------------------------------------------------

\|void\| **remove_valid_left_disconnect_type**(type:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_method_remove_valid_left_disconnect_type\>\`

Disallows to disconnect nodes when dragging from the left port of the
:ref:\`GraphNode\<class_GraphNode\>\`\'s slot if it has the specified
type. Use this to disable a disconnection previously allowed with
:ref:\`add_valid_left_disconnect_type()\<class_GraphEdit_method_add_valid_left_disconnect_type\>\`.

------------------------------------------------------------------------

\|void\| **remove_valid_right_disconnect_type**(type:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GraphEdit_method_remove_valid_right_disconnect_type\>\`

Disallows to disconnect nodes when dragging from the right port of the
:ref:\`GraphNode\<class_GraphNode\>\`\'s slot if it has the specified
type. Use this to disable a disconnection previously allowed with
:ref:\`add_valid_right_disconnect_type()\<class_GraphEdit_method_add_valid_right_disconnect_type\>\`.

------------------------------------------------------------------------

\|void\| **set_connection_activity**(from_node:
:ref:\`StringName\<class_StringName\>\`, from_port:
:ref:\`int\<class_int\>\`, to_node:
:ref:\`StringName\<class_StringName\>\`, to_port:
:ref:\`int\<class_int\>\`, amount: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_GraphEdit_method_set_connection_activity\>\`

Sets the coloration of the connection between `from_node`{.docutils
.literal}\'s `from_port`{.docutils .literal} and `to_node`{.docutils
.literal}\'s `to_port`{.docutils .literal} with the color provided in
the :ref:\`activity\<class_GraphEdit_theme_color_activity\>\` theme
property. The color is linearly interpolated between the connection
color and the activity color using `amount`{.docutils .literal} as
weight.

------------------------------------------------------------------------

\|void\| **set_selected**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_GraphEdit_method_set_selected\>\`

Sets the specified `node`{.docutils .literal} as the one selected.
:::

------------------------------------------------------------------------

:::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **activity** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_theme_color_activity\>\`

Color the connection line is interpolated to based on the activity value
of a connection (see
:ref:\`set_connection_activity()\<class_GraphEdit_method_set_connection_activity\>\`).

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **connection_hover_tint_color** =
`Color(0, 0, 0, 0.3)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_theme_color_connection_hover_tint_color\>\`

Color which is blended with the connection line when the mouse is
hovering over it.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **connection_rim_color** =
`Color(0.1, 0.1, 0.1, 0.6)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_theme_color_connection_rim_color\>\`

Color of the rim around each connection line used for making
intersecting lines more distinguishable.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **connection_valid_target_tint_color** =
`Color(1, 1, 1, 0.4)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_theme_color_connection_valid_target_tint_color\>\`

Color which is blended with the connection line when the currently
dragged connection is hovering over a valid target port.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **grid_major** =
`Color(1, 1, 1, 0.2)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_theme_color_grid_major\>\`

Color of major grid lines/dots.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **grid_minor** =
`Color(1, 1, 1, 0.05)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_theme_color_grid_minor\>\`

Color of minor grid lines/dots.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **selection_fill** =
`Color(1, 1, 1, 0.3)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_theme_color_selection_fill\>\`

The fill color of the selection rectangle.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **selection_stroke** =
`Color(1, 1, 1, 0.8)`{.docutils .literal}
:ref:\`🔗\<class_GraphEdit_theme_color_selection_stroke\>\`

The outline color of the selection rectangle.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **connection_hover_thickness** = `0`{.docutils
.literal}
:ref:\`🔗\<class_GraphEdit_theme_constant_connection_hover_thickness\>\`

Widens the line of a connection when the mouse is hovering over it by a
percentage factor. A value of `0`{.docutils .literal} disables the
highlight. A value of `100`{.docutils .literal} doubles the line width.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **port_hotzone_inner_extent** = `22`{.docutils
.literal}
:ref:\`🔗\<class_GraphEdit_theme_constant_port_hotzone_inner_extent\>\`

The horizontal range within which a port can be grabbed (inner side).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **port_hotzone_outer_extent** = `26`{.docutils
.literal}
:ref:\`🔗\<class_GraphEdit_theme_constant_port_hotzone_outer_extent\>\`

The horizontal range within which a port can be grabbed (outer side).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **grid_toggle**
:ref:\`🔗\<class_GraphEdit_theme_icon_grid_toggle\>\`

The icon for the grid toggle button.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **layout**
:ref:\`🔗\<class_GraphEdit_theme_icon_layout\>\`

The icon for the layout button for auto-arranging the graph.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **minimap_toggle**
:ref:\`🔗\<class_GraphEdit_theme_icon_minimap_toggle\>\`

The icon for the minimap toggle button.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **snapping_toggle**
:ref:\`🔗\<class_GraphEdit_theme_icon_snapping_toggle\>\`

The icon for the snapping toggle button.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **zoom_in**
:ref:\`🔗\<class_GraphEdit_theme_icon_zoom_in\>\`

The icon for the zoom in button.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **zoom_out**
:ref:\`🔗\<class_GraphEdit_theme_icon_zoom_out\>\`

The icon for the zoom out button.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **zoom_reset**
:ref:\`🔗\<class_GraphEdit_theme_icon_zoom_reset\>\`

The icon for the zoom reset button.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **menu_panel**
:ref:\`🔗\<class_GraphEdit_theme_style_menu_panel\>\`

::: {.contribute .docutils .container}
There is currently no description for this theme property. Please help
us by [contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel**
:ref:\`🔗\<class_GraphEdit_theme_style_panel\>\`

The background drawn under the grid.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel_focus**
:ref:\`🔗\<class_GraphEdit_theme_style_panel_focus\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **GraphEdit** is
focused (when used with assistive apps).
::::
:::::::::::::
::::::::::::::
