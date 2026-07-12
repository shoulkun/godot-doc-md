:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#curvetexture .section}
[]{#class-curvetexture}

# CurveTexture

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 1D texture where pixel brightness corresponds to points on a curve.

::: {#description .classref-introduction-group .section}
## Description

A 1D texture where pixel brightness corresponds to points on a unit
:ref:\`Curve\<class_Curve\>\` resource, either in grayscale or in red.
This visual representation simplifies the task of saving curves as image
files.

If you need to store up to 3 curves within a single texture, use
:ref:\`CurveXYZTexture\<class_CurveXYZTexture\>\` instead. See also
:ref:\`GradientTexture1D\<class_GradientTexture1D\>\` and
:ref:\`GradientTexture2D\<class_GradientTexture2D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
  :ref:\`Curve\<class_Curve\>\`                           :ref:\`curve\<class_CurveTexture_property_curve\>\`                  
  :ref:\`bool\<class_bool\>\`                             resource_local_to_scene                                             `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`TextureMode\<enum_CurveTexture_TextureMode\>\`   :ref:\`texture_mode\<class_CurveTexture_property_texture_mode\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`width\<class_CurveTexture_property_width\>\`                 `256`{.docutils .literal}
  ------------------------------------------------------- ------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TextureMode**: :ref:\`🔗\<enum_CurveTexture_TextureMode\>\`

:ref:\`TextureMode\<enum_CurveTexture_TextureMode\>\`
**TEXTURE_MODE_RGB** = `0`{.docutils .literal}

Store the curve equally across the red, green and blue channels. This
uses more video memory, but is more compatible with shaders that only
read the green and blue values.

:ref:\`TextureMode\<enum_CurveTexture_TextureMode\>\`
**TEXTURE_MODE_RED** = `1`{.docutils .literal}

Store the curve only in the red channel. This saves video memory, but
some custom shaders may not be able to work with this.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Curve\<class_Curve\>\` **curve**
:ref:\`🔗\<class_CurveTexture_property_curve\>\`

- \|void\| **set_curve**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_curve**()

The :ref:\`Curve\<class_Curve\>\` that is rendered onto the texture.
Should be a unit :ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`TextureMode\<enum_CurveTexture_TextureMode\>\` **texture_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_CurveTexture_property_texture_mode\>\`

- \|void\| **set_texture_mode**(value:
  :ref:\`TextureMode\<enum_CurveTexture_TextureMode\>\`)
- :ref:\`TextureMode\<enum_CurveTexture_TextureMode\>\`
  **get_texture_mode**()

The format the texture should be generated with. When passing a
CurveTexture as an input to a :ref:\`Shader\<class_Shader\>\`, this may
need to be adjusted.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **width** = `256`{.docutils .literal}
:ref:\`🔗\<class_CurveTexture_property_width\>\`

- \|void\| **set_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_width**()

The width of the texture (in pixels). Higher values make it possible to
represent high-frequency data better (such as sudden direction changes),
at the cost of increased generation time and memory usage.
:::
:::::::
::::::::
