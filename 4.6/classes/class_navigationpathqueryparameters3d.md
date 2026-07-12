::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#navigationpathqueryparameters3d .section}
[]{#class-navigationpathqueryparameters3d}

# NavigationPathQueryParameters3D

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides parameters for 3D navigation path queries.

::: {#description .classref-introduction-group .section}
## Description

By changing various properties of this object, such as the start and
target position, you can configure path queries to the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using NavigationPathQueryObjects
  \<../tutorials/navigation/navigation_using_navigationpathqueryobjects\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------- ----------------------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]                                             :ref:\`excluded_regions\<class_NavigationPathQueryParameters3D_property_excluded_regions\>\`                   `[]`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]                                             :ref:\`included_regions\<class_NavigationPathQueryParameters3D_property_included_regions\>\`                   `[]`{.docutils .literal}
  :ref:\`RID\<class_RID\>\`                                                                              :ref:\`map\<class_NavigationPathQueryParameters3D_property_map\>\`                                             `RID()`{.docutils .literal}
  \|bitfield\|\[:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`\]   :ref:\`metadata_flags\<class_NavigationPathQueryParameters3D_property_metadata_flags\>\`                       `7`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                                              :ref:\`navigation_layers\<class_NavigationPathQueryParameters3D_property_navigation_layers\>\`                 `1`{.docutils .literal}
  :ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`                 :ref:\`path_postprocessing\<class_NavigationPathQueryParameters3D_property_path_postprocessing\>\`             `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`path_return_max_length\<class_NavigationPathQueryParameters3D_property_path_return_max_length\>\`       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`path_return_max_radius\<class_NavigationPathQueryParameters3D_property_path_return_max_radius\>\`       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`path_search_max_distance\<class_NavigationPathQueryParameters3D_property_path_search_max_distance\>\`   `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                                              :ref:\`path_search_max_polygons\<class_NavigationPathQueryParameters3D_property_path_search_max_polygons\>\`   `4096`{.docutils .literal}
  :ref:\`PathfindingAlgorithm\<enum_NavigationPathQueryParameters3D_PathfindingAlgorithm\>\`             :ref:\`pathfinding_algorithm\<class_NavigationPathQueryParameters3D_property_pathfinding_algorithm\>\`         `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`simplify_epsilon\<class_NavigationPathQueryParameters3D_property_simplify_epsilon\>\`                   `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                                            :ref:\`simplify_path\<class_NavigationPathQueryParameters3D_property_simplify_path\>\`                         `false`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                                                      :ref:\`start_position\<class_NavigationPathQueryParameters3D_property_start_position\>\`                       `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                                                      :ref:\`target_position\<class_NavigationPathQueryParameters3D_property_target_position\>\`                     `Vector3(0, 0, 0)`{.docutils .literal}
  ------------------------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PathfindingAlgorithm**:
:ref:\`🔗\<enum_NavigationPathQueryParameters3D_PathfindingAlgorithm\>\`

:ref:\`PathfindingAlgorithm\<enum_NavigationPathQueryParameters3D_PathfindingAlgorithm\>\`
**PATHFINDING_ALGORITHM_ASTAR** = `0`{.docutils .literal}

The path query uses the default A\* pathfinding algorithm.

------------------------------------------------------------------------

enum **PathPostProcessing**:
:ref:\`🔗\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`

:ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`
**PATH_POSTPROCESSING_CORRIDORFUNNEL** = `0`{.docutils .literal}

Applies a funnel algorithm to the raw path corridor found by the
pathfinding algorithm. This will result in the shortest path possible
inside the path corridor. This postprocessing very much depends on the
navigation mesh polygon layout and the created corridor. Especially
tile- or gridbased layouts can face artificial corners with diagonal
movement due to a jagged path corridor imposed by the cell shapes.

:ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`
**PATH_POSTPROCESSING_EDGECENTERED** = `1`{.docutils .literal}

Centers every path position in the middle of the traveled navigation
mesh polygon edge. This creates better paths for tile- or gridbased
layouts that restrict the movement to the cells center.

:ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`
**PATH_POSTPROCESSING_NONE** = `2`{.docutils .literal}

Applies no postprocessing and returns the raw path corridor as found by
the pathfinding algorithm.

------------------------------------------------------------------------

flags **PathMetadataFlags**:
:ref:\`🔗\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`

:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`
**PATH_METADATA_INCLUDE_NONE** = `0`{.docutils .literal}

Don\'t include any additional metadata about the returned path.

:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`
**PATH_METADATA_INCLUDE_TYPES** = `1`{.docutils .literal}

Include the type of navigation primitive (region or link) that each
point of the path goes through.

:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`
**PATH_METADATA_INCLUDE_RIDS** = `2`{.docutils .literal}

Include the :ref:\`RID\<class_RID\>\`s of the regions and links that
each point of the path goes through.

:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`
**PATH_METADATA_INCLUDE_OWNERS** = `4`{.docutils .literal}

Include the `ObjectID`{.docutils .literal}s of the
:ref:\`Object\<class_Object\>\`s which manage the regions and links each
point of the path goes through.

:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`
**PATH_METADATA_INCLUDE_ALL** = `7`{.docutils .literal}

Include all available metadata about the returned path.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]
**excluded_regions** = `[]`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_excluded_regions\>\`

- \|void\| **set_excluded_regions**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]
  **get_excluded_regions**()

The list of region :ref:\`RID\<class_RID\>\`s that will be excluded from
the path query. Use
:ref:\`NavigationRegion3D.get_rid()\<class_NavigationRegion3D_method_get_rid\>\`
to get the :ref:\`RID\<class_RID\>\` associated with a
:ref:\`NavigationRegion3D\<class_NavigationRegion3D\>\` node.

**Note:** The returned array is copied and any changes to it will not
update the original property value. To update the value you need to
modify the returned array, and then set it to the property again.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]
**included_regions** = `[]`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_included_regions\>\`

- \|void\| **set_included_regions**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]
  **get_included_regions**()

The list of region :ref:\`RID\<class_RID\>\`s that will be included by
the path query. Use
:ref:\`NavigationRegion3D.get_rid()\<class_NavigationRegion3D_method_get_rid\>\`
to get the :ref:\`RID\<class_RID\>\` associated with a
:ref:\`NavigationRegion3D\<class_NavigationRegion3D\>\` node. If left
empty all regions are included. If a region ends up being both included
and excluded at the same time it will be excluded.

**Note:** The returned array is copied and any changes to it will not
update the original property value. To update the value you need to
modify the returned array, and then set it to the property again.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **map** = `RID()`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_map\>\`

- \|void\| **set_map**(value: :ref:\`RID\<class_RID\>\`)
- :ref:\`RID\<class_RID\>\` **get_map**()

The navigation map :ref:\`RID\<class_RID\>\` used in the path query.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`\]
**metadata_flags** = `7`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_metadata_flags\>\`

- \|void\| **set_metadata_flags**(value:
  \|bitfield\|\[:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`\])
- \|bitfield\|\[:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`\]
  **get_metadata_flags**()

Additional information to include with the navigation path.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **navigation_layers** = `1`{.docutils
.literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_navigation_layers\>\`

- \|void\| **set_navigation_layers**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_navigation_layers**()

The navigation layers the query will use (as a bitmask).

------------------------------------------------------------------------

:ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`
**path_postprocessing** = `0`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_path_postprocessing\>\`

- \|void\| **set_path_postprocessing**(value:
  :ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`)
- :ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`
  **get_path_postprocessing**()

The path postprocessing applied to the raw path corridor found by the
:ref:\`pathfinding_algorithm\<class_NavigationPathQueryParameters3D_property_pathfinding_algorithm\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_return_max_length** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_path_return_max_length\>\`

- \|void\| **set_path_return_max_length**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_path_return_max_length**()

The maximum allowed length of the returned path in world units. A path
will be clipped when going over this length. A value of `0`{.docutils
.literal} or below counts as disabled.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_return_max_radius** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_path_return_max_radius\>\`

- \|void\| **set_path_return_max_radius**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_path_return_max_radius**()

The maximum allowed radius in world units that the returned path can be
from the path start. The path will be clipped when going over this
radius. A value of `0`{.docutils .literal} or below counts as disabled.

**Note:** This will perform a sphere shaped clip operation on the path
with the first path position being the sphere\'s center position.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_search_max_distance** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_path_search_max_distance\>\`

- \|void\| **set_path_search_max_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_path_search_max_distance**()

The maximum distance a searched polygon can be away from the start
polygon before the pathfinding cancels the search for a path to the
(possibly unreachable or very far away) target position polygon. In this
case the pathfinding resets and builds a path from the start polygon to
the polygon that was found closest to the target position so far. A
value of `0`{.docutils .literal} or below counts as unlimited. In case
of unlimited the pathfinding will search all polygons connected with the
start polygon until either the target position polygon is found or all
available polygon search options are exhausted.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **path_search_max_polygons** =
`4096`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_path_search_max_polygons\>\`

- \|void\| **set_path_search_max_polygons**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_path_search_max_polygons**()

The maximum number of polygons that are searched before the pathfinding
cancels the search for a path to the (possibly unreachable or very far
away) target position polygon. In this case the pathfinding resets and
builds a path from the start polygon to the polygon that was found
closest to the target position so far. A value of `0`{.docutils
.literal} or below counts as unlimited. In case of unlimited the
pathfinding will search all polygons connected with the start polygon
until either the target position polygon is found or all available
polygon search options are exhausted.

------------------------------------------------------------------------

:ref:\`PathfindingAlgorithm\<enum_NavigationPathQueryParameters3D_PathfindingAlgorithm\>\`
**pathfinding_algorithm** = `0`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_pathfinding_algorithm\>\`

- \|void\| **set_pathfinding_algorithm**(value:
  :ref:\`PathfindingAlgorithm\<enum_NavigationPathQueryParameters3D_PathfindingAlgorithm\>\`)
- :ref:\`PathfindingAlgorithm\<enum_NavigationPathQueryParameters3D_PathfindingAlgorithm\>\`
  **get_pathfinding_algorithm**()

The pathfinding algorithm used in the path query.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **simplify_epsilon** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_simplify_epsilon\>\`

- \|void\| **set_simplify_epsilon**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_simplify_epsilon**()

The path simplification amount in worlds units.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **simplify_path** = `false`{.docutils
.literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_simplify_path\>\`

- \|void\| **set_simplify_path**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_simplify_path**()

If `true`{.docutils .literal} a simplified version of the path will be
returned with less critical path points removed. The simplification
amount is controlled by
:ref:\`simplify_epsilon\<class_NavigationPathQueryParameters3D_property_simplify_epsilon\>\`.
The simplification uses a variant of Ramer-Douglas-Peucker algorithm for
curve point decimation.

Path simplification can be helpful to mitigate various path following
issues that can arise with certain agent types and script behaviors.
E.g. \"steering\" agents or avoidance in \"open fields\".

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **start_position** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_start_position\>\`

- \|void\| **set_start_position**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_start_position**()

The pathfinding start position in global coordinates.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **target_position** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_NavigationPathQueryParameters3D_property_target_position\>\`

- \|void\| **set_target_position**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_target_position**()

The pathfinding target position in global coordinates.
:::
::::::::
:::::::::
