:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#parallax2d .section}
[]{#class-parallax2d}

# Parallax2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node used to create a parallax scrolling background.

::: {#description .classref-introduction-group .section}
## Description

A **Parallax2D** is used to create a parallax effect. It can move at a
different speed relative to the camera movement using
:ref:\`scroll_scale\<class_Parallax2D_property_scroll_scale\>\`. This
creates an illusion of depth in a 2D game. If manual scrolling is
desired, the :ref:\`Camera2D\<class_Camera2D\>\` position can be ignored
with
:ref:\`ignore_camera_scroll\<class_Parallax2D_property_ignore_camera_scroll\>\`.

**Note:** Any changes to this node\'s position made after it enters the
scene tree will be overridden if
:ref:\`ignore_camera_scroll\<class_Parallax2D_property_ignore_camera_scroll\>\`
is `false`{.docutils .literal} or
:ref:\`screen_offset\<class_Parallax2D_property_screen_offset\>\` is
modified.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`2D Parallax \<../tutorials/2d/2d_parallax\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------- --------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`autoscroll\<class_Parallax2D_property_autoscroll\>\`                       `Vector2(0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`follow_viewport\<class_Parallax2D_property_follow_viewport\>\`             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`ignore_camera_scroll\<class_Parallax2D_property_ignore_camera_scroll\>\`   `false`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`limit_begin\<class_Parallax2D_property_limit_begin\>\`                     [`Vector2(-10000000,`{.docutils .literal}](.pre)` `{.docutils .literal}[`-10000000)`{.docutils .literal}](.pre)
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`limit_end\<class_Parallax2D_property_limit_end\>\`                         `Vector2(10000000, 10000000)`{.docutils .literal}
  :ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`   physics_interpolation_mode                                                        `2`{.docutils .literal} (overrides :ref:\`Node\<class_Node_property_physics_interpolation_mode\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`repeat_size\<class_Parallax2D_property_repeat_size\>\`                     `Vector2(0, 0)`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                 :ref:\`repeat_times\<class_Parallax2D_property_repeat_times\>\`                   `1`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`screen_offset\<class_Parallax2D_property_screen_offset\>\`                 `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`scroll_offset\<class_Parallax2D_property_scroll_offset\>\`                 `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`scroll_scale\<class_Parallax2D_property_scroll_scale\>\`                   `Vector2(1, 1)`{.docutils .literal}
  ------------------------------------------------------------------------- --------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **autoscroll** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Parallax2D_property_autoscroll\>\`

- \|void\| **set_autoscroll**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_autoscroll**()

Velocity at which the offset scrolls automatically, in pixels per
second.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **follow_viewport** = `true`{.docutils
.literal} :ref:\`🔗\<class_Parallax2D_property_follow_viewport\>\`

- \|void\| **set_follow_viewport**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_follow_viewport**()

If `true`{.docutils .literal}, this **Parallax2D** is offset by the
current camera\'s position. If the **Parallax2D** is in a
:ref:\`CanvasLayer\<class_CanvasLayer\>\` separate from the current
camera, it may be desired to match the value with
:ref:\`CanvasLayer.follow_viewport_enabled\<class_CanvasLayer_property_follow_viewport_enabled\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **ignore_camera_scroll** = `false`{.docutils
.literal} :ref:\`🔗\<class_Parallax2D_property_ignore_camera_scroll\>\`

- \|void\| **set_ignore_camera_scroll**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_ignore_camera_scroll**()

If `true`{.docutils .literal}, **Parallax2D**\'s position is not
affected by the position of the camera.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **limit_begin** =
[`Vector2(-10000000,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-10000000)`{.docutils .literal}](.pre)
:ref:\`🔗\<class_Parallax2D_property_limit_begin\>\`

- \|void\| **set_limit_begin**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_limit_begin**()

Top-left limits for scrolling to begin. If the camera is outside of this
limit, the **Parallax2D** stops scrolling. Must be lower than
:ref:\`limit_end\<class_Parallax2D_property_limit_end\>\` minus the
viewport size to work.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **limit_end** =
`Vector2(10000000, 10000000)`{.docutils .literal}
:ref:\`🔗\<class_Parallax2D_property_limit_end\>\`

- \|void\| **set_limit_end**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_limit_end**()

Bottom-right limits for scrolling to end. If the camera is outside of
this limit, the **Parallax2D** will stop scrolling. Must be higher than
:ref:\`limit_begin\<class_Parallax2D_property_limit_begin\>\` and the
viewport size combined to work.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **repeat_size** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Parallax2D_property_repeat_size\>\`

- \|void\| **set_repeat_size**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_repeat_size**()

Repeats the :ref:\`Texture2D\<class_Texture2D\>\` of each of this
node\'s children and offsets them by this value. When scrolling, the
node\'s position loops, giving the illusion of an infinite scrolling
background if the values are larger than the screen size. If an axis is
set to `0`{.docutils .literal}, the
:ref:\`Texture2D\<class_Texture2D\>\` will not be repeated.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **repeat_times** = `1`{.docutils .literal}
:ref:\`🔗\<class_Parallax2D_property_repeat_times\>\`

- \|void\| **set_repeat_times**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_repeat_times**()

Overrides the amount of times the texture repeats. Each texture copy
spreads evenly from the original by
:ref:\`repeat_size\<class_Parallax2D_property_repeat_size\>\`. Useful
for when zooming out with a camera.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **screen_offset** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Parallax2D_property_screen_offset\>\`

- \|void\| **set_screen_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_screen_offset**()

Offset used to scroll this **Parallax2D**. This value is updated
automatically unless
:ref:\`ignore_camera_scroll\<class_Parallax2D_property_ignore_camera_scroll\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **scroll_offset** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Parallax2D_property_scroll_offset\>\`

- \|void\| **set_scroll_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_scroll_offset**()

The **Parallax2D**\'s offset. Similar to
:ref:\`screen_offset\<class_Parallax2D_property_screen_offset\>\` and
:ref:\`Node2D.position\<class_Node2D_property_position\>\`, but will not
be overridden.

**Note:** Values will loop if
:ref:\`repeat_size\<class_Parallax2D_property_repeat_size\>\` is set
higher than `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **scroll_scale** =
`Vector2(1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Parallax2D_property_scroll_scale\>\`

- \|void\| **set_scroll_scale**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_scroll_scale**()

Multiplier to the final **Parallax2D**\'s offset. Can be used to
simulate distance from the camera.

For example, a value of `1`{.docutils .literal} scrolls at the same
speed as the camera. A value greater than `1`{.docutils .literal}
scrolls faster, making objects appear closer. Less than `1`{.docutils
.literal} scrolls slower, making objects appear further, and a value of
`0`{.docutils .literal} stops the objects completely.
:::
:::::::
::::::::
