github_url
:   hide

# TileMapPattern {#class_TileMapPattern}

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Holds a pattern to be copied from or pasted into [TileMap](#class_TileMap)s.

## Description

This resource holds a set of cells to help bulk manipulations of [TileMap](#class_TileMap).

A pattern always starts at the `(0, 0)` coordinates and cannot have cells with negative coordinates.

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_TileMapPattern_method_get_cell_alternative_tile}
:::

[int](#class_int) **get_cell_alternative_tile**(coords: [Vector2i](#class_Vector2i)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TileMapPattern_method_get_cell_alternative_tile)

Returns the tile alternative ID of the cell at `coords`.

------------------------------------------------------------------------

::: {#class_TileMapPattern_method_get_cell_atlas_coords}
:::

[Vector2i](#class_Vector2i) **get_cell_atlas_coords**(coords: [Vector2i](#class_Vector2i)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TileMapPattern_method_get_cell_atlas_coords)

Returns the tile atlas coordinates ID of the cell at `coords`.

------------------------------------------------------------------------

::: {#class_TileMapPattern_method_get_cell_source_id}
:::

[int](#class_int) **get_cell_source_id**(coords: [Vector2i](#class_Vector2i)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TileMapPattern_method_get_cell_source_id)

Returns the tile source ID of the cell at `coords`.

------------------------------------------------------------------------

::: {#class_TileMapPattern_method_get_size}
:::

[Vector2i](#class_Vector2i) **get_size**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TileMapPattern_method_get_size)

Returns the size, in cells, of the pattern.

------------------------------------------------------------------------

::: {#class_TileMapPattern_method_get_used_cells}
:::

[Array](#class_Array)\[[Vector2i](#class_Vector2i)\] **get_used_cells**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TileMapPattern_method_get_used_cells)

Returns the list of used cell coordinates in the pattern.

------------------------------------------------------------------------

::: {#class_TileMapPattern_method_has_cell}
:::

[bool](#class_bool) **has_cell**(coords: [Vector2i](#class_Vector2i)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TileMapPattern_method_has_cell)

Returns whether the pattern has a tile at the given coordinates.

------------------------------------------------------------------------

::: {#class_TileMapPattern_method_is_empty}
:::

[bool](#class_bool) **is_empty**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TileMapPattern_method_is_empty)

Returns whether the pattern is empty or not.

------------------------------------------------------------------------

::: {#class_TileMapPattern_method_remove_cell}
:::

void (No return value.) **remove_cell**(coords: [Vector2i](#class_Vector2i), update_size: [bool](#class_bool)) [🔗](#class_TileMapPattern_method_remove_cell)

Remove the cell at the given coordinates.

------------------------------------------------------------------------

::: {#class_TileMapPattern_method_set_cell}
:::

void (No return value.) **set_cell**(coords: [Vector2i](#class_Vector2i), source_id: [int](#class_int) = -1, atlas_coords: [Vector2i](#class_Vector2i) = Vector2i(-1, -1), alternative_tile: [int](#class_int) = -1) [🔗](#class_TileMapPattern_method_set_cell)

Sets the tile identifiers for the cell at coordinates `coords`. See [TileMap.set_cell()](#class_TileMap_method_set_cell).

------------------------------------------------------------------------

::: {#class_TileMapPattern_method_set_size}
:::

void (No return value.) **set_size**(size: [Vector2i](#class_Vector2i)) [🔗](#class_TileMapPattern_method_set_size)

Sets the size of the pattern.
