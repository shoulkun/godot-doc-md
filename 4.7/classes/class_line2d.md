github_url
:   hide

# Line2D {#class_Line2D}

**Inherits:** [Node2D](#class_Node2D) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

A 2D polyline that can optionally be textured.

## Description

This node draws a 2D polyline, i.e. a shape consisting of several points connected by segments. **Line2D** is not a mathematical polyline, i.e. the segments are not infinitely thin. It is intended for rendering and it can be colored and optionally textured.

\*\*Warning:\*\* Certain configurations may be impossible to draw nicely, such as very sharp angles. In these situations, the node uses fallback drawing logic to look decent.

\*\*Note:\*\* **Line2D** is drawn using a 2D mesh.

## Tutorials

- [Matrix Transform Demo](https://godotengine.org/asset-library/asset/2787)
- [2.5D Game Demo](https://godotengine.org/asset-library/asset/2783)

## Properties

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_Line2D_LineJointMode}
:::

enum **LineJointMode**: [🔗](#enum_Line2D_LineJointMode)

::: {#class_Line2D_constant_LINE_JOINT_SHARP}
:::

[LineJointMode](#enum_Line2D_LineJointMode) **LINE_JOINT_SHARP** = `0`

Makes the polyline\'s joints pointy, connecting the sides of the two segments by extending them until they intersect. If the rotation of a joint is too big (based on [sharp_limit](#class_Line2D_property_sharp_limit)), the joint falls back to [LINE_JOINT_BEVEL](#class_Line2D_constant_LINE_JOINT_BEVEL) to prevent very long miters.

::: {#class_Line2D_constant_LINE_JOINT_BEVEL}
:::

[LineJointMode](#enum_Line2D_LineJointMode) **LINE_JOINT_BEVEL** = `1`

Makes the polyline\'s joints bevelled/chamfered, connecting the sides of the two segments with a simple line.

::: {#class_Line2D_constant_LINE_JOINT_ROUND}
:::

[LineJointMode](#enum_Line2D_LineJointMode) **LINE_JOINT_ROUND** = `2`

Makes the polyline\'s joints rounded, connecting the sides of the two segments with an arc. The detail of this arc depends on [round_precision](#class_Line2D_property_round_precision).

------------------------------------------------------------------------

::: {#enum_Line2D_LineCapMode}
:::

enum **LineCapMode**: [🔗](#enum_Line2D_LineCapMode)

::: {#class_Line2D_constant_LINE_CAP_NONE}
:::

[LineCapMode](#enum_Line2D_LineCapMode) **LINE_CAP_NONE** = `0`

Draws no line cap.

::: {#class_Line2D_constant_LINE_CAP_BOX}
:::

[LineCapMode](#enum_Line2D_LineCapMode) **LINE_CAP_BOX** = `1`

Draws the line cap as a box, slightly extending the first/last segment.

::: {#class_Line2D_constant_LINE_CAP_ROUND}
:::

[LineCapMode](#enum_Line2D_LineCapMode) **LINE_CAP_ROUND** = `2`

Draws the line cap as a semicircle attached to the first/last segment.

------------------------------------------------------------------------

::: {#enum_Line2D_LineTextureMode}
:::

enum **LineTextureMode**: [🔗](#enum_Line2D_LineTextureMode)

::: {#class_Line2D_constant_LINE_TEXTURE_NONE}
:::

[LineTextureMode](#enum_Line2D_LineTextureMode) **LINE_TEXTURE_NONE** = `0`

Takes the left pixels of the texture and renders them over the whole polyline.

::: {#class_Line2D_constant_LINE_TEXTURE_TILE}
:::

[LineTextureMode](#enum_Line2D_LineTextureMode) **LINE_TEXTURE_TILE** = `1`

Tiles the texture over the polyline. [CanvasItem.texture_repeat](#class_CanvasItem_property_texture_repeat) of the **Line2D** node must be [CanvasItem.TEXTURE_REPEAT_ENABLED](#class_CanvasItem_constant_TEXTURE_REPEAT_ENABLED) or [CanvasItem.TEXTURE_REPEAT_MIRROR](#class_CanvasItem_constant_TEXTURE_REPEAT_MIRROR) for it to work properly.

::: {#class_Line2D_constant_LINE_TEXTURE_STRETCH}
:::

[LineTextureMode](#enum_Line2D_LineTextureMode) **LINE_TEXTURE_STRETCH** = `2`

Stretches the texture across the polyline. [CanvasItem.texture_repeat](#class_CanvasItem_property_texture_repeat) of the **Line2D** node must be [CanvasItem.TEXTURE_REPEAT_DISABLED](#class_CanvasItem_constant_TEXTURE_REPEAT_DISABLED) for best results.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_Line2D_property_antialiased}
:::

[bool](#class_bool) **antialiased** = `false` [🔗](#class_Line2D_property_antialiased)

- void (No return value.) **set_antialiased**(value: [bool](#class_bool))
- [bool](#class_bool) **get_antialiased**()

If `true`, the polyline\'s border will be anti-aliased.

\*\*Note:\*\* **Line2D** is not accelerated by batching when being anti-aliased.

------------------------------------------------------------------------

::: {#class_Line2D_property_begin_cap_mode}
:::

[LineCapMode](#enum_Line2D_LineCapMode) **begin_cap_mode** = `0` [🔗](#class_Line2D_property_begin_cap_mode)

- void (No return value.) **set_begin_cap_mode**(value: [LineCapMode](#enum_Line2D_LineCapMode))
- [LineCapMode](#enum_Line2D_LineCapMode) **get_begin_cap_mode**()

The style of the beginning of the polyline, if [closed](#class_Line2D_property_closed) is `false`.

------------------------------------------------------------------------

::: {#class_Line2D_property_closed}
:::

[bool](#class_bool) **closed** = `false` [🔗](#class_Line2D_property_closed)

- void (No return value.) **set_closed**(value: [bool](#class_bool))
- [bool](#class_bool) **is_closed**()

If `true` and the polyline has more than 2 points, the last point and the first one will be connected by a segment.

\*\*Note:\*\* The shape of the closing segment is not guaranteed to be seamless if a [width_curve](#class_Line2D_property_width_curve) is provided.

\*\*Note:\*\* The joint between the closing segment and the first segment is drawn first and it samples the [gradient](#class_Line2D_property_gradient) and the [width_curve](#class_Line2D_property_width_curve) at the beginning. This is an implementation detail that might change in a future version.

------------------------------------------------------------------------

::: {#class_Line2D_property_default_color}
:::

[Color](#class_Color) **default_color** = `Color(1, 1, 1, 1)` [🔗](#class_Line2D_property_default_color)

- void (No return value.) **set_default_color**(value: [Color](#class_Color))
- [Color](#class_Color) **get_default_color**()

The color of the polyline. Will not be used if a gradient is set.

------------------------------------------------------------------------

::: {#class_Line2D_property_end_cap_mode}
:::

[LineCapMode](#enum_Line2D_LineCapMode) **end_cap_mode** = `0` [🔗](#class_Line2D_property_end_cap_mode)

- void (No return value.) **set_end_cap_mode**(value: [LineCapMode](#enum_Line2D_LineCapMode))
- [LineCapMode](#enum_Line2D_LineCapMode) **get_end_cap_mode**()

The style of the end of the polyline, if [closed](#class_Line2D_property_closed) is `false`.

------------------------------------------------------------------------

::: {#class_Line2D_property_gradient}
:::

[Gradient](#class_Gradient) **gradient** [🔗](#class_Line2D_property_gradient)

- void (No return value.) **set_gradient**(value: [Gradient](#class_Gradient))
- [Gradient](#class_Gradient) **get_gradient**()

The gradient is drawn through the whole line from start to finish. The [default_color](#class_Line2D_property_default_color) will not be used if this property is set.

------------------------------------------------------------------------

::: {#class_Line2D_property_joint_mode}
:::

[LineJointMode](#enum_Line2D_LineJointMode) **joint_mode** = `0` [🔗](#class_Line2D_property_joint_mode)

- void (No return value.) **set_joint_mode**(value: [LineJointMode](#enum_Line2D_LineJointMode))
- [LineJointMode](#enum_Line2D_LineJointMode) **get_joint_mode**()

The style of the connections between segments of the polyline.

------------------------------------------------------------------------

::: {#class_Line2D_property_points}
:::

[PackedVector2Array](#class_PackedVector2Array) **points** = `PackedVector2Array()` [🔗](#class_Line2D_property_points)

- void (No return value.) **set_points**(value: [PackedVector2Array](#class_PackedVector2Array))
- [PackedVector2Array](#class_PackedVector2Array) **get_points**()

The points of the polyline, interpreted in local 2D coordinates. Segments are drawn between the adjacent points in this array.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedVector2Array](#class_PackedVector2Array) for more details.

------------------------------------------------------------------------

::: {#class_Line2D_property_round_precision}
:::

[int](#class_int) **round_precision** = `8` [🔗](#class_Line2D_property_round_precision)

- void (No return value.) **set_round_precision**(value: [int](#class_int))
- [int](#class_int) **get_round_precision**()

The smoothness used for rounded joints and caps. Higher values result in smoother corners, but are more demanding to render and update.

------------------------------------------------------------------------

::: {#class_Line2D_property_sharp_limit}
:::

[float](#class_float) **sharp_limit** = `2.0` [🔗](#class_Line2D_property_sharp_limit)

- void (No return value.) **set_sharp_limit**(value: [float](#class_float))
- [float](#class_float) **get_sharp_limit**()

Determines the miter limit of the polyline. Normally, when [joint_mode](#class_Line2D_property_joint_mode) is set to [LINE_JOINT_SHARP](#class_Line2D_constant_LINE_JOINT_SHARP), sharp angles fall back to using the logic of [LINE_JOINT_BEVEL](#class_Line2D_constant_LINE_JOINT_BEVEL) joints to prevent very long miters. Higher values of this property mean that the fallback to a bevel joint will happen at sharper angles.

------------------------------------------------------------------------

::: {#class_Line2D_property_texture}
:::

[Texture2D](#class_Texture2D) **texture** [🔗](#class_Line2D_property_texture)

- void (No return value.) **set_texture**(value: [Texture2D](#class_Texture2D))
- [Texture2D](#class_Texture2D) **get_texture**()

The texture used for the polyline. Uses [texture_mode](#class_Line2D_property_texture_mode) for drawing style.

------------------------------------------------------------------------

::: {#class_Line2D_property_texture_mode}
:::

[LineTextureMode](#enum_Line2D_LineTextureMode) **texture_mode** = `0` [🔗](#class_Line2D_property_texture_mode)

- void (No return value.) **set_texture_mode**(value: [LineTextureMode](#enum_Line2D_LineTextureMode))
- [LineTextureMode](#enum_Line2D_LineTextureMode) **get_texture_mode**()

The style to render the [texture](#class_Line2D_property_texture) of the polyline.

------------------------------------------------------------------------

::: {#class_Line2D_property_width}
:::

[float](#class_float) **width** = `10.0` [🔗](#class_Line2D_property_width)

- void (No return value.) **set_width**(value: [float](#class_float))
- [float](#class_float) **get_width**()

The polyline\'s width.

------------------------------------------------------------------------

::: {#class_Line2D_property_width_curve}
:::

[Curve](#class_Curve) **width_curve** [🔗](#class_Line2D_property_width_curve)

- void (No return value.) **set_curve**(value: [Curve](#class_Curve))
- [Curve](#class_Curve) **get_curve**()

The polyline\'s width curve. The width of the polyline over its length will be equivalent to the value of the width curve over its domain. The width curve should be a unit [Curve](#class_Curve).

------------------------------------------------------------------------

## Method Descriptions

::: {#class_Line2D_method_add_point}
:::

void (No return value.) **add_point**(position: [Vector2](#class_Vector2), index: [int](#class_int) = -1) [🔗](#class_Line2D_method_add_point)

Adds a point with the specified `position` relative to the polyline\'s own position. If no `index` is provided, the new point will be added to the end of the points array.

If `index` is given, the new point is inserted before the existing point identified by index `index`. The indices of the points after the new point get increased by 1. The provided `index` must not exceed the number of existing points in the polyline. See [get_point_count()](#class_Line2D_method_get_point_count).

------------------------------------------------------------------------

::: {#class_Line2D_method_clear_points}
:::

void (No return value.) **clear_points**() [🔗](#class_Line2D_method_clear_points)

Removes all points from the polyline, making it empty.

------------------------------------------------------------------------

::: {#class_Line2D_method_get_point_count}
:::

[int](#class_int) **get_point_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Line2D_method_get_point_count)

Returns the number of points in the polyline.

------------------------------------------------------------------------

::: {#class_Line2D_method_get_point_position}
:::

[Vector2](#class_Vector2) **get_point_position**(index: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Line2D_method_get_point_position)

Returns the position of the point at index `index`.

------------------------------------------------------------------------

::: {#class_Line2D_method_remove_point}
:::

void (No return value.) **remove_point**(index: [int](#class_int)) [🔗](#class_Line2D_method_remove_point)

Removes the point at index `index` from the polyline.

------------------------------------------------------------------------

::: {#class_Line2D_method_set_point_position}
:::

void (No return value.) **set_point_position**(index: [int](#class_int), position: [Vector2](#class_Vector2)) [🔗](#class_Line2D_method_set_point_position)

Overwrites the position of the point at the given `index` with the supplied `position`.
