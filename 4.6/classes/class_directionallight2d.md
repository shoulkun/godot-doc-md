:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#directionallight2d .section}
[]{#class-directionallight2d}

# DirectionalLight2D

**Inherits:** :ref:\`Light2D\<class_Light2D\>\` **\<**
:ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Directional 2D light from a distance.

::: {#description .classref-introduction-group .section}
## Description

A directional light is a type of :ref:\`Light2D\<class_Light2D\>\` node
that models an infinite number of parallel rays covering the entire
scene. It is used for lights with strong intensity that are located far
away from the scene (for example: to model sunlight or moonlight).

Light is emitted in the +Y direction of the node\'s global basis. For an
unrotated light, this means that the light is emitted downwards. The
position of the node is ignored; only the basis is used to determine
light direction.

**Note:** **DirectionalLight2D** does not support light cull masks (but
it supports shadow cull masks). It will always light up 2D nodes,
regardless of the 2D node\'s
:ref:\`CanvasItem.light_mask\<class_CanvasItem_property_light_mask\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`2D lights and shadows
  \<../tutorials/2d/2d_lights_and_shadows\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------- -------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`height\<class_DirectionalLight2D_property_height\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`max_distance\<class_DirectionalLight2D_property_max_distance\>\`   `10000.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------- -------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **height** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight2D_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

The height of the light. Used with 2D normal mapping. Ranges from 0
(parallel to the plane) to 1 (perpendicular to the plane).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **max_distance** = `10000.0`{.docutils
.literal} :ref:\`🔗\<class_DirectionalLight2D_property_max_distance\>\`

- \|void\| **set_max_distance**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_max_distance**()

The maximum distance from the camera center objects can be before their
shadows are culled (in pixels). Decreasing this value can prevent
objects located outside the camera from casting shadows (while also
improving performance).
:ref:\`Camera2D.zoom\<class_Camera2D_property_zoom\>\` is not taken into
account by
:ref:\`max_distance\<class_DirectionalLight2D_property_max_distance\>\`,
which means that at higher zoom values, shadows will appear to fade out
sooner when zooming onto a given point.
:::
:::::::
::::::::
