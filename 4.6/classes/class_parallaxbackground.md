::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#parallaxbackground .section}
[]{#class-parallaxbackground}

# ParallaxBackground

**Deprecated:** Use the :ref:\`Parallax2D\<class_Parallax2D\>\` node
instead.

**Inherits:** :ref:\`CanvasLayer\<class_CanvasLayer\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node used to create a parallax scrolling background.

::: {#description .classref-introduction-group .section}
## Description

A ParallaxBackground uses one or more
:ref:\`ParallaxLayer\<class_ParallaxLayer\>\` child nodes to create a
parallax effect. Each :ref:\`ParallaxLayer\<class_ParallaxLayer\>\` can
move at a different speed using
:ref:\`ParallaxLayer.motion_offset\<class_ParallaxLayer_property_motion_offset\>\`.
This creates an illusion of depth in a 2D game. If not used with a
:ref:\`Camera2D\<class_Camera2D\>\`, you must manually calculate the
:ref:\`scroll_offset\<class_ParallaxBackground_property_scroll_offset\>\`.

**Note:** Each **ParallaxBackground** is drawn on one specific
:ref:\`Viewport\<class_Viewport\>\` and cannot be shared between
multiple :ref:\`Viewport\<class_Viewport\>\`s, see
:ref:\`CanvasLayer.custom_viewport\<class_CanvasLayer_property_custom_viewport\>\`.
When using multiple :ref:\`Viewport\<class_Viewport\>\`s, for example in
a split-screen game, you need create an individual
**ParallaxBackground** for each :ref:\`Viewport\<class_Viewport\>\` you
want it to be drawn on.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- --------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`           layer                                                                                               [`-100`{.docutils .literal}](.pre) (overrides :ref:\`CanvasLayer\<class_CanvasLayer_property_layer\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`scroll_base_offset\<class_ParallaxBackground_property_scroll_base_offset\>\`                 `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`scroll_base_scale\<class_ParallaxBackground_property_scroll_base_scale\>\`                   `Vector2(1, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`scroll_ignore_camera_zoom\<class_ParallaxBackground_property_scroll_ignore_camera_zoom\>\`   `false`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`scroll_limit_begin\<class_ParallaxBackground_property_scroll_limit_begin\>\`                 `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`scroll_limit_end\<class_ParallaxBackground_property_scroll_limit_end\>\`                     `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`scroll_offset\<class_ParallaxBackground_property_scroll_offset\>\`                           `Vector2(0, 0)`{.docutils .literal}
  ----------------------------------- --------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **scroll_base_offset** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ParallaxBackground_property_scroll_base_offset\>\`

- \|void\| **set_scroll_base_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_scroll_base_offset**()

The base position offset for all
:ref:\`ParallaxLayer\<class_ParallaxLayer\>\` children.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **scroll_base_scale** =
`Vector2(1, 1)`{.docutils .literal}
:ref:\`🔗\<class_ParallaxBackground_property_scroll_base_scale\>\`

- \|void\| **set_scroll_base_scale**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_scroll_base_scale**()

The base motion scale for all
:ref:\`ParallaxLayer\<class_ParallaxLayer\>\` children.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scroll_ignore_camera_zoom** =
`false`{.docutils .literal}
:ref:\`🔗\<class_ParallaxBackground_property_scroll_ignore_camera_zoom\>\`

- \|void\| **set_ignore_camera_zoom**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_ignore_camera_zoom**()

If `true`{.docutils .literal}, elements in
:ref:\`ParallaxLayer\<class_ParallaxLayer\>\` child aren\'t affected by
the zoom level of the camera.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **scroll_limit_begin** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ParallaxBackground_property_scroll_limit_begin\>\`

- \|void\| **set_limit_begin**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_limit_begin**()

Top-left limits for scrolling to begin. If the camera is outside of this
limit, the background will stop scrolling. Must be lower than
:ref:\`scroll_limit_end\<class_ParallaxBackground_property_scroll_limit_end\>\`
to work.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **scroll_limit_end** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ParallaxBackground_property_scroll_limit_end\>\`

- \|void\| **set_limit_end**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_limit_end**()

Bottom-right limits for scrolling to end. If the camera is outside of
this limit, the background will stop scrolling. Must be higher than
:ref:\`scroll_limit_begin\<class_ParallaxBackground_property_scroll_limit_begin\>\`
to work.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **scroll_offset** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ParallaxBackground_property_scroll_offset\>\`

- \|void\| **set_scroll_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_scroll_offset**()

The ParallaxBackground\'s scroll value. Calculated automatically when
using a :ref:\`Camera2D\<class_Camera2D\>\`, but can be used to manually
manage scrolling when no camera is present.
:::
::::::
:::::::
