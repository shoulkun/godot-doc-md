github_url
:   hide

# AspectRatioContainer {#class_AspectRatioContainer}

**Inherits:** [Container](#class_Container) **\<** [Control](#class_Control) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

A container that preserves the proportions of its child controls.

## Description

A container type that arranges its child controls in a way that preserves their proportions automatically when the container is resized. Useful when a container has a dynamic size and the child nodes must adjust their sizes accordingly without losing their aspect ratios.

## Tutorials

- [Using Containers](tutorials/ui/gui_containers.md)

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_AspectRatioContainer_StretchMode}
:::

enum **StretchMode**: [🔗](#enum_AspectRatioContainer_StretchMode)

::: {#class_AspectRatioContainer_constant_STRETCH_WIDTH_CONTROLS_HEIGHT}
:::

[StretchMode](#enum_AspectRatioContainer_StretchMode) **STRETCH_WIDTH_CONTROLS_HEIGHT** = `0`

The height of child controls is automatically adjusted based on the width of the container.

::: {#class_AspectRatioContainer_constant_STRETCH_HEIGHT_CONTROLS_WIDTH}
:::

[StretchMode](#enum_AspectRatioContainer_StretchMode) **STRETCH_HEIGHT_CONTROLS_WIDTH** = `1`

The width of child controls is automatically adjusted based on the height of the container.

::: {#class_AspectRatioContainer_constant_STRETCH_FIT}
:::

[StretchMode](#enum_AspectRatioContainer_StretchMode) **STRETCH_FIT** = `2`

The bounding rectangle of child controls is automatically adjusted to fit inside the container while keeping the aspect ratio.

::: {#class_AspectRatioContainer_constant_STRETCH_COVER}
:::

[StretchMode](#enum_AspectRatioContainer_StretchMode) **STRETCH_COVER** = `3`

The width and height of child controls is automatically adjusted to make their bounding rectangle cover the entire area of the container while keeping the aspect ratio.

When the bounding rectangle of child controls exceed the container\'s size and [Control.clip_contents](#class_Control_property_clip_contents) is enabled, this allows to show only the container\'s area restricted by its own bounding rectangle.

------------------------------------------------------------------------

::: {#enum_AspectRatioContainer_AlignmentMode}
:::

enum **AlignmentMode**: [🔗](#enum_AspectRatioContainer_AlignmentMode)

::: {#class_AspectRatioContainer_constant_ALIGNMENT_BEGIN}
:::

[AlignmentMode](#enum_AspectRatioContainer_AlignmentMode) **ALIGNMENT_BEGIN** = `0`

Aligns child controls with the beginning (left or top) of the container.

::: {#class_AspectRatioContainer_constant_ALIGNMENT_CENTER}
:::

[AlignmentMode](#enum_AspectRatioContainer_AlignmentMode) **ALIGNMENT_CENTER** = `1`

Aligns child controls with the center of the container.

::: {#class_AspectRatioContainer_constant_ALIGNMENT_END}
:::

[AlignmentMode](#enum_AspectRatioContainer_AlignmentMode) **ALIGNMENT_END** = `2`

Aligns child controls with the end (right or bottom) of the container.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_AspectRatioContainer_property_alignment_horizontal}
:::

[AlignmentMode](#enum_AspectRatioContainer_AlignmentMode) **alignment_horizontal** = `1` [🔗](#class_AspectRatioContainer_property_alignment_horizontal)

- void (No return value.) **set_alignment_horizontal**(value: [AlignmentMode](#enum_AspectRatioContainer_AlignmentMode))
- [AlignmentMode](#enum_AspectRatioContainer_AlignmentMode) **get_alignment_horizontal**()

Specifies the horizontal relative position of child controls.

------------------------------------------------------------------------

::: {#class_AspectRatioContainer_property_alignment_vertical}
:::

[AlignmentMode](#enum_AspectRatioContainer_AlignmentMode) **alignment_vertical** = `1` [🔗](#class_AspectRatioContainer_property_alignment_vertical)

- void (No return value.) **set_alignment_vertical**(value: [AlignmentMode](#enum_AspectRatioContainer_AlignmentMode))
- [AlignmentMode](#enum_AspectRatioContainer_AlignmentMode) **get_alignment_vertical**()

Specifies the vertical relative position of child controls.

------------------------------------------------------------------------

::: {#class_AspectRatioContainer_property_ratio}
:::

[float](#class_float) **ratio** = `1.0` [🔗](#class_AspectRatioContainer_property_ratio)

- void (No return value.) **set_ratio**(value: [float](#class_float))
- [float](#class_float) **get_ratio**()

The aspect ratio to enforce on child controls. This is the width divided by the height. The ratio depends on the [stretch_mode](#class_AspectRatioContainer_property_stretch_mode).

------------------------------------------------------------------------

::: {#class_AspectRatioContainer_property_stretch_mode}
:::

[StretchMode](#enum_AspectRatioContainer_StretchMode) **stretch_mode** = `2` [🔗](#class_AspectRatioContainer_property_stretch_mode)

- void (No return value.) **set_stretch_mode**(value: [StretchMode](#enum_AspectRatioContainer_StretchMode))
- [StretchMode](#enum_AspectRatioContainer_StretchMode) **get_stretch_mode**()

The stretch mode used to align child controls.
