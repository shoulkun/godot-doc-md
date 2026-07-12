::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#navigationregion3d .section}
[]{#class-navigationregion3d}

# NavigationRegion3D

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A traversable 3D region that
:ref:\`NavigationAgent3D\<class_NavigationAgent3D\>\`s can use for
pathfinding.

::: {#description .classref-introduction-group .section}
## Description

A traversable 3D region based on a
:ref:\`NavigationMesh\<class_NavigationMesh\>\` that
:ref:\`NavigationAgent3D\<class_NavigationAgent3D\>\`s can use for
pathfinding.

Two regions can be connected to each other if they share a similar edge.
You can set the minimum distance between two vertices required to
connect two edges by using
:ref:\`NavigationServer3D.map_set_edge_connection_margin()\<class_NavigationServer3D_method_map_set_edge_connection_margin\>\`.

**Note:** Overlapping two regions\' navigation meshes is not enough for
connecting two regions. They must share a similar edge.

The cost of entering this region from another region can be controlled
with the
:ref:\`enter_cost\<class_NavigationRegion3D_property_enter_cost\>\`
value.

**Note:** This value is not added to the path cost when the start
position is already inside this region.

The cost of traveling distances inside this region can be controlled
with the
:ref:\`travel_cost\<class_NavigationRegion3D_property_travel_cost\>\`
multiplier.

**Note:** This node caches changes to its properties, so if you make
changes to the underlying region :ref:\`RID\<class_RID\>\` in
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`, they will not
be reflected in this node\'s properties.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using NavigationRegions
  \<../tutorials/navigation/navigation_using_navigationregions\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------- ----------------------------------------------------------------------------------------- ----------------------------
  :ref:\`bool\<class_bool\>\`                       :ref:\`enabled\<class_NavigationRegion3D_property_enabled\>\`                             `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                     :ref:\`enter_cost\<class_NavigationRegion3D_property_enter_cost\>\`                       `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                         :ref:\`navigation_layers\<class_NavigationRegion3D_property_navigation_layers\>\`         `1`{.docutils .literal}
  :ref:\`NavigationMesh\<class_NavigationMesh\>\`   :ref:\`navigation_mesh\<class_NavigationRegion3D_property_navigation_mesh\>\`              
  :ref:\`float\<class_float\>\`                     :ref:\`travel_cost\<class_NavigationRegion3D_property_travel_cost\>\`                     `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                       :ref:\`use_edge_connections\<class_NavigationRegion3D_property_use_edge_connections\>\`   `true`{.docutils .literal}
  ------------------------------------------------- ----------------------------------------------------------------------------------------- ----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                      :ref:\`bake_navigation_mesh\<class_NavigationRegion3D_method_bake_navigation_mesh\>\`(on_thread: :ref:\`bool\<class_bool\>\` = true)
  :ref:\`AABB\<class_AABB\>\`   :ref:\`get_bounds\<class_NavigationRegion3D_method_get_bounds\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`   :ref:\`get_navigation_layer_value\<class_NavigationRegion3D_method_get_navigation_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`     :ref:\`get_navigation_map\<class_NavigationRegion3D_method_get_navigation_map\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`     :ref:\`get_region_rid\<class_NavigationRegion3D_method_get_region_rid\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`     :ref:\`get_rid\<class_NavigationRegion3D_method_get_rid\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`   :ref:\`is_baking\<class_NavigationRegion3D_method_is_baking\>\`() \|const\|
  \|void\|                      :ref:\`set_navigation_layer_value\<class_NavigationRegion3D_method_set_navigation_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                      :ref:\`set_navigation_map\<class_NavigationRegion3D_method_set_navigation_map\>\`(navigation_map: :ref:\`RID\<class_RID\>\`)
  ----------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**bake_finished**()
:ref:\`🔗\<class_NavigationRegion3D_signal_bake_finished\>\`

Notifies when the navigation mesh bake operation is completed.

------------------------------------------------------------------------

**navigation_mesh_changed**()
:ref:\`🔗\<class_NavigationRegion3D_signal_navigation_mesh_changed\>\`

Notifies when the :ref:\`NavigationMesh\<class_NavigationMesh\>\` has
changed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **enabled** = `true`{.docutils .literal}
:ref:\`🔗\<class_NavigationRegion3D_property_enabled\>\`

- \|void\| **set_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_enabled**()

Determines if the **NavigationRegion3D** is enabled or disabled.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **enter_cost** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationRegion3D_property_enter_cost\>\`

- \|void\| **set_enter_cost**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_enter_cost**()

When pathfinding enters this region\'s navigation mesh from another
regions navigation mesh the
:ref:\`enter_cost\<class_NavigationRegion3D_property_enter_cost\>\`
value is added to the path distance for determining the shortest path.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **navigation_layers** = `1`{.docutils
.literal}
:ref:\`🔗\<class_NavigationRegion3D_property_navigation_layers\>\`

- \|void\| **set_navigation_layers**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_navigation_layers**()

A bitfield determining all navigation layers the region belongs to.
These navigation layers can be checked upon when requesting a path with
:ref:\`NavigationServer3D.map_get_path()\<class_NavigationServer3D_method_map_get_path\>\`.

------------------------------------------------------------------------

:ref:\`NavigationMesh\<class_NavigationMesh\>\` **navigation_mesh**
:ref:\`🔗\<class_NavigationRegion3D_property_navigation_mesh\>\`

- \|void\| **set_navigation_mesh**(value:
  :ref:\`NavigationMesh\<class_NavigationMesh\>\`)
- :ref:\`NavigationMesh\<class_NavigationMesh\>\`
  **get_navigation_mesh**()

The :ref:\`NavigationMesh\<class_NavigationMesh\>\` resource to use.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **travel_cost** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_NavigationRegion3D_property_travel_cost\>\`

- \|void\| **set_travel_cost**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_travel_cost**()

When pathfinding moves inside this region\'s navigation mesh the
traveled distances are multiplied with
:ref:\`travel_cost\<class_NavigationRegion3D_property_travel_cost\>\`
for determining the shortest path.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_edge_connections** = `true`{.docutils
.literal}
:ref:\`🔗\<class_NavigationRegion3D_property_use_edge_connections\>\`

- \|void\| **set_use_edge_connections**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_edge_connections**()

If enabled the navigation region will use edge connections to connect
with other navigation regions within proximity of the navigation map
edge connection margin.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **bake_navigation_mesh**(on_thread: :ref:\`bool\<class_bool\>\`
= true)
:ref:\`🔗\<class_NavigationRegion3D_method_bake_navigation_mesh\>\`

Bakes the :ref:\`NavigationMesh\<class_NavigationMesh\>\`. If
`on_thread`{.docutils .literal} is set to `true`{.docutils .literal}
(default), the baking is done on a separate thread. Baking on separate
thread is useful because navigation baking is not a cheap operation.
When it is completed, it automatically sets the new
:ref:\`NavigationMesh\<class_NavigationMesh\>\`. Please note that baking
on separate thread may be very slow if geometry is parsed from meshes as
async access to each mesh involves heavy synchronization. Also, please
note that baking on a separate thread is automatically disabled on
operating systems that cannot use threads (such as Web with threads
disabled).

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **get_bounds**() \|const\|
:ref:\`🔗\<class_NavigationRegion3D_method_get_bounds\>\`

Returns the axis-aligned bounding box for the region\'s transformed
navigation mesh.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_navigation_layer_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NavigationRegion3D_method_get_navigation_layer_value\>\`

Returns whether or not the specified layer of the
:ref:\`navigation_layers\<class_NavigationRegion3D_property_navigation_layers\>\`
bitmask is enabled, given a `layer_number`{.docutils .literal} between 1
and 32.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_navigation_map**() \|const\|
:ref:\`🔗\<class_NavigationRegion3D_method_get_navigation_map\>\`

Returns the current navigation map :ref:\`RID\<class_RID\>\` used by
this region.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_region_rid**() \|const\|
:ref:\`🔗\<class_NavigationRegion3D_method_get_region_rid\>\`

**Deprecated:** Use
:ref:\`get_rid()\<class_NavigationRegion3D_method_get_rid\>\` instead.

Returns the :ref:\`RID\<class_RID\>\` of this region on the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_rid**() \|const\|
:ref:\`🔗\<class_NavigationRegion3D_method_get_rid\>\`

Returns the :ref:\`RID\<class_RID\>\` of this region on the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`. Combined with
:ref:\`NavigationServer3D.map_get_closest_point_owner()\<class_NavigationServer3D_method_map_get_closest_point_owner\>\`
can be used to identify the **NavigationRegion3D** closest to a point on
the merged navigation map.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_baking**() \|const\|
:ref:\`🔗\<class_NavigationRegion3D_method_is_baking\>\`

Returns `true`{.docutils .literal} when the
:ref:\`NavigationMesh\<class_NavigationMesh\>\` is being baked on a
background thread.

------------------------------------------------------------------------

\|void\| **set_navigation_layer_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NavigationRegion3D_method_set_navigation_layer_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`navigation_layers\<class_NavigationRegion3D_property_navigation_layers\>\`
bitmask, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

\|void\| **set_navigation_map**(navigation_map:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_NavigationRegion3D_method_set_navigation_map\>\`

Sets the :ref:\`RID\<class_RID\>\` of the navigation map this region
should use. By default the region will automatically join the
:ref:\`World3D\<class_World3D\>\` default navigation map so this
function is only required to override the default map.
:::
::::::::::
:::::::::::
