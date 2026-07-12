:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#lightoccluder2d .section}
[]{#class-lightoccluder2d}

# LightOccluder2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Occludes light cast by a Light2D, casting shadows.

::: {#description .classref-introduction-group .section}
## Description

Occludes light cast by a Light2D, casting shadows. The LightOccluder2D
must be provided with an
:ref:\`OccluderPolygon2D\<class_OccluderPolygon2D\>\` in order for the
shadow to be computed.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`2D lights and shadows
  \<../tutorials/2d/2d_lights_and_shadows\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ------------------------------------------------------------------------------------ ----------------------------
  :ref:\`OccluderPolygon2D\<class_OccluderPolygon2D\>\`   :ref:\`occluder\<class_LightOccluder2D_property_occluder\>\`                          
  :ref:\`int\<class_int\>\`                               :ref:\`occluder_light_mask\<class_LightOccluder2D_property_occluder_light_mask\>\`   `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                             :ref:\`sdf_collision\<class_LightOccluder2D_property_sdf_collision\>\`               `true`{.docutils .literal}
  ------------------------------------------------------- ------------------------------------------------------------------------------------ ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OccluderPolygon2D\<class_OccluderPolygon2D\>\` **occluder**
:ref:\`🔗\<class_LightOccluder2D_property_occluder\>\`

- \|void\| **set_occluder_polygon**(value:
  :ref:\`OccluderPolygon2D\<class_OccluderPolygon2D\>\`)
- :ref:\`OccluderPolygon2D\<class_OccluderPolygon2D\>\`
  **get_occluder_polygon**()

The :ref:\`OccluderPolygon2D\<class_OccluderPolygon2D\>\` used to
compute the shadow.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **occluder_light_mask** = `1`{.docutils
.literal}
:ref:\`🔗\<class_LightOccluder2D_property_occluder_light_mask\>\`

- \|void\| **set_occluder_light_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_occluder_light_mask**()

The LightOccluder2D\'s occluder light mask. The LightOccluder2D will
cast shadows only from Light2D(s) that have the same light mask(s).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **sdf_collision** = `true`{.docutils
.literal} :ref:\`🔗\<class_LightOccluder2D_property_sdf_collision\>\`

- \|void\| **set_as_sdf_collision**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_set_as_sdf_collision**()

If enabled, the occluder will be part of a real-time generated signed
distance field that can be used in custom shaders.
:::
:::::::
::::::::
