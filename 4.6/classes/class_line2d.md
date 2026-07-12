::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#line2d .section}
[]{#class-line2d}

# Line2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A 2D polyline that can optionally be textured.

::: {#description .classref-introduction-group .section}
## Description

This node draws a 2D polyline, i.e. a shape consisting of several points
connected by segments. **Line2D** is not a mathematical polyline, i.e.
the segments are not infinitely thin. It is intended for rendering and
it can be colored and optionally textured.

**Warning:** Certain configurations may be impossible to draw nicely,
such as very sharp angles. In these situations, the node uses fallback
drawing logic to look decent.

**Note:** **Line2D** is drawn using a 2D mesh.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Matrix Transform
  Demo](https://godotengine.org/asset-library/asset/2787){.reference
  .external}
- [2.5D Game
  Demo](https://godotengine.org/asset-library/asset/2783){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ------------------------------------------------------------------- --------------------------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`antialiased\<class_Line2D_property_antialiased\>\`           `false`{.docutils .literal}
  :ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\`           :ref:\`begin_cap_mode\<class_Line2D_property_begin_cap_mode\>\`     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`closed\<class_Line2D_property_closed\>\`                     `false`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                             :ref:\`default_color\<class_Line2D_property_default_color\>\`       `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\`           :ref:\`end_cap_mode\<class_Line2D_property_end_cap_mode\>\`         `0`{.docutils .literal}
  :ref:\`Gradient\<class_Gradient\>\`                       :ref:\`gradient\<class_Line2D_property_gradient\>\`                  
  :ref:\`LineJointMode\<enum_Line2D_LineJointMode\>\`       :ref:\`joint_mode\<class_Line2D_property_joint_mode\>\`             `0`{.docutils .literal}
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`points\<class_Line2D_property_points\>\`                     `PackedVector2Array()`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                 :ref:\`round_precision\<class_Line2D_property_round_precision\>\`   `8`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`sharp_limit\<class_Line2D_property_sharp_limit\>\`           `2.0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                     :ref:\`texture\<class_Line2D_property_texture\>\`                    
  :ref:\`LineTextureMode\<enum_Line2D_LineTextureMode\>\`   :ref:\`texture_mode\<class_Line2D_property_texture_mode\>\`         `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`width\<class_Line2D_property_width\>\`                       `10.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                             :ref:\`width_curve\<class_Line2D_property_width_curve\>\`            
  --------------------------------------------------------- ------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                            :ref:\`add_point\<class_Line2D_method_add_point\>\`(position: :ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                            :ref:\`clear_points\<class_Line2D_method_clear_points\>\`()
  :ref:\`int\<class_int\>\`           :ref:\`get_point_count\<class_Line2D_method_get_point_count\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_point_position\<class_Line2D_method_get_point_position\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                            :ref:\`remove_point\<class_Line2D_method_remove_point\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                            :ref:\`set_point_position\<class_Line2D_method_set_point_position\>\`(index: :ref:\`int\<class_int\>\`, position: :ref:\`Vector2\<class_Vector2\>\`)
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **LineJointMode**: :ref:\`🔗\<enum_Line2D_LineJointMode\>\`

:ref:\`LineJointMode\<enum_Line2D_LineJointMode\>\` **LINE_JOINT_SHARP**
= `0`{.docutils .literal}

Makes the polyline\'s joints pointy, connecting the sides of the two
segments by extending them until they intersect. If the rotation of a
joint is too big (based on
:ref:\`sharp_limit\<class_Line2D_property_sharp_limit\>\`), the joint
falls back to
:ref:\`LINE_JOINT_BEVEL\<class_Line2D_constant_LINE_JOINT_BEVEL\>\` to
prevent very long miters.

:ref:\`LineJointMode\<enum_Line2D_LineJointMode\>\` **LINE_JOINT_BEVEL**
= `1`{.docutils .literal}

Makes the polyline\'s joints bevelled/chamfered, connecting the sides of
the two segments with a simple line.

:ref:\`LineJointMode\<enum_Line2D_LineJointMode\>\` **LINE_JOINT_ROUND**
= `2`{.docutils .literal}

Makes the polyline\'s joints rounded, connecting the sides of the two
segments with an arc. The detail of this arc depends on
:ref:\`round_precision\<class_Line2D_property_round_precision\>\`.

------------------------------------------------------------------------

enum **LineCapMode**: :ref:\`🔗\<enum_Line2D_LineCapMode\>\`

:ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\` **LINE_CAP_NONE** =
`0`{.docutils .literal}

Draws no line cap.

:ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\` **LINE_CAP_BOX** =
`1`{.docutils .literal}

Draws the line cap as a box, slightly extending the first/last segment.

:ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\` **LINE_CAP_ROUND** =
`2`{.docutils .literal}

Draws the line cap as a semicircle attached to the first/last segment.

------------------------------------------------------------------------

enum **LineTextureMode**: :ref:\`🔗\<enum_Line2D_LineTextureMode\>\`

:ref:\`LineTextureMode\<enum_Line2D_LineTextureMode\>\`
**LINE_TEXTURE_NONE** = `0`{.docutils .literal}

Takes the left pixels of the texture and renders them over the whole
polyline.

:ref:\`LineTextureMode\<enum_Line2D_LineTextureMode\>\`
**LINE_TEXTURE_TILE** = `1`{.docutils .literal}

Tiles the texture over the polyline.
:ref:\`CanvasItem.texture_repeat\<class_CanvasItem_property_texture_repeat\>\`
of the **Line2D** node must be
:ref:\`CanvasItem.TEXTURE_REPEAT_ENABLED\<class_CanvasItem_constant_TEXTURE_REPEAT_ENABLED\>\`
or
:ref:\`CanvasItem.TEXTURE_REPEAT_MIRROR\<class_CanvasItem_constant_TEXTURE_REPEAT_MIRROR\>\`
for it to work properly.

:ref:\`LineTextureMode\<enum_Line2D_LineTextureMode\>\`
**LINE_TEXTURE_STRETCH** = `2`{.docutils .literal}

Stretches the texture across the polyline.
:ref:\`CanvasItem.texture_repeat\<class_CanvasItem_property_texture_repeat\>\`
of the **Line2D** node must be
:ref:\`CanvasItem.TEXTURE_REPEAT_DISABLED\<class_CanvasItem_constant_TEXTURE_REPEAT_DISABLED\>\`
for best results.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **antialiased** = `false`{.docutils
.literal} :ref:\`🔗\<class_Line2D_property_antialiased\>\`

- \|void\| **set_antialiased**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_antialiased**()

If `true`{.docutils .literal}, the polyline\'s border will be
anti-aliased.

**Note:** **Line2D** is not accelerated by batching when being
anti-aliased.

------------------------------------------------------------------------

:ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\` **begin_cap_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_Line2D_property_begin_cap_mode\>\`

- \|void\| **set_begin_cap_mode**(value:
  :ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\`)
- :ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\`
  **get_begin_cap_mode**()

The style of the beginning of the polyline, if
:ref:\`closed\<class_Line2D_property_closed\>\` is `false`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **closed** = `false`{.docutils .literal}
:ref:\`🔗\<class_Line2D_property_closed\>\`

- \|void\| **set_closed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_closed**()

If `true`{.docutils .literal} and the polyline has more than 2 points,
the last point and the first one will be connected by a segment.

**Note:** The shape of the closing segment is not guaranteed to be
seamless if a :ref:\`width_curve\<class_Line2D_property_width_curve\>\`
is provided.

**Note:** The joint between the closing segment and the first segment is
drawn first and it samples the
:ref:\`gradient\<class_Line2D_property_gradient\>\` and the
:ref:\`width_curve\<class_Line2D_property_width_curve\>\` at the
beginning. This is an implementation detail that might change in a
future version.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **default_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Line2D_property_default_color\>\`

- \|void\| **set_default_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_default_color**()

The color of the polyline. Will not be used if a gradient is set.

------------------------------------------------------------------------

:ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\` **end_cap_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_Line2D_property_end_cap_mode\>\`

- \|void\| **set_end_cap_mode**(value:
  :ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\`)
- :ref:\`LineCapMode\<enum_Line2D_LineCapMode\>\` **get_end_cap_mode**()

The style of the end of the polyline, if
:ref:\`closed\<class_Line2D_property_closed\>\` is `false`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Gradient\<class_Gradient\>\` **gradient**
:ref:\`🔗\<class_Line2D_property_gradient\>\`

- \|void\| **set_gradient**(value: :ref:\`Gradient\<class_Gradient\>\`)
- :ref:\`Gradient\<class_Gradient\>\` **get_gradient**()

The gradient is drawn through the whole line from start to finish. The
:ref:\`default_color\<class_Line2D_property_default_color\>\` will not
be used if this property is set.

------------------------------------------------------------------------

:ref:\`LineJointMode\<enum_Line2D_LineJointMode\>\` **joint_mode** =
`0`{.docutils .literal} :ref:\`🔗\<class_Line2D_property_joint_mode\>\`

- \|void\| **set_joint_mode**(value:
  :ref:\`LineJointMode\<enum_Line2D_LineJointMode\>\`)
- :ref:\`LineJointMode\<enum_Line2D_LineJointMode\>\`
  **get_joint_mode**()

The style of the connections between segments of the polyline.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **points** =
`PackedVector2Array()`{.docutils .literal}
:ref:\`🔗\<class_Line2D_property_points\>\`

- \|void\| **set_points**(value:
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
- :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
  **get_points**()

The points of the polyline, interpreted in local 2D coordinates.
Segments are drawn between the adjacent points in this array.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for more
details.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **round_precision** = `8`{.docutils .literal}
:ref:\`🔗\<class_Line2D_property_round_precision\>\`

- \|void\| **set_round_precision**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_round_precision**()

The smoothness used for rounded joints and caps. Higher values result in
smoother corners, but are more demanding to render and update.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **sharp_limit** = `2.0`{.docutils
.literal} :ref:\`🔗\<class_Line2D_property_sharp_limit\>\`

- \|void\| **set_sharp_limit**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_sharp_limit**()

Determines the miter limit of the polyline. Normally, when
:ref:\`joint_mode\<class_Line2D_property_joint_mode\>\` is set to
:ref:\`LINE_JOINT_SHARP\<class_Line2D_constant_LINE_JOINT_SHARP\>\`,
sharp angles fall back to using the logic of
:ref:\`LINE_JOINT_BEVEL\<class_Line2D_constant_LINE_JOINT_BEVEL\>\`
joints to prevent very long miters. Higher values of this property mean
that the fallback to a bevel joint will happen at sharper angles.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture**
:ref:\`🔗\<class_Line2D_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**()

The texture used for the polyline. Uses
:ref:\`texture_mode\<class_Line2D_property_texture_mode\>\` for drawing
style.

------------------------------------------------------------------------

:ref:\`LineTextureMode\<enum_Line2D_LineTextureMode\>\` **texture_mode**
= `0`{.docutils .literal}
:ref:\`🔗\<class_Line2D_property_texture_mode\>\`

- \|void\| **set_texture_mode**(value:
  :ref:\`LineTextureMode\<enum_Line2D_LineTextureMode\>\`)
- :ref:\`LineTextureMode\<enum_Line2D_LineTextureMode\>\`
  **get_texture_mode**()

The style to render the
:ref:\`texture\<class_Line2D_property_texture\>\` of the polyline.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **width** = `10.0`{.docutils .literal}
:ref:\`🔗\<class_Line2D_property_width\>\`

- \|void\| **set_width**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_width**()

The polyline\'s width.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **width_curve**
:ref:\`🔗\<class_Line2D_property_width_curve\>\`

- \|void\| **set_curve**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_curve**()

The polyline\'s width curve. The width of the polyline over its length
will be equivalent to the value of the width curve over its domain. The
width curve should be a unit :ref:\`Curve\<class_Curve\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_point**(position: :ref:\`Vector2\<class_Vector2\>\`,
index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_Line2D_method_add_point\>\`

Adds a point with the specified `position`{.docutils .literal} relative
to the polyline\'s own position. If no `index`{.docutils .literal} is
provided, the new point will be added to the end of the points array.

If `index`{.docutils .literal} is given, the new point is inserted
before the existing point identified by index `index`{.docutils
.literal}. The indices of the points after the new point get increased
by 1. The provided `index`{.docutils .literal} must not exceed the
number of existing points in the polyline. See
:ref:\`get_point_count()\<class_Line2D_method_get_point_count\>\`.

------------------------------------------------------------------------

\|void\| **clear_points**()
:ref:\`🔗\<class_Line2D_method_clear_points\>\`

Removes all points from the polyline, making it empty.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_point_count**() \|const\|
:ref:\`🔗\<class_Line2D_method_get_point_count\>\`

Returns the number of points in the polyline.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_point_position**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Line2D_method_get_point_position\>\`

Returns the position of the point at index `index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_point**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Line2D_method_remove_point\>\`

Removes the point at index `index`{.docutils .literal} from the
polyline.

------------------------------------------------------------------------

\|void\| **set_point_position**(index: :ref:\`int\<class_int\>\`,
position: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Line2D_method_set_point_position\>\`

Overwrites the position of the point at the given `index`{.docutils
.literal} with the supplied `position`{.docutils .literal}.
:::
::::::::::
:::::::::::
