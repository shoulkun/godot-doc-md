::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#navigationpolygon .section}
[]{#class-navigationpolygon}

# NavigationPolygon

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 2D navigation mesh that describes a traversable surface for
pathfinding.

::: {#description .classref-introduction-group .section}
## Description

A navigation mesh can be created either by baking it with the help of
the :ref:\`NavigationServer2D\<class_NavigationServer2D\>\`, or by
adding vertices and convex polygon indices arrays manually.

To bake a navigation mesh at least one outline needs to be added that
defines the outer bounds of the baked area.

Adding vertices and polygon indices manually.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using NavigationMeshes
  \<../tutorials/navigation/navigation_using_navigationmeshes\>\`
- [Navigation Polygon 2D
  Demo](https://godotengine.org/asset-library/asset/2722){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------- -------------------------------------------------------------------
  :ref:\`float\<class_float\>\`                                                :ref:\`agent_radius\<class_NavigationPolygon_property_agent_radius\>\`                               `10.0`{.docutils .literal}
  :ref:\`Rect2\<class_Rect2\>\`                                                :ref:\`baking_rect\<class_NavigationPolygon_property_baking_rect\>\`                                 `Rect2(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                            :ref:\`baking_rect_offset\<class_NavigationPolygon_property_baking_rect_offset\>\`                   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                :ref:\`border_size\<class_NavigationPolygon_property_border_size\>\`                                 `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                :ref:\`cell_size\<class_NavigationPolygon_property_cell_size\>\`                                     `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                    :ref:\`parsed_collision_mask\<class_NavigationPolygon_property_parsed_collision_mask\>\`             `4294967295`{.docutils .literal}
  :ref:\`ParsedGeometryType\<enum_NavigationPolygon_ParsedGeometryType\>\`     :ref:\`parsed_geometry_type\<class_NavigationPolygon_property_parsed_geometry_type\>\`               `2`{.docutils .literal}
  :ref:\`SamplePartitionType\<enum_NavigationPolygon_SamplePartitionType\>\`   :ref:\`sample_partition_type\<class_NavigationPolygon_property_sample_partition_type\>\`             `0`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`                                      :ref:\`source_geometry_group_name\<class_NavigationPolygon_property_source_geometry_group_name\>\`   `&"navigation_polygon_source_geometry_group"`{.docutils .literal}
  :ref:\`SourceGeometryMode\<enum_NavigationPolygon_SourceGeometryMode\>\`     :ref:\`source_geometry_mode\<class_NavigationPolygon_property_source_geometry_mode\>\`               `0`{.docutils .literal}
  ---------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------- -------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                  :ref:\`add_outline\<class_NavigationPolygon_method_add_outline\>\`(outline: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  \|void\|                                                  :ref:\`add_outline_at_index\<class_NavigationPolygon_method_add_outline_at_index\>\`(outline: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, index: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`add_polygon\<class_NavigationPolygon_method_add_polygon\>\`(polygon: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
  \|void\|                                                  :ref:\`clear\<class_NavigationPolygon_method_clear\>\`()
  \|void\|                                                  :ref:\`clear_outlines\<class_NavigationPolygon_method_clear_outlines\>\`()
  \|void\|                                                  :ref:\`clear_polygons\<class_NavigationPolygon_method_clear_polygons\>\`()
  :ref:\`NavigationMesh\<class_NavigationMesh\>\`           :ref:\`get_navigation_mesh\<class_NavigationPolygon_method_get_navigation_mesh\>\`()
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`get_outline\<class_NavigationPolygon_method_get_outline\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_outline_count\<class_NavigationPolygon_method_get_outline_count\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`get_parsed_collision_mask_value\<class_NavigationPolygon_method_get_parsed_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`get_polygon\<class_NavigationPolygon_method_get_polygon\>\`(idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`get_polygon_count\<class_NavigationPolygon_method_get_polygon_count\>\`() \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`get_vertices\<class_NavigationPolygon_method_get_vertices\>\`() \|const\|
  \|void\|                                                  :ref:\`make_polygons_from_outlines\<class_NavigationPolygon_method_make_polygons_from_outlines\>\`()
  \|void\|                                                  :ref:\`remove_outline\<class_NavigationPolygon_method_remove_outline\>\`(idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`set_outline\<class_NavigationPolygon_method_set_outline\>\`(idx: :ref:\`int\<class_int\>\`, outline: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  \|void\|                                                  :ref:\`set_parsed_collision_mask_value\<class_NavigationPolygon_method_set_parsed_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                  :ref:\`set_vertices\<class_NavigationPolygon_method_set_vertices\>\`(vertices: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  --------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **SamplePartitionType**:
:ref:\`🔗\<enum_NavigationPolygon_SamplePartitionType\>\`

:ref:\`SamplePartitionType\<enum_NavigationPolygon_SamplePartitionType\>\`
**SAMPLE_PARTITION_CONVEX_PARTITION** = `0`{.docutils .literal}

Convex partitioning that results in a navigation mesh with convex
polygons.

:ref:\`SamplePartitionType\<enum_NavigationPolygon_SamplePartitionType\>\`
**SAMPLE_PARTITION_TRIANGULATE** = `1`{.docutils .literal}

Triangulation partitioning that results in a navigation mesh with
triangle polygons.

:ref:\`SamplePartitionType\<enum_NavigationPolygon_SamplePartitionType\>\`
**SAMPLE_PARTITION_MAX** = `2`{.docutils .literal}

Represents the size of the
:ref:\`SamplePartitionType\<enum_NavigationPolygon_SamplePartitionType\>\`
enum.

------------------------------------------------------------------------

enum **ParsedGeometryType**:
:ref:\`🔗\<enum_NavigationPolygon_ParsedGeometryType\>\`

:ref:\`ParsedGeometryType\<enum_NavigationPolygon_ParsedGeometryType\>\`
**PARSED_GEOMETRY_MESH_INSTANCES** = `0`{.docutils .literal}

Parses mesh instances as obstruction geometry. This includes
:ref:\`Polygon2D\<class_Polygon2D\>\`,
:ref:\`MeshInstance2D\<class_MeshInstance2D\>\`,
:ref:\`MultiMeshInstance2D\<class_MultiMeshInstance2D\>\`, and
:ref:\`TileMap\<class_TileMap\>\` nodes.

Meshes are only parsed when they use a 2D vertices surface format.

:ref:\`ParsedGeometryType\<enum_NavigationPolygon_ParsedGeometryType\>\`
**PARSED_GEOMETRY_STATIC_COLLIDERS** = `1`{.docutils .literal}

Parses :ref:\`StaticBody2D\<class_StaticBody2D\>\` and
:ref:\`TileMap\<class_TileMap\>\` colliders as obstruction geometry. The
collider should be in any of the layers specified by
:ref:\`parsed_collision_mask\<class_NavigationPolygon_property_parsed_collision_mask\>\`.

:ref:\`ParsedGeometryType\<enum_NavigationPolygon_ParsedGeometryType\>\`
**PARSED_GEOMETRY_BOTH** = `2`{.docutils .literal}

Both
:ref:\`PARSED_GEOMETRY_MESH_INSTANCES\<class_NavigationPolygon_constant_PARSED_GEOMETRY_MESH_INSTANCES\>\`
and
:ref:\`PARSED_GEOMETRY_STATIC_COLLIDERS\<class_NavigationPolygon_constant_PARSED_GEOMETRY_STATIC_COLLIDERS\>\`.

:ref:\`ParsedGeometryType\<enum_NavigationPolygon_ParsedGeometryType\>\`
**PARSED_GEOMETRY_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`ParsedGeometryType\<enum_NavigationPolygon_ParsedGeometryType\>\`
enum.

------------------------------------------------------------------------

enum **SourceGeometryMode**:
:ref:\`🔗\<enum_NavigationPolygon_SourceGeometryMode\>\`

:ref:\`SourceGeometryMode\<enum_NavigationPolygon_SourceGeometryMode\>\`
**SOURCE_GEOMETRY_ROOT_NODE_CHILDREN** = `0`{.docutils .literal}

Scans the child nodes of the root node recursively for geometry.

:ref:\`SourceGeometryMode\<enum_NavigationPolygon_SourceGeometryMode\>\`
**SOURCE_GEOMETRY_GROUPS_WITH_CHILDREN** = `1`{.docutils .literal}

Scans nodes in a group and their child nodes recursively for geometry.
The group is specified by
:ref:\`source_geometry_group_name\<class_NavigationPolygon_property_source_geometry_group_name\>\`.

:ref:\`SourceGeometryMode\<enum_NavigationPolygon_SourceGeometryMode\>\`
**SOURCE_GEOMETRY_GROUPS_EXPLICIT** = `2`{.docutils .literal}

Uses nodes in a group for geometry. The group is specified by
:ref:\`source_geometry_group_name\<class_NavigationPolygon_property_source_geometry_group_name\>\`.

:ref:\`SourceGeometryMode\<enum_NavigationPolygon_SourceGeometryMode\>\`
**SOURCE_GEOMETRY_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`SourceGeometryMode\<enum_NavigationPolygon_SourceGeometryMode\>\`
enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **agent_radius** = `10.0`{.docutils
.literal} :ref:\`🔗\<class_NavigationPolygon_property_agent_radius\>\`

- \|void\| **set_agent_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_agent_radius**()

The distance to erode/shrink the walkable surface when baking the
navigation mesh.

**Note:** The radius must be equal or higher than `0.0`{.docutils
.literal}. If the radius is `0.0`{.docutils .literal}, it won\'t be
possible to fix invalid outline overlaps and other precision errors
during the baking process. As a result, some obstacles may be excluded
incorrectly from the final navigation mesh, or may delete the navigation
mesh\'s polygons.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **baking_rect** =
`Rect2(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_NavigationPolygon_property_baking_rect\>\`

- \|void\| **set_baking_rect**(value: :ref:\`Rect2\<class_Rect2\>\`)
- :ref:\`Rect2\<class_Rect2\>\` **get_baking_rect**()

If the baking :ref:\`Rect2\<class_Rect2\>\` has an area the navigation
mesh baking will be restricted to its enclosing area.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **baking_rect_offset** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_NavigationPolygon_property_baking_rect_offset\>\`

- \|void\| **set_baking_rect_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_baking_rect_offset**()

The position offset applied to the
:ref:\`baking_rect\<class_NavigationPolygon_property_baking_rect\>\`
:ref:\`Rect2\<class_Rect2\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **border_size** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_NavigationPolygon_property_border_size\>\`

- \|void\| **set_border_size**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_border_size**()

The size of the non-navigable border around the bake bounding area
defined by the
:ref:\`baking_rect\<class_NavigationPolygon_property_baking_rect\>\`
:ref:\`Rect2\<class_Rect2\>\`.

In conjunction with the
:ref:\`baking_rect\<class_NavigationPolygon_property_baking_rect\>\` the
border size can be used to bake tile aligned navigation meshes without
the tile edges being shrunk by
:ref:\`agent_radius\<class_NavigationPolygon_property_agent_radius\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cell_size** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationPolygon_property_cell_size\>\`

- \|void\| **set_cell_size**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_cell_size**()

The cell size used to rasterize the navigation mesh vertices. Must match
with the cell size on the navigation map.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **parsed_collision_mask** =
`4294967295`{.docutils .literal}
:ref:\`🔗\<class_NavigationPolygon_property_parsed_collision_mask\>\`

- \|void\| **set_parsed_collision_mask**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_parsed_collision_mask**()

The physics layers to scan for static colliders.

Only used when
:ref:\`parsed_geometry_type\<class_NavigationPolygon_property_parsed_geometry_type\>\`
is
:ref:\`PARSED_GEOMETRY_STATIC_COLLIDERS\<class_NavigationPolygon_constant_PARSED_GEOMETRY_STATIC_COLLIDERS\>\`
or
:ref:\`PARSED_GEOMETRY_BOTH\<class_NavigationPolygon_constant_PARSED_GEOMETRY_BOTH\>\`.

------------------------------------------------------------------------

:ref:\`ParsedGeometryType\<enum_NavigationPolygon_ParsedGeometryType\>\`
**parsed_geometry_type** = `2`{.docutils .literal}
:ref:\`🔗\<class_NavigationPolygon_property_parsed_geometry_type\>\`

- \|void\| **set_parsed_geometry_type**(value:
  :ref:\`ParsedGeometryType\<enum_NavigationPolygon_ParsedGeometryType\>\`)
- :ref:\`ParsedGeometryType\<enum_NavigationPolygon_ParsedGeometryType\>\`
  **get_parsed_geometry_type**()

Determines which type of nodes will be parsed as geometry.

------------------------------------------------------------------------

:ref:\`SamplePartitionType\<enum_NavigationPolygon_SamplePartitionType\>\`
**sample_partition_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_NavigationPolygon_property_sample_partition_type\>\`

- \|void\| **set_sample_partition_type**(value:
  :ref:\`SamplePartitionType\<enum_NavigationPolygon_SamplePartitionType\>\`)
- :ref:\`SamplePartitionType\<enum_NavigationPolygon_SamplePartitionType\>\`
  **get_sample_partition_type**()

Partitioning algorithm for creating the navigation mesh polys.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **source_geometry_group_name** =
`&"navigation_polygon_source_geometry_group"`{.docutils .literal}
:ref:\`🔗\<class_NavigationPolygon_property_source_geometry_group_name\>\`

- \|void\| **set_source_geometry_group_name**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\`
  **get_source_geometry_group_name**()

The group name of nodes that should be parsed for baking source
geometry.

Only used when
:ref:\`source_geometry_mode\<class_NavigationPolygon_property_source_geometry_mode\>\`
is
:ref:\`SOURCE_GEOMETRY_GROUPS_WITH_CHILDREN\<class_NavigationPolygon_constant_SOURCE_GEOMETRY_GROUPS_WITH_CHILDREN\>\`
or
:ref:\`SOURCE_GEOMETRY_GROUPS_EXPLICIT\<class_NavigationPolygon_constant_SOURCE_GEOMETRY_GROUPS_EXPLICIT\>\`.

------------------------------------------------------------------------

:ref:\`SourceGeometryMode\<enum_NavigationPolygon_SourceGeometryMode\>\`
**source_geometry_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_NavigationPolygon_property_source_geometry_mode\>\`

- \|void\| **set_source_geometry_mode**(value:
  :ref:\`SourceGeometryMode\<enum_NavigationPolygon_SourceGeometryMode\>\`)
- :ref:\`SourceGeometryMode\<enum_NavigationPolygon_SourceGeometryMode\>\`
  **get_source_geometry_mode**()

The source of the geometry used when baking.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_outline**(outline:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_NavigationPolygon_method_add_outline\>\`

Appends a :ref:\`PackedVector2Array\<class_PackedVector2Array\>\` that
contains the vertices of an outline to the internal array that contains
all the outlines.

------------------------------------------------------------------------

\|void\| **add_outline_at_index**(outline:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_NavigationPolygon_method_add_outline_at_index\>\`

Adds a :ref:\`PackedVector2Array\<class_PackedVector2Array\>\` that
contains the vertices of an outline to the internal array that contains
all the outlines at a fixed position.

------------------------------------------------------------------------

\|void\| **add_polygon**(polygon:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
:ref:\`🔗\<class_NavigationPolygon_method_add_polygon\>\`

Adds a polygon using the indices of the vertices you get when calling
:ref:\`get_vertices()\<class_NavigationPolygon_method_get_vertices\>\`.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_NavigationPolygon_method_clear\>\`

Clears the internal arrays for vertices and polygon indices.

------------------------------------------------------------------------

\|void\| **clear_outlines**()
:ref:\`🔗\<class_NavigationPolygon_method_clear_outlines\>\`

Clears the array of the outlines, but it doesn\'t clear the vertices and
the polygons that were created by them.

------------------------------------------------------------------------

\|void\| **clear_polygons**()
:ref:\`🔗\<class_NavigationPolygon_method_clear_polygons\>\`

Clears the array of polygons, but it doesn\'t clear the array of
outlines and vertices.

------------------------------------------------------------------------

:ref:\`NavigationMesh\<class_NavigationMesh\>\`
**get_navigation_mesh**()
:ref:\`🔗\<class_NavigationPolygon_method_get_navigation_mesh\>\`

Returns the :ref:\`NavigationMesh\<class_NavigationMesh\>\` resulting
from this navigation polygon. This navigation mesh can be used to update
the navigation mesh of a region with the
:ref:\`NavigationServer3D.region_set_navigation_mesh()\<class_NavigationServer3D_method_region_set_navigation_mesh\>\`
API directly.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_outline**(idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NavigationPolygon_method_get_outline\>\`

Returns a :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
containing the vertices of an outline that was created in the editor or
by script.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_outline_count**() \|const\|
:ref:\`🔗\<class_NavigationPolygon_method_get_outline_count\>\`

Returns the number of outlines that were created in the editor or by
script.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**get_parsed_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NavigationPolygon_method_get_parsed_collision_mask_value\>\`

Returns whether or not the specified layer of the
:ref:\`parsed_collision_mask\<class_NavigationPolygon_property_parsed_collision_mask\>\`
is enabled, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **get_polygon**(idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_NavigationPolygon_method_get_polygon\>\`

Returns a :ref:\`PackedInt32Array\<class_PackedInt32Array\>\` containing
the indices of the vertices of a created polygon.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_polygon_count**() \|const\|
:ref:\`🔗\<class_NavigationPolygon_method_get_polygon_count\>\`

Returns the count of all polygons.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_vertices**() \|const\|
:ref:\`🔗\<class_NavigationPolygon_method_get_vertices\>\`

Returns a :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
containing all the vertices being used to create the polygons.

------------------------------------------------------------------------

\|void\| **make_polygons_from_outlines**()
:ref:\`🔗\<class_NavigationPolygon_method_make_polygons_from_outlines\>\`

**Deprecated:** Use
:ref:\`NavigationServer2D.parse_source_geometry_data()\<class_NavigationServer2D_method_parse_source_geometry_data\>\`
and
:ref:\`NavigationServer2D.bake_from_source_geometry_data()\<class_NavigationServer2D_method_bake_from_source_geometry_data\>\`
instead.

Creates polygons from the outlines added in the editor or by script.

------------------------------------------------------------------------

\|void\| **remove_outline**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_NavigationPolygon_method_remove_outline\>\`

Removes an outline created in the editor or by script. You have to call
:ref:\`make_polygons_from_outlines()\<class_NavigationPolygon_method_make_polygons_from_outlines\>\`
for the polygons to update.

------------------------------------------------------------------------

\|void\| **set_outline**(idx: :ref:\`int\<class_int\>\`, outline:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_NavigationPolygon_method_set_outline\>\`

Changes an outline created in the editor or by script. You have to call
:ref:\`make_polygons_from_outlines()\<class_NavigationPolygon_method_make_polygons_from_outlines\>\`
for the polygons to update.

------------------------------------------------------------------------

\|void\| **set_parsed_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NavigationPolygon_method_set_parsed_collision_mask_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`parsed_collision_mask\<class_NavigationPolygon_property_parsed_collision_mask\>\`,
given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

\|void\| **set_vertices**(vertices:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_NavigationPolygon_method_set_vertices\>\`

Sets the vertices that can be then indexed to create polygons with the
:ref:\`add_polygon()\<class_NavigationPolygon_method_add_polygon\>\`
method.
:::
::::::::::
:::::::::::
