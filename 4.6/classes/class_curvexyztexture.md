::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#curvexyztexture .section}
[]{#class-curvexyztexture}

# CurveXYZTexture

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 1D texture where the red, green, and blue color channels correspond to
points on 3 curves.

::: {#description .classref-introduction-group .section}
## Description

A 1D texture where the red, green, and blue color channels correspond to
points on 3 unit :ref:\`Curve\<class_Curve\>\` resources. Compared to
using separate :ref:\`CurveTexture\<class_CurveTexture\>\`s, this
further simplifies the task of saving curves as image files.

If you only need to store one curve within a single texture, use
:ref:\`CurveTexture\<class_CurveTexture\>\` instead. See also
:ref:\`GradientTexture1D\<class_GradientTexture1D\>\` and
:ref:\`GradientTexture2D\<class_GradientTexture2D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
  :ref:\`Curve\<class_Curve\>\`   :ref:\`curve_x\<class_CurveXYZTexture_property_curve_x\>\`    
  :ref:\`Curve\<class_Curve\>\`   :ref:\`curve_y\<class_CurveXYZTexture_property_curve_y\>\`    
  :ref:\`Curve\<class_Curve\>\`   :ref:\`curve_z\<class_CurveXYZTexture_property_curve_z\>\`    
  :ref:\`bool\<class_bool\>\`     resource_local_to_scene                                      `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`int\<class_int\>\`       :ref:\`width\<class_CurveXYZTexture_property_width\>\`       `256`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Curve\<class_Curve\>\` **curve_x**
:ref:\`🔗\<class_CurveXYZTexture_property_curve_x\>\`

- \|void\| **set_curve_x**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_curve_x**()

The :ref:\`Curve\<class_Curve\>\` that is rendered onto the texture\'s
red channel. Should be a unit :ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **curve_y**
:ref:\`🔗\<class_CurveXYZTexture_property_curve_y\>\`

- \|void\| **set_curve_y**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_curve_y**()

The :ref:\`Curve\<class_Curve\>\` that is rendered onto the texture\'s
green channel. Should be a unit :ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **curve_z**
:ref:\`🔗\<class_CurveXYZTexture_property_curve_z\>\`

- \|void\| **set_curve_z**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_curve_z**()

The :ref:\`Curve\<class_Curve\>\` that is rendered onto the texture\'s
blue channel. Should be a unit :ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **width** = `256`{.docutils .literal}
:ref:\`🔗\<class_CurveXYZTexture_property_width\>\`

- \|void\| **set_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_width**()

The width of the texture (in pixels). Higher values make it possible to
represent high-frequency data better (such as sudden direction changes),
at the cost of increased generation time and memory usage.
:::
::::::
:::::::
