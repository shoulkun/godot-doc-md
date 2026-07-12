::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#canvaslayer .section}
[]{#class-canvaslayer}

# CanvasLayer

**Inherits:** :ref:\`Node\<class_Node\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`ParallaxBackground\<class_ParallaxBackground\>\`

A node used for independent rendering of objects within a 2D scene.

::: {#description .classref-introduction-group .section}
## Description

:ref:\`CanvasItem\<class_CanvasItem\>\`-derived nodes that are direct or
indirect children of a **CanvasLayer** will be drawn in that layer. The
layer is a numeric index that defines the draw order. The default 2D
scene renders with index `0`{.docutils .literal}, so a **CanvasLayer**
with index [`-1`{.docutils .literal}](.pre) will be drawn below, and a
**CanvasLayer** with index `1`{.docutils .literal} will be drawn above.
This order will hold regardless of the
:ref:\`CanvasItem.z_index\<class_CanvasItem_property_z_index\>\` of the
nodes within each layer.

**CanvasLayer**s can be hidden and they can also optionally follow the
viewport. This makes them useful for HUDs like health bar overlays (on
layers `1`{.docutils .literal} and higher) or backgrounds (on layers
[`-1`{.docutils .literal}](.pre) and lower).

**Note:** Embedded :ref:\`Window\<class_Window\>\`s are placed on layer
`1024`{.docutils .literal}. :ref:\`CanvasItem\<class_CanvasItem\>\`s on
layers `1025`{.docutils .literal} and higher appear in front of embedded
windows.

**Note:** Each **CanvasLayer** is drawn on one specific
:ref:\`Viewport\<class_Viewport\>\` and cannot be shared between
multiple :ref:\`Viewport\<class_Viewport\>\`s, see
:ref:\`custom_viewport\<class_CanvasLayer_property_custom_viewport\>\`.
When using multiple :ref:\`Viewport\<class_Viewport\>\`s, for example in
a split-screen game, you need to create an individual **CanvasLayer**
for each :ref:\`Viewport\<class_Viewport\>\` you want it to be drawn on.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Viewport and canvas transforms
  \<../tutorials/2d/2d_transforms\>\`
- :doc:\`Canvas layers \<../tutorials/2d/canvas_layers\>\`
- [2D Dodge The Creeps
  Demo](https://godotengine.org/asset-library/asset/2712){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------- ---------------------------------------------------------------------------------------- -----------------------------------------------------
  :ref:\`Node\<class_Node\>\`                 :ref:\`custom_viewport\<class_CanvasLayer_property_custom_viewport\>\`                    
  :ref:\`bool\<class_bool\>\`                 :ref:\`follow_viewport_enabled\<class_CanvasLayer_property_follow_viewport_enabled\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`               :ref:\`follow_viewport_scale\<class_CanvasLayer_property_follow_viewport_scale\>\`       `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`layer\<class_CanvasLayer_property_layer\>\`                                       `1`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`           :ref:\`offset\<class_CanvasLayer_property_offset\>\`                                     `Vector2(0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`               :ref:\`rotation\<class_CanvasLayer_property_rotation\>\`                                 `0.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`           :ref:\`scale\<class_CanvasLayer_property_scale\>\`                                       `Vector2(1, 1)`{.docutils .literal}
  :ref:\`Transform2D\<class_Transform2D\>\`   :ref:\`transform\<class_CanvasLayer_property_transform\>\`                               `Transform2D(1, 0, 0, 1, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                 :ref:\`visible\<class_CanvasLayer_property_visible\>\`                                   `true`{.docutils .literal}
  ------------------------------------------- ---------------------------------------------------------------------------------------- -----------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- ------------------------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`                   :ref:\`get_canvas\<class_CanvasLayer_method_get_canvas\>\`() \|const\|
  :ref:\`Transform2D\<class_Transform2D\>\`   :ref:\`get_final_transform\<class_CanvasLayer_method_get_final_transform\>\`() \|const\|
  \|void\|                                    :ref:\`hide\<class_CanvasLayer_method_hide\>\`()
  \|void\|                                    :ref:\`show\<class_CanvasLayer_method_show\>\`()
  ------------------------------------------- ------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**visibility_changed**()
:ref:\`🔗\<class_CanvasLayer_signal_visibility_changed\>\`

Emitted when visibility of the layer is changed. See
:ref:\`visible\<class_CanvasLayer_property_visible\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Node\<class_Node\>\` **custom_viewport**
:ref:\`🔗\<class_CanvasLayer_property_custom_viewport\>\`

- \|void\| **set_custom_viewport**(value: :ref:\`Node\<class_Node\>\`)
- :ref:\`Node\<class_Node\>\` **get_custom_viewport**()

The custom :ref:\`Viewport\<class_Viewport\>\` node assigned to the
**CanvasLayer**. If `null`{.docutils .literal}, uses the default
viewport instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **follow_viewport_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_CanvasLayer_property_follow_viewport_enabled\>\`

- \|void\| **set_follow_viewport**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_following_viewport**()

If enabled, the **CanvasLayer** maintains its position in world space.
If disabled, the **CanvasLayer** stays in a fixed position on the
screen.

Together with
:ref:\`follow_viewport_scale\<class_CanvasLayer_property_follow_viewport_scale\>\`,
this can be used for a pseudo-3D effect.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **follow_viewport_scale** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_CanvasLayer_property_follow_viewport_scale\>\`

- \|void\| **set_follow_viewport_scale**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_follow_viewport_scale**()

Scales the layer when using
:ref:\`follow_viewport_enabled\<class_CanvasLayer_property_follow_viewport_enabled\>\`.
Layers moving into the foreground should have increasing scales, while
layers moving into the background should have decreasing scales.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **layer** = `1`{.docutils .literal}
:ref:\`🔗\<class_CanvasLayer_property_layer\>\`

- \|void\| **set_layer**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_layer**()

Layer index for draw order. Lower values are drawn behind higher values.

**Note:** If multiple CanvasLayers have the same layer index,
:ref:\`CanvasItem\<class_CanvasItem\>\` children of one CanvasLayer are
drawn behind the :ref:\`CanvasItem\<class_CanvasItem\>\` children of the
other CanvasLayer. Which CanvasLayer is drawn in front is
non-deterministic.

**Note:** The layer index should be between
:ref:\`RenderingServer.CANVAS_LAYER_MIN\<class_RenderingServer_constant_CANVAS_LAYER_MIN\>\`
and
:ref:\`RenderingServer.CANVAS_LAYER_MAX\<class_RenderingServer_constant_CANVAS_LAYER_MAX\>\`
(inclusive). Any other value will wrap around.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **offset** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_CanvasLayer_property_offset\>\`

- \|void\| **set_offset**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_offset**()

The layer\'s base offset.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **rotation** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CanvasLayer_property_rotation\>\`

- \|void\| **set_rotation**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_rotation**()

The layer\'s rotation in radians.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **scale** = `Vector2(1, 1)`{.docutils
.literal} :ref:\`🔗\<class_CanvasLayer_property_scale\>\`

- \|void\| **set_scale**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_scale**()

The layer\'s scale.

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\` **transform** =
`Transform2D(1, 0, 0, 1, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_CanvasLayer_property_transform\>\`

- \|void\| **set_transform**(value:
  :ref:\`Transform2D\<class_Transform2D\>\`)
- :ref:\`Transform2D\<class_Transform2D\>\` **get_transform**()

The layer\'s transform.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **visible** = `true`{.docutils .literal}
:ref:\`🔗\<class_CanvasLayer_property_visible\>\`

- \|void\| **set_visible**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_visible**()

If `false`{.docutils .literal}, any
:ref:\`CanvasItem\<class_CanvasItem\>\` under this **CanvasLayer** will
be hidden.

Unlike :ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\`,
visibility of a **CanvasLayer** isn\'t propagated to underlying layers.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RID\<class_RID\>\` **get_canvas**() \|const\|
:ref:\`🔗\<class_CanvasLayer_method_get_canvas\>\`

Returns the RID of the canvas used by this layer.

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\` **get_final_transform**()
\|const\| :ref:\`🔗\<class_CanvasLayer_method_get_final_transform\>\`

Returns the transform from the **CanvasLayer**s coordinate system to the
:ref:\`Viewport\<class_Viewport\>\`s coordinate system.

------------------------------------------------------------------------

\|void\| **hide**() :ref:\`🔗\<class_CanvasLayer_method_hide\>\`

Hides any :ref:\`CanvasItem\<class_CanvasItem\>\` under this
**CanvasLayer**. This is equivalent to setting
:ref:\`visible\<class_CanvasLayer_property_visible\>\` to
`false`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **show**() :ref:\`🔗\<class_CanvasLayer_method_show\>\`

Shows any :ref:\`CanvasItem\<class_CanvasItem\>\` under this
**CanvasLayer**. This is equivalent to setting
:ref:\`visible\<class_CanvasLayer_property_visible\>\` to
`true`{.docutils .literal}.
:::
::::::::::
:::::::::::
