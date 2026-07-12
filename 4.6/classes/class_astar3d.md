::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#astar3d .section}
[]{#class-astar3d}

# AStar3D

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An implementation of A\* for finding the shortest path between two
vertices on a connected graph in 3D space.

::: {#description .classref-introduction-group .section}
## Description

A\* (A star) is a computer algorithm used in pathfinding and graph
traversal, the process of plotting short paths among vertices (points),
passing through a given set of edges (segments). It enjoys widespread
use due to its performance and accuracy. Godot\'s A\* implementation
uses points in 3D space and Euclidean distances by default.

You must add points manually with
:ref:\`add_point()\<class_AStar3D_method_add_point\>\` and create
segments manually with
:ref:\`connect_points()\<class_AStar3D_method_connect_points\>\`. Once
done, you can test if there is a path between two points with the
:ref:\`are_points_connected()\<class_AStar3D_method_are_points_connected\>\`
function, get a path containing indices by
:ref:\`get_id_path()\<class_AStar3D_method_get_id_path\>\`, or one
containing actual coordinates with
:ref:\`get_point_path()\<class_AStar3D_method_get_point_path\>\`.

It is also possible to use non-Euclidean distances. To do so, create a
script that extends **AStar3D** and override the methods
:ref:\`_compute_cost()\<class_AStar3D_private_method__compute_cost\>\`
and
:ref:\`_estimate_cost()\<class_AStar3D_private_method__estimate_cost\>\`.
Both should take two point IDs and return the distance between the
corresponding points.

**Example:** Use Manhattan distance instead of Euclidean distance:

:ref:\`_estimate_cost()\<class_AStar3D_private_method__estimate_cost\>\`
should return a lower bound of the distance, i.e.
`_estimate_cost(u, v) <= _compute_cost(u, v)`{.docutils .literal}. This
serves as a hint to the algorithm because the custom
:ref:\`_compute_cost()\<class_AStar3D_private_method__compute_cost\>\`
might be computation-heavy. If this is not the case, make
:ref:\`_estimate_cost()\<class_AStar3D_private_method__estimate_cost\>\`
return the same value as
:ref:\`_compute_cost()\<class_AStar3D_private_method__compute_cost\>\`
to provide the algorithm with the most accurate information.

If the default
:ref:\`_estimate_cost()\<class_AStar3D_private_method__estimate_cost\>\`
and
:ref:\`_compute_cost()\<class_AStar3D_private_method__compute_cost\>\`
methods are used, or if the supplied
:ref:\`_estimate_cost()\<class_AStar3D_private_method__estimate_cost\>\`
method returns a lower bound of the cost, then the paths returned by A\*
will be the lowest-cost paths. Here, the cost of a path equals the sum
of the
:ref:\`_compute_cost()\<class_AStar3D_private_method__compute_cost\>\`
results of all segments in the path multiplied by the
`weight_scale`{.docutils .literal}s of the endpoints of the respective
segments. If the default methods are used and the
`weight_scale`{.docutils .literal}s of all points are set to
`1.0`{.docutils .literal}, then this equals the sum of Euclidean
distances of all segments in the path.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------------------------------------------------------------------------ -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`neighbor_filter_enabled\<class_AStar3D_property_neighbor_filter_enabled\>\`   `false`{.docutils .literal}
  ----------------------------- ------------------------------------------------------------------------------------ -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`                             :ref:\`_compute_cost\<class_AStar3D_private_method__compute_cost\>\`(from_id: :ref:\`int\<class_int\>\`, to_id: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`                             :ref:\`_estimate_cost\<class_AStar3D_private_method__estimate_cost\>\`(from_id: :ref:\`int\<class_int\>\`, end_id: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`_filter_neighbor\<class_AStar3D_private_method__filter_neighbor\>\`(from_id: :ref:\`int\<class_int\>\`, neighbor_id: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  \|void\|                                                  :ref:\`add_point\<class_AStar3D_method_add_point\>\`(id: :ref:\`int\<class_int\>\`, position: :ref:\`Vector3\<class_Vector3\>\`, weight_scale: :ref:\`float\<class_float\>\` = 1.0)
  :ref:\`bool\<class_bool\>\`                               :ref:\`are_points_connected\<class_AStar3D_method_are_points_connected\>\`(id: :ref:\`int\<class_int\>\`, to_id: :ref:\`int\<class_int\>\`, bidirectional: :ref:\`bool\<class_bool\>\` = true) \|const\|
  \|void\|                                                  :ref:\`clear\<class_AStar3D_method_clear\>\`()
  \|void\|                                                  :ref:\`connect_points\<class_AStar3D_method_connect_points\>\`(id: :ref:\`int\<class_int\>\`, to_id: :ref:\`int\<class_int\>\`, bidirectional: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                  :ref:\`disconnect_points\<class_AStar3D_method_disconnect_points\>\`(id: :ref:\`int\<class_int\>\`, to_id: :ref:\`int\<class_int\>\`, bidirectional: :ref:\`bool\<class_bool\>\` = true)
  :ref:\`int\<class_int\>\`                                 :ref:\`get_available_point_id\<class_AStar3D_method_get_available_point_id\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_closest_point\<class_AStar3D_method_get_closest_point\>\`(to_position: :ref:\`Vector3\<class_Vector3\>\`, include_disabled: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`get_closest_position_in_segment\<class_AStar3D_method_get_closest_position_in_segment\>\`(to_position: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`       :ref:\`get_id_path\<class_AStar3D_method_get_id_path\>\`(from_id: :ref:\`int\<class_int\>\`, to_id: :ref:\`int\<class_int\>\`, allow_partial_path: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`int\<class_int\>\`                                 :ref:\`get_point_capacity\<class_AStar3D_method_get_point_capacity\>\`() \|const\|
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`       :ref:\`get_point_connections\<class_AStar3D_method_get_point_connections\>\`(id: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`get_point_count\<class_AStar3D_method_get_point_count\>\`() \|const\|
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`       :ref:\`get_point_ids\<class_AStar3D_method_get_point_ids\>\`()
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`get_point_path\<class_AStar3D_method_get_point_path\>\`(from_id: :ref:\`int\<class_int\>\`, to_id: :ref:\`int\<class_int\>\`, allow_partial_path: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`get_point_position\<class_AStar3D_method_get_point_position\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                             :ref:\`get_point_weight_scale\<class_AStar3D_method_get_point_weight_scale\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`has_point\<class_AStar3D_method_has_point\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                               :ref:\`is_point_disabled\<class_AStar3D_method_is_point_disabled\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                  :ref:\`remove_point\<class_AStar3D_method_remove_point\>\`(id: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`reserve_space\<class_AStar3D_method_reserve_space\>\`(num_nodes: :ref:\`int\<class_int\>\`)
  \|void\|                                                  :ref:\`set_point_disabled\<class_AStar3D_method_set_point_disabled\>\`(id: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                  :ref:\`set_point_position\<class_AStar3D_method_set_point_position\>\`(id: :ref:\`int\<class_int\>\`, position: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                  :ref:\`set_point_weight_scale\<class_AStar3D_method_set_point_weight_scale\>\`(id: :ref:\`int\<class_int\>\`, weight_scale: :ref:\`float\<class_float\>\`)
  --------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **neighbor_filter_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_AStar3D_property_neighbor_filter_enabled\>\`

- \|void\| **set_neighbor_filter_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_neighbor_filter_enabled**()

If `true`{.docutils .literal} enables the filtering of neighbors via
:ref:\`_filter_neighbor()\<class_AStar3D_private_method__filter_neighbor\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **_compute_cost**(from_id:
:ref:\`int\<class_int\>\`, to_id: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\| :ref:\`🔗\<class_AStar3D_private_method__compute_cost\>\`

Called when computing the cost between two connected points.

Note that this function is hidden in the default **AStar3D** class.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_estimate_cost**(from_id:
:ref:\`int\<class_int\>\`, end_id: :ref:\`int\<class_int\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_AStar3D_private_method__estimate_cost\>\`

Called when estimating the cost between a point and the path\'s ending
point.

Note that this function is hidden in the default **AStar3D** class.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_filter_neighbor**(from_id:
:ref:\`int\<class_int\>\`, neighbor_id: :ref:\`int\<class_int\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_AStar3D_private_method__filter_neighbor\>\`

Called when neighboring point enters processing and if
:ref:\`neighbor_filter_enabled\<class_AStar3D_property_neighbor_filter_enabled\>\`
is `true`{.docutils .literal}. If `true`{.docutils .literal} is returned
the point will not be processed.

Note that this function is hidden in the default **AStar3D** class.

------------------------------------------------------------------------

\|void\| **add_point**(id: :ref:\`int\<class_int\>\`, position:
:ref:\`Vector3\<class_Vector3\>\`, weight_scale:
:ref:\`float\<class_float\>\` = 1.0)
:ref:\`🔗\<class_AStar3D_method_add_point\>\`

Adds a new point at the given position with the given identifier. The
`id`{.docutils .literal} must be 0 or larger, and the
`weight_scale`{.docutils .literal} must be 0.0 or greater.

The `weight_scale`{.docutils .literal} is multiplied by the result of
:ref:\`_compute_cost()\<class_AStar3D_private_method__compute_cost\>\`
when determining the overall cost of traveling across a segment from a
neighboring point to this point. Thus, all else being equal, the
algorithm prefers points with lower `weight_scale`{.docutils .literal}s
to form a path.

If there already exists a point for the given `id`{.docutils .literal},
its position and weight scale are updated to the given values.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **are_points_connected**(id:
:ref:\`int\<class_int\>\`, to_id: :ref:\`int\<class_int\>\`,
bidirectional: :ref:\`bool\<class_bool\>\` = true) \|const\|
:ref:\`🔗\<class_AStar3D_method_are_points_connected\>\`

Returns whether the two given points are directly connected by a
segment. If `bidirectional`{.docutils .literal} is `false`{.docutils
.literal}, returns whether movement from `id`{.docutils .literal} to
`to_id`{.docutils .literal} is possible through this segment.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_AStar3D_method_clear\>\`

Clears all the points and segments.

------------------------------------------------------------------------

\|void\| **connect_points**(id: :ref:\`int\<class_int\>\`, to_id:
:ref:\`int\<class_int\>\`, bidirectional: :ref:\`bool\<class_bool\>\` =
true) :ref:\`🔗\<class_AStar3D_method_connect_points\>\`

Creates a segment between the given points. If `bidirectional`{.docutils
.literal} is `false`{.docutils .literal}, only movement from
`id`{.docutils .literal} to `to_id`{.docutils .literal} is allowed, not
the reverse direction.

------------------------------------------------------------------------

\|void\| **disconnect_points**(id: :ref:\`int\<class_int\>\`, to_id:
:ref:\`int\<class_int\>\`, bidirectional: :ref:\`bool\<class_bool\>\` =
true) :ref:\`🔗\<class_AStar3D_method_disconnect_points\>\`

Deletes the segment between the given points. If
`bidirectional`{.docutils .literal} is `false`{.docutils .literal}, only
movement from `id`{.docutils .literal} to `to_id`{.docutils .literal} is
prevented, and a unidirectional segment possibly remains.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_available_point_id**() \|const\|
:ref:\`🔗\<class_AStar3D_method_get_available_point_id\>\`

Returns the next available point ID with no point associated to it.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_closest_point**(to_position:
:ref:\`Vector3\<class_Vector3\>\`, include_disabled:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_AStar3D_method_get_closest_point\>\`

Returns the ID of the closest point to `to_position`{.docutils
.literal}, optionally taking disabled points into account. Returns
[`-1`{.docutils .literal}](.pre) if there are no points in the points
pool.

**Note:** If several points are the closest to `to_position`{.docutils
.literal}, the one with the smallest ID will be returned, ensuring a
deterministic result.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_closest_position_in_segment**(to_position:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_AStar3D_method_get_closest_position_in_segment\>\`

Returns the closest position to `to_position`{.docutils .literal} that
resides inside a segment between two connected points.

The result is in the segment that goes from `y = 0`{.docutils .literal}
to `y = 5`{.docutils .literal}. It\'s the closest position in the
segment to the given point.

------------------------------------------------------------------------

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**get_id_path**(from_id: :ref:\`int\<class_int\>\`, to_id:
:ref:\`int\<class_int\>\`, allow_partial_path:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_AStar3D_method_get_id_path\>\`

Returns an array with the IDs of the points that form the path found by
AStar3D between the given points. The array is ordered from the starting
point to the ending point of the path.

If `from_id`{.docutils .literal} point is disabled, returns an empty
array (even if `from_id == to_id`{.docutils .literal}).

If `from_id`{.docutils .literal} point is not disabled, there is no
valid path to the target, and `allow_partial_path`{.docutils .literal}
is `true`{.docutils .literal}, returns a path to the point closest to
the target that can be reached.

**Note:** When `allow_partial_path`{.docutils .literal} is
`true`{.docutils .literal} and `to_id`{.docutils .literal} is disabled
the search may take an unusually long time to finish.

If you change the 2nd point\'s weight to 3, then the result will be
`[1, 4, 3]`{.docutils .literal} instead, because now even though the
distance is longer, it\'s \"easier\" to get through point 4 than through
point 2.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_point_capacity**() \|const\|
:ref:\`🔗\<class_AStar3D_method_get_point_capacity\>\`

Returns the capacity of the structure backing the points, useful in
conjunction with
:ref:\`reserve_space()\<class_AStar3D_method_reserve_space\>\`.

------------------------------------------------------------------------

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**get_point_connections**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AStar3D_method_get_point_connections\>\`

Returns an array with the IDs of the points that form the connection
with the given point.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_point_count**() \|const\|
:ref:\`🔗\<class_AStar3D_method_get_point_count\>\`

Returns the number of points currently in the points pool.

------------------------------------------------------------------------

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\` **get_point_ids**()
:ref:\`🔗\<class_AStar3D_method_get_point_ids\>\`

Returns an array of all point IDs.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**get_point_path**(from_id: :ref:\`int\<class_int\>\`, to_id:
:ref:\`int\<class_int\>\`, allow_partial_path:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_AStar3D_method_get_point_path\>\`

Returns an array with the points that are in the path found by AStar3D
between the given points. The array is ordered from the starting point
to the ending point of the path.

If `from_id`{.docutils .literal} point is disabled, returns an empty
array (even if `from_id == to_id`{.docutils .literal}).

If `from_id`{.docutils .literal} point is not disabled, there is no
valid path to the target, and `allow_partial_path`{.docutils .literal}
is `true`{.docutils .literal}, returns a path to the point closest to
the target that can be reached.

**Note:** This method is not thread-safe; it can only be used from a
single :ref:\`Thread\<class_Thread\>\` at a given time. Consider using
:ref:\`Mutex\<class_Mutex\>\` to ensure exclusive access to one thread
to avoid race conditions.

Additionally, when `allow_partial_path`{.docutils .literal} is
`true`{.docutils .literal} and `to_id`{.docutils .literal} is disabled
the search may take an unusually long time to finish.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_point_position**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AStar3D_method_get_point_position\>\`

Returns the position of the point associated with the given
`id`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_point_weight_scale**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AStar3D_method_get_point_weight_scale\>\`

Returns the weight scale of the point associated with the given
`id`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_point**(id: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_AStar3D_method_has_point\>\`

Returns whether a point associated with the given `id`{.docutils
.literal} exists.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_point_disabled**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AStar3D_method_is_point_disabled\>\`

Returns whether a point is disabled or not for pathfinding. By default,
all points are enabled.

------------------------------------------------------------------------

\|void\| **remove_point**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AStar3D_method_remove_point\>\`

Removes the point associated with the given `id`{.docutils .literal}
from the points pool.

------------------------------------------------------------------------

\|void\| **reserve_space**(num_nodes: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AStar3D_method_reserve_space\>\`

Reserves space internally for `num_nodes`{.docutils .literal} points.
Useful if you\'re adding a known large number of points at once, such as
points on a grid.

------------------------------------------------------------------------

\|void\| **set_point_disabled**(id: :ref:\`int\<class_int\>\`, disabled:
:ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_AStar3D_method_set_point_disabled\>\`

Disables or enables the specified point for pathfinding. Useful for
making a temporary obstacle.

------------------------------------------------------------------------

\|void\| **set_point_position**(id: :ref:\`int\<class_int\>\`, position:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_AStar3D_method_set_point_position\>\`

Sets the `position`{.docutils .literal} for the point with the given
`id`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_point_weight_scale**(id: :ref:\`int\<class_int\>\`,
weight_scale: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AStar3D_method_set_point_weight_scale\>\`

Sets the `weight_scale`{.docutils .literal} for the point with the given
`id`{.docutils .literal}. The `weight_scale`{.docutils .literal} is
multiplied by the result of
:ref:\`_compute_cost()\<class_AStar3D_private_method__compute_cost\>\`
when determining the overall cost of traveling across a segment from a
neighboring point to this point.
:::
::::::::
:::::::::
