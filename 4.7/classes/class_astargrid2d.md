github_url
:   hide

# AStarGrid2D {#class_AStarGrid2D}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

An implementation of A\* for finding the shortest path between two points on a partial 2D grid.

## Description

**AStarGrid2D** is a variant of [AStar2D](#class_AStar2D) that is specialized for partial 2D grids. It is simpler to use because it doesn\'t require you to manually create points and connect them together. This class also supports multiple types of heuristics, modes for diagonal movement, and a jumping mode to speed up calculations.

To use **AStarGrid2D**, you only need to set the [region](#class_AStarGrid2D_property_region) of the grid, optionally set the [cell_size](#class_AStarGrid2D_property_cell_size), and then call the [update()](#class_AStarGrid2D_method_update) method:

``` gdscript
var astar_grid = AStarGrid2D.new()
astar_grid.region = Rect2i(0, 0, 32, 32)
astar_grid.cell_size = Vector2(16, 16)
astar_grid.update()
print(astar_grid.get_id_path(Vector2i(0, 0), Vector2i(3, 4))) # Prints [(0, 0), (1, 1), (2, 2), (3, 3), (3, 4)]
print(astar_grid.get_point_path(Vector2i(0, 0), Vector2i(3, 4))) # Prints [(0, 0), (16, 16), (32, 32), (48, 48), (48, 64)]
```

``` csharp
AStarGrid2D astarGrid = new AStarGrid2D();
astarGrid.Region = new Rect2I(0, 0, 32, 32);
astarGrid.CellSize = new Vector2I(16, 16);
astarGrid.Update();
GD.Print(astarGrid.GetIdPath(Vector2I.Zero, new Vector2I(3, 4))); // Prints [(0, 0), (1, 1), (2, 2), (3, 3), (3, 4)]
GD.Print(astarGrid.GetPointPath(Vector2I.Zero, new Vector2I(3, 4))); // Prints [(0, 0), (16, 16), (32, 32), (48, 48), (48, 64)]
```

To remove a point from the pathfinding grid, it must be set as \"solid\" with [set_point_solid()](#class_AStarGrid2D_method_set_point_solid).

## Tutorials

- [Grid-based Navigation with AStarGrid2D Demo](https://godotengine.org/asset-library/asset/2723)

## Properties

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_AStarGrid2D_Heuristic}
:::

enum **Heuristic**: [🔗](#enum_AStarGrid2D_Heuristic)

::: {#class_AStarGrid2D_constant_HEURISTIC_EUCLIDEAN}
:::

[Heuristic](#enum_AStarGrid2D_Heuristic) **HEURISTIC_EUCLIDEAN** = `0`

The [Euclidean heuristic](https://en.wikipedia.org/wiki/Euclidean_distance) to be used for the pathfinding using the following formula:

    dx = abs(to_id.x - from_id.x)
    dy = abs(to_id.y - from_id.y)
    result = sqrt(dx * dx + dy * dy)

\*\*Note:\*\* This is also the internal heuristic used in [AStar3D](#class_AStar3D) and [AStar2D](#class_AStar2D) by default (with the inclusion of possible z-axis coordinate).

::: {#class_AStarGrid2D_constant_HEURISTIC_MANHATTAN}
:::

[Heuristic](#enum_AStarGrid2D_Heuristic) **HEURISTIC_MANHATTAN** = `1`

The [Manhattan heuristic](https://en.wikipedia.org/wiki/Taxicab_geometry) to be used for the pathfinding using the following formula:

    dx = abs(to_id.x - from_id.x)
    dy = abs(to_id.y - from_id.y)
    result = dx + dy

\*\*Note:\*\* This heuristic is intended to be used with 4-side orthogonal movements, provided by setting the [diagonal_mode](#class_AStarGrid2D_property_diagonal_mode) to [DIAGONAL_MODE_NEVER](#class_AStarGrid2D_constant_DIAGONAL_MODE_NEVER).

::: {#class_AStarGrid2D_constant_HEURISTIC_OCTILE}
:::

[Heuristic](#enum_AStarGrid2D_Heuristic) **HEURISTIC_OCTILE** = `2`

The Octile heuristic to be used for the pathfinding using the following formula:

    dx = abs(to_id.x - from_id.x)
    dy = abs(to_id.y - from_id.y)
    f = sqrt(2) - 1
    result = (dx < dy) ? f * dx + dy : f * dy + dx;

::: {#class_AStarGrid2D_constant_HEURISTIC_CHEBYSHEV}
:::

[Heuristic](#enum_AStarGrid2D_Heuristic) **HEURISTIC_CHEBYSHEV** = `3`

The [Chebyshev heuristic](https://en.wikipedia.org/wiki/Chebyshev_distance) to be used for the pathfinding using the following formula:

    dx = abs(to_id.x - from_id.x)
    dy = abs(to_id.y - from_id.y)
    result = max(dx, dy)

::: {#class_AStarGrid2D_constant_HEURISTIC_MAX}
:::

[Heuristic](#enum_AStarGrid2D_Heuristic) **HEURISTIC_MAX** = `4`

Represents the size of the [Heuristic](#enum_AStarGrid2D_Heuristic) enum.

------------------------------------------------------------------------

::: {#enum_AStarGrid2D_DiagonalMode}
:::

enum **DiagonalMode**: [🔗](#enum_AStarGrid2D_DiagonalMode)

::: {#class_AStarGrid2D_constant_DIAGONAL_MODE_ALWAYS}
:::

[DiagonalMode](#enum_AStarGrid2D_DiagonalMode) **DIAGONAL_MODE_ALWAYS** = `0`

The pathfinding algorithm will ignore solid neighbors around the target cell and allow passing using diagonals.

::: {#class_AStarGrid2D_constant_DIAGONAL_MODE_NEVER}
:::

[DiagonalMode](#enum_AStarGrid2D_DiagonalMode) **DIAGONAL_MODE_NEVER** = `1`

The pathfinding algorithm will ignore all diagonals and the way will be always orthogonal.

::: {#class_AStarGrid2D_constant_DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE}
:::

[DiagonalMode](#enum_AStarGrid2D_DiagonalMode) **DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE** = `2`

The pathfinding algorithm will avoid using diagonals if at least two obstacles have been placed around the neighboring cells of the specific path segment.

::: {#class_AStarGrid2D_constant_DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES}
:::

[DiagonalMode](#enum_AStarGrid2D_DiagonalMode) **DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES** = `3`

The pathfinding algorithm will avoid using diagonals if any obstacle has been placed around the neighboring cells of the specific path segment.

::: {#class_AStarGrid2D_constant_DIAGONAL_MODE_MAX}
:::

[DiagonalMode](#enum_AStarGrid2D_DiagonalMode) **DIAGONAL_MODE_MAX** = `4`

Represents the size of the [DiagonalMode](#enum_AStarGrid2D_DiagonalMode) enum.

------------------------------------------------------------------------

::: {#enum_AStarGrid2D_CellShape}
:::

enum **CellShape**: [🔗](#enum_AStarGrid2D_CellShape)

::: {#class_AStarGrid2D_constant_CELL_SHAPE_SQUARE}
:::

[CellShape](#enum_AStarGrid2D_CellShape) **CELL_SHAPE_SQUARE** = `0`

Rectangular cell shape.

::: {#class_AStarGrid2D_constant_CELL_SHAPE_ISOMETRIC_RIGHT}
:::

[CellShape](#enum_AStarGrid2D_CellShape) **CELL_SHAPE_ISOMETRIC_RIGHT** = `1`

Diamond cell shape (for isometric look). Cell coordinates layout where the horizontal axis goes up-right, and the vertical one goes down-right.

::: {#class_AStarGrid2D_constant_CELL_SHAPE_ISOMETRIC_DOWN}
:::

[CellShape](#enum_AStarGrid2D_CellShape) **CELL_SHAPE_ISOMETRIC_DOWN** = `2`

Diamond cell shape (for isometric look). Cell coordinates layout where the horizontal axis goes down-right, and the vertical one goes down-left.

::: {#class_AStarGrid2D_constant_CELL_SHAPE_MAX}
:::

[CellShape](#enum_AStarGrid2D_CellShape) **CELL_SHAPE_MAX** = `3`

Represents the size of the [CellShape](#enum_AStarGrid2D_CellShape) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_AStarGrid2D_property_cell_shape}
:::

[CellShape](#enum_AStarGrid2D_CellShape) **cell_shape** = `0` [🔗](#class_AStarGrid2D_property_cell_shape)

- void (No return value.) **set_cell_shape**(value: [CellShape](#enum_AStarGrid2D_CellShape))
- [CellShape](#enum_AStarGrid2D_CellShape) **get_cell_shape**()

The cell shape. Affects how the positions are placed in the grid. If changed, [update()](#class_AStarGrid2D_method_update) needs to be called before finding the next path.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_property_cell_size}
:::

[Vector2](#class_Vector2) **cell_size** = `Vector2(1, 1)` [🔗](#class_AStarGrid2D_property_cell_size)

- void (No return value.) **set_cell_size**(value: [Vector2](#class_Vector2))
- [Vector2](#class_Vector2) **get_cell_size**()

The size of the point cell which will be applied to calculate the resulting point position returned by [get_point_path()](#class_AStarGrid2D_method_get_point_path). If changed, [update()](#class_AStarGrid2D_method_update) needs to be called before finding the next path.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_property_default_compute_heuristic}
:::

[Heuristic](#enum_AStarGrid2D_Heuristic) **default_compute_heuristic** = `0` [🔗](#class_AStarGrid2D_property_default_compute_heuristic)

- void (No return value.) **set_default_compute_heuristic**(value: [Heuristic](#enum_AStarGrid2D_Heuristic))
- [Heuristic](#enum_AStarGrid2D_Heuristic) **get_default_compute_heuristic**()

The default [Heuristic](#enum_AStarGrid2D_Heuristic) which will be used to calculate the cost between two points if [\_compute_cost()](#class_AStarGrid2D_private_method__compute_cost) was not overridden.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_property_default_estimate_heuristic}
:::

[Heuristic](#enum_AStarGrid2D_Heuristic) **default_estimate_heuristic** = `0` [🔗](#class_AStarGrid2D_property_default_estimate_heuristic)

- void (No return value.) **set_default_estimate_heuristic**(value: [Heuristic](#enum_AStarGrid2D_Heuristic))
- [Heuristic](#enum_AStarGrid2D_Heuristic) **get_default_estimate_heuristic**()

The default [Heuristic](#enum_AStarGrid2D_Heuristic) which will be used to calculate the cost between the point and the end point if [\_estimate_cost()](#class_AStarGrid2D_private_method__estimate_cost) was not overridden.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_property_diagonal_mode}
:::

[DiagonalMode](#enum_AStarGrid2D_DiagonalMode) **diagonal_mode** = `0` [🔗](#class_AStarGrid2D_property_diagonal_mode)

- void (No return value.) **set_diagonal_mode**(value: [DiagonalMode](#enum_AStarGrid2D_DiagonalMode))
- [DiagonalMode](#enum_AStarGrid2D_DiagonalMode) **get_diagonal_mode**()

A specific [DiagonalMode](#enum_AStarGrid2D_DiagonalMode) mode which will force the path to avoid or accept the specified diagonals.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_property_jumping_enabled}
:::

[bool](#class_bool) **jumping_enabled** = `false` [🔗](#class_AStarGrid2D_property_jumping_enabled)

- void (No return value.) **set_jumping_enabled**(value: [bool](#class_bool))
- [bool](#class_bool) **is_jumping_enabled**()

Enables or disables jumping to skip up the intermediate points and speeds up the searching algorithm.

\*\*Note:\*\* Currently, toggling it on disables the consideration of weight scaling in pathfinding.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_property_offset}
:::

[Vector2](#class_Vector2) **offset** = `Vector2(0, 0)` [🔗](#class_AStarGrid2D_property_offset)

- void (No return value.) **set_offset**(value: [Vector2](#class_Vector2))
- [Vector2](#class_Vector2) **get_offset**()

The offset of the grid which will be applied to calculate the resulting point position returned by [get_point_path()](#class_AStarGrid2D_method_get_point_path). If changed, [update()](#class_AStarGrid2D_method_update) needs to be called before finding the next path.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_property_region}
:::

[Rect2i](#class_Rect2i) **region** = `Rect2i(0, 0, 0, 0)` [🔗](#class_AStarGrid2D_property_region)

- void (No return value.) **set_region**(value: [Rect2i](#class_Rect2i))
- [Rect2i](#class_Rect2i) **get_region**()

The region of grid cells available for pathfinding. If changed, [update()](#class_AStarGrid2D_method_update) needs to be called before finding the next path.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_property_size}
:::

[Vector2i](#class_Vector2i) **size** = `Vector2i(0, 0)` [🔗](#class_AStarGrid2D_property_size)

- void (No return value.) **set_size**(value: [Vector2i](#class_Vector2i))
- [Vector2i](#class_Vector2i) **get_size**()

**Deprecated:** Use [region](#class_AStarGrid2D_property_region) instead.

The size of the grid (number of cells of size [cell_size](#class_AStarGrid2D_property_cell_size) on each axis). If changed, [update()](#class_AStarGrid2D_method_update) needs to be called before finding the next path.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_AStarGrid2D_private_method__compute_cost}
:::

[float](#class_float) **\_compute_cost**(from_id: [Vector2i](#class_Vector2i), to_id: [Vector2i](#class_Vector2i)) virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AStarGrid2D_private_method__compute_cost)

Called when computing the cost between two connected points.

Note that this function is hidden in the default **AStarGrid2D** class.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_private_method__estimate_cost}
:::

[float](#class_float) **\_estimate_cost**(from_id: [Vector2i](#class_Vector2i), end_id: [Vector2i](#class_Vector2i)) virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AStarGrid2D_private_method__estimate_cost)

Called when estimating the cost between a point and the path\'s ending point.

Note that this function is hidden in the default **AStarGrid2D** class.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_clear}
:::

void (No return value.) **clear**() [🔗](#class_AStarGrid2D_method_clear)

Clears the grid and sets the [region](#class_AStarGrid2D_property_region) to `Rect2i(0, 0, 0, 0)`.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_fill_solid_region}
:::

void (No return value.) **fill_solid_region**(region: [Rect2i](#class_Rect2i), solid: [bool](#class_bool) = true) [🔗](#class_AStarGrid2D_method_fill_solid_region)

Fills the given `region` on the grid with the specified value for the solid flag.

\*\*Note:\*\* Calling [update()](#class_AStarGrid2D_method_update) is not needed after the call of this function.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_fill_weight_scale_region}
:::

void (No return value.) **fill_weight_scale_region**(region: [Rect2i](#class_Rect2i), weight_scale: [float](#class_float)) [🔗](#class_AStarGrid2D_method_fill_weight_scale_region)

Fills the given `region` on the grid with the specified value for the weight scale.

\*\*Note:\*\* Calling [update()](#class_AStarGrid2D_method_update) is not needed after the call of this function.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_get_id_path}
:::

[Array](#class_Array)\[[Vector2i](#class_Vector2i)\] **get_id_path**(from_id: [Vector2i](#class_Vector2i), to_id: [Vector2i](#class_Vector2i), allow_partial_path: [bool](#class_bool) = false) [🔗](#class_AStarGrid2D_method_get_id_path)

Returns an array with the IDs of the points that form the path found by AStar2D between the given points. The array is ordered from the starting point to the ending point of the path.

If `from_id` point is disabled, returns an empty array (even if `from_id == to_id`).

If `from_id` point is not disabled, there is no valid path to the target, and `allow_partial_path` is `true`, returns a path to the point closest to the target that can be reached.

\*\*Note:\*\* When `allow_partial_path` is `true` and `to_id` is solid the search may take an unusually long time to finish.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_get_point_data_in_region}
:::

[Array](#class_Array)\[[Dictionary](#class_Dictionary)\] **get_point_data_in_region**(region: [Rect2i](#class_Rect2i)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AStarGrid2D_method_get_point_data_in_region)

Returns an array of dictionaries with point data (`id`: [Vector2i](#class_Vector2i), `position`: [Vector2](#class_Vector2), `solid`: [bool](#class_bool), `weight_scale`: [float](#class_float)) within a `region`.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_get_point_path}
:::

[PackedVector2Array](#class_PackedVector2Array) **get_point_path**(from_id: [Vector2i](#class_Vector2i), to_id: [Vector2i](#class_Vector2i), allow_partial_path: [bool](#class_bool) = false) [🔗](#class_AStarGrid2D_method_get_point_path)

Returns an array with the points that are in the path found by **AStarGrid2D** between the given points. The array is ordered from the starting point to the ending point of the path.

If `from_id` point is disabled, returns an empty array (even if `from_id == to_id`).

If `from_id` point is not disabled, there is no valid path to the target, and `allow_partial_path` is `true`, returns a path to the point closest to the target that can be reached.

\*\*Note:\*\* This method is not thread-safe; it can only be used from a single [Thread](#class_Thread) at a given time. Consider using [Mutex](#class_Mutex) to ensure exclusive access to one thread to avoid race conditions.

Additionally, when `allow_partial_path` is `true` and `to_id` is solid the search may take an unusually long time to finish.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_get_point_position}
:::

[Vector2](#class_Vector2) **get_point_position**(id: [Vector2i](#class_Vector2i)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AStarGrid2D_method_get_point_position)

Returns the position of the point associated with the given `id`.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_get_point_weight_scale}
:::

[float](#class_float) **get_point_weight_scale**(id: [Vector2i](#class_Vector2i)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AStarGrid2D_method_get_point_weight_scale)

Returns the weight scale of the point associated with the given `id`.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_is_dirty}
:::

[bool](#class_bool) **is_dirty**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AStarGrid2D_method_is_dirty)

Indicates that the grid parameters were changed and [update()](#class_AStarGrid2D_method_update) needs to be called.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_is_in_bounds}
:::

[bool](#class_bool) **is_in_bounds**(x: [int](#class_int), y: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AStarGrid2D_method_is_in_bounds)

Returns `true` if the `x` and `y` is a valid grid coordinate (id), i.e. if it is inside [region](#class_AStarGrid2D_property_region). Equivalent to `region.has_point(Vector2i(x, y))`.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_is_in_boundsv}
:::

[bool](#class_bool) **is_in_boundsv**(id: [Vector2i](#class_Vector2i)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AStarGrid2D_method_is_in_boundsv)

Returns `true` if the `id` vector is a valid grid coordinate, i.e. if it is inside [region](#class_AStarGrid2D_property_region). Equivalent to `region.has_point(id)`.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_is_point_solid}
:::

[bool](#class_bool) **is_point_solid**(id: [Vector2i](#class_Vector2i)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AStarGrid2D_method_is_point_solid)

Returns `true` if a point is disabled for pathfinding. By default, all points are enabled.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_set_point_solid}
:::

void (No return value.) **set_point_solid**(id: [Vector2i](#class_Vector2i), solid: [bool](#class_bool) = true) [🔗](#class_AStarGrid2D_method_set_point_solid)

Disables or enables the specified point for pathfinding. Useful for making an obstacle. By default, all points are enabled.

\*\*Note:\*\* Calling [update()](#class_AStarGrid2D_method_update) is not needed after the call of this function.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_set_point_weight_scale}
:::

void (No return value.) **set_point_weight_scale**(id: [Vector2i](#class_Vector2i), weight_scale: [float](#class_float)) [🔗](#class_AStarGrid2D_method_set_point_weight_scale)

Sets the `weight_scale` for the point with the given `id`. The `weight_scale` is multiplied by the result of [\_compute_cost()](#class_AStarGrid2D_private_method__compute_cost) when determining the overall cost of traveling across a segment from a neighboring point to this point.

\*\*Note:\*\* Calling [update()](#class_AStarGrid2D_method_update) is not needed after the call of this function.

------------------------------------------------------------------------

::: {#class_AStarGrid2D_method_update}
:::

void (No return value.) **update**() [🔗](#class_AStarGrid2D_method_update)

Updates the internal state of the grid according to the parameters to prepare it to search the path. Needs to be called if parameters like [region](#class_AStarGrid2D_property_region), [cell_size](#class_AStarGrid2D_property_cell_size) or [offset](#class_AStarGrid2D_property_offset) are changed. [is_dirty()](#class_AStarGrid2D_method_is_dirty) will return `true` if this is the case and this needs to be called.

\*\*Note:\*\* All point data (solidity and weight scale) will be cleared.
