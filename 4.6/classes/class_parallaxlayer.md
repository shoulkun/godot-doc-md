::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#parallaxlayer .section}
[]{#class-parallaxlayer}

# ParallaxLayer

**Deprecated:** Use the :ref:\`Parallax2D\<class_Parallax2D\>\` node
instead.

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A parallax scrolling layer to be used with
:ref:\`ParallaxBackground\<class_ParallaxBackground\>\`.

::: {#description .classref-introduction-group .section}
## Description

A ParallaxLayer must be the child of a
:ref:\`ParallaxBackground\<class_ParallaxBackground\>\` node. Each
ParallaxLayer can be set to move at different speeds relative to the
camera movement or the
:ref:\`ParallaxBackground.scroll_offset\<class_ParallaxBackground_property_scroll_offset\>\`
value.

This node\'s children will be affected by its scroll offset.

**Note:** Any changes to this node\'s position and scale made after it
enters the scene will be ignored.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------- ---------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`motion_mirroring\<class_ParallaxLayer_property_motion_mirroring\>\`   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`motion_offset\<class_ParallaxLayer_property_motion_offset\>\`         `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`motion_scale\<class_ParallaxLayer_property_motion_scale\>\`           `Vector2(1, 1)`{.docutils .literal}
  :ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`   physics_interpolation_mode                                                   `2`{.docutils .literal} (overrides :ref:\`Node\<class_Node_property_physics_interpolation_mode\>\`)
  ------------------------------------------------------------------------- ---------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **motion_mirroring** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ParallaxLayer_property_motion_mirroring\>\`

- \|void\| **set_mirroring**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_mirroring**()

The interval, in pixels, at which the **ParallaxLayer** is drawn
repeatedly. Useful for creating an infinitely scrolling background. If
an axis is set to `0`{.docutils .literal}, the **ParallaxLayer** will be
drawn only once along that direction.

**Note:** If you want the repetition to pixel-perfect match a
:ref:\`Texture2D\<class_Texture2D\>\` displayed by a child node, you
should account for any scale applied to the texture when defining this
interval. For example, if you use a child
:ref:\`Sprite2D\<class_Sprite2D\>\` scaled to `0.5`{.docutils .literal}
to display a 600x600 texture, and want this sprite to be repeated
continuously horizontally, you should set the mirroring to
`Vector2(300, 0)`{.docutils .literal}.

**Note:** If the length of the viewport axis is bigger than twice the
repeated axis size, it will not repeat infinitely, as the parallax layer
only draws 2 instances of the layer at any given time. The visibility
window is calculated from the parent
:ref:\`ParallaxBackground\<class_ParallaxBackground\>\`\'s position, not
the layer\'s own position. So, if you use mirroring, **do not** change
the **ParallaxLayer** position relative to its parent. Instead, if you
need to adjust the background\'s position, set the
:ref:\`CanvasLayer.offset\<class_CanvasLayer_property_offset\>\`
property in the parent
:ref:\`ParallaxBackground\<class_ParallaxBackground\>\`.

**Note:** Despite the name, the layer will not be mirrored, it will only
be repeated.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **motion_offset** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ParallaxLayer_property_motion_offset\>\`

- \|void\| **set_motion_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_motion_offset**()

The ParallaxLayer\'s offset relative to the parent ParallaxBackground\'s
:ref:\`ParallaxBackground.scroll_offset\<class_ParallaxBackground_property_scroll_offset\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **motion_scale** =
`Vector2(1, 1)`{.docutils .literal}
:ref:\`🔗\<class_ParallaxLayer_property_motion_scale\>\`

- \|void\| **set_motion_scale**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_motion_scale**()

Multiplies the ParallaxLayer\'s motion. If an axis is set to
`0`{.docutils .literal}, it will not scroll.
:::
::::::
:::::::
