:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#gridmap .section}
[]{#class-gridmap}

# GridMap

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Node for 3D tile-based maps.

::: {#description .classref-introduction-group .section}
## Description

GridMap lets you place meshes on a grid interactively. It works both
from the editor and from scripts, which can help you create in-game
level editors.

GridMaps use a :ref:\`MeshLibrary\<class_MeshLibrary\>\` which contains
a list of tiles. Each tile is a mesh with materials plus optional
collision and navigation shapes.

A GridMap contains a collection of cells. Each grid cell refers to a
tile in the :ref:\`MeshLibrary\<class_MeshLibrary\>\`. All cells in the
map have the same dimensions.

Internally, a GridMap is split into a sparse collection of octants for
efficient rendering and physics processing. Every octant has the same
dimensions and can contain several cells.

**Note:** GridMap doesn\'t extend
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` and therefore can\'t
be hidden or cull masked based on
:ref:\`VisualInstance3D.layers\<class_VisualInstance3D_property_layers\>\`.
If you make a light not affect the first layer, the whole GridMap won\'t
be lit by the light in question.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using gridmaps \<../tutorials/3d/using_gridmaps\>\`
- [3D Platformer
  Demo](https://godotengine.org/asset-library/asset/2748){.reference
  .external}
- [3D Kinematic Character
  Demo](https://godotengine.org/asset-library/asset/2739){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- -------------------------------------------------------------------------- ----------------------------------------
  :ref:\`bool\<class_bool\>\`                         :ref:\`bake_navigation\<class_GridMap_property_bake_navigation\>\`         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         :ref:\`cell_center_x\<class_GridMap_property_cell_center_x\>\`             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         :ref:\`cell_center_y\<class_GridMap_property_cell_center_y\>\`             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         :ref:\`cell_center_z\<class_GridMap_property_cell_center_z\>\`             `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                           :ref:\`cell_octant_size\<class_GridMap_property_cell_octant_size\>\`       `8`{.docutils .literal}
  :ref:\`float\<class_float\>\`                       :ref:\`cell_scale\<class_GridMap_property_cell_scale\>\`                   `1.0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                   :ref:\`cell_size\<class_GridMap_property_cell_size\>\`                     `Vector3(2, 2, 2)`{.docutils .literal}
  :ref:\`int\<class_int\>\`                           :ref:\`collision_layer\<class_GridMap_property_collision_layer\>\`         `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`                           :ref:\`collision_mask\<class_GridMap_property_collision_mask\>\`           `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                       :ref:\`collision_priority\<class_GridMap_property_collision_priority\>\`   `1.0`{.docutils .literal}
  :ref:\`MeshLibrary\<class_MeshLibrary\>\`           :ref:\`mesh_library\<class_GridMap_property_mesh_library\>\`                
  :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`   :ref:\`physics_material\<class_GridMap_property_physics_material\>\`        
  --------------------------------------------------- -------------------------------------------------------------------------- ----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                               :ref:\`clear\<class_GridMap_method_clear\>\`()
  \|void\|                                                               :ref:\`clear_baked_meshes\<class_GridMap_method_clear_baked_meshes\>\`()
  :ref:\`RID\<class_RID\>\`                                              :ref:\`get_bake_mesh_instance\<class_GridMap_method_get_bake_mesh_instance\>\`(idx: :ref:\`int\<class_int\>\`)
  :ref:\`Array\<class_Array\>\`                                          :ref:\`get_bake_meshes\<class_GridMap_method_get_bake_meshes\>\`()
  :ref:\`Basis\<class_Basis\>\`                                          :ref:\`get_basis_with_orthogonal_index\<class_GridMap_method_get_basis_with_orthogonal_index\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_cell_item\<class_GridMap_method_get_cell_item\>\`(position: :ref:\`Vector3i\<class_Vector3i\>\`) \|const\|
  :ref:\`Basis\<class_Basis\>\`                                          :ref:\`get_cell_item_basis\<class_GridMap_method_get_cell_item_basis\>\`(position: :ref:\`Vector3i\<class_Vector3i\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_cell_item_orientation\<class_GridMap_method_get_cell_item_orientation\>\`(position: :ref:\`Vector3i\<class_Vector3i\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`get_collision_layer_value\<class_GridMap_method_get_collision_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`get_collision_mask_value\<class_GridMap_method_get_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`                                          :ref:\`get_meshes\<class_GridMap_method_get_meshes\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`                                              :ref:\`get_navigation_map\<class_GridMap_method_get_navigation_map\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_orthogonal_index_from_basis\<class_GridMap_method_get_orthogonal_index_from_basis\>\`(basis: :ref:\`Basis\<class_Basis\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector3i\<class_Vector3i\>\`\]   :ref:\`get_used_cells\<class_GridMap_method_get_used_cells\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector3i\<class_Vector3i\>\`\]   :ref:\`get_used_cells_by_item\<class_GridMap_method_get_used_cells_by_item\>\`(item: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3i\<class_Vector3i\>\`                                    :ref:\`local_to_map\<class_GridMap_method_local_to_map\>\`(local_position: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  \|void\|                                                               :ref:\`make_baked_meshes\<class_GridMap_method_make_baked_meshes\>\`(gen_lightmap_uv: :ref:\`bool\<class_bool\>\` = false, lightmap_uv_texel_size: :ref:\`float\<class_float\>\` = 0.1)
  :ref:\`Vector3\<class_Vector3\>\`                                      :ref:\`map_to_local\<class_GridMap_method_map_to_local\>\`(map_position: :ref:\`Vector3i\<class_Vector3i\>\`) \|const\|
  \|void\|                                                               :ref:\`resource_changed\<class_GridMap_method_resource_changed\>\`(resource: :ref:\`Resource\<class_Resource\>\`)
  \|void\|                                                               :ref:\`set_cell_item\<class_GridMap_method_set_cell_item\>\`(position: :ref:\`Vector3i\<class_Vector3i\>\`, item: :ref:\`int\<class_int\>\`, orientation: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`set_collision_layer_value\<class_GridMap_method_set_collision_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                               :ref:\`set_collision_mask_value\<class_GridMap_method_set_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                               :ref:\`set_navigation_map\<class_GridMap_method_set_navigation_map\>\`(navigation_map: :ref:\`RID\<class_RID\>\`)
  ---------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**cell_size_changed**(cell_size: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_GridMap_signal_cell_size_changed\>\`

Emitted when :ref:\`cell_size\<class_GridMap_property_cell_size\>\`
changes.

------------------------------------------------------------------------

**changed**() :ref:\`🔗\<class_GridMap_signal_changed\>\`

Emitted when the :ref:\`MeshLibrary\<class_MeshLibrary\>\` of this
GridMap changes.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**INVALID_CELL_ITEM** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_GridMap_constant_INVALID_CELL_ITEM\>\`

Invalid cell item that can be used in
:ref:\`set_cell_item()\<class_GridMap_method_set_cell_item\>\` to clear
cells (or represent an empty cell in
:ref:\`get_cell_item()\<class_GridMap_method_get_cell_item\>\`).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **bake_navigation** = `false`{.docutils
.literal} :ref:\`🔗\<class_GridMap_property_bake_navigation\>\`

- \|void\| **set_bake_navigation**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_baking_navigation**()

If `true`{.docutils .literal}, this GridMap creates a navigation region
for each cell that uses a
:ref:\`mesh_library\<class_GridMap_property_mesh_library\>\` item with a
navigation mesh. The created navigation region will use the navigation
layers bitmask assigned to the
:ref:\`MeshLibrary\<class_MeshLibrary\>\`\'s item.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **cell_center_x** = `true`{.docutils
.literal} :ref:\`🔗\<class_GridMap_property_cell_center_x\>\`

- \|void\| **set_center_x**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_center_x**()

If `true`{.docutils .literal}, grid items are centered on the X axis.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **cell_center_y** = `true`{.docutils
.literal} :ref:\`🔗\<class_GridMap_property_cell_center_y\>\`

- \|void\| **set_center_y**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_center_y**()

If `true`{.docutils .literal}, grid items are centered on the Y axis.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **cell_center_z** = `true`{.docutils
.literal} :ref:\`🔗\<class_GridMap_property_cell_center_z\>\`

- \|void\| **set_center_z**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_center_z**()

If `true`{.docutils .literal}, grid items are centered on the Z axis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **cell_octant_size** = `8`{.docutils .literal}
:ref:\`🔗\<class_GridMap_property_cell_octant_size\>\`

- \|void\| **set_octant_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_octant_size**()

The size of each octant measured in number of cells. This applies to all
three axis.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cell_scale** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_GridMap_property_cell_scale\>\`

- \|void\| **set_cell_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_cell_scale**()

The scale of the cell items.

This does not affect the size of the grid cells themselves, only the
items in them. This can be used to make cell items overlap their
neighbors.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **cell_size** =
`Vector3(2, 2, 2)`{.docutils .literal}
:ref:\`🔗\<class_GridMap_property_cell_size\>\`

- \|void\| **set_cell_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_cell_size**()

The dimensions of the grid\'s cells.

This does not affect the size of the meshes. See
:ref:\`cell_scale\<class_GridMap_property_cell_scale\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_layer** = `1`{.docutils .literal}
:ref:\`🔗\<class_GridMap_property_collision_layer\>\`

- \|void\| **set_collision_layer**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_layer**()

The physics layers this GridMap is in.

GridMaps act as static bodies, meaning they aren\'t affected by gravity
or other forces. They only affect other physics bodies that collide with
them.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask** = `1`{.docutils .literal}
:ref:\`🔗\<class_GridMap_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The physics layers this GridMap detects collisions in. See [Collision
layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **collision_priority** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_GridMap_property_collision_priority\>\`

- \|void\| **set_collision_priority**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_collision_priority**()

The priority used to solve colliding when occurring penetration. The
higher the priority is, the lower the penetration into the object will
be. This can for example be used to prevent the player from breaking
through the boundaries of a level.

------------------------------------------------------------------------

:ref:\`MeshLibrary\<class_MeshLibrary\>\` **mesh_library**
:ref:\`🔗\<class_GridMap_property_mesh_library\>\`

- \|void\| **set_mesh_library**(value:
  :ref:\`MeshLibrary\<class_MeshLibrary\>\`)
- :ref:\`MeshLibrary\<class_MeshLibrary\>\` **get_mesh_library**()

The assigned :ref:\`MeshLibrary\<class_MeshLibrary\>\`.

------------------------------------------------------------------------

:ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\` **physics_material**
:ref:\`🔗\<class_GridMap_property_physics_material\>\`

- \|void\| **set_physics_material**(value:
  :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`)
- :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`
  **get_physics_material**()

Overrides the default friction and bounce physics properties for the
whole **GridMap**.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear**() :ref:\`🔗\<class_GridMap_method_clear\>\`

Clear all cells.

------------------------------------------------------------------------

\|void\| **clear_baked_meshes**()
:ref:\`🔗\<class_GridMap_method_clear_baked_meshes\>\`

Clears all baked meshes. See
:ref:\`make_baked_meshes()\<class_GridMap_method_make_baked_meshes\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_bake_mesh_instance**(idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GridMap_method_get_bake_mesh_instance\>\`

Returns :ref:\`RID\<class_RID\>\` of a baked mesh with the given
`idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_bake_meshes**()
:ref:\`🔗\<class_GridMap_method_get_bake_meshes\>\`

Returns an array of :ref:\`ArrayMesh\<class_ArrayMesh\>\`es and
:ref:\`Transform3D\<class_Transform3D\>\` references of all bake meshes
that exist within the current GridMap. Even indices contain
:ref:\`ArrayMesh\<class_ArrayMesh\>\`es, while odd indices contain
:ref:\`Transform3D\<class_Transform3D\>\`s that are always equal to
:ref:\`Transform3D.IDENTITY\<class_Transform3D_constant_IDENTITY\>\`.

This method relies on the output of
:ref:\`make_baked_meshes()\<class_GridMap_method_make_baked_meshes\>\`,
which will be called with `gen_lightmap_uv`{.docutils .literal} set to
`true`{.docutils .literal} and `lightmap_uv_texel_size`{.docutils
.literal} set to `0.1`{.docutils .literal} if it hasn\'t been called
yet.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **get_basis_with_orthogonal_index**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_get_basis_with_orthogonal_index\>\`

Returns one of 24 possible rotations that lie along the vectors (x,y,z)
with each component being either -1, 0, or 1. For further details, refer
to the Godot source code.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_cell_item**(position:
:ref:\`Vector3i\<class_Vector3i\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_get_cell_item\>\`

The :ref:\`MeshLibrary\<class_MeshLibrary\>\` item index located at the
given grid coordinates. If the cell is empty,
:ref:\`INVALID_CELL_ITEM\<class_GridMap_constant_INVALID_CELL_ITEM\>\`
will be returned.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **get_cell_item_basis**(position:
:ref:\`Vector3i\<class_Vector3i\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_get_cell_item_basis\>\`

Returns the basis that gives the specified cell its orientation.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_cell_item_orientation**(position:
:ref:\`Vector3i\<class_Vector3i\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_get_cell_item_orientation\>\`

The orientation of the cell at the given grid coordinates.
[`-1`{.docutils .literal}](.pre) is returned if the cell is empty.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_collision_layer_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_get_collision_layer_value\>\`

Returns whether or not the specified layer of the
:ref:\`collision_layer\<class_GridMap_property_collision_layer\>\` is
enabled, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_get_collision_mask_value\>\`

Returns whether or not the specified layer of the
:ref:\`collision_mask\<class_GridMap_property_collision_mask\>\` is
enabled, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_meshes**() \|const\|
:ref:\`🔗\<class_GridMap_method_get_meshes\>\`

Returns an array of :ref:\`Transform3D\<class_Transform3D\>\` and
:ref:\`Mesh\<class_Mesh\>\` references corresponding to the non-empty
cells in the grid. The transforms are specified in local space. Even
indices contain :ref:\`Transform3D\<class_Transform3D\>\`s, while odd
indices contain :ref:\`Mesh\<class_Mesh\>\`es related to the
:ref:\`Transform3D\<class_Transform3D\>\` in the index preceding it.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_navigation_map**() \|const\|
:ref:\`🔗\<class_GridMap_method_get_navigation_map\>\`

Returns the :ref:\`RID\<class_RID\>\` of the navigation map this GridMap
node uses for its cell baked navigation meshes.

This function returns always the map set on the GridMap node and not the
map on the NavigationServer. If the map is changed directly with the
NavigationServer API the GridMap node will not be aware of the map
change.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_orthogonal_index_from_basis**(basis:
:ref:\`Basis\<class_Basis\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_get_orthogonal_index_from_basis\>\`

This function considers a discretization of rotations into 24 points on
unit sphere, lying along the vectors (x,y,z) with each component being
either -1, 0, or 1, and returns the index (in the range from 0 to 23) of
the point best representing the orientation of the object. For further
details, refer to the Godot source code.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector3i\<class_Vector3i\>\`\]
**get_used_cells**() \|const\|
:ref:\`🔗\<class_GridMap_method_get_used_cells\>\`

Returns an array of :ref:\`Vector3\<class_Vector3\>\` with the non-empty
cell coordinates in the grid map.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector3i\<class_Vector3i\>\`\]
**get_used_cells_by_item**(item: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_get_used_cells_by_item\>\`

Returns an array of all cells with the given item index specified in
`item`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3i\<class_Vector3i\>\` **local_to_map**(local_position:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_local_to_map\>\`

Returns the map coordinates of the cell containing the given
`local_position`{.docutils .literal}. If `local_position`{.docutils
.literal} is in global coordinates, consider using
:ref:\`Node3D.to_local()\<class_Node3D_method_to_local\>\` before
passing it to this method. See also
:ref:\`map_to_local()\<class_GridMap_method_map_to_local\>\`.

------------------------------------------------------------------------

\|void\| **make_baked_meshes**(gen_lightmap_uv:
:ref:\`bool\<class_bool\>\` = false, lightmap_uv_texel_size:
:ref:\`float\<class_float\>\` = 0.1)
:ref:\`🔗\<class_GridMap_method_make_baked_meshes\>\`

Generates a baked mesh that represents all meshes in the assigned
:ref:\`MeshLibrary\<class_MeshLibrary\>\` for use with
:ref:\`LightmapGI\<class_LightmapGI\>\`. If `gen_lightmap_uv`{.docutils
.literal} is `true`{.docutils .literal}, UV2 data will be generated for
each mesh currently used in the **GridMap**. Otherwise, only meshes that
already have UV2 data present will be able to use baked lightmaps. When
generating UV2, `lightmap_uv_texel_size`{.docutils .literal} controls
the texel density for lightmaps, with lower values resulting in more
detailed lightmaps. `lightmap_uv_texel_size`{.docutils .literal} is
ignored if `gen_lightmap_uv`{.docutils .literal} is `false`{.docutils
.literal}. See also
:ref:\`get_bake_meshes()\<class_GridMap_method_get_bake_meshes\>\`,
which relies on the output of this method.

**Note:** Calling this method will not actually bake lightmaps, as
lightmap baking is performed using the
:ref:\`LightmapGI\<class_LightmapGI\>\` node.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **map_to_local**(map_position:
:ref:\`Vector3i\<class_Vector3i\>\`) \|const\|
:ref:\`🔗\<class_GridMap_method_map_to_local\>\`

Returns the position of a grid cell in the GridMap\'s local coordinate
space. To convert the returned value into global coordinates, use
:ref:\`Node3D.to_global()\<class_Node3D_method_to_global\>\`. See also
:ref:\`local_to_map()\<class_GridMap_method_local_to_map\>\`.

------------------------------------------------------------------------

\|void\| **resource_changed**(resource:
:ref:\`Resource\<class_Resource\>\`)
:ref:\`🔗\<class_GridMap_method_resource_changed\>\`

**Deprecated:** Use
:ref:\`Resource.changed\<class_Resource_signal_changed\>\` instead.

This method does nothing.

------------------------------------------------------------------------

\|void\| **set_cell_item**(position:
:ref:\`Vector3i\<class_Vector3i\>\`, item: :ref:\`int\<class_int\>\`,
orientation: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_GridMap_method_set_cell_item\>\`

Sets the mesh index for the cell referenced by its grid coordinates.

A negative item index such as
:ref:\`INVALID_CELL_ITEM\<class_GridMap_constant_INVALID_CELL_ITEM\>\`
will clear the cell.

Optionally, the item\'s orientation can be passed. For valid orientation
values, see
:ref:\`get_orthogonal_index_from_basis()\<class_GridMap_method_get_orthogonal_index_from_basis\>\`.

------------------------------------------------------------------------

\|void\| **set_collision_layer_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_GridMap_method_set_collision_layer_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`collision_layer\<class_GridMap_property_collision_layer\>\`,
given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

\|void\| **set_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_GridMap_method_set_collision_mask_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`collision_mask\<class_GridMap_property_collision_mask\>\`, given
a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

\|void\| **set_navigation_map**(navigation_map:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_GridMap_method_set_navigation_map\>\`

Sets the :ref:\`RID\<class_RID\>\` of the navigation map this GridMap
node should use for its cell baked navigation meshes.
:::
:::::::::::
::::::::::::
