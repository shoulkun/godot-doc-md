::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#gradienttexture1d .section}
[]{#class-gradienttexture1d}

# GradientTexture1D

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 1D texture that uses colors obtained from a
:ref:\`Gradient\<class_Gradient\>\`.

::: {#description .classref-introduction-group .section}
## Description

A 1D texture that obtains colors from a
:ref:\`Gradient\<class_Gradient\>\` to fill the texture data. The
texture is filled by sampling the gradient for each pixel. Therefore,
the texture does not necessarily represent an exact copy of the
gradient, as it may miss some colors if there are not enough pixels. See
also :ref:\`GradientTexture2D\<class_GradientTexture2D\>\`,
:ref:\`CurveTexture\<class_CurveTexture\>\` and
:ref:\`CurveXYZTexture\<class_CurveXYZTexture\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ---------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
  :ref:\`Gradient\<class_Gradient\>\`   :ref:\`gradient\<class_GradientTexture1D_property_gradient\>\`    
  :ref:\`bool\<class_bool\>\`           resource_local_to_scene                                          `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`bool\<class_bool\>\`           :ref:\`use_hdr\<class_GradientTexture1D_property_use_hdr\>\`     `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`width\<class_GradientTexture1D_property_width\>\`         `256`{.docutils .literal}
  ------------------------------------- ---------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Gradient\<class_Gradient\>\` **gradient**
:ref:\`🔗\<class_GradientTexture1D_property_gradient\>\`

- \|void\| **set_gradient**(value: :ref:\`Gradient\<class_Gradient\>\`)
- :ref:\`Gradient\<class_Gradient\>\` **get_gradient**()

The :ref:\`Gradient\<class_Gradient\>\` used to fill the texture.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_hdr** = `false`{.docutils .literal}
:ref:\`🔗\<class_GradientTexture1D_property_use_hdr\>\`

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

:ref:\`int\<class_int\>\` **width** = `256`{.docutils .literal}
:ref:\`🔗\<class_GradientTexture1D_property_width\>\`

- \|void\| **set_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_width**()

The number of color samples that will be obtained from the
:ref:\`Gradient\<class_Gradient\>\`.
:::
::::::
:::::::
