:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#navigationobstacle2d .section}
[]{#class-navigationobstacle2d}

# NavigationObstacle2D

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

2D obstacle used to affect navigation mesh baking or constrain
velocities of avoidance controlled agents.

::: {#description .classref-introduction-group .section}
## Description

An obstacle needs a navigation map and outline
:ref:\`vertices\<class_NavigationObstacle2D_property_vertices\>\`
defined to work correctly. The outlines can not cross or overlap.

Obstacles can be included in the navigation mesh baking process when
:ref:\`affect_navigation_mesh\<class_NavigationObstacle2D_property_affect_navigation_mesh\>\`
is enabled. They do not add walkable geometry, instead their role is to
discard other source geometry inside the shape. This can be used to
prevent navigation mesh from appearing in unwanted places. If
:ref:\`carve_navigation_mesh\<class_NavigationObstacle2D_property_carve_navigation_mesh\>\`
is enabled the baked shape will not be affected by offsets of the
navigation mesh baking, e.g. the agent radius.

With
:ref:\`avoidance_enabled\<class_NavigationObstacle2D_property_avoidance_enabled\>\`
the obstacle can constrain the avoidance velocities of avoidance using
agents. If the obstacle\'s vertices are wound in clockwise order,
avoidance agents will be pushed in by the obstacle, otherwise, avoidance
agents will be pushed out. Obstacles using vertices and avoidance can
warp to a new position but should not be moved every single frame as
each change requires a rebuild of the avoidance map.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using NavigationObstacles
  \<../tutorials/navigation/navigation_using_navigationobstacles\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ----------------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`affect_navigation_mesh\<class_NavigationObstacle2D_property_affect_navigation_mesh\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`avoidance_enabled\<class_NavigationObstacle2D_property_avoidance_enabled\>\`             `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                 :ref:\`avoidance_layers\<class_NavigationObstacle2D_property_avoidance_layers\>\`               `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`carve_navigation_mesh\<class_NavigationObstacle2D_property_carve_navigation_mesh\>\`     `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`radius\<class_NavigationObstacle2D_property_radius\>\`                                   `0.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`velocity\<class_NavigationObstacle2D_property_velocity\>\`                               `Vector2(0, 0)`{.docutils .literal}
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`vertices\<class_NavigationObstacle2D_property_vertices\>\`                               `PackedVector2Array()`{.docutils .literal}
  --------------------------------------------------------- ----------------------------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`get_avoidance_layer_value\<class_NavigationObstacle2D_method_get_avoidance_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`     :ref:\`get_navigation_map\<class_NavigationObstacle2D_method_get_navigation_map\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`     :ref:\`get_rid\<class_NavigationObstacle2D_method_get_rid\>\`() \|const\|
  \|void\|                      :ref:\`set_avoidance_layer_value\<class_NavigationObstacle2D_method_set_avoidance_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                      :ref:\`set_navigation_map\<class_NavigationObstacle2D_method_set_navigation_map\>\`(navigation_map: :ref:\`RID\<class_RID\>\`)
  ----------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **affect_navigation_mesh** =
`false`{.docutils .literal}
:ref:\`🔗\<class_NavigationObstacle2D_property_affect_navigation_mesh\>\`

- \|void\| **set_affect_navigation_mesh**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_affect_navigation_mesh**()

If enabled and parsed in a navigation mesh baking process the obstacle
will discard source geometry inside its
:ref:\`vertices\<class_NavigationObstacle2D_property_vertices\>\`
defined shape.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **avoidance_enabled** = `true`{.docutils
.literal}
:ref:\`🔗\<class_NavigationObstacle2D_property_avoidance_enabled\>\`

- \|void\| **set_avoidance_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_avoidance_enabled**()

If `true`{.docutils .literal} the obstacle affects avoidance using
agents.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **avoidance_layers** = `1`{.docutils .literal}
:ref:\`🔗\<class_NavigationObstacle2D_property_avoidance_layers\>\`

- \|void\| **set_avoidance_layers**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_avoidance_layers**()

A bitfield determining the avoidance layers for this obstacle. Agents
with a matching bit on the their avoidance mask will avoid this
obstacle.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **carve_navigation_mesh** =
`false`{.docutils .literal}
:ref:\`🔗\<class_NavigationObstacle2D_property_carve_navigation_mesh\>\`

- \|void\| **set_carve_navigation_mesh**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_carve_navigation_mesh**()

If enabled the obstacle vertices will carve into the baked navigation
mesh with the shape unaffected by additional offsets (e.g. agent
radius).

It will still be affected by further postprocessing of the baking
process, like edge and polygon simplification.

Requires
:ref:\`affect_navigation_mesh\<class_NavigationObstacle2D_property_affect_navigation_mesh\>\`
to be enabled.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationObstacle2D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

Sets the avoidance radius for the obstacle.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **velocity** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_NavigationObstacle2D_property_velocity\>\`

- \|void\| **set_velocity**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_velocity**()

Sets the wanted velocity for the obstacle so other agent\'s can better
predict the obstacle if it is moved with a velocity regularly (every
frame) instead of warped to a new position. Does only affect avoidance
for the obstacles
:ref:\`radius\<class_NavigationObstacle2D_property_radius\>\`. Does
nothing for the obstacles static vertices.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **vertices** =
`PackedVector2Array()`{.docutils .literal}
:ref:\`🔗\<class_NavigationObstacle2D_property_vertices\>\`

- \|void\| **set_vertices**(value:
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
- :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
  **get_vertices**()

The outline vertices of the obstacle. If the vertices are winded in
clockwise order agents will be pushed in by the obstacle, else they will
be pushed out. Outlines can not be crossed or overlap. Should the
vertices using obstacle be warped to a new position agent\'s can not
predict this movement and may get trapped inside the obstacle.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for more
details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **get_avoidance_layer_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NavigationObstacle2D_method_get_avoidance_layer_value\>\`

Returns whether or not the specified layer of the
:ref:\`avoidance_layers\<class_NavigationObstacle2D_property_avoidance_layers\>\`
bitmask is enabled, given a `layer_number`{.docutils .literal} between 1
and 32.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_navigation_map**() \|const\|
:ref:\`🔗\<class_NavigationObstacle2D_method_get_navigation_map\>\`

Returns the :ref:\`RID\<class_RID\>\` of the navigation map for this
NavigationObstacle node. This function returns always the map set on the
NavigationObstacle node and not the map of the abstract obstacle on the
NavigationServer. If the obstacle map is changed directly with the
NavigationServer API the NavigationObstacle node will not be aware of
the map change. Use
:ref:\`set_navigation_map()\<class_NavigationObstacle2D_method_set_navigation_map\>\`
to change the navigation map for the NavigationObstacle and also update
the obstacle on the NavigationServer.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_rid**() \|const\|
:ref:\`🔗\<class_NavigationObstacle2D_method_get_rid\>\`

Returns the :ref:\`RID\<class_RID\>\` of this obstacle on the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

------------------------------------------------------------------------

\|void\| **set_avoidance_layer_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NavigationObstacle2D_method_set_avoidance_layer_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`avoidance_layers\<class_NavigationObstacle2D_property_avoidance_layers\>\`
bitmask, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

\|void\| **set_navigation_map**(navigation_map:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_NavigationObstacle2D_method_set_navigation_map\>\`

Sets the :ref:\`RID\<class_RID\>\` of the navigation map this
NavigationObstacle node should use and also updates the
`obstacle`{.docutils .literal} on the NavigationServer.
:::
:::::::::
::::::::::
