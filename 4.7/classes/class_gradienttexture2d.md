github_url
:   hide

# GradientTexture2D {#class_GradientTexture2D}

**Inherits:** [Texture2D](#class_Texture2D) **\<** [Texture](#class_Texture) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A 2D texture that creates a pattern with colors obtained from a [Gradient](#class_Gradient).

## Description

A 2D texture that obtains colors from a [Gradient](#class_Gradient) to fill the texture data. This texture is able to transform a color transition into different patterns such as a linear or a radial gradient. The texture is filled by interpolating colors starting from [fill_from](#class_GradientTexture2D_property_fill_from) to [fill_to](#class_GradientTexture2D_property_fill_to) offsets by default, but the gradient fill can be repeated to cover the entire texture.

The gradient is sampled individually for each pixel so it does not necessarily represent an exact copy of the gradient (see [width](#class_GradientTexture2D_property_width) and [height](#class_GradientTexture2D_property_height)). See also [GradientTexture1D](#class_GradientTexture1D), [CurveTexture](#class_CurveTexture) and [CurveXYZTexture](#class_CurveXYZTexture).

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_GradientTexture2D_Fill}
:::

enum **Fill**: [🔗](#enum_GradientTexture2D_Fill)

::: {#class_GradientTexture2D_constant_FILL_LINEAR}
:::

[Fill](#enum_GradientTexture2D_Fill) **FILL_LINEAR** = `0`

The colors are linearly interpolated in a straight line.

::: {#class_GradientTexture2D_constant_FILL_RADIAL}
:::

[Fill](#enum_GradientTexture2D_Fill) **FILL_RADIAL** = `1`

The colors are linearly interpolated in a circular pattern.

::: {#class_GradientTexture2D_constant_FILL_SQUARE}
:::

[Fill](#enum_GradientTexture2D_Fill) **FILL_SQUARE** = `2`

The colors are linearly interpolated in a square pattern.

::: {#class_GradientTexture2D_constant_FILL_CONIC}
:::

[Fill](#enum_GradientTexture2D_Fill) **FILL_CONIC** = `3`

The colors are linearly interpolated in a cone pattern.

------------------------------------------------------------------------

::: {#enum_GradientTexture2D_Repeat}
:::

enum **Repeat**: [🔗](#enum_GradientTexture2D_Repeat)

::: {#class_GradientTexture2D_constant_REPEAT_NONE}
:::

[Repeat](#enum_GradientTexture2D_Repeat) **REPEAT_NONE** = `0`

The gradient fill is restricted to the range defined by [fill_from](#class_GradientTexture2D_property_fill_from) to [fill_to](#class_GradientTexture2D_property_fill_to) offsets.

::: {#class_GradientTexture2D_constant_REPEAT}
:::

[Repeat](#enum_GradientTexture2D_Repeat) **REPEAT** = `1`

The texture is filled starting from [fill_from](#class_GradientTexture2D_property_fill_from) to [fill_to](#class_GradientTexture2D_property_fill_to) offsets, repeating the same pattern in both directions.

::: {#class_GradientTexture2D_constant_REPEAT_MIRROR}
:::

[Repeat](#enum_GradientTexture2D_Repeat) **REPEAT_MIRROR** = `2`

The texture is filled starting from [fill_from](#class_GradientTexture2D_property_fill_from) to [fill_to](#class_GradientTexture2D_property_fill_to) offsets, mirroring the pattern in both directions.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_GradientTexture2D_property_fill}
:::

[Fill](#enum_GradientTexture2D_Fill) **fill** = `0` [🔗](#class_GradientTexture2D_property_fill)

- void (No return value.) **set_fill**(value: [Fill](#enum_GradientTexture2D_Fill))
- [Fill](#enum_GradientTexture2D_Fill) **get_fill**()

The gradient\'s fill type.

------------------------------------------------------------------------

::: {#class_GradientTexture2D_property_fill_from}
:::

[Vector2](#class_Vector2) **fill_from** = `Vector2(0, 0)` [🔗](#class_GradientTexture2D_property_fill_from)

- void (No return value.) **set_fill_from**(value: [Vector2](#class_Vector2))
- [Vector2](#class_Vector2) **get_fill_from**()

The initial offset used to fill the texture specified in UV coordinates.

------------------------------------------------------------------------

::: {#class_GradientTexture2D_property_fill_to}
:::

[Vector2](#class_Vector2) **fill_to** = `Vector2(1, 0)` [🔗](#class_GradientTexture2D_property_fill_to)

- void (No return value.) **set_fill_to**(value: [Vector2](#class_Vector2))
- [Vector2](#class_Vector2) **get_fill_to**()

The final offset used to fill the texture specified in UV coordinates.

------------------------------------------------------------------------

::: {#class_GradientTexture2D_property_gradient}
:::

[Gradient](#class_Gradient) **gradient** [🔗](#class_GradientTexture2D_property_gradient)

- void (No return value.) **set_gradient**(value: [Gradient](#class_Gradient))
- [Gradient](#class_Gradient) **get_gradient**()

The [Gradient](#class_Gradient) used to fill the texture.

------------------------------------------------------------------------

::: {#class_GradientTexture2D_property_height}
:::

[int](#class_int) **height** = `64` [🔗](#class_GradientTexture2D_property_height)

- void (No return value.) **set_height**(value: [int](#class_int))
- [int](#class_int) **get_height**()

The number of vertical color samples that will be obtained from the [Gradient](#class_Gradient), which also represents the texture\'s height.

------------------------------------------------------------------------

::: {#class_GradientTexture2D_property_repeat}
:::

[Repeat](#enum_GradientTexture2D_Repeat) **repeat** = `0` [🔗](#class_GradientTexture2D_property_repeat)

- void (No return value.) **set_repeat**(value: [Repeat](#enum_GradientTexture2D_Repeat))
- [Repeat](#enum_GradientTexture2D_Repeat) **get_repeat**()

The gradient\'s repeat type.

------------------------------------------------------------------------

::: {#class_GradientTexture2D_property_use_hdr}
:::

[bool](#class_bool) **use_hdr** = `false` [🔗](#class_GradientTexture2D_property_use_hdr)

- void (No return value.) **set_use_hdr**(value: [bool](#class_bool))
- [bool](#class_bool) **is_using_hdr**()

If `true`, the generated texture will support high dynamic range ([Image.FORMAT_RGBAF](#class_Image_constant_FORMAT_RGBAF) format). This allows for glow effects to work if [Environment.glow_enabled](#class_Environment_property_glow_enabled) is `true`. If `false`, the generated texture will use low dynamic range; overbright colors will be clamped ([Image.FORMAT_RGBA8](#class_Image_constant_FORMAT_RGBA8) format).

------------------------------------------------------------------------

::: {#class_GradientTexture2D_property_width}
:::

[int](#class_int) **width** = `64` [🔗](#class_GradientTexture2D_property_width)

- void (No return value.) **set_width**(value: [int](#class_int))
- [int](#class_int) **get_width**()

The number of horizontal color samples that will be obtained from the [Gradient](#class_Gradient), which also represents the texture\'s width.
