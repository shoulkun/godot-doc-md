:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#gradient .section}
[]{#class-gradient}

# Gradient

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A color transition.

::: {#description .classref-introduction-group .section}
## Description

This resource describes a color transition by defining a set of colored
points and how to interpolate between them.

See also :ref:\`Curve\<class_Curve\>\` which supports more complex
easing methods, but does not support colors.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------- ----------------------------------------------------------------------------------------- ----------------------------------------------------------------
  :ref:\`PackedColorArray\<class_PackedColorArray\>\`             :ref:\`colors\<class_Gradient_property_colors\>\`                                         `PackedColorArray(0, 0, 0, 1, 1, 1, 1, 1)`{.docutils .literal}
  :ref:\`ColorSpace\<enum_Gradient_ColorSpace\>\`                 :ref:\`interpolation_color_space\<class_Gradient_property_interpolation_color_space\>\`   `0`{.docutils .literal}
  :ref:\`InterpolationMode\<enum_Gradient_InterpolationMode\>\`   :ref:\`interpolation_mode\<class_Gradient_property_interpolation_mode\>\`                 `0`{.docutils .literal}
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`         :ref:\`offsets\<class_Gradient_property_offsets\>\`                                       `PackedFloat32Array(0, 1)`{.docutils .literal}
  --------------------------------------------------------------- ----------------------------------------------------------------------------------------- ----------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                        :ref:\`add_point\<class_Gradient_method_add_point\>\`(offset: :ref:\`float\<class_float\>\`, color: :ref:\`Color\<class_Color\>\`)
  :ref:\`Color\<class_Color\>\`   :ref:\`get_color\<class_Gradient_method_get_color\>\`(point: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`   :ref:\`get_offset\<class_Gradient_method_get_offset\>\`(point: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`       :ref:\`get_point_count\<class_Gradient_method_get_point_count\>\`() \|const\|
  \|void\|                        :ref:\`remove_point\<class_Gradient_method_remove_point\>\`(point: :ref:\`int\<class_int\>\`)
  \|void\|                        :ref:\`reverse\<class_Gradient_method_reverse\>\`()
  :ref:\`Color\<class_Color\>\`   :ref:\`sample\<class_Gradient_method_sample\>\`(offset: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_color\<class_Gradient_method_set_color\>\`(point: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                        :ref:\`set_offset\<class_Gradient_method_set_offset\>\`(point: :ref:\`int\<class_int\>\`, offset: :ref:\`float\<class_float\>\`)
  ------------------------------- ------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **InterpolationMode**:
:ref:\`🔗\<enum_Gradient_InterpolationMode\>\`

:ref:\`InterpolationMode\<enum_Gradient_InterpolationMode\>\`
**GRADIENT_INTERPOLATE_LINEAR** = `0`{.docutils .literal}

Linear interpolation.

:ref:\`InterpolationMode\<enum_Gradient_InterpolationMode\>\`
**GRADIENT_INTERPOLATE_CONSTANT** = `1`{.docutils .literal}

Constant interpolation, color changes abruptly at each point and stays
uniform between. This might cause visible aliasing when used for a
gradient texture in some cases.

:ref:\`InterpolationMode\<enum_Gradient_InterpolationMode\>\`
**GRADIENT_INTERPOLATE_CUBIC** = `2`{.docutils .literal}

Cubic interpolation.

------------------------------------------------------------------------

enum **ColorSpace**: :ref:\`🔗\<enum_Gradient_ColorSpace\>\`

:ref:\`ColorSpace\<enum_Gradient_ColorSpace\>\`
**GRADIENT_COLOR_SPACE_SRGB** = `0`{.docutils .literal}

sRGB color space.

:ref:\`ColorSpace\<enum_Gradient_ColorSpace\>\`
**GRADIENT_COLOR_SPACE_LINEAR_SRGB** = `1`{.docutils .literal}

Linear sRGB color space.

:ref:\`ColorSpace\<enum_Gradient_ColorSpace\>\`
**GRADIENT_COLOR_SPACE_OKLAB** = `2`{.docutils .literal}

[Oklab](https://bottosson.github.io/posts/oklab/){.reference .external}
color space. This color space provides a smooth and uniform-looking
transition between colors.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedColorArray\<class_PackedColorArray\>\` **colors** =
`PackedColorArray(0, 0, 0, 1, 1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Gradient_property_colors\>\`

- \|void\| **set_colors**(value:
  :ref:\`PackedColorArray\<class_PackedColorArray\>\`)
- :ref:\`PackedColorArray\<class_PackedColorArray\>\` **get_colors**()

Gradient\'s colors as a
:ref:\`PackedColorArray\<class_PackedColorArray\>\`.

**Note:** Setting this property updates all colors at once. To update
any color individually use
:ref:\`set_color()\<class_Gradient_method_set_color\>\`.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedColorArray\<class_PackedColorArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`ColorSpace\<enum_Gradient_ColorSpace\>\`
**interpolation_color_space** = `0`{.docutils .literal}
:ref:\`🔗\<class_Gradient_property_interpolation_color_space\>\`

- \|void\| **set_interpolation_color_space**(value:
  :ref:\`ColorSpace\<enum_Gradient_ColorSpace\>\`)
- :ref:\`ColorSpace\<enum_Gradient_ColorSpace\>\`
  **get_interpolation_color_space**()

The color space used to interpolate between points of the gradient. It
does not affect the returned colors, which will always use nonlinear
sRGB encoding.

**Note:** This setting has no effect when
:ref:\`interpolation_mode\<class_Gradient_property_interpolation_mode\>\`
is set to
:ref:\`GRADIENT_INTERPOLATE_CONSTANT\<class_Gradient_constant_GRADIENT_INTERPOLATE_CONSTANT\>\`.

------------------------------------------------------------------------

:ref:\`InterpolationMode\<enum_Gradient_InterpolationMode\>\`
**interpolation_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_Gradient_property_interpolation_mode\>\`

- \|void\| **set_interpolation_mode**(value:
  :ref:\`InterpolationMode\<enum_Gradient_InterpolationMode\>\`)
- :ref:\`InterpolationMode\<enum_Gradient_InterpolationMode\>\`
  **get_interpolation_mode**()

The algorithm used to interpolate between points of the gradient.

------------------------------------------------------------------------

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` **offsets** =
`PackedFloat32Array(0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Gradient_property_offsets\>\`

- \|void\| **set_offsets**(value:
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
- :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`
  **get_offsets**()

Gradient\'s offsets as a
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`.

**Note:** Setting this property updates all offsets at once. To update
any offset individually use
:ref:\`set_offset()\<class_Gradient_method_set_offset\>\`.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` for more
details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_point**(offset: :ref:\`float\<class_float\>\`, color:
:ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_Gradient_method_add_point\>\`

Adds the specified color to the gradient, with the specified offset.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_color**(point:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Gradient_method_get_color\>\`

Returns the color of the gradient color at index `point`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_offset**(point:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Gradient_method_get_offset\>\`

Returns the offset of the gradient color at index `point`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_point_count**() \|const\|
:ref:\`🔗\<class_Gradient_method_get_point_count\>\`

Returns the number of colors in the gradient.

------------------------------------------------------------------------

\|void\| **remove_point**(point: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Gradient_method_remove_point\>\`

Removes the color at index `point`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **reverse**() :ref:\`🔗\<class_Gradient_method_reverse\>\`

Reverses/mirrors the gradient.

**Note:** This method mirrors all points around the middle of the
gradient, which may produce unexpected results when
:ref:\`interpolation_mode\<class_Gradient_property_interpolation_mode\>\`
is set to
:ref:\`GRADIENT_INTERPOLATE_CONSTANT\<class_Gradient_constant_GRADIENT_INTERPOLATE_CONSTANT\>\`.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **sample**(offset:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Gradient_method_sample\>\`

Returns the interpolated color specified by `offset`{.docutils
.literal}. `offset`{.docutils .literal} should be between
`0.0`{.docutils .literal} and `1.0`{.docutils .literal} (inclusive).
Using a value lower than `0.0`{.docutils .literal} will return the same
color as `0.0`{.docutils .literal}, and using a value higher than
`1.0`{.docutils .literal} will return the same color as `1.0`{.docutils
.literal}. If your input value is not within this range, consider using
:ref:\`@GlobalScope.remap()\<class_@GlobalScope_method_remap\>\` on the
input value with output values set to `0.0`{.docutils .literal} and
`1.0`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_color**(point: :ref:\`int\<class_int\>\`, color:
:ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_Gradient_method_set_color\>\`

Sets the color of the gradient color at index `point`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_offset**(point: :ref:\`int\<class_int\>\`, offset:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Gradient_method_set_offset\>\`

Sets the offset for the gradient color at index `point`{.docutils
.literal}.
:::
:::::::::
::::::::::
