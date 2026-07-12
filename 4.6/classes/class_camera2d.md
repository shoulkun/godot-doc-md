::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#camera2d .section}
[]{#class-camera2d}

# Camera2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Camera node for 2D scenes.

::: {#description .classref-introduction-group .section}
## Description

Camera node for 2D scenes. It forces the screen (current layer) to
scroll following this node. This makes it easier (and faster) to program
scrollable scenes than manually changing the position of
:ref:\`CanvasItem\<class_CanvasItem\>\`-based nodes.

Cameras register themselves in the nearest
:ref:\`Viewport\<class_Viewport\>\` node (when ascending the tree). Only
one camera can be active per viewport. If no viewport is available
ascending the tree, the camera will register in the global viewport.

This node is intended to be a simple helper to get things going quickly,
but more functionality may be desired to change how the camera works. To
make your own custom camera node, inherit it from
:ref:\`Node2D\<class_Node2D\>\` and change the transform of the canvas
by setting
:ref:\`Viewport.canvas_transform\<class_Viewport_property_canvas_transform\>\`
in :ref:\`Viewport\<class_Viewport\>\` (you can obtain the current
:ref:\`Viewport\<class_Viewport\>\` by using
:ref:\`Node.get_viewport()\<class_Node_method_get_viewport\>\`).

Note that the **Camera2D** node\'s
:ref:\`Node2D.global_position\<class_Node2D_property_global_position\>\`
doesn\'t represent the actual position of the screen, which may differ
due to applied smoothing or limits. You can use
:ref:\`get_screen_center_position()\<class_Camera2D_method_get_screen_center_position\>\`
to get the real position. Same for the node\'s
:ref:\`Node2D.global_rotation\<class_Node2D_property_global_rotation\>\`
which may be different due to applied rotation smoothing. You can use
:ref:\`get_screen_rotation()\<class_Camera2D_method_get_screen_rotation\>\`
to get the current rotation of the screen.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [2D Platformer
  Demo](https://godotengine.org/asset-library/asset/2727){.reference
  .external}
- [2D Isometric
  Demo](https://godotengine.org/asset-library/asset/2718){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------------- ------------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`AnchorMode\<enum_Camera2D_AnchorMode\>\`                             :ref:\`anchor_mode\<class_Camera2D_property_anchor_mode\>\`                                 `1`{.docutils .literal}
  :ref:\`Node\<class_Node\>\`                                                 :ref:\`custom_viewport\<class_Camera2D_property_custom_viewport\>\`                          
  :ref:\`float\<class_float\>\`                                               :ref:\`drag_bottom_margin\<class_Camera2D_property_drag_bottom_margin\>\`                   `0.2`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`drag_horizontal_enabled\<class_Camera2D_property_drag_horizontal_enabled\>\`         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                               :ref:\`drag_horizontal_offset\<class_Camera2D_property_drag_horizontal_offset\>\`           `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                               :ref:\`drag_left_margin\<class_Camera2D_property_drag_left_margin\>\`                       `0.2`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                               :ref:\`drag_right_margin\<class_Camera2D_property_drag_right_margin\>\`                     `0.2`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                               :ref:\`drag_top_margin\<class_Camera2D_property_drag_top_margin\>\`                         `0.2`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`drag_vertical_enabled\<class_Camera2D_property_drag_vertical_enabled\>\`             `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                               :ref:\`drag_vertical_offset\<class_Camera2D_property_drag_vertical_offset\>\`               `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`editor_draw_drag_margin\<class_Camera2D_property_editor_draw_drag_margin\>\`         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`editor_draw_limits\<class_Camera2D_property_editor_draw_limits\>\`                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`editor_draw_screen\<class_Camera2D_property_editor_draw_screen\>\`                   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`enabled\<class_Camera2D_property_enabled\>\`                                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`ignore_rotation\<class_Camera2D_property_ignore_rotation\>\`                         `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                   :ref:\`limit_bottom\<class_Camera2D_property_limit_bottom\>\`                               `10000000`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`limit_enabled\<class_Camera2D_property_limit_enabled\>\`                             `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                   :ref:\`limit_left\<class_Camera2D_property_limit_left\>\`                                   [`-10000000`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`                                                   :ref:\`limit_right\<class_Camera2D_property_limit_right\>\`                                 `10000000`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`limit_smoothed\<class_Camera2D_property_limit_smoothed\>\`                           `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                   :ref:\`limit_top\<class_Camera2D_property_limit_top\>\`                                     [`-10000000`{.docutils .literal}](.pre)
  :ref:\`Vector2\<class_Vector2\>\`                                           :ref:\`offset\<class_Camera2D_property_offset\>\`                                           `Vector2(0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`position_smoothing_enabled\<class_Camera2D_property_position_smoothing_enabled\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                               :ref:\`position_smoothing_speed\<class_Camera2D_property_position_smoothing_speed\>\`       `5.0`{.docutils .literal}
  :ref:\`Camera2DProcessCallback\<enum_Camera2D_Camera2DProcessCallback\>\`   :ref:\`process_callback\<class_Camera2D_property_process_callback\>\`                       `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`rotation_smoothing_enabled\<class_Camera2D_property_rotation_smoothing_enabled\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                               :ref:\`rotation_smoothing_speed\<class_Camera2D_property_rotation_smoothing_speed\>\`       `5.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                           :ref:\`zoom\<class_Camera2D_property_zoom\>\`                                               `Vector2(1, 1)`{.docutils .literal}
  --------------------------------------------------------------------------- ------------------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                            :ref:\`align\<class_Camera2D_method_align\>\`()
  \|void\|                            :ref:\`force_update_scroll\<class_Camera2D_method_force_update_scroll\>\`()
  :ref:\`float\<class_float\>\`       :ref:\`get_drag_margin\<class_Camera2D_method_get_drag_margin\>\`(margin: :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_limit\<class_Camera2D_method_get_limit\>\`(margin: :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_screen_center_position\<class_Camera2D_method_get_screen_center_position\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_screen_rotation\<class_Camera2D_method_get_screen_rotation\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_target_position\<class_Camera2D_method_get_target_position\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_current\<class_Camera2D_method_is_current\>\`() \|const\|
  \|void\|                            :ref:\`make_current\<class_Camera2D_method_make_current\>\`()
  \|void\|                            :ref:\`reset_smoothing\<class_Camera2D_method_reset_smoothing\>\`()
  \|void\|                            :ref:\`set_drag_margin\<class_Camera2D_method_set_drag_margin\>\`(margin: :ref:\`Side\<enum_@GlobalScope_Side\>\`, drag_margin: :ref:\`float\<class_float\>\`)
  \|void\|                            :ref:\`set_limit\<class_Camera2D_method_set_limit\>\`(margin: :ref:\`Side\<enum_@GlobalScope_Side\>\`, limit: :ref:\`int\<class_int\>\`)
  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **AnchorMode**: :ref:\`🔗\<enum_Camera2D_AnchorMode\>\`

:ref:\`AnchorMode\<enum_Camera2D_AnchorMode\>\`
**ANCHOR_MODE_FIXED_TOP_LEFT** = `0`{.docutils .literal}

The camera\'s position is fixed so that the top-left corner is always at
the origin.

:ref:\`AnchorMode\<enum_Camera2D_AnchorMode\>\`
**ANCHOR_MODE_DRAG_CENTER** = `1`{.docutils .literal}

The camera\'s position takes into account vertical/horizontal offsets
and the screen size.

------------------------------------------------------------------------

enum **Camera2DProcessCallback**:
:ref:\`🔗\<enum_Camera2D_Camera2DProcessCallback\>\`

:ref:\`Camera2DProcessCallback\<enum_Camera2D_Camera2DProcessCallback\>\`
**CAMERA2D_PROCESS_PHYSICS** = `0`{.docutils .literal}

The camera updates during physics frames (see
:ref:\`Node.NOTIFICATION_INTERNAL_PHYSICS_PROCESS\<class_Node_constant_NOTIFICATION_INTERNAL_PHYSICS_PROCESS\>\`).

:ref:\`Camera2DProcessCallback\<enum_Camera2D_Camera2DProcessCallback\>\`
**CAMERA2D_PROCESS_IDLE** = `1`{.docutils .literal}

The camera updates during process frames (see
:ref:\`Node.NOTIFICATION_INTERNAL_PROCESS\<class_Node_constant_NOTIFICATION_INTERNAL_PROCESS\>\`).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AnchorMode\<enum_Camera2D_AnchorMode\>\` **anchor_mode** =
`1`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_anchor_mode\>\`

- \|void\| **set_anchor_mode**(value:
  :ref:\`AnchorMode\<enum_Camera2D_AnchorMode\>\`)
- :ref:\`AnchorMode\<enum_Camera2D_AnchorMode\>\` **get_anchor_mode**()

The Camera2D\'s anchor point.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **custom_viewport**
:ref:\`🔗\<class_Camera2D_property_custom_viewport\>\`

- \|void\| **set_custom_viewport**(value: :ref:\`Node\<class_Node\>\`)
- :ref:\`Node\<class_Node\>\` **get_custom_viewport**()

The custom :ref:\`Viewport\<class_Viewport\>\` node attached to the
**Camera2D**. If `null`{.docutils .literal} or not a
:ref:\`Viewport\<class_Viewport\>\`, uses the default viewport instead.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **drag_bottom_margin** = `0.2`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_drag_bottom_margin\>\`

- \|void\| **set_drag_margin**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`, drag_margin:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_drag_margin**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|

Bottom margin needed to drag the camera. A value of `1`{.docutils
.literal} makes the camera move only when reaching the bottom edge of
the screen.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **drag_horizontal_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_drag_horizontal_enabled\>\`

- \|void\| **set_drag_horizontal_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_drag_horizontal_enabled**()

If `true`{.docutils .literal}, the camera only moves when reaching the
horizontal (left and right) drag margins. If `false`{.docutils
.literal}, the camera moves horizontally regardless of margins.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **drag_horizontal_offset** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_drag_horizontal_offset\>\`

- \|void\| **set_drag_horizontal_offset**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_drag_horizontal_offset**()

The relative horizontal drag offset of the camera between the right
([`-1`{.docutils .literal}](.pre)) and left (`1`{.docutils .literal})
drag margins.

**Note:** Used to set the initial horizontal drag offset; determine the
current offset; or force the current offset. It\'s not automatically
updated when
:ref:\`drag_horizontal_enabled\<class_Camera2D_property_drag_horizontal_enabled\>\`
is `true`{.docutils .literal} or the drag margins are changed.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **drag_left_margin** = `0.2`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_drag_left_margin\>\`

- \|void\| **set_drag_margin**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`, drag_margin:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_drag_margin**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|

Left margin needed to drag the camera. A value of `1`{.docutils
.literal} makes the camera move only when reaching the left edge of the
screen.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **drag_right_margin** = `0.2`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_drag_right_margin\>\`

- \|void\| **set_drag_margin**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`, drag_margin:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_drag_margin**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|

Right margin needed to drag the camera. A value of `1`{.docutils
.literal} makes the camera move only when reaching the right edge of the
screen.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **drag_top_margin** = `0.2`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_drag_top_margin\>\`

- \|void\| **set_drag_margin**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`, drag_margin:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_drag_margin**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|

Top margin needed to drag the camera. A value of `1`{.docutils .literal}
makes the camera move only when reaching the top edge of the screen.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **drag_vertical_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_drag_vertical_enabled\>\`

- \|void\| **set_drag_vertical_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_drag_vertical_enabled**()

If `true`{.docutils .literal}, the camera only moves when reaching the
vertical (top and bottom) drag margins. If `false`{.docutils .literal},
the camera moves vertically regardless of the drag margins.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **drag_vertical_offset** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_drag_vertical_offset\>\`

- \|void\| **set_drag_vertical_offset**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_drag_vertical_offset**()

The relative vertical drag offset of the camera between the bottom
([`-1`{.docutils .literal}](.pre)) and top (`1`{.docutils .literal})
drag margins.

**Note:** Used to set the initial vertical drag offset; determine the
current offset; or force the current offset. It\'s not automatically
updated when
:ref:\`drag_vertical_enabled\<class_Camera2D_property_drag_vertical_enabled\>\`
is `true`{.docutils .literal} or the drag margins are changed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editor_draw_drag_margin** =
`false`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_editor_draw_drag_margin\>\`

- \|void\| **set_margin_drawing_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_margin_drawing_enabled**()

If `true`{.docutils .literal}, draws the camera\'s drag margin rectangle
in the editor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editor_draw_limits** = `false`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_editor_draw_limits\>\`

- \|void\| **set_limit_drawing_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_limit_drawing_enabled**()

If `true`{.docutils .literal}, draws the camera\'s limits rectangle in
the editor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editor_draw_screen** = `true`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_editor_draw_screen\>\`

- \|void\| **set_screen_drawing_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_screen_drawing_enabled**()

If `true`{.docutils .literal}, draws the camera\'s screen rectangle in
the editor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enabled** = `true`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_enabled\>\`

- \|void\| **set_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_enabled**()

Controls whether the camera can be active or not. If `true`{.docutils
.literal}, the **Camera2D** will become the main camera when it enters
the scene tree and there is no active camera currently (see
:ref:\`Viewport.get_camera_2d()\<class_Viewport_method_get_camera_2d\>\`).

When the camera is currently active and
:ref:\`enabled\<class_Camera2D_property_enabled\>\` is set to
`false`{.docutils .literal}, the next enabled **Camera2D** in the scene
tree will become active.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **ignore_rotation** = `true`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_ignore_rotation\>\`

- \|void\| **set_ignore_rotation**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_ignoring_rotation**()

If `true`{.docutils .literal}, the camera\'s rendered view is not
affected by its
:ref:\`Node2D.rotation\<class_Node2D_property_rotation\>\` and
:ref:\`Node2D.global_rotation\<class_Node2D_property_global_rotation\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **limit_bottom** = `10000000`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_limit_bottom\>\`

- \|void\| **set_limit**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`, limit:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_limit**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|

Bottom scroll limit in pixels. The camera stops moving when reaching
this value, but :ref:\`offset\<class_Camera2D_property_offset\>\` can
push the view past the limit.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **limit_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_limit_enabled\>\`

- \|void\| **set_limit_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_limit_enabled**()

If `true`{.docutils .literal}, the limits will be enabled. Disabling
this will allow the camera to focus anywhere, when the four
`limit_*`{.docutils .literal} properties will not work.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **limit_left** = [`-10000000`{.docutils
.literal}](.pre) :ref:\`🔗\<class_Camera2D_property_limit_left\>\`

- \|void\| **set_limit**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`, limit:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_limit**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|

Left scroll limit in pixels. The camera stops moving when reaching this
value, but :ref:\`offset\<class_Camera2D_property_offset\>\` can push
the view past the limit.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **limit_right** = `10000000`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_limit_right\>\`

- \|void\| **set_limit**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`, limit:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_limit**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|

Right scroll limit in pixels. The camera stops moving when reaching this
value, but :ref:\`offset\<class_Camera2D_property_offset\>\` can push
the view past the limit.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **limit_smoothed** = `false`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_limit_smoothed\>\`

- \|void\| **set_limit_smoothing_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_limit_smoothing_enabled**()

If `true`{.docutils .literal}, the camera smoothly stops when reaches
its limits.

This property has no effect if
:ref:\`position_smoothing_enabled\<class_Camera2D_property_position_smoothing_enabled\>\`
is `false`{.docutils .literal}.

**Note:** To immediately update the camera\'s position to be within
limits without smoothing, even with this setting enabled, invoke
:ref:\`reset_smoothing()\<class_Camera2D_method_reset_smoothing\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **limit_top** = [`-10000000`{.docutils
.literal}](.pre) :ref:\`🔗\<class_Camera2D_property_limit_top\>\`

- \|void\| **set_limit**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`, limit:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_limit**(margin:
  :ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|

Top scroll limit in pixels. The camera stops moving when reaching this
value, but :ref:\`offset\<class_Camera2D_property_offset\>\` can push
the view past the limit.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **offset** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_offset\>\`

- \|void\| **set_offset**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_offset**()

The camera\'s relative offset. Useful for looking around or camera shake
animations. The offsetted camera can go past the limits defined in
:ref:\`limit_top\<class_Camera2D_property_limit_top\>\`,
:ref:\`limit_bottom\<class_Camera2D_property_limit_bottom\>\`,
:ref:\`limit_left\<class_Camera2D_property_limit_left\>\` and
:ref:\`limit_right\<class_Camera2D_property_limit_right\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **position_smoothing_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_position_smoothing_enabled\>\`

- \|void\| **set_position_smoothing_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_position_smoothing_enabled**()

If `true`{.docutils .literal}, the camera\'s view smoothly moves towards
its target position at
:ref:\`position_smoothing_speed\<class_Camera2D_property_position_smoothing_speed\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **position_smoothing_speed** =
`5.0`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_position_smoothing_speed\>\`

- \|void\| **set_position_smoothing_speed**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_position_smoothing_speed**()

Speed in pixels per second of the camera\'s smoothing effect when
:ref:\`position_smoothing_enabled\<class_Camera2D_property_position_smoothing_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Camera2DProcessCallback\<enum_Camera2D_Camera2DProcessCallback\>\`
**process_callback** = `1`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_process_callback\>\`

- \|void\| **set_process_callback**(value:
  :ref:\`Camera2DProcessCallback\<enum_Camera2D_Camera2DProcessCallback\>\`)
- :ref:\`Camera2DProcessCallback\<enum_Camera2D_Camera2DProcessCallback\>\`
  **get_process_callback**()

The camera\'s process callback.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **rotation_smoothing_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_rotation_smoothing_enabled\>\`

- \|void\| **set_rotation_smoothing_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_rotation_smoothing_enabled**()

If `true`{.docutils .literal}, the camera\'s view smoothly rotates, via
asymptotic smoothing, to align with its target rotation at
:ref:\`rotation_smoothing_speed\<class_Camera2D_property_rotation_smoothing_speed\>\`.

**Note:** This property has no effect if
:ref:\`ignore_rotation\<class_Camera2D_property_ignore_rotation\>\` is
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **rotation_smoothing_speed** =
`5.0`{.docutils .literal}
:ref:\`🔗\<class_Camera2D_property_rotation_smoothing_speed\>\`

- \|void\| **set_rotation_smoothing_speed**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_rotation_smoothing_speed**()

The angular, asymptotic speed of the camera\'s rotation smoothing effect
when
:ref:\`rotation_smoothing_enabled\<class_Camera2D_property_rotation_smoothing_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **zoom** = `Vector2(1, 1)`{.docutils
.literal} :ref:\`🔗\<class_Camera2D_property_zoom\>\`

- \|void\| **set_zoom**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_zoom**()

The camera\'s zoom. Higher values are more zoomed in. For example, a
zoom of `Vector2(2.0, 2.0)`{.docutils .literal} will be twice as zoomed
in on each axis (the view covers an area four times smaller). In
contrast, a zoom of `Vector2(0.5, 0.5)`{.docutils .literal} will be
twice as zoomed out on each axis (the view covers an area four times
larger). The X and Y components should generally always be set to the
same value, unless you wish to stretch the camera view.

**Note:**
:ref:\`FontFile.oversampling\<class_FontFile_property_oversampling\>\`
does *not* take **Camera2D** zoom into account. This means that zooming
in/out will cause bitmap fonts and rasterized (non-MSDF) dynamic fonts
to appear blurry or pixelated unless the font is part of a
:ref:\`CanvasLayer\<class_CanvasLayer\>\` that makes it ignore camera
zoom. To ensure text remains crisp regardless of zoom, you can enable
MSDF font rendering by enabling
:ref:\`ProjectSettings.gui/theme/default_font_multichannel_signed_distance_field\<class_ProjectSettings_property_gui/theme/default_font_multichannel_signed_distance_field\>\`
(applies to the default project font only), or enabling **Multichannel
Signed Distance Field** in the import options of a DynamicFont for
custom fonts. On system fonts,
:ref:\`SystemFont.multichannel_signed_distance_field\<class_SystemFont_property_multichannel_signed_distance_field\>\`
can be enabled in the inspector.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **align**() :ref:\`🔗\<class_Camera2D_method_align\>\`

Aligns the camera to the tracked node.

**Note:** Calling
:ref:\`force_update_scroll()\<class_Camera2D_method_force_update_scroll\>\`
after this method is not required.

------------------------------------------------------------------------

\|void\| **force_update_scroll**()
:ref:\`🔗\<class_Camera2D_method_force_update_scroll\>\`

Forces the camera to update scroll immediately.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_drag_margin**(margin:
:ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|
:ref:\`🔗\<class_Camera2D_method_get_drag_margin\>\`

Returns the specified :ref:\`Side\<enum_@GlobalScope_Side\>\`\'s
margin. See also
:ref:\`drag_bottom_margin\<class_Camera2D_property_drag_bottom_margin\>\`,
:ref:\`drag_top_margin\<class_Camera2D_property_drag_top_margin\>\`,
:ref:\`drag_left_margin\<class_Camera2D_property_drag_left_margin\>\`,
and
:ref:\`drag_right_margin\<class_Camera2D_property_drag_right_margin\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_limit**(margin:
:ref:\`Side\<enum_@GlobalScope_Side\>\`) \|const\|
:ref:\`🔗\<class_Camera2D_method_get_limit\>\`

Returns the camera limit for the specified
:ref:\`Side\<enum_@GlobalScope_Side\>\`. See also
:ref:\`limit_bottom\<class_Camera2D_property_limit_bottom\>\`,
:ref:\`limit_top\<class_Camera2D_property_limit_top\>\`,
:ref:\`limit_left\<class_Camera2D_property_limit_left\>\`, and
:ref:\`limit_right\<class_Camera2D_property_limit_right\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_screen_center_position**()
\|const\|
:ref:\`🔗\<class_Camera2D_method_get_screen_center_position\>\`

Returns the center of the screen from this camera\'s point of view, in
global coordinates.

**Note:** The exact targeted position of the camera may be different.
See
:ref:\`get_target_position()\<class_Camera2D_method_get_target_position\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_screen_rotation**() \|const\|
:ref:\`🔗\<class_Camera2D_method_get_screen_rotation\>\`

Returns the current screen rotation from this camera\'s point of view.

**Note:** The screen rotation can be different from
:ref:\`Node2D.global_rotation\<class_Node2D_property_global_rotation\>\`
if the camera is rotating smoothly due to
:ref:\`rotation_smoothing_enabled\<class_Camera2D_property_rotation_smoothing_enabled\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_target_position**() \|const\|
:ref:\`🔗\<class_Camera2D_method_get_target_position\>\`

Returns this camera\'s target position, in global coordinates.

**Note:** The returned value is not the same as
:ref:\`Node2D.global_position\<class_Node2D_property_global_position\>\`,
as it is affected by the drag properties. It is also not the same as the
current position if
:ref:\`position_smoothing_enabled\<class_Camera2D_property_position_smoothing_enabled\>\`
is `true`{.docutils .literal} (see
:ref:\`get_screen_center_position()\<class_Camera2D_method_get_screen_center_position\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_current**() \|const\|
:ref:\`🔗\<class_Camera2D_method_is_current\>\`

Returns `true`{.docutils .literal} if this **Camera2D** is the active
camera (see
:ref:\`Viewport.get_camera_2d()\<class_Viewport_method_get_camera_2d\>\`).

------------------------------------------------------------------------

\|void\| **make_current**()
:ref:\`🔗\<class_Camera2D_method_make_current\>\`

Forces this **Camera2D** to become the current active one.
:ref:\`enabled\<class_Camera2D_property_enabled\>\` must be
`true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **reset_smoothing**()
:ref:\`🔗\<class_Camera2D_method_reset_smoothing\>\`

Sets the camera\'s position immediately to its current smoothing
destination.

This method has no effect if
:ref:\`position_smoothing_enabled\<class_Camera2D_property_position_smoothing_enabled\>\`
is `false`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_drag_margin**(margin:
:ref:\`Side\<enum_@GlobalScope_Side\>\`, drag_margin:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Camera2D_method_set_drag_margin\>\`

Sets the specified :ref:\`Side\<enum_@GlobalScope_Side\>\`\'s margin.
See also
:ref:\`drag_bottom_margin\<class_Camera2D_property_drag_bottom_margin\>\`,
:ref:\`drag_top_margin\<class_Camera2D_property_drag_top_margin\>\`,
:ref:\`drag_left_margin\<class_Camera2D_property_drag_left_margin\>\`,
and
:ref:\`drag_right_margin\<class_Camera2D_property_drag_right_margin\>\`.

------------------------------------------------------------------------

\|void\| **set_limit**(margin: :ref:\`Side\<enum_@GlobalScope_Side\>\`,
limit: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Camera2D_method_set_limit\>\`

Sets the camera limit for the specified
:ref:\`Side\<enum_@GlobalScope_Side\>\`. See also
:ref:\`limit_bottom\<class_Camera2D_property_limit_bottom\>\`,
:ref:\`limit_top\<class_Camera2D_property_limit_top\>\`,
:ref:\`limit_left\<class_Camera2D_property_limit_left\>\`, and
:ref:\`limit_right\<class_Camera2D_property_limit_right\>\`.
:::
::::::::::
:::::::::::
