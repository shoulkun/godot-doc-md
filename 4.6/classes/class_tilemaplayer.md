:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#tilemaplayer .section}
[]{#class-tilemaplayer}

# TileMapLayer

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Node for 2D tile-based maps.

::: {#description .classref-introduction-group .section}
## Description

Node for 2D tile-based maps. A **TileMapLayer** uses a
:ref:\`TileSet\<class_TileSet\>\` which contain a list of tiles which
are used to create grid-based maps. Unlike the
:ref:\`TileMap\<class_TileMap\>\` node, which is deprecated,
**TileMapLayer** has only one layer of tiles. You can use several
**TileMapLayer** to achieve the same result as a
:ref:\`TileMap\<class_TileMap\>\` node.

For performance reasons, all TileMap updates are batched at the end of a
frame. Notably, this means that scene tiles from a
:ref:\`TileSetScenesCollectionSource\<class_TileSetScenesCollectionSource\>\`
are initialized after their parent. This is only queued when inside the
scene tree.

To force an update earlier on, call
:ref:\`update_internals()\<class_TileMapLayer_method_update_internals\>\`.

**Note:** For performance and compatibility reasons, the coordinates
serialized by **TileMapLayer** are limited to 16-bit signed integers,
i.e. the range for X and Y coordinates is from [`-32768`{.docutils
.literal}](.pre) to `32767`{.docutils .literal}. When saving tile data,
tiles outside this range are wrapped.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Tilemaps \<../tutorials/2d/using_tilemaps\>\`
- [2D Platformer
  Demo](https://godotengine.org/asset-library/asset/2727){.reference
  .external}
- [2D Isometric
  Demo](https://godotengine.org/asset-library/asset/2718){.reference
  .external}
- [2D Hexagonal
  Demo](https://godotengine.org/asset-library/asset/2717){.reference
  .external}
- [2D Grid-based Navigation with AStarGrid2D
  Demo](https://godotengine.org/asset-library/asset/2723){.reference
  .external}
- [2D Role Playing Game (RPG)
  Demo](https://godotengine.org/asset-library/asset/2729){.reference
  .external}
- [2D Kinematic Character
  Demo](https://godotengine.org/asset-library/asset/2719){.reference
  .external}
- [2D Dynamic TileMap Layers
  Demo](https://godotengine.org/asset-library/asset/2713){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------------------- ----------------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`bool\<class_bool\>\`                                             :ref:\`collision_enabled\<class_TileMapLayer_property_collision_enabled\>\`                     `true`{.docutils .literal}
  :ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`   :ref:\`collision_visibility_mode\<class_TileMapLayer_property_collision_visibility_mode\>\`     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`enabled\<class_TileMapLayer_property_enabled\>\`                                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`navigation_enabled\<class_TileMapLayer_property_navigation_enabled\>\`                   `true`{.docutils .literal}
  :ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`   :ref:\`navigation_visibility_mode\<class_TileMapLayer_property_navigation_visibility_mode\>\`   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`occlusion_enabled\<class_TileMapLayer_property_occlusion_enabled\>\`                     `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                               :ref:\`physics_quadrant_size\<class_TileMapLayer_property_physics_quadrant_size\>\`             `16`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                               :ref:\`rendering_quadrant_size\<class_TileMapLayer_property_rendering_quadrant_size\>\`         `16`{.docutils .literal}
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                       :ref:\`tile_map_data\<class_TileMapLayer_property_tile_map_data\>\`                             `PackedByteArray()`{.docutils .literal}
  :ref:\`TileSet\<class_TileSet\>\`                                       :ref:\`tile_set\<class_TileMapLayer_property_tile_set\>\`                                        
  :ref:\`bool\<class_bool\>\`                                             :ref:\`use_kinematic_bodies\<class_TileMapLayer_property_use_kinematic_bodies\>\`               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`x_draw_order_reversed\<class_TileMapLayer_property_x_draw_order_reversed\>\`             `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                               :ref:\`y_sort_origin\<class_TileMapLayer_property_y_sort_origin\>\`                             `0`{.docutils .literal}
  ----------------------------------------------------------------------- ----------------------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                               :ref:\`_tile_data_runtime_update\<class_TileMapLayer_private_method__tile_data_runtime_update\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`, tile_data: :ref:\`TileData\<class_TileData\>\`) \|virtual\|
  \|void\|                                                               :ref:\`_update_cells\<class_TileMapLayer_private_method__update_cells\>\`(coords: :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\], forced_cleanup: :ref:\`bool\<class_bool\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`_use_tile_data_runtime_update\<class_TileMapLayer_private_method__use_tile_data_runtime_update\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\|
  \|void\|                                                               :ref:\`clear\<class_TileMapLayer_method_clear\>\`()
  \|void\|                                                               :ref:\`erase_cell\<class_TileMapLayer_method_erase_cell\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`)
  \|void\|                                                               :ref:\`fix_invalid_tiles\<class_TileMapLayer_method_fix_invalid_tiles\>\`()
  :ref:\`int\<class_int\>\`                                              :ref:\`get_cell_alternative_tile\<class_TileMapLayer_method_get_cell_alternative_tile\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`get_cell_atlas_coords\<class_TileMapLayer_method_get_cell_atlas_coords\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_cell_source_id\<class_TileMapLayer_method_get_cell_source_id\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`TileData\<class_TileData\>\`                                    :ref:\`get_cell_tile_data\<class_TileMapLayer_method_get_cell_tile_data\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`get_coords_for_body_rid\<class_TileMapLayer_method_get_coords_for_body_rid\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                              :ref:\`get_navigation_map\<class_TileMapLayer_method_get_navigation_map\>\`() \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`get_neighbor_cell\<class_TileMapLayer_method_get_neighbor_cell\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`, neighbor: :ref:\`CellNeighbor\<enum_TileSet_CellNeighbor\>\`) \|const\|
  :ref:\`TileMapPattern\<class_TileMapPattern\>\`                        :ref:\`get_pattern\<class_TileMapLayer_method_get_pattern\>\`(coords_array: :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\])
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]   :ref:\`get_surrounding_cells\<class_TileMapLayer_method_get_surrounding_cells\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]   :ref:\`get_used_cells\<class_TileMapLayer_method_get_used_cells\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]   :ref:\`get_used_cells_by_id\<class_TileMapLayer_method_get_used_cells_by_id\>\`(source_id: :ref:\`int\<class_int\>\` = -1, atlas_coords: :ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(-1, -1), alternative_tile: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`                                        :ref:\`get_used_rect\<class_TileMapLayer_method_get_used_rect\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`has_body_rid\<class_TileMapLayer_method_has_body_rid\>\`(body: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_cell_flipped_h\<class_TileMapLayer_method_is_cell_flipped_h\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_cell_flipped_v\<class_TileMapLayer_method_is_cell_flipped_v\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_cell_transposed\<class_TileMapLayer_method_is_cell_transposed\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`local_to_map\<class_TileMapLayer_method_local_to_map\>\`(local_position: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`map_pattern\<class_TileMapLayer_method_map_pattern\>\`(position_in_tilemap: :ref:\`Vector2i\<class_Vector2i\>\`, coords_in_pattern: :ref:\`Vector2i\<class_Vector2i\>\`, pattern: :ref:\`TileMapPattern\<class_TileMapPattern\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                                      :ref:\`map_to_local\<class_TileMapLayer_method_map_to_local\>\`(map_position: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  \|void\|                                                               :ref:\`notify_runtime_tile_data_update\<class_TileMapLayer_method_notify_runtime_tile_data_update\>\`()
  \|void\|                                                               :ref:\`set_cell\<class_TileMapLayer_method_set_cell\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`, source_id: :ref:\`int\<class_int\>\` = -1, atlas_coords: :ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(-1, -1), alternative_tile: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`set_cells_terrain_connect\<class_TileMapLayer_method_set_cells_terrain_connect\>\`(cells: :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\], terrain_set: :ref:\`int\<class_int\>\`, terrain: :ref:\`int\<class_int\>\`, ignore_empty_terrains: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                               :ref:\`set_cells_terrain_path\<class_TileMapLayer_method_set_cells_terrain_path\>\`(path: :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\], terrain_set: :ref:\`int\<class_int\>\`, terrain: :ref:\`int\<class_int\>\`, ignore_empty_terrains: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                               :ref:\`set_navigation_map\<class_TileMapLayer_method_set_navigation_map\>\`(map: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                               :ref:\`set_pattern\<class_TileMapLayer_method_set_pattern\>\`(position: :ref:\`Vector2i\<class_Vector2i\>\`, pattern: :ref:\`TileMapPattern\<class_TileMapPattern\>\`)
  \|void\|                                                               :ref:\`update_internals\<class_TileMapLayer_method_update_internals\>\`()
  ---------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**changed**() :ref:\`🔗\<class_TileMapLayer_signal_changed\>\`

Emitted when this **TileMapLayer**\'s properties changes. This includes
modified cells, properties, or changes made to its assigned
:ref:\`TileSet\<class_TileSet\>\`.

**Note:** This signal may be emitted very often when batch-modifying a
**TileMapLayer**. Avoid executing complex processing in a connected
function, and consider delaying it to the end of the frame instead (i.e.
calling
:ref:\`Object.call_deferred()\<class_Object_method_call_deferred\>\`).
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DebugVisibilityMode**:
:ref:\`🔗\<enum_TileMapLayer_DebugVisibilityMode\>\`

:ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`
**DEBUG_VISIBILITY_MODE_DEFAULT** = `0`{.docutils .literal}

Hide the collisions or navigation debug shapes in the editor, and use
the debug settings to determine their visibility in game (i.e.
:ref:\`SceneTree.debug_collisions_hint\<class_SceneTree_property_debug_collisions_hint\>\`
or
:ref:\`SceneTree.debug_navigation_hint\<class_SceneTree_property_debug_navigation_hint\>\`).

:ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`
**DEBUG_VISIBILITY_MODE_FORCE_HIDE** = `2`{.docutils .literal}

Always hide the collisions or navigation debug shapes.

:ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`
**DEBUG_VISIBILITY_MODE_FORCE_SHOW** = `1`{.docutils .literal}

Always show the collisions or navigation debug shapes.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collision_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_TileMapLayer_property_collision_enabled\>\`

- \|void\| **set_collision_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collision_enabled**()

Enable or disable collisions.

------------------------------------------------------------------------

:ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`
**collision_visibility_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_TileMapLayer_property_collision_visibility_mode\>\`

- \|void\| **set_collision_visibility_mode**(value:
  :ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`)
- :ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`
  **get_collision_visibility_mode**()

Show or hide the **TileMapLayer**\'s collision shapes. If set to
:ref:\`DEBUG_VISIBILITY_MODE_DEFAULT\<class_TileMapLayer_constant_DEBUG_VISIBILITY_MODE_DEFAULT\>\`,
this depends on the show collision debug settings.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enabled** = `true`{.docutils .literal}
:ref:\`🔗\<class_TileMapLayer_property_enabled\>\`

- \|void\| **set_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_enabled**()

If `false`{.docutils .literal}, disables this **TileMapLayer**
completely (rendering, collision, navigation, scene tiles, etc.)

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **navigation_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_TileMapLayer_property_navigation_enabled\>\`

- \|void\| **set_navigation_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_navigation_enabled**()

If `true`{.docutils .literal}, navigation regions are enabled.

------------------------------------------------------------------------

:ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`
**navigation_visibility_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_TileMapLayer_property_navigation_visibility_mode\>\`

- \|void\| **set_navigation_visibility_mode**(value:
  :ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`)
- :ref:\`DebugVisibilityMode\<enum_TileMapLayer_DebugVisibilityMode\>\`
  **get_navigation_visibility_mode**()

Show or hide the **TileMapLayer**\'s navigation meshes. If set to
:ref:\`DEBUG_VISIBILITY_MODE_DEFAULT\<class_TileMapLayer_constant_DEBUG_VISIBILITY_MODE_DEFAULT\>\`,
this depends on the show navigation debug settings.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **occlusion_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_TileMapLayer_property_occlusion_enabled\>\`

- \|void\| **set_occlusion_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_occlusion_enabled**()

Enable or disable light occlusion.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **physics_quadrant_size** = `16`{.docutils
.literal}
:ref:\`🔗\<class_TileMapLayer_property_physics_quadrant_size\>\`

- \|void\| **set_physics_quadrant_size**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_physics_quadrant_size**()

The **TileMapLayer**\'s physics quadrant size. Within a physics
quadrant, cells with similar physics properties are grouped together and
their collision shapes get merged.
:ref:\`physics_quadrant_size\<class_TileMapLayer_property_physics_quadrant_size\>\`
defines the length of a square\'s side, in the map\'s coordinate system,
that forms the quadrant. Thus, the default quadrant size groups together
`16 * 16 = 256`{.docutils .literal} tiles.

**Note:** As quadrants are created according to the map\'s coordinate
system, the quadrant\'s \"square shape\" might not look like square in
the **TileMapLayer**\'s local coordinate system.

**Note:** This impacts the value returned by
:ref:\`get_coords_for_body_rid()\<class_TileMapLayer_method_get_coords_for_body_rid\>\`.
Higher values will make that function less precise. To get the exact
cell coordinates, you need to set
:ref:\`physics_quadrant_size\<class_TileMapLayer_property_physics_quadrant_size\>\`
to `1`{.docutils .literal}, which disables physics chunking.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rendering_quadrant_size** = `16`{.docutils
.literal}
:ref:\`🔗\<class_TileMapLayer_property_rendering_quadrant_size\>\`

- \|void\| **set_rendering_quadrant_size**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_rendering_quadrant_size**()

The **TileMapLayer**\'s rendering quadrant size. A quadrant is a group
of tiles to be drawn together on a single canvas item, for optimization
purposes.
:ref:\`rendering_quadrant_size\<class_TileMapLayer_property_rendering_quadrant_size\>\`
defines the length of a square\'s side, in the map\'s coordinate system,
that forms the quadrant. Thus, the default quadrant size groups together
`16 * 16 = 256`{.docutils .literal} tiles.

The quadrant size does not apply on a Y-sorted **TileMapLayer**, as
tiles are grouped by Y position instead in that case.

**Note:** As quadrants are created according to the map\'s coordinate
system, the quadrant\'s \"square shape\" might not look like square in
the **TileMapLayer**\'s local coordinate system.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **tile_map_data** =
`PackedByteArray()`{.docutils .literal}
:ref:\`🔗\<class_TileMapLayer_property_tile_map_data\>\`

- \|void\| **set_tile_map_data_from_array**(value:
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
- :ref:\`PackedByteArray\<class_PackedByteArray\>\`
  **get_tile_map_data_as_array**()

The raw tile map data as a byte array.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedByteArray\<class_PackedByteArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`TileSet\<class_TileSet\>\` **tile_set**
:ref:\`🔗\<class_TileMapLayer_property_tile_set\>\`

- \|void\| **set_tile_set**(value: :ref:\`TileSet\<class_TileSet\>\`)
- :ref:\`TileSet\<class_TileSet\>\` **get_tile_set**()

The :ref:\`TileSet\<class_TileSet\>\` used by this layer. The textures,
collisions, and additional behavior of all available tiles are stored
here.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_kinematic_bodies** = `false`{.docutils
.literal}
:ref:\`🔗\<class_TileMapLayer_property_use_kinematic_bodies\>\`

- \|void\| **set_use_kinematic_bodies**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_kinematic_bodies**()

If `true`{.docutils .literal}, this **TileMapLayer** collision shapes
will be instantiated as kinematic bodies. This can be needed for moving
**TileMapLayer** nodes (i.e. moving platforms).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **x_draw_order_reversed** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TileMapLayer_property_x_draw_order_reversed\>\`

- \|void\| **set_x_draw_order_reversed**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_x_draw_order_reversed**()

If
:ref:\`CanvasItem.y_sort_enabled\<class_CanvasItem_property_y_sort_enabled\>\`
is enabled, setting this to `true`{.docutils .literal} will reverse the
order the tiles are drawn on the X-axis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **y_sort_origin** = `0`{.docutils .literal}
:ref:\`🔗\<class_TileMapLayer_property_y_sort_origin\>\`

- \|void\| **set_y_sort_origin**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_y_sort_origin**()

This Y-sort origin value is added to each tile\'s Y-sort origin value.
This allows, for example, to fake a different height level. This can be
useful for top-down view games.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_tile_data_runtime_update**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`, tile_data:
:ref:\`TileData\<class_TileData\>\`) \|virtual\|
:ref:\`🔗\<class_TileMapLayer_private_method__tile_data_runtime_update\>\`

Called with a :ref:\`TileData\<class_TileData\>\` object about to be
used internally by the **TileMapLayer**, allowing its modification at
runtime.

This method is only called if
:ref:\`_use_tile_data_runtime_update()\<class_TileMapLayer_private_method__use_tile_data_runtime_update\>\`
is implemented and returns `true`{.docutils .literal} for the given tile
`coords`{.docutils .literal}.

**Warning:** The `tile_data`{.docutils .literal} object\'s sub-resources
are the same as the one in the TileSet. Modifying them might impact the
whole TileSet. Instead, make sure to duplicate those resources.

**Note:** If the properties of `tile_data`{.docutils .literal} object
should change over time, use
:ref:\`notify_runtime_tile_data_update()\<class_TileMapLayer_method_notify_runtime_tile_data_update\>\`
to notify the **TileMapLayer** it needs an update.

------------------------------------------------------------------------

\|void\| **_update_cells**(coords:
:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\],
forced_cleanup: :ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_TileMapLayer_private_method__update_cells\>\`

Called when this **TileMapLayer**\'s cells need an internal update. This
update may be caused from individual cells being modified or by a change
in the :ref:\`tile_set\<class_TileMapLayer_property_tile_set\>\`
(causing all cells to be queued for an update). The first call to this
function is always for initializing all the **TileMapLayer**\'s cells.
`coords`{.docutils .literal} contains the coordinates of all modified
cells, roughly in the order they were modified.
`forced_cleanup`{.docutils .literal} is `true`{.docutils .literal} when
the **TileMapLayer**\'s internals should be fully cleaned up. This is
the case when:

- The layer is disabled;
- The layer is not visible;
- :ref:\`tile_set\<class_TileMapLayer_property_tile_set\>\` is set to
  `null`{.docutils .literal};
- The node is removed from the tree;
- The node is freed.

Note that any internal update happening while one of these conditions is
verified is considered to be a \"cleanup\". See also
:ref:\`update_internals()\<class_TileMapLayer_method_update_internals\>\`.

**Warning:** Implementing this method may degrade the
**TileMapLayer**\'s performance.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_use_tile_data_runtime_update**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\|
:ref:\`🔗\<class_TileMapLayer_private_method__use_tile_data_runtime_update\>\`

Should return `true`{.docutils .literal} if the tile at coordinates
`coords`{.docutils .literal} requires a runtime update.

**Warning:** Make sure this function only returns `true`{.docutils
.literal} when needed. Any tile processed at runtime without a need for
it will imply a significant performance penalty.

**Note:** If the result of this function should change, use
:ref:\`notify_runtime_tile_data_update()\<class_TileMapLayer_method_notify_runtime_tile_data_update\>\`
to notify the **TileMapLayer** it needs an update.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_TileMapLayer_method_clear\>\`

Clears all cells.

------------------------------------------------------------------------

\|void\| **erase_cell**(coords: :ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_TileMapLayer_method_erase_cell\>\`

Erases the cell at coordinates `coords`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **fix_invalid_tiles**()
:ref:\`🔗\<class_TileMapLayer_method_fix_invalid_tiles\>\`

Clears cells containing tiles that do not exist in the
:ref:\`tile_set\<class_TileMapLayer_property_tile_set\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_cell_alternative_tile**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_cell_alternative_tile\>\`

Returns the tile alternative ID of the cell at coordinates
`coords`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **get_cell_atlas_coords**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_cell_atlas_coords\>\`

Returns the tile atlas coordinates ID of the cell at coordinates
`coords`{.docutils .literal}. Returns [`Vector2i(-1,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-1)`{.docutils .literal}](.pre)
if the cell does not exist.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_cell_source_id**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_cell_source_id\>\`

Returns the tile source ID of the cell at coordinates `coords`{.docutils
.literal}. Returns [`-1`{.docutils .literal}](.pre) if the cell does not
exist.

------------------------------------------------------------------------

:ref:\`TileData\<class_TileData\>\` **get_cell_tile_data**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_cell_tile_data\>\`

Returns the :ref:\`TileData\<class_TileData\>\` object associated with
the given cell, or `null`{.docutils .literal} if the cell does not exist
or is not a :ref:\`TileSetAtlasSource\<class_TileSetAtlasSource\>\`.

``` literal-block

func get_clicked_tile_power():
    var clicked_cell = tile_map_layer.local_to_map(tile_map_layer.get_local_mouse_position())
    var data = tile_map_layer.get_cell_tile_data(clicked_cell)
    if data:
        return data.get_custom_data("power")
    else:
        return 0
```

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **get_coords_for_body_rid**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_coords_for_body_rid\>\`

Returns the coordinates of the physics quadrant (see
:ref:\`physics_quadrant_size\<class_TileMapLayer_property_physics_quadrant_size\>\`)
for given physics body :ref:\`RID\<class_RID\>\`. Such an
:ref:\`RID\<class_RID\>\` can be retrieved from
:ref:\`KinematicCollision2D.get_collider_rid()\<class_KinematicCollision2D_method_get_collider_rid\>\`,
when colliding with a tile.

**Note:** Higher values of
:ref:\`physics_quadrant_size\<class_TileMapLayer_property_physics_quadrant_size\>\`
will make this function less precise. To get the exact cell coordinates,
you need to set
:ref:\`physics_quadrant_size\<class_TileMapLayer_property_physics_quadrant_size\>\`
to `1`{.docutils .literal}, which disables physics chunking.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_navigation_map**() \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_navigation_map\>\`

Returns the :ref:\`RID\<class_RID\>\` of the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` navigation used
by this **TileMapLayer**.

By default this returns the default :ref:\`World2D\<class_World2D\>\`
navigation map, unless a custom map was provided using
:ref:\`set_navigation_map()\<class_TileMapLayer_method_set_navigation_map\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **get_neighbor_cell**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`, neighbor:
:ref:\`CellNeighbor\<enum_TileSet_CellNeighbor\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_neighbor_cell\>\`

Returns the neighboring cell to the one at coordinates
`coords`{.docutils .literal}, identified by the `neighbor`{.docutils
.literal} direction. This method takes into account the different
layouts a TileMap can take.

------------------------------------------------------------------------

:ref:\`TileMapPattern\<class_TileMapPattern\>\`
**get_pattern**(coords_array:
:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\])
:ref:\`🔗\<class_TileMapLayer_method_get_pattern\>\`

Creates and returns a new
:ref:\`TileMapPattern\<class_TileMapPattern\>\` from the given array of
cells. See also
:ref:\`set_pattern()\<class_TileMapLayer_method_set_pattern\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**get_surrounding_cells**(coords: :ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_TileMapLayer_method_get_surrounding_cells\>\`

Returns the list of all neighboring cells to the one at
`coords`{.docutils .literal}. Any neighboring cell is one that is
touching edges, so for a square cell 4 cells would be returned, for a
hexagon 6 cells are returned.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**get_used_cells**() \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_used_cells\>\`

Returns a :ref:\`Vector2i\<class_Vector2i\>\` array with the positions
of all cells containing a tile. A cell is considered empty if its source
identifier equals [`-1`{.docutils .literal}](.pre), its atlas coordinate
identifier is [`Vector2(-1,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-1)`{.docutils .literal}](.pre) and its alternative
identifier is [`-1`{.docutils .literal}](.pre).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**get_used_cells_by_id**(source_id: :ref:\`int\<class_int\>\` = -1,
atlas_coords: :ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(-1, -1),
alternative_tile: :ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_used_cells_by_id\>\`

Returns a :ref:\`Vector2i\<class_Vector2i\>\` array with the positions
of all cells containing a tile. Tiles may be filtered according to their
source (`source_id`{.docutils .literal}), their atlas coordinates
(`atlas_coords`{.docutils .literal}), or alternative id
(`alternative_tile`{.docutils .literal}).

If a parameter has its value set to the default one, this parameter is
not used to filter a cell. Thus, if all parameters have their respective
default values, this method returns the same result as
:ref:\`get_used_cells()\<class_TileMapLayer_method_get_used_cells\>\`.

A cell is considered empty if its source identifier equals
[`-1`{.docutils .literal}](.pre), its atlas coordinate identifier is
[`Vector2(-1,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-1)`{.docutils .literal}](.pre) and its alternative
identifier is [`-1`{.docutils .literal}](.pre).

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **get_used_rect**() \|const\|
:ref:\`🔗\<class_TileMapLayer_method_get_used_rect\>\`

Returns a rectangle enclosing the used (non-empty) tiles of the map.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_body_rid**(body:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_has_body_rid\>\`

Returns whether the provided `body`{.docutils .literal}
:ref:\`RID\<class_RID\>\` belongs to one of this **TileMapLayer**\'s
cells.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_cell_flipped_h**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_is_cell_flipped_h\>\`

Returns `true`{.docutils .literal} if the cell at coordinates
`coords`{.docutils .literal} is flipped horizontally. The result is
valid only for atlas sources.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_cell_flipped_v**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_is_cell_flipped_v\>\`

Returns `true`{.docutils .literal} if the cell at coordinates
`coords`{.docutils .literal} is flipped vertically. The result is valid
only for atlas sources.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_cell_transposed**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_is_cell_transposed\>\`

Returns `true`{.docutils .literal} if the cell at coordinates
`coords`{.docutils .literal} is transposed. The result is valid only for
atlas sources.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **local_to_map**(local_position:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_local_to_map\>\`

Returns the map coordinates of the cell containing the given
`local_position`{.docutils .literal}. If `local_position`{.docutils
.literal} is in global coordinates, consider using
:ref:\`Node2D.to_local()\<class_Node2D_method_to_local\>\` before
passing it to this method. See also
:ref:\`map_to_local()\<class_TileMapLayer_method_map_to_local\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **map_pattern**(position_in_tilemap:
:ref:\`Vector2i\<class_Vector2i\>\`, coords_in_pattern:
:ref:\`Vector2i\<class_Vector2i\>\`, pattern:
:ref:\`TileMapPattern\<class_TileMapPattern\>\`)
:ref:\`🔗\<class_TileMapLayer_method_map_pattern\>\`

Returns for the given coordinates `coords_in_pattern`{.docutils
.literal} in a :ref:\`TileMapPattern\<class_TileMapPattern\>\` the
corresponding cell coordinates if the pattern was pasted at the
`position_in_tilemap`{.docutils .literal} coordinates (see
:ref:\`set_pattern()\<class_TileMapLayer_method_set_pattern\>\`). This
mapping is required as in half-offset tile shapes, the mapping might not
work by calculating `position_in_tile_map + coords_in_pattern`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **map_to_local**(map_position:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapLayer_method_map_to_local\>\`

Returns the centered position of a cell in the **TileMapLayer**\'s local
coordinate space. To convert the returned value into global coordinates,
use :ref:\`Node2D.to_global()\<class_Node2D_method_to_global\>\`. See
also :ref:\`local_to_map()\<class_TileMapLayer_method_local_to_map\>\`.

**Note:** This may not correspond to the visual position of the tile,
i.e. it ignores the
:ref:\`TileData.texture_origin\<class_TileData_property_texture_origin\>\`
property of individual tiles.

------------------------------------------------------------------------

\|void\| **notify_runtime_tile_data_update**()
:ref:\`🔗\<class_TileMapLayer_method_notify_runtime_tile_data_update\>\`

Notifies the **TileMapLayer** node that calls to
:ref:\`_use_tile_data_runtime_update()\<class_TileMapLayer_private_method__use_tile_data_runtime_update\>\`
or
:ref:\`_tile_data_runtime_update()\<class_TileMapLayer_private_method__tile_data_runtime_update\>\`
will lead to different results. This will thus trigger a
**TileMapLayer** update.

**Warning:** Updating the **TileMapLayer** is computationally expensive
and may impact performance. Try to limit the number of calls to this
function to avoid unnecessary update.

**Note:** This does not trigger a direct update of the **TileMapLayer**,
the update will be done at the end of the frame as usual (unless you
call
:ref:\`update_internals()\<class_TileMapLayer_method_update_internals\>\`).

------------------------------------------------------------------------

\|void\| **set_cell**(coords: :ref:\`Vector2i\<class_Vector2i\>\`,
source_id: :ref:\`int\<class_int\>\` = -1, atlas_coords:
:ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(-1, -1),
alternative_tile: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_TileMapLayer_method_set_cell\>\`

Sets the tile identifiers for the cell at coordinates `coords`{.docutils
.literal}. Each tile of the :ref:\`TileSet\<class_TileSet\>\` is
identified using three parts:

- The source identifier `source_id`{.docutils .literal} identifies a
  :ref:\`TileSetSource\<class_TileSetSource\>\` identifier. See
  :ref:\`TileSet.set_source_id()\<class_TileSet_method_set_source_id\>\`,
- The atlas coordinate identifier `atlas_coords`{.docutils .literal}
  identifies a tile coordinates in the atlas (if the source is a
  :ref:\`TileSetAtlasSource\<class_TileSetAtlasSource\>\`). For
  :ref:\`TileSetScenesCollectionSource\<class_TileSetScenesCollectionSource\>\`
  it should always be `Vector2i(0, 0)`{.docutils .literal},
- The alternative tile identifier `alternative_tile`{.docutils .literal}
  identifies a tile alternative in the atlas (if the source is a
  :ref:\`TileSetAtlasSource\<class_TileSetAtlasSource\>\`), and the
  scene for a
  :ref:\`TileSetScenesCollectionSource\<class_TileSetScenesCollectionSource\>\`.

If `source_id`{.docutils .literal} is set to [`-1`{.docutils
.literal}](.pre), `atlas_coords`{.docutils .literal} to
[`Vector2i(-1,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-1)`{.docutils .literal}](.pre), or
`alternative_tile`{.docutils .literal} to [`-1`{.docutils
.literal}](.pre), the cell will be erased. An erased cell gets **all**
its identifiers automatically set to their respective invalid values,
namely [`-1`{.docutils .literal}](.pre), [`Vector2i(-1,`{.docutils
.literal}](.pre)` `{.docutils .literal}[`-1)`{.docutils .literal}](.pre)
and [`-1`{.docutils .literal}](.pre).

------------------------------------------------------------------------

\|void\| **set_cells_terrain_connect**(cells:
:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\],
terrain_set: :ref:\`int\<class_int\>\`, terrain:
:ref:\`int\<class_int\>\`, ignore_empty_terrains:
:ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_TileMapLayer_method_set_cells_terrain_connect\>\`

Update all the cells in the `cells`{.docutils .literal} coordinates
array so that they use the given `terrain`{.docutils .literal} for the
given `terrain_set`{.docutils .literal}. If an updated cell has the same
terrain as one of its neighboring cells, this function tries to join the
two. This function might update neighboring tiles if needed to create
correct terrain transitions.

If `ignore_empty_terrains`{.docutils .literal} is `true`{.docutils
.literal}, empty terrains will be ignored when trying to find the best
fitting tile for the given terrain constraints.

**Note:** To work correctly, this method requires the
**TileMapLayer**\'s TileSet to have terrains set up with all required
terrain combinations. Otherwise, it may produce unexpected results.

------------------------------------------------------------------------

\|void\| **set_cells_terrain_path**(path:
:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\],
terrain_set: :ref:\`int\<class_int\>\`, terrain:
:ref:\`int\<class_int\>\`, ignore_empty_terrains:
:ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_TileMapLayer_method_set_cells_terrain_path\>\`

Update all the cells in the `path`{.docutils .literal} coordinates array
so that they use the given `terrain`{.docutils .literal} for the given
`terrain_set`{.docutils .literal}. The function will also connect two
successive cell in the path with the same terrain. This function might
update neighboring tiles if needed to create correct terrain
transitions.

If `ignore_empty_terrains`{.docutils .literal} is `true`{.docutils
.literal}, empty terrains will be ignored when trying to find the best
fitting tile for the given terrain constraints.

**Note:** To work correctly, this method requires the
**TileMapLayer**\'s TileSet to have terrains set up with all required
terrain combinations. Otherwise, it may produce unexpected results.

------------------------------------------------------------------------

\|void\| **set_navigation_map**(map: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TileMapLayer_method_set_navigation_map\>\`

Sets a custom `map`{.docutils .literal} as a
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` navigation map.
If not set, uses the default :ref:\`World2D\<class_World2D\>\`
navigation map instead.

------------------------------------------------------------------------

\|void\| **set_pattern**(position: :ref:\`Vector2i\<class_Vector2i\>\`,
pattern: :ref:\`TileMapPattern\<class_TileMapPattern\>\`)
:ref:\`🔗\<class_TileMapLayer_method_set_pattern\>\`

Pastes the :ref:\`TileMapPattern\<class_TileMapPattern\>\` at the given
`position`{.docutils .literal} in the tile map. See also
:ref:\`get_pattern()\<class_TileMapLayer_method_get_pattern\>\`.

------------------------------------------------------------------------

\|void\| **update_internals**()
:ref:\`🔗\<class_TileMapLayer_method_update_internals\>\`

Triggers a direct update of the **TileMapLayer**. Usually, calling this
function is not needed, as **TileMapLayer** node updates automatically
when one of its properties or cells is modified.

However, for performance reasons, those updates are batched and delayed
to the end of the frame. Calling this function will force the
**TileMapLayer** to update right away instead.

**Warning:** Updating the **TileMapLayer** is computationally expensive
and may impact performance. Try to limit the number of updates and how
many tiles they impact.
:::
:::::::::::
::::::::::::
