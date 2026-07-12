::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#animationnodeblendspace1d .section}
[]{#class-animationnodeblendspace1d}

# AnimationNodeBlendSpace1D

**Inherits:** :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`
**\<** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A set of :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s placed
on a virtual axis, crossfading between the two adjacent ones. Used by
:ref:\`AnimationTree\<class_AnimationTree\>\`.

::: {#description .classref-introduction-group .section}
## Description

A resource used by
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`.

**AnimationNodeBlendSpace1D** represents a virtual axis on which any
type of :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s can be
added using
:ref:\`add_blend_point()\<class_AnimationNodeBlendSpace1D_method_add_blend_point\>\`.
Outputs the linear blend of the two
:ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s adjacent to the
current value.

You can set the extents of the axis with
:ref:\`min_space\<class_AnimationNodeBlendSpace1D_property_min_space\>\`
and
:ref:\`max_space\<class_AnimationNodeBlendSpace1D_property_max_space\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- ------------------------------------------------------------------------------ ------------------------------------
  :ref:\`BlendMode\<enum_AnimationNodeBlendSpace1D_BlendMode\>\`   :ref:\`blend_mode\<class_AnimationNodeBlendSpace1D_property_blend_mode\>\`     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`max_space\<class_AnimationNodeBlendSpace1D_property_max_space\>\`       `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`min_space\<class_AnimationNodeBlendSpace1D_property_min_space\>\`       [`-1.0`{.docutils .literal}](.pre)
  :ref:\`float\<class_float\>\`                                    :ref:\`snap\<class_AnimationNodeBlendSpace1D_property_snap\>\`                 `0.1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`sync\<class_AnimationNodeBlendSpace1D_property_sync\>\`                 `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                  :ref:\`value_label\<class_AnimationNodeBlendSpace1D_property_value_label\>\`   `"value"`{.docutils .literal}
  ---------------------------------------------------------------- ------------------------------------------------------------------------------ ------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                :ref:\`add_blend_point\<class_AnimationNodeBlendSpace1D_method_add_blend_point\>\`(node: :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`, pos: :ref:\`float\<class_float\>\`, at_index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                               :ref:\`get_blend_point_count\<class_AnimationNodeBlendSpace1D_method_get_blend_point_count\>\`() \|const\|
  :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`   :ref:\`get_blend_point_node\<class_AnimationNodeBlendSpace1D_method_get_blend_point_node\>\`(point: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                           :ref:\`get_blend_point_position\<class_AnimationNodeBlendSpace1D_method_get_blend_point_position\>\`(point: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                :ref:\`remove_blend_point\<class_AnimationNodeBlendSpace1D_method_remove_blend_point\>\`(point: :ref:\`int\<class_int\>\`)
  \|void\|                                                :ref:\`set_blend_point_node\<class_AnimationNodeBlendSpace1D_method_set_blend_point_node\>\`(point: :ref:\`int\<class_int\>\`, node: :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`)
  \|void\|                                                :ref:\`set_blend_point_position\<class_AnimationNodeBlendSpace1D_method_set_blend_point_position\>\`(point: :ref:\`int\<class_int\>\`, pos: :ref:\`float\<class_float\>\`)
  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **BlendMode**:
:ref:\`🔗\<enum_AnimationNodeBlendSpace1D_BlendMode\>\`

:ref:\`BlendMode\<enum_AnimationNodeBlendSpace1D_BlendMode\>\`
**BLEND_MODE_INTERPOLATED** = `0`{.docutils .literal}

The interpolation between animations is linear.

:ref:\`BlendMode\<enum_AnimationNodeBlendSpace1D_BlendMode\>\`
**BLEND_MODE_DISCRETE** = `1`{.docutils .literal}

The blend space plays the animation of the animation node which blending
position is closest to. Useful for frame-by-frame 2D animations.

:ref:\`BlendMode\<enum_AnimationNodeBlendSpace1D_BlendMode\>\`
**BLEND_MODE_DISCRETE_CARRY** = `2`{.docutils .literal}

Similar to
:ref:\`BLEND_MODE_DISCRETE\<class_AnimationNodeBlendSpace1D_constant_BLEND_MODE_DISCRETE\>\`,
but starts the new animation at the last animation\'s playback position.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`BlendMode\<enum_AnimationNodeBlendSpace1D_BlendMode\>\`
**blend_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_property_blend_mode\>\`

- \|void\| **set_blend_mode**(value:
  :ref:\`BlendMode\<enum_AnimationNodeBlendSpace1D_BlendMode\>\`)
- :ref:\`BlendMode\<enum_AnimationNodeBlendSpace1D_BlendMode\>\`
  **get_blend_mode**()

Controls the interpolation between animations.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **max_space** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_property_max_space\>\`

- \|void\| **set_max_space**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_max_space**()

The blend space\'s axis\'s upper limit for the points\' position. See
:ref:\`add_blend_point()\<class_AnimationNodeBlendSpace1D_method_add_blend_point\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **min_space** = [`-1.0`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_property_min_space\>\`

- \|void\| **set_min_space**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_min_space**()

The blend space\'s axis\'s lower limit for the points\' position. See
:ref:\`add_blend_point()\<class_AnimationNodeBlendSpace1D_method_add_blend_point\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **snap** = `0.1`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_property_snap\>\`

- \|void\| **set_snap**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_snap**()

Position increment to snap to when moving a point on the axis.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **sync** = `false`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_property_sync\>\`

- \|void\| **set_use_sync**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_sync**()

If `false`{.docutils .literal}, the blended animations\' frame are
stopped when the blend value is `0`{.docutils .literal}.

If `true`{.docutils .literal}, forcing the blended animations to advance
frame.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **value_label** = `"value"`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_property_value_label\>\`

- \|void\| **set_value_label**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_value_label**()

Label of the virtual axis of the blend space.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_blend_point**(node:
:ref:\`AnimationRootNode\<class_AnimationRootNode\>\`, pos:
:ref:\`float\<class_float\>\`, at_index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_method_add_blend_point\>\`

Adds a new point that represents a `node`{.docutils .literal} on the
virtual axis at a given position set by `pos`{.docutils .literal}. You
can insert it at a specific index using the `at_index`{.docutils
.literal} argument. If you use the default value for
`at_index`{.docutils .literal}, the point is inserted at the end of the
blend points array.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_blend_point_count**() \|const\|
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_method_get_blend_point_count\>\`

Returns the number of points on the blend axis.

------------------------------------------------------------------------

:ref:\`AnimationRootNode\<class_AnimationRootNode\>\`
**get_blend_point_node**(point: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_method_get_blend_point_node\>\`

Returns the :ref:\`AnimationNode\<class_AnimationNode\>\` referenced by
the point at index `point`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_blend_point_position**(point:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_method_get_blend_point_position\>\`

Returns the position of the point at index `point`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_blend_point**(point: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_method_remove_blend_point\>\`

Removes the point at index `point`{.docutils .literal} from the blend
axis.

------------------------------------------------------------------------

\|void\| **set_blend_point_node**(point: :ref:\`int\<class_int\>\`,
node: :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`)
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_method_set_blend_point_node\>\`

Changes the :ref:\`AnimationNode\<class_AnimationNode\>\` referenced by
the point at index `point`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_blend_point_position**(point: :ref:\`int\<class_int\>\`,
pos: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AnimationNodeBlendSpace1D_method_set_blend_point_position\>\`

Updates the position of the point at index `point`{.docutils .literal}
on the blend axis.
:::
::::::::::
:::::::::::
