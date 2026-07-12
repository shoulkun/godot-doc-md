github_url
:   hide

# NavigationPolygon {#class_NavigationPolygon}

**Experimental:** This class may be changed or removed in future versions.

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A 2D navigation mesh that describes a traversable surface for pathfinding.

## Description

A navigation mesh can be created either by baking it with the help of the [NavigationServer2D](#class_NavigationServer2D), or by adding vertices and convex polygon indices arrays manually.

To bake a navigation mesh at least one outline needs to be added that defines the outer bounds of the baked area.

``` gdscript
var new_navigation_mesh = NavigationPolygon.new()
var bounding_outline = PackedVector2Array([Vector2(0, 0), Vector2(0, 50), Vector2(50, 50), Vector2(50, 0)])
new_navigation_mesh.add_outline(bounding_outline)
NavigationServer2D.bake_from_source_geometry_data(new_navigation_mesh, NavigationMeshSourceGeometryData2D.new());
$NavigationRegion2D.navigation_polygon = new_navigation_mesh
```

``` csharp
var newNavigationMesh = new NavigationPolygon();
Vector2[] boundingOutline = [new Vector2(0, 0), new Vector2(0, 50), new Vector2(50, 50), new Vector2(50, 0)];
newNavigationMesh.AddOutline(boundingOutline);
NavigationServer2D.BakeFromSourceGeometryData(newNavigationMesh, new NavigationMeshSourceGeometryData2D());
GetNode<NavigationRegion2D>("NavigationRegion2D").NavigationPolygon = newNavigationMesh;
```

Adding vertices and polygon indices manually.

``` gdscript
var new_navigation_mesh = NavigationPolygon.new()
var new_vertices = PackedVector2Array([Vector2(0, 0), Vector2(0, 50), Vector2(50, 50), Vector2(50, 0)])
new_navigation_mesh.vertices = new_vertices
var new_polygon_indices = PackedInt32Array([0, 1, 2, 3])
new_navigation_mesh.add_polygon(new_polygon_indices)
$NavigationRegion2D.navigation_polygon = new_navigation_mesh
```

``` csharp
var newNavigationMesh = new NavigationPolygon();
Vector2[] newVertices = [new Vector2(0, 0), new Vector2(0, 50), new Vector2(50, 50), new Vector2(50, 0)];
newNavigationMesh.Vertices = newVertices;
int[] newPolygonIndices = [0, 1, 2, 3];
newNavigationMesh.AddPolygon(newPolygonIndices);
GetNode<NavigationRegion2D>("NavigationRegion2D").NavigationPolygon = newNavigationMesh;
```

## Tutorials

- [Using NavigationMeshes](tutorials/navigation/navigation_using_navigationmeshes.md)
- [Navigation Polygon 2D Demo](https://godotengine.org/asset-library/asset/2722)

## Properties

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_NavigationPolygon_SamplePartitionType}
:::

enum **SamplePartitionType**: [🔗](#enum_NavigationPolygon_SamplePartitionType)

::: {#class_NavigationPolygon_constant_SAMPLE_PARTITION_CONVEX_PARTITION}
:::

[SamplePartitionType](#enum_NavigationPolygon_SamplePartitionType) **SAMPLE_PARTITION_CONVEX_PARTITION** = `0`

Convex partitioning that results in a navigation mesh with convex polygons.

::: {#class_NavigationPolygon_constant_SAMPLE_PARTITION_TRIANGULATE}
:::

[SamplePartitionType](#enum_NavigationPolygon_SamplePartitionType) **SAMPLE_PARTITION_TRIANGULATE** = `1`

Triangulation partitioning that results in a navigation mesh with triangle polygons.

::: {#class_NavigationPolygon_constant_SAMPLE_PARTITION_MAX}
:::

[SamplePartitionType](#enum_NavigationPolygon_SamplePartitionType) **SAMPLE_PARTITION_MAX** = `2`

Represents the size of the [SamplePartitionType](#enum_NavigationPolygon_SamplePartitionType) enum.

------------------------------------------------------------------------

::: {#enum_NavigationPolygon_ParsedGeometryType}
:::

enum **ParsedGeometryType**: [🔗](#enum_NavigationPolygon_ParsedGeometryType)

::: {#class_NavigationPolygon_constant_PARSED_GEOMETRY_MESH_INSTANCES}
:::

[ParsedGeometryType](#enum_NavigationPolygon_ParsedGeometryType) **PARSED_GEOMETRY_MESH_INSTANCES** = `0`

Parses mesh instances as obstruction geometry. This includes [Polygon2D](#class_Polygon2D), [MeshInstance2D](#class_MeshInstance2D), [MultiMeshInstance2D](#class_MultiMeshInstance2D), and [TileMap](#class_TileMap) nodes.

Meshes are only parsed when they use a 2D vertices surface format.

::: {#class_NavigationPolygon_constant_PARSED_GEOMETRY_STATIC_COLLIDERS}
:::

[ParsedGeometryType](#enum_NavigationPolygon_ParsedGeometryType) **PARSED_GEOMETRY_STATIC_COLLIDERS** = `1`

Parses [StaticBody2D](#class_StaticBody2D) and [TileMap](#class_TileMap) colliders as obstruction geometry. The collider should be in any of the layers specified by [parsed_collision_mask](#class_NavigationPolygon_property_parsed_collision_mask).

::: {#class_NavigationPolygon_constant_PARSED_GEOMETRY_BOTH}
:::

[ParsedGeometryType](#enum_NavigationPolygon_ParsedGeometryType) **PARSED_GEOMETRY_BOTH** = `2`

Both [PARSED_GEOMETRY_MESH_INSTANCES](#class_NavigationPolygon_constant_PARSED_GEOMETRY_MESH_INSTANCES) and [PARSED_GEOMETRY_STATIC_COLLIDERS](#class_NavigationPolygon_constant_PARSED_GEOMETRY_STATIC_COLLIDERS).

::: {#class_NavigationPolygon_constant_PARSED_GEOMETRY_MAX}
:::

[ParsedGeometryType](#enum_NavigationPolygon_ParsedGeometryType) **PARSED_GEOMETRY_MAX** = `3`

Represents the size of the [ParsedGeometryType](#enum_NavigationPolygon_ParsedGeometryType) enum.

------------------------------------------------------------------------

::: {#enum_NavigationPolygon_SourceGeometryMode}
:::

enum **SourceGeometryMode**: [🔗](#enum_NavigationPolygon_SourceGeometryMode)

::: {#class_NavigationPolygon_constant_SOURCE_GEOMETRY_ROOT_NODE_CHILDREN}
:::

[SourceGeometryMode](#enum_NavigationPolygon_SourceGeometryMode) **SOURCE_GEOMETRY_ROOT_NODE_CHILDREN** = `0`

Scans the child nodes of the root node recursively for geometry.

::: {#class_NavigationPolygon_constant_SOURCE_GEOMETRY_GROUPS_WITH_CHILDREN}
:::

[SourceGeometryMode](#enum_NavigationPolygon_SourceGeometryMode) **SOURCE_GEOMETRY_GROUPS_WITH_CHILDREN** = `1`

Scans nodes in a group and their child nodes recursively for geometry. The group is specified by [source_geometry_group_name](#class_NavigationPolygon_property_source_geometry_group_name).

::: {#class_NavigationPolygon_constant_SOURCE_GEOMETRY_GROUPS_EXPLICIT}
:::

[SourceGeometryMode](#enum_NavigationPolygon_SourceGeometryMode) **SOURCE_GEOMETRY_GROUPS_EXPLICIT** = `2`

Uses nodes in a group for geometry. The group is specified by [source_geometry_group_name](#class_NavigationPolygon_property_source_geometry_group_name).

::: {#class_NavigationPolygon_constant_SOURCE_GEOMETRY_MAX}
:::

[SourceGeometryMode](#enum_NavigationPolygon_SourceGeometryMode) **SOURCE_GEOMETRY_MAX** = `3`

Represents the size of the [SourceGeometryMode](#enum_NavigationPolygon_SourceGeometryMode) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_NavigationPolygon_property_agent_radius}
:::

[float](#class_float) **agent_radius** = `10.0` [🔗](#class_NavigationPolygon_property_agent_radius)

- void (No return value.) **set_agent_radius**(value: [float](#class_float))
- [float](#class_float) **get_agent_radius**()

The distance to erode/shrink the walkable surface when baking the navigation mesh.

\*\*Note:\*\* The radius must be equal or higher than `0.0`. If the radius is `0.0`, it won\'t be possible to fix invalid outline overlaps and other precision errors during the baking process. As a result, some obstacles may be excluded incorrectly from the final navigation mesh, or may delete the navigation mesh\'s polygons.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_property_baking_rect}
:::

[Rect2](#class_Rect2) **baking_rect** = `Rect2(0, 0, 0, 0)` [🔗](#class_NavigationPolygon_property_baking_rect)

- void (No return value.) **set_baking_rect**(value: [Rect2](#class_Rect2))
- [Rect2](#class_Rect2) **get_baking_rect**()

If the baking [Rect2](#class_Rect2) has an area the navigation mesh baking will be restricted to its enclosing area.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_property_baking_rect_offset}
:::

[Vector2](#class_Vector2) **baking_rect_offset** = `Vector2(0, 0)` [🔗](#class_NavigationPolygon_property_baking_rect_offset)

- void (No return value.) **set_baking_rect_offset**(value: [Vector2](#class_Vector2))
- [Vector2](#class_Vector2) **get_baking_rect_offset**()

The position offset applied to the [baking_rect](#class_NavigationPolygon_property_baking_rect) [Rect2](#class_Rect2).

------------------------------------------------------------------------

::: {#class_NavigationPolygon_property_border_size}
:::

[float](#class_float) **border_size** = `0.0` [🔗](#class_NavigationPolygon_property_border_size)

- void (No return value.) **set_border_size**(value: [float](#class_float))
- [float](#class_float) **get_border_size**()

The size of the non-navigable border around the bake bounding area defined by the [baking_rect](#class_NavigationPolygon_property_baking_rect) [Rect2](#class_Rect2).

In conjunction with the [baking_rect](#class_NavigationPolygon_property_baking_rect) the border size can be used to bake tile aligned navigation meshes without the tile edges being shrunk by [agent_radius](#class_NavigationPolygon_property_agent_radius).

------------------------------------------------------------------------

::: {#class_NavigationPolygon_property_cell_size}
:::

[float](#class_float) **cell_size** = `1.0` [🔗](#class_NavigationPolygon_property_cell_size)

- void (No return value.) **set_cell_size**(value: [float](#class_float))
- [float](#class_float) **get_cell_size**()

The cell size used to rasterize the navigation mesh vertices. Must match with the cell size on the navigation map.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_property_parsed_collision_mask}
:::

[int](#class_int) **parsed_collision_mask** = `4294967295` [🔗](#class_NavigationPolygon_property_parsed_collision_mask)

- void (No return value.) **set_parsed_collision_mask**(value: [int](#class_int))
- [int](#class_int) **get_parsed_collision_mask**()

The physics layers to scan for static colliders.

Only used when [parsed_geometry_type](#class_NavigationPolygon_property_parsed_geometry_type) is [PARSED_GEOMETRY_STATIC_COLLIDERS](#class_NavigationPolygon_constant_PARSED_GEOMETRY_STATIC_COLLIDERS) or [PARSED_GEOMETRY_BOTH](#class_NavigationPolygon_constant_PARSED_GEOMETRY_BOTH).

------------------------------------------------------------------------

::: {#class_NavigationPolygon_property_parsed_geometry_type}
:::

[ParsedGeometryType](#enum_NavigationPolygon_ParsedGeometryType) **parsed_geometry_type** = `2` [🔗](#class_NavigationPolygon_property_parsed_geometry_type)

- void (No return value.) **set_parsed_geometry_type**(value: [ParsedGeometryType](#enum_NavigationPolygon_ParsedGeometryType))
- [ParsedGeometryType](#enum_NavigationPolygon_ParsedGeometryType) **get_parsed_geometry_type**()

Determines which type of nodes will be parsed as geometry.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_property_sample_partition_type}
:::

[SamplePartitionType](#enum_NavigationPolygon_SamplePartitionType) **sample_partition_type** = `0` [🔗](#class_NavigationPolygon_property_sample_partition_type)

- void (No return value.) **set_sample_partition_type**(value: [SamplePartitionType](#enum_NavigationPolygon_SamplePartitionType))
- [SamplePartitionType](#enum_NavigationPolygon_SamplePartitionType) **get_sample_partition_type**()

Partitioning algorithm for creating the navigation mesh polys.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_property_source_geometry_group_name}
:::

[StringName](#class_StringName) **source_geometry_group_name** = `&"navigation_polygon_source_geometry_group"` [🔗](#class_NavigationPolygon_property_source_geometry_group_name)

- void (No return value.) **set_source_geometry_group_name**(value: [StringName](#class_StringName))
- [StringName](#class_StringName) **get_source_geometry_group_name**()

The group name of nodes that should be parsed for baking source geometry.

Only used when [source_geometry_mode](#class_NavigationPolygon_property_source_geometry_mode) is [SOURCE_GEOMETRY_GROUPS_WITH_CHILDREN](#class_NavigationPolygon_constant_SOURCE_GEOMETRY_GROUPS_WITH_CHILDREN) or [SOURCE_GEOMETRY_GROUPS_EXPLICIT](#class_NavigationPolygon_constant_SOURCE_GEOMETRY_GROUPS_EXPLICIT).

------------------------------------------------------------------------

::: {#class_NavigationPolygon_property_source_geometry_mode}
:::

[SourceGeometryMode](#enum_NavigationPolygon_SourceGeometryMode) **source_geometry_mode** = `0` [🔗](#class_NavigationPolygon_property_source_geometry_mode)

- void (No return value.) **set_source_geometry_mode**(value: [SourceGeometryMode](#enum_NavigationPolygon_SourceGeometryMode))
- [SourceGeometryMode](#enum_NavigationPolygon_SourceGeometryMode) **get_source_geometry_mode**()

The source of the geometry used when baking.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_NavigationPolygon_method_add_outline}
:::

void (No return value.) **add_outline**(outline: [PackedVector2Array](#class_PackedVector2Array)) [🔗](#class_NavigationPolygon_method_add_outline)

Appends a [PackedVector2Array](#class_PackedVector2Array) that contains the vertices of an outline to the internal array that contains all the outlines.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_add_outline_at_index}
:::

void (No return value.) **add_outline_at_index**(outline: [PackedVector2Array](#class_PackedVector2Array), index: [int](#class_int)) [🔗](#class_NavigationPolygon_method_add_outline_at_index)

Adds a [PackedVector2Array](#class_PackedVector2Array) that contains the vertices of an outline to the internal array that contains all the outlines at a fixed position.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_add_polygon}
:::

void (No return value.) **add_polygon**(polygon: [PackedInt32Array](#class_PackedInt32Array)) [🔗](#class_NavigationPolygon_method_add_polygon)

Adds a polygon using the indices of the vertices you get when calling [get_vertices()](#class_NavigationPolygon_method_get_vertices).

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_clear}
:::

void (No return value.) **clear**() [🔗](#class_NavigationPolygon_method_clear)

Clears the internal arrays for vertices and polygon indices.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_clear_outlines}
:::

void (No return value.) **clear_outlines**() [🔗](#class_NavigationPolygon_method_clear_outlines)

Clears the array of the outlines, but it doesn\'t clear the vertices and the polygons that were created by them.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_clear_polygons}
:::

void (No return value.) **clear_polygons**() [🔗](#class_NavigationPolygon_method_clear_polygons)

Clears the array of polygons, but it doesn\'t clear the array of outlines and vertices.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_get_navigation_mesh}
:::

[NavigationMesh](#class_NavigationMesh) **get_navigation_mesh**() [🔗](#class_NavigationPolygon_method_get_navigation_mesh)

Returns the [NavigationMesh](#class_NavigationMesh) resulting from this navigation polygon. This navigation mesh can be used to update the navigation mesh of a region with the [NavigationServer3D.region_set_navigation_mesh()](#class_NavigationServer3D_method_region_set_navigation_mesh) API directly.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_get_outline}
:::

[PackedVector2Array](#class_PackedVector2Array) **get_outline**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_NavigationPolygon_method_get_outline)

Returns a [PackedVector2Array](#class_PackedVector2Array) containing the vertices of an outline that was created in the editor or by script.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_get_outline_count}
:::

[int](#class_int) **get_outline_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_NavigationPolygon_method_get_outline_count)

Returns the number of outlines that were created in the editor or by script.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_get_parsed_collision_mask_value}
:::

[bool](#class_bool) **get_parsed_collision_mask_value**(layer_number: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_NavigationPolygon_method_get_parsed_collision_mask_value)

Returns whether or not the specified layer of the [parsed_collision_mask](#class_NavigationPolygon_property_parsed_collision_mask) is enabled, given a `layer_number` between 1 and 32.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_get_polygon}
:::

[PackedInt32Array](#class_PackedInt32Array) **get_polygon**(idx: [int](#class_int)) [🔗](#class_NavigationPolygon_method_get_polygon)

Returns a [PackedInt32Array](#class_PackedInt32Array) containing the indices of the vertices of a created polygon.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_get_polygon_count}
:::

[int](#class_int) **get_polygon_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_NavigationPolygon_method_get_polygon_count)

Returns the count of all polygons.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_get_vertices}
:::

[PackedVector2Array](#class_PackedVector2Array) **get_vertices**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_NavigationPolygon_method_get_vertices)

Returns a [PackedVector2Array](#class_PackedVector2Array) containing all the vertices being used to create the polygons.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_make_polygons_from_outlines}
:::

void (No return value.) **make_polygons_from_outlines**() [🔗](#class_NavigationPolygon_method_make_polygons_from_outlines)

**Deprecated:** Use [NavigationServer2D.parse_source_geometry_data()](#class_NavigationServer2D_method_parse_source_geometry_data) and [NavigationServer2D.bake_from_source_geometry_data()](#class_NavigationServer2D_method_bake_from_source_geometry_data) instead.

Creates polygons from the outlines added in the editor or by script.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_remove_outline}
:::

void (No return value.) **remove_outline**(idx: [int](#class_int)) [🔗](#class_NavigationPolygon_method_remove_outline)

Removes an outline created in the editor or by script. You have to call [make_polygons_from_outlines()](#class_NavigationPolygon_method_make_polygons_from_outlines) for the polygons to update.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_set_outline}
:::

void (No return value.) **set_outline**(idx: [int](#class_int), outline: [PackedVector2Array](#class_PackedVector2Array)) [🔗](#class_NavigationPolygon_method_set_outline)

Changes an outline created in the editor or by script. You have to call [make_polygons_from_outlines()](#class_NavigationPolygon_method_make_polygons_from_outlines) for the polygons to update.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_set_parsed_collision_mask_value}
:::

void (No return value.) **set_parsed_collision_mask_value**(layer_number: [int](#class_int), value: [bool](#class_bool)) [🔗](#class_NavigationPolygon_method_set_parsed_collision_mask_value)

Based on `value`, enables or disables the specified layer in the [parsed_collision_mask](#class_NavigationPolygon_property_parsed_collision_mask), given a `layer_number` between 1 and 32.

------------------------------------------------------------------------

::: {#class_NavigationPolygon_method_set_vertices}
:::

void (No return value.) **set_vertices**(vertices: [PackedVector2Array](#class_PackedVector2Array)) [🔗](#class_NavigationPolygon_method_set_vertices)

Sets the vertices that can be then indexed to create polygons with the [add_polygon()](#class_NavigationPolygon_method_add_polygon) method.
