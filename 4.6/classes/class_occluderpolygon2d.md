:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#occluderpolygon2d .section}
[]{#class-occluderpolygon2d}

# OccluderPolygon2D

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Defines a 2D polygon for LightOccluder2D.

::: {#description .classref-introduction-group .section}
## Description

Editor facility that helps you draw a 2D polygon used as resource for
:ref:\`LightOccluder2D\<class_LightOccluder2D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ------------------------------------------------------------------ --------------------------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`closed\<class_OccluderPolygon2D_property_closed\>\`         `true`{.docutils .literal}
  :ref:\`CullMode\<enum_OccluderPolygon2D_CullMode\>\`      :ref:\`cull_mode\<class_OccluderPolygon2D_property_cull_mode\>\`   `0`{.docutils .literal}
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`polygon\<class_OccluderPolygon2D_property_polygon\>\`       `PackedVector2Array()`{.docutils .literal}
  --------------------------------------------------------- ------------------------------------------------------------------ --------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **CullMode**: :ref:\`🔗\<enum_OccluderPolygon2D_CullMode\>\`

:ref:\`CullMode\<enum_OccluderPolygon2D_CullMode\>\` **CULL_DISABLED** =
`0`{.docutils .literal}

Culling is disabled. See
:ref:\`cull_mode\<class_OccluderPolygon2D_property_cull_mode\>\`.

:ref:\`CullMode\<enum_OccluderPolygon2D_CullMode\>\` **CULL_CLOCKWISE**
= `1`{.docutils .literal}

Culling is performed in the clockwise direction. See
:ref:\`cull_mode\<class_OccluderPolygon2D_property_cull_mode\>\`.

:ref:\`CullMode\<enum_OccluderPolygon2D_CullMode\>\`
**CULL_COUNTER_CLOCKWISE** = `2`{.docutils .literal}

Culling is performed in the counterclockwise direction. See
:ref:\`cull_mode\<class_OccluderPolygon2D_property_cull_mode\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **closed** = `true`{.docutils .literal}
:ref:\`🔗\<class_OccluderPolygon2D_property_closed\>\`

- \|void\| **set_closed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_closed**()

If `true`{.docutils .literal}, closes the polygon. A closed
OccluderPolygon2D occludes the light coming from any direction. An
opened OccluderPolygon2D occludes the light only at its outline\'s
direction.

------------------------------------------------------------------------

:ref:\`CullMode\<enum_OccluderPolygon2D_CullMode\>\` **cull_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_OccluderPolygon2D_property_cull_mode\>\`

- \|void\| **set_cull_mode**(value:
  :ref:\`CullMode\<enum_OccluderPolygon2D_CullMode\>\`)
- :ref:\`CullMode\<enum_OccluderPolygon2D_CullMode\>\`
  **get_cull_mode**()

The culling mode to use.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **polygon** =
`PackedVector2Array()`{.docutils .literal}
:ref:\`🔗\<class_OccluderPolygon2D_property_polygon\>\`

- \|void\| **set_polygon**(value:
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
- :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
  **get_polygon**()

A :ref:\`Vector2\<class_Vector2\>\` array with the index for polygon\'s
vertices positions.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for more
details.
:::
:::::::
::::::::
