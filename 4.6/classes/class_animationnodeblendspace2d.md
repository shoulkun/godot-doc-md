:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#animationnodeblendspace2d .section}
[]{#class-animationnodeblendspace2d}

# AnimationNodeBlendSpace2D

**Inherits:** :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`
**\<** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A set of :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s placed
on 2D coordinates, crossfading between the three adjacent ones. Used by
:ref:\`AnimationTree\<class_AnimationTree\>\`.

::: {#description .classref-introduction-group .section}
## Description

A resource used by
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`.

**AnimationNodeBlendSpace2D** represents a virtual 2D space on which
:ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s are placed.
Outputs the linear blend of the three adjacent animations using a
:ref:\`Vector2\<class_Vector2\>\` weight. Adjacent in this context means
the three :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s making
up the triangle that contains the current value.

You can add vertices to the blend space with
:ref:\`add_blend_point()\<class_AnimationNodeBlendSpace2D_method_add_blend_point\>\`
and automatically triangulate it by setting
:ref:\`auto_triangles\<class_AnimationNodeBlendSpace2D_property_auto_triangles\>\`
to `true`{.docutils .literal}. Otherwise, use
:ref:\`add_triangle()\<class_AnimationNodeBlendSpace2D_method_add_triangle\>\`
and
:ref:\`remove_triangle()\<class_AnimationNodeBlendSpace2D_method_remove_triangle\>\`
to triangulate the blend space by hand.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- ------------------------------------------------------------------------------------ ---------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                      :ref:\`auto_triangles\<class_AnimationNodeBlendSpace2D_property_auto_triangles\>\`   `true`{.docutils .literal}
  :ref:\`BlendMode\<enum_AnimationNodeBlendSpace2D_BlendMode\>\`   :ref:\`blend_mode\<class_AnimationNodeBlendSpace2D_property_blend_mode\>\`           `0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                :ref:\`max_space\<class_AnimationNodeBlendSpace2D_property_max_space\>\`             `Vector2(1, 1)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                :ref:\`min_space\<class_AnimationNodeBlendSpace2D_property_min_space\>\`             [`Vector2(-1,`{.docutils .literal}](.pre)` `{.docutils .literal}[`-1)`{.docutils .literal}](.pre)
  :ref:\`Vector2\<class_Vector2\>\`                                :ref:\`snap\<class_AnimationNodeBlendSpace2D_property_snap\>\`                       `Vector2(0.1, 0.1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`sync\<class_AnimationNodeBlendSpace2D_property_sync\>\`                       `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                  :ref:\`x_label\<class_AnimationNodeBlendSpace2D_property_x_label\>\`                 `"x"`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                  :ref:\`y_label\<class_AnimationNodeBlendSpace2D_property_y_label\>\`                 `"y"`{.docutils .literal}
  ---------------------------------------------------------------- ------------------------------------------------------------------------------------ ---------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                :ref:\`add_blend_point\<class_AnimationNodeBlendSpace2D_method_add_blend_point\>\`(node: :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, at_index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                :ref:\`add_triangle\<class_AnimationNodeBlendSpace2D_method_add_triangle\>\`(x: :ref:\`int\<class_int\>\`, y: :ref:\`int\<class_int\>\`, z: :ref:\`int\<class_int\>\`, at_index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                               :ref:\`get_blend_point_count\<class_AnimationNodeBlendSpace2D_method_get_blend_point_count\>\`() \|const\|
  :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`   :ref:\`get_blend_point_node\<class_AnimationNodeBlendSpace2D_method_get_blend_point_node\>\`(point: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                       :ref:\`get_blend_point_position\<class_AnimationNodeBlendSpace2D_method_get_blend_point_position\>\`(point: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_triangle_count\<class_AnimationNodeBlendSpace2D_method_get_triangle_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_triangle_point\<class_AnimationNodeBlendSpace2D_method_get_triangle_point\>\`(triangle: :ref:\`int\<class_int\>\`, point: :ref:\`int\<class_int\>\`)
  \|void\|                                                :ref:\`remove_blend_point\<class_AnimationNodeBlendSpace2D_method_remove_blend_point\>\`(point: :ref:\`int\<class_int\>\`)
  \|void\|                                                :ref:\`remove_triangle\<class_AnimationNodeBlendSpace2D_method_remove_triangle\>\`(triangle: :ref:\`int\<class_int\>\`)
  \|void\|                                                :ref:\`set_blend_point_node\<class_AnimationNodeBlendSpace2D_method_set_blend_point_node\>\`(point: :ref:\`int\<class_int\>\`, node: :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`)
  \|void\|                                                :ref:\`set_blend_point_position\<class_AnimationNodeBlendSpace2D_method_set_blend_point_position\>\`(point: :ref:\`int\<class_int\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`)
  ------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**triangles_updated**()
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_signal_triangles_updated\>\`

Emitted every time the blend space\'s triangles are created, removed, or
when one of their vertices changes position.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **BlendMode**:
:ref:\`🔗\<enum_AnimationNodeBlendSpace2D_BlendMode\>\`

:ref:\`BlendMode\<enum_AnimationNodeBlendSpace2D_BlendMode\>\`
**BLEND_MODE_INTERPOLATED** = `0`{.docutils .literal}

The interpolation between animations is linear.

:ref:\`BlendMode\<enum_AnimationNodeBlendSpace2D_BlendMode\>\`
**BLEND_MODE_DISCRETE** = `1`{.docutils .literal}

The blend space plays the animation of the animation node which blending
position is closest to. Useful for frame-by-frame 2D animations.

:ref:\`BlendMode\<enum_AnimationNodeBlendSpace2D_BlendMode\>\`
**BLEND_MODE_DISCRETE_CARRY** = `2`{.docutils .literal}

Similar to
:ref:\`BLEND_MODE_DISCRETE\<class_AnimationNodeBlendSpace2D_constant_BLEND_MODE_DISCRETE\>\`,
but starts the new animation at the last animation\'s playback position.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **auto_triangles** = `true`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_property_auto_triangles\>\`

- \|void\| **set_auto_triangles**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_auto_triangles**()

If `true`{.docutils .literal}, the blend space is triangulated
automatically. The mesh updates every time you add or remove points with
:ref:\`add_blend_point()\<class_AnimationNodeBlendSpace2D_method_add_blend_point\>\`
and
:ref:\`remove_blend_point()\<class_AnimationNodeBlendSpace2D_method_remove_blend_point\>\`.

------------------------------------------------------------------------

:ref:\`BlendMode\<enum_AnimationNodeBlendSpace2D_BlendMode\>\`
**blend_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_property_blend_mode\>\`

- \|void\| **set_blend_mode**(value:
  :ref:\`BlendMode\<enum_AnimationNodeBlendSpace2D_BlendMode\>\`)
- :ref:\`BlendMode\<enum_AnimationNodeBlendSpace2D_BlendMode\>\`
  **get_blend_mode**()

Controls the interpolation between animations.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **max_space** =
`Vector2(1, 1)`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_property_max_space\>\`

- \|void\| **set_max_space**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_max_space**()

The blend space\'s X and Y axes\' upper limit for the points\' position.
See
:ref:\`add_blend_point()\<class_AnimationNodeBlendSpace2D_method_add_blend_point\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **min_space** =
[`Vector2(-1,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-1)`{.docutils .literal}](.pre)
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_property_min_space\>\`

- \|void\| **set_min_space**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_min_space**()

The blend space\'s X and Y axes\' lower limit for the points\' position.
See
:ref:\`add_blend_point()\<class_AnimationNodeBlendSpace2D_method_add_blend_point\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **snap** =
`Vector2(0.1, 0.1)`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_property_snap\>\`

- \|void\| **set_snap**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_snap**()

Position increment to snap to when moving a point.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **sync** = `false`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_property_sync\>\`

- \|void\| **set_use_sync**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_sync**()

If `false`{.docutils .literal}, the blended animations\' frame are
stopped when the blend value is `0`{.docutils .literal}.

If `true`{.docutils .literal}, forcing the blended animations to advance
frame.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **x_label** = `"x"`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_property_x_label\>\`

- \|void\| **set_x_label**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_x_label**()

Name of the blend space\'s X axis.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **y_label** = `"y"`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_property_y_label\>\`

- \|void\| **set_y_label**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_y_label**()

Name of the blend space\'s Y axis.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_blend_point**(node:
:ref:\`AnimationRootNode\<class_AnimationRootNode\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, at_index: :ref:\`int\<class_int\>\` =
-1)
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_add_blend_point\>\`

Adds a new point that represents a `node`{.docutils .literal} at the
position set by `pos`{.docutils .literal}. You can insert it at a
specific index using the `at_index`{.docutils .literal} argument. If you
use the default value for `at_index`{.docutils .literal}, the point is
inserted at the end of the blend points array.

------------------------------------------------------------------------

\|void\| **add_triangle**(x: :ref:\`int\<class_int\>\`, y:
:ref:\`int\<class_int\>\`, z: :ref:\`int\<class_int\>\`, at_index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_add_triangle\>\`

Creates a new triangle using three points `x`{.docutils .literal},
`y`{.docutils .literal}, and `z`{.docutils .literal}. Triangles can
overlap. You can insert the triangle at a specific index using the
`at_index`{.docutils .literal} argument. If you use the default value
for `at_index`{.docutils .literal}, the point is inserted at the end of
the blend points array.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_blend_point_count**() \|const\|
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_get_blend_point_count\>\`

Returns the number of points in the blend space.

------------------------------------------------------------------------

:ref:\`AnimationRootNode\<class_AnimationRootNode\>\`
**get_blend_point_node**(point: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_get_blend_point_node\>\`

Returns the :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`
referenced by the point at index `point`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_blend_point_position**(point:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_get_blend_point_position\>\`

Returns the position of the point at index `point`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_triangle_count**() \|const\|
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_get_triangle_count\>\`

Returns the number of triangles in the blend space.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_triangle_point**(triangle:
:ref:\`int\<class_int\>\`, point: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_get_triangle_point\>\`

Returns the position of the point at index `point`{.docutils .literal}
in the triangle of index `triangle`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_blend_point**(point: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_remove_blend_point\>\`

Removes the point at index `point`{.docutils .literal} from the blend
space.

------------------------------------------------------------------------

\|void\| **remove_triangle**(triangle: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_remove_triangle\>\`

Removes the triangle at index `triangle`{.docutils .literal} from the
blend space.

------------------------------------------------------------------------

\|void\| **set_blend_point_node**(point: :ref:\`int\<class_int\>\`,
node: :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`)
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_set_blend_point_node\>\`

Changes the :ref:\`AnimationNode\<class_AnimationNode\>\` referenced by
the point at index `point`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_blend_point_position**(point: :ref:\`int\<class_int\>\`,
pos: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_AnimationNodeBlendSpace2D_method_set_blend_point_position\>\`

Updates the position of the point at index `point`{.docutils .literal}
in the blend space.
:::
:::::::::::
::::::::::::
