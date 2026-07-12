:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#pointlight2d .section}
[]{#class-pointlight2d}

# PointLight2D

**Inherits:** :ref:\`Light2D\<class_Light2D\>\` **\<**
:ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Positional 2D light source.

::: {#description .classref-introduction-group .section}
## Description

Casts light in a 2D environment. This light\'s shape is defined by a
(usually grayscale) texture.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`2D lights and shadows
  \<../tutorials/2d/2d_lights_and_shadows\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- --------------------------------------------------------------------- -------------------------------------
  :ref:\`float\<class_float\>\`           :ref:\`height\<class_PointLight2D_property_height\>\`                 `0.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`       :ref:\`offset\<class_PointLight2D_property_offset\>\`                 `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`texture\<class_PointLight2D_property_texture\>\`                
  :ref:\`float\<class_float\>\`           :ref:\`texture_scale\<class_PointLight2D_property_texture_scale\>\`   `1.0`{.docutils .literal}
  --------------------------------------- --------------------------------------------------------------------- -------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **height** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_PointLight2D_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

The height of the light. Used with 2D normal mapping. The units are in
pixels, e.g. if the height is 100, then it will illuminate an object 100
pixels away at a 45° angle to the plane.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **offset** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_PointLight2D_property_offset\>\`

- \|void\| **set_texture_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_texture_offset**()

The offset of the light\'s
:ref:\`texture\<class_PointLight2D_property_texture\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture**
:ref:\`🔗\<class_PointLight2D_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**()

:ref:\`Texture2D\<class_Texture2D\>\` used for the light\'s appearance.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **texture_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_PointLight2D_property_texture_scale\>\`

- \|void\| **set_texture_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_texture_scale**()

The :ref:\`texture\<class_PointLight2D_property_texture\>\`\'s scale
factor.
:::
:::::::
::::::::
