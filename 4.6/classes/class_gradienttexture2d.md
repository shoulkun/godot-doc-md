:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#gradienttexture2d .section}
[]{#class-gradienttexture2d}

# GradientTexture2D

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 2D texture that creates a pattern with colors obtained from a
:ref:\`Gradient\<class_Gradient\>\`.

::: {#description .classref-introduction-group .section}
## Description

A 2D texture that obtains colors from a
:ref:\`Gradient\<class_Gradient\>\` to fill the texture data. This
texture is able to transform a color transition into different patterns
such as a linear or a radial gradient. The texture is filled by
interpolating colors starting from
:ref:\`fill_from\<class_GradientTexture2D_property_fill_from\>\` to
:ref:\`fill_to\<class_GradientTexture2D_property_fill_to\>\` offsets by
default, but the gradient fill can be repeated to cover the entire
texture.

The gradient is sampled individually for each pixel so it does not
necessarily represent an exact copy of the gradient (see
:ref:\`width\<class_GradientTexture2D_property_width\>\` and
:ref:\`height\<class_GradientTexture2D_property_height\>\`). See also
:ref:\`GradientTexture1D\<class_GradientTexture1D\>\`,
:ref:\`CurveTexture\<class_CurveTexture\>\` and
:ref:\`CurveXYZTexture\<class_CurveXYZTexture\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------- ------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
  :ref:\`Fill\<enum_GradientTexture2D_Fill\>\`       :ref:\`fill\<class_GradientTexture2D_property_fill\>\`             `0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                  :ref:\`fill_from\<class_GradientTexture2D_property_fill_from\>\`   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                  :ref:\`fill_to\<class_GradientTexture2D_property_fill_to\>\`       `Vector2(1, 0)`{.docutils .literal}
  :ref:\`Gradient\<class_Gradient\>\`                :ref:\`gradient\<class_GradientTexture2D_property_gradient\>\`      
  :ref:\`int\<class_int\>\`                          :ref:\`height\<class_GradientTexture2D_property_height\>\`         `64`{.docutils .literal}
  :ref:\`Repeat\<enum_GradientTexture2D_Repeat\>\`   :ref:\`repeat\<class_GradientTexture2D_property_repeat\>\`         `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                        resource_local_to_scene                                            `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`bool\<class_bool\>\`                        :ref:\`use_hdr\<class_GradientTexture2D_property_use_hdr\>\`       `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                          :ref:\`width\<class_GradientTexture2D_property_width\>\`           `64`{.docutils .literal}
  -------------------------------------------------- ------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Fill**: :ref:\`🔗\<enum_GradientTexture2D_Fill\>\`

:ref:\`Fill\<enum_GradientTexture2D_Fill\>\` **FILL_LINEAR** =
`0`{.docutils .literal}

The colors are linearly interpolated in a straight line.

:ref:\`Fill\<enum_GradientTexture2D_Fill\>\` **FILL_RADIAL** =
`1`{.docutils .literal}

The colors are linearly interpolated in a circular pattern.

:ref:\`Fill\<enum_GradientTexture2D_Fill\>\` **FILL_SQUARE** =
`2`{.docutils .literal}

The colors are linearly interpolated in a square pattern.

------------------------------------------------------------------------

enum **Repeat**: :ref:\`🔗\<enum_GradientTexture2D_Repeat\>\`

:ref:\`Repeat\<enum_GradientTexture2D_Repeat\>\` **REPEAT_NONE** =
`0`{.docutils .literal}

The gradient fill is restricted to the range defined by
:ref:\`fill_from\<class_GradientTexture2D_property_fill_from\>\` to
:ref:\`fill_to\<class_GradientTexture2D_property_fill_to\>\` offsets.

:ref:\`Repeat\<enum_GradientTexture2D_Repeat\>\` **REPEAT** =
`1`{.docutils .literal}

The texture is filled starting from
:ref:\`fill_from\<class_GradientTexture2D_property_fill_from\>\` to
:ref:\`fill_to\<class_GradientTexture2D_property_fill_to\>\` offsets,
repeating the same pattern in both directions.

:ref:\`Repeat\<enum_GradientTexture2D_Repeat\>\` **REPEAT_MIRROR** =
`2`{.docutils .literal}

The texture is filled starting from
:ref:\`fill_from\<class_GradientTexture2D_property_fill_from\>\` to
:ref:\`fill_to\<class_GradientTexture2D_property_fill_to\>\` offsets,
mirroring the pattern in both directions.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Fill\<enum_GradientTexture2D_Fill\>\` **fill** = `0`{.docutils
.literal} :ref:\`🔗\<class_GradientTexture2D_property_fill\>\`

- \|void\| **set_fill**(value:
  :ref:\`Fill\<enum_GradientTexture2D_Fill\>\`)
- :ref:\`Fill\<enum_GradientTexture2D_Fill\>\` **get_fill**()

The gradient\'s fill type.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **fill_from** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_GradientTexture2D_property_fill_from\>\`

- \|void\| **set_fill_from**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_fill_from**()

The initial offset used to fill the texture specified in UV coordinates.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **fill_to** =
`Vector2(1, 0)`{.docutils .literal}
:ref:\`🔗\<class_GradientTexture2D_property_fill_to\>\`

- \|void\| **set_fill_to**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_fill_to**()

The final offset used to fill the texture specified in UV coordinates.

------------------------------------------------------------------------

:ref:\`Gradient\<class_Gradient\>\` **gradient**
:ref:\`🔗\<class_GradientTexture2D_property_gradient\>\`

- \|void\| **set_gradient**(value: :ref:\`Gradient\<class_Gradient\>\`)
- :ref:\`Gradient\<class_Gradient\>\` **get_gradient**()

The :ref:\`Gradient\<class_Gradient\>\` used to fill the texture.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **height** = `64`{.docutils .literal}
:ref:\`🔗\<class_GradientTexture2D_property_height\>\`

- \|void\| **set_height**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_height**()

The number of vertical color samples that will be obtained from the
:ref:\`Gradient\<class_Gradient\>\`, which also represents the
texture\'s height.

------------------------------------------------------------------------

:ref:\`Repeat\<enum_GradientTexture2D_Repeat\>\` **repeat** =
`0`{.docutils .literal}
:ref:\`🔗\<class_GradientTexture2D_property_repeat\>\`

- \|void\| **set_repeat**(value:
  :ref:\`Repeat\<enum_GradientTexture2D_Repeat\>\`)
- :ref:\`Repeat\<enum_GradientTexture2D_Repeat\>\` **get_repeat**()

The gradient\'s repeat type.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_hdr** = `false`{.docutils .literal}
:ref:\`🔗\<class_GradientTexture2D_property_use_hdr\>\`

- \|void\| **set_use_hdr**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_hdr**()

If `true`{.docutils .literal}, the generated texture will support high
dynamic range
(:ref:\`Image.FORMAT_RGBAF\<class_Image_constant_FORMAT_RGBAF\>\`
format). This allows for glow effects to work if
:ref:\`Environment.glow_enabled\<class_Environment_property_glow_enabled\>\`
is `true`{.docutils .literal}. If `false`{.docutils .literal}, the
generated texture will use low dynamic range; overbright colors will be
clamped
(:ref:\`Image.FORMAT_RGBA8\<class_Image_constant_FORMAT_RGBA8\>\`
format).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **width** = `64`{.docutils .literal}
:ref:\`🔗\<class_GradientTexture2D_property_width\>\`

- \|void\| **set_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_width**()

The number of horizontal color samples that will be obtained from the
:ref:\`Gradient\<class_Gradient\>\`, which also represents the
texture\'s width.
:::
:::::::
::::::::
