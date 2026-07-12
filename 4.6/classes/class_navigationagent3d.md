::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#navigationagent3d .section}
[]{#class-navigationagent3d}

# NavigationAgent3D

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`Node\<class_Node\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 3D agent used to pathfind to a position while avoiding obstacles.

::: {#description .classref-introduction-group .section}
## Description

A 3D agent used to pathfind to a position while avoiding static and
dynamic obstacles. The calculation can be used by the parent node to
dynamically move it along the path. Requires navigation data to work
correctly.

Dynamic obstacles are avoided using RVO collision avoidance. Avoidance
is computed before physics, so the pathfinding information can be used
safely in the physics step.

**Note:** After setting the
:ref:\`target_position\<class_NavigationAgent3D_property_target_position\>\`
property, the
:ref:\`get_next_path_position()\<class_NavigationAgent3D_method_get_next_path_position\>\`
method must be used once every physics frame to update the internal path
logic of the navigation agent. The vector position it returns should be
used as the next movement position for the agent\'s parent node.

**Note:** Several methods of this class, such as
:ref:\`get_next_path_position()\<class_NavigationAgent3D_method_get_next_path_position\>\`,
can trigger a new path calculation. Calling these in your callback to an
agent\'s signal, such as
:ref:\`waypoint_reached\<class_NavigationAgent3D_signal_waypoint_reached\>\`,
can cause infinite recursion. It is recommended to call these methods in
the physics step or, alternatively, delay their call until the end of
the frame (see
:ref:\`Object.call_deferred()\<class_Object_method_call_deferred\>\` or
:ref:\`Object.CONNECT_DEFERRED\<class_Object_constant_CONNECT_DEFERRED\>\`).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using NavigationAgents
  \<../tutorials/navigation/navigation_using_navigationagents\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`bool\<class_bool\>\`                                                                            :ref:\`avoidance_enabled\<class_NavigationAgent3D_property_avoidance_enabled\>\`                         `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                                              :ref:\`avoidance_layers\<class_NavigationAgent3D_property_avoidance_layers\>\`                           `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                                              :ref:\`avoidance_mask\<class_NavigationAgent3D_property_avoidance_mask\>\`                               `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`avoidance_priority\<class_NavigationAgent3D_property_avoidance_priority\>\`                       `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                                            :ref:\`debug_enabled\<class_NavigationAgent3D_property_debug_enabled\>\`                                 `false`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                                                                          :ref:\`debug_path_custom_color\<class_NavigationAgent3D_property_debug_path_custom_color\>\`             `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`debug_path_custom_point_size\<class_NavigationAgent3D_property_debug_path_custom_point_size\>\`   `4.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                                            :ref:\`debug_use_custom\<class_NavigationAgent3D_property_debug_use_custom\>\`                           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`height\<class_NavigationAgent3D_property_height\>\`                                               `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                                            :ref:\`keep_y_velocity\<class_NavigationAgent3D_property_keep_y_velocity\>\`                             `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                                              :ref:\`max_neighbors\<class_NavigationAgent3D_property_max_neighbors\>\`                                 `10`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`max_speed\<class_NavigationAgent3D_property_max_speed\>\`                                         `10.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                                              :ref:\`navigation_layers\<class_NavigationAgent3D_property_navigation_layers\>\`                         `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`neighbor_distance\<class_NavigationAgent3D_property_neighbor_distance\>\`                         `50.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`path_desired_distance\<class_NavigationAgent3D_property_path_desired_distance\>\`                 `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`path_height_offset\<class_NavigationAgent3D_property_path_height_offset\>\`                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`path_max_distance\<class_NavigationAgent3D_property_path_max_distance\>\`                         `5.0`{.docutils .literal}
  \|bitfield\|\[:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`\]   :ref:\`path_metadata_flags\<class_NavigationAgent3D_property_path_metadata_flags\>\`                     `7`{.docutils .literal}
  :ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`                 :ref:\`path_postprocessing\<class_NavigationAgent3D_property_path_postprocessing\>\`                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`path_return_max_length\<class_NavigationAgent3D_property_path_return_max_length\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`path_return_max_radius\<class_NavigationAgent3D_property_path_return_max_radius\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`path_search_max_distance\<class_NavigationAgent3D_property_path_search_max_distance\>\`           `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                                              :ref:\`path_search_max_polygons\<class_NavigationAgent3D_property_path_search_max_polygons\>\`           `4096`{.docutils .literal}
  :ref:\`PathfindingAlgorithm\<enum_NavigationPathQueryParameters3D_PathfindingAlgorithm\>\`             :ref:\`pathfinding_algorithm\<class_NavigationAgent3D_property_pathfinding_algorithm\>\`                 `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`radius\<class_NavigationAgent3D_property_radius\>\`                                               `0.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`simplify_epsilon\<class_NavigationAgent3D_property_simplify_epsilon\>\`                           `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                                            :ref:\`simplify_path\<class_NavigationAgent3D_property_simplify_path\>\`                                 `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`target_desired_distance\<class_NavigationAgent3D_property_target_desired_distance\>\`             `1.0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                                                      :ref:\`target_position\<class_NavigationAgent3D_property_target_position\>\`                             `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`time_horizon_agents\<class_NavigationAgent3D_property_time_horizon_agents\>\`                     `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                          :ref:\`time_horizon_obstacles\<class_NavigationAgent3D_property_time_horizon_obstacles\>\`               `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                                            :ref:\`use_3d_avoidance\<class_NavigationAgent3D_property_use_3d_avoidance\>\`                           `false`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                                                      :ref:\`velocity\<class_NavigationAgent3D_property_velocity\>\`                                           `Vector3(0, 0, 0)`{.docutils .literal}
  ------------------------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`                                               :ref:\`distance_to_target\<class_NavigationAgent3D_method_distance_to_target\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`get_avoidance_layer_value\<class_NavigationAgent3D_method_get_avoidance_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`get_avoidance_mask_value\<class_NavigationAgent3D_method_get_avoidance_mask_value\>\`(mask_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`                     :ref:\`get_current_navigation_path\<class_NavigationAgent3D_method_get_current_navigation_path\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                   :ref:\`get_current_navigation_path_index\<class_NavigationAgent3D_method_get_current_navigation_path_index\>\`() \|const\|
  :ref:\`NavigationPathQueryResult3D\<class_NavigationPathQueryResult3D\>\`   :ref:\`get_current_navigation_result\<class_NavigationAgent3D_method_get_current_navigation_result\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                           :ref:\`get_final_position\<class_NavigationAgent3D_method_get_final_position\>\`()
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`get_navigation_layer_value\<class_NavigationAgent3D_method_get_navigation_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                                   :ref:\`get_navigation_map\<class_NavigationAgent3D_method_get_navigation_map\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                           :ref:\`get_next_path_position\<class_NavigationAgent3D_method_get_next_path_position\>\`()
  :ref:\`float\<class_float\>\`                                               :ref:\`get_path_length\<class_NavigationAgent3D_method_get_path_length\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`                                                   :ref:\`get_rid\<class_NavigationAgent3D_method_get_rid\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`is_navigation_finished\<class_NavigationAgent3D_method_is_navigation_finished\>\`()
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`is_target_reachable\<class_NavigationAgent3D_method_is_target_reachable\>\`()
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`is_target_reached\<class_NavigationAgent3D_method_is_target_reached\>\`() \|const\|
  \|void\|                                                                    :ref:\`set_avoidance_layer_value\<class_NavigationAgent3D_method_set_avoidance_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                    :ref:\`set_avoidance_mask_value\<class_NavigationAgent3D_method_set_avoidance_mask_value\>\`(mask_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                    :ref:\`set_navigation_layer_value\<class_NavigationAgent3D_method_set_navigation_layer_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                    :ref:\`set_navigation_map\<class_NavigationAgent3D_method_set_navigation_map\>\`(navigation_map: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                    :ref:\`set_velocity_forced\<class_NavigationAgent3D_method_set_velocity_forced\>\`(velocity: :ref:\`Vector3\<class_Vector3\>\`)
  --------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**link_reached**(details: :ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_NavigationAgent3D_signal_link_reached\>\`

Signals that the agent reached a navigation link. Emitted when the agent
moves within
:ref:\`path_desired_distance\<class_NavigationAgent3D_property_path_desired_distance\>\`
of the next position of the path when that position is a navigation
link.

The details dictionary may contain the following keys depending on the
value of
:ref:\`path_metadata_flags\<class_NavigationAgent3D_property_path_metadata_flags\>\`:

- `position`{.docutils .literal}: The start position of the link that
  was reached.
- `type`{.docutils .literal}: Always
  :ref:\`NavigationPathQueryResult3D.PATH_SEGMENT_TYPE_LINK\<class_NavigationPathQueryResult3D_constant_PATH_SEGMENT_TYPE_LINK\>\`.
- `rid`{.docutils .literal}: The :ref:\`RID\<class_RID\>\` of the link.
- `owner`{.docutils .literal}: The object which manages the link
  (usually :ref:\`NavigationLink3D\<class_NavigationLink3D\>\`).
- `link_entry_position`{.docutils .literal}: If `owner`{.docutils
  .literal} is available and the owner is a
  :ref:\`NavigationLink3D\<class_NavigationLink3D\>\`, it will contain
  the global position of the link\'s point the agent is entering.
- `link_exit_position`{.docutils .literal}: If `owner`{.docutils
  .literal} is available and the owner is a
  :ref:\`NavigationLink3D\<class_NavigationLink3D\>\`, it will contain
  the global position of the link\'s point which the agent is exiting.

------------------------------------------------------------------------

**navigation_finished**()
:ref:\`🔗\<class_NavigationAgent3D_signal_navigation_finished\>\`

Signals that the agent\'s navigation has finished. If the target is
reachable, navigation ends when the target is reached. If the target is
unreachable, navigation ends when the last waypoint of the path is
reached. This signal is emitted only once per loaded path.

This signal will be emitted just after
:ref:\`target_reached\<class_NavigationAgent3D_signal_target_reached\>\`
when the target is reachable.

------------------------------------------------------------------------

**path_changed**()
:ref:\`🔗\<class_NavigationAgent3D_signal_path_changed\>\`

Emitted when the agent had to update the loaded path:

- because path was previously empty.
- because navigation map has changed.
- because agent pushed further away from the current path segment than
  the
  :ref:\`path_max_distance\<class_NavigationAgent3D_property_path_max_distance\>\`.

------------------------------------------------------------------------

**target_reached**()
:ref:\`🔗\<class_NavigationAgent3D_signal_target_reached\>\`

Signals that the agent reached the target, i.e. the agent moved within
:ref:\`target_desired_distance\<class_NavigationAgent3D_property_target_desired_distance\>\`
of the
:ref:\`target_position\<class_NavigationAgent3D_property_target_position\>\`.
This signal is emitted only once per loaded path.

This signal will be emitted just before
:ref:\`navigation_finished\<class_NavigationAgent3D_signal_navigation_finished\>\`
when the target is reachable.

It may not always be possible to reach the target but it should always
be possible to reach the final position. See
:ref:\`get_final_position()\<class_NavigationAgent3D_method_get_final_position\>\`.

------------------------------------------------------------------------

**velocity_computed**(safe_velocity: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_NavigationAgent3D_signal_velocity_computed\>\`

Notifies when the collision avoidance velocity is calculated. Emitted
every update as long as
:ref:\`avoidance_enabled\<class_NavigationAgent3D_property_avoidance_enabled\>\`
is `true`{.docutils .literal} and the agent has a navigation map.

------------------------------------------------------------------------

**waypoint_reached**(details: :ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_NavigationAgent3D_signal_waypoint_reached\>\`

Signals that the agent reached a waypoint. Emitted when the agent moves
within
:ref:\`path_desired_distance\<class_NavigationAgent3D_property_path_desired_distance\>\`
of the next position of the path.

The details dictionary may contain the following keys depending on the
value of
:ref:\`path_metadata_flags\<class_NavigationAgent3D_property_path_metadata_flags\>\`:

- `position`{.docutils .literal}: The position of the waypoint that was
  reached.
- `type`{.docutils .literal}: The type of navigation primitive (region
  or link) that contains this waypoint.
- `rid`{.docutils .literal}: The :ref:\`RID\<class_RID\>\` of the
  containing navigation primitive (region or link).
- `owner`{.docutils .literal}: The object which manages the containing
  navigation primitive (region or link).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **avoidance_enabled** = `false`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_avoidance_enabled\>\`

- \|void\| **set_avoidance_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_avoidance_enabled**()

If `true`{.docutils .literal} the agent is registered for an RVO
avoidance callback on the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`. When
:ref:\`velocity\<class_NavigationAgent3D_property_velocity\>\` is set
and the processing is completed a `safe_velocity`{.docutils .literal}
Vector3 is received with a signal connection to
:ref:\`velocity_computed\<class_NavigationAgent3D_signal_velocity_computed\>\`.
Avoidance processing with many registered agents has a significant
performance cost and should only be enabled on agents that currently
require it.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **avoidance_layers** = `1`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_avoidance_layers\>\`

- \|void\| **set_avoidance_layers**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_avoidance_layers**()

A bitfield determining the avoidance layers for this NavigationAgent.
Other agents with a matching bit on the
:ref:\`avoidance_mask\<class_NavigationAgent3D_property_avoidance_mask\>\`
will avoid this agent.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **avoidance_mask** = `1`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_avoidance_mask\>\`

- \|void\| **set_avoidance_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_avoidance_mask**()

A bitfield determining what other avoidance agents and obstacles this
NavigationAgent will avoid when a bit matches at least one of their
:ref:\`avoidance_layers\<class_NavigationAgent3D_property_avoidance_layers\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **avoidance_priority** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_avoidance_priority\>\`

- \|void\| **set_avoidance_priority**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_avoidance_priority**()

The agent does not adjust the velocity for other agents that would match
the
:ref:\`avoidance_mask\<class_NavigationAgent3D_property_avoidance_mask\>\`
but have a lower
:ref:\`avoidance_priority\<class_NavigationAgent3D_property_avoidance_priority\>\`.
This in turn makes the other agents with lower priority adjust their
velocities even more to avoid collision with this agent.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **debug_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_NavigationAgent3D_property_debug_enabled\>\`

- \|void\| **set_debug_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_debug_enabled**()

If `true`{.docutils .literal} shows debug visuals for this agent.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **debug_path_custom_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_debug_path_custom_color\>\`

- \|void\| **set_debug_path_custom_color**(value:
  :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_debug_path_custom_color**()

If
:ref:\`debug_use_custom\<class_NavigationAgent3D_property_debug_use_custom\>\`
is `true`{.docutils .literal} uses this color for this agent instead of
global color.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **debug_path_custom_point_size** =
`4.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_debug_path_custom_point_size\>\`

- \|void\| **set_debug_path_custom_point_size**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_debug_path_custom_point_size**()

If
:ref:\`debug_use_custom\<class_NavigationAgent3D_property_debug_use_custom\>\`
is `true`{.docutils .literal} uses this rasterized point size for
rendering path points for this agent instead of global point size.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **debug_use_custom** = `false`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_debug_use_custom\>\`

- \|void\| **set_debug_use_custom**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_debug_use_custom**()

If `true`{.docutils .literal} uses the defined
:ref:\`debug_path_custom_color\<class_NavigationAgent3D_property_debug_path_custom_color\>\`
for this agent instead of global color.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **height** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

The height of the avoidance agent. Agents will ignore other agents or
obstacles that are above or below their current position + height in 2D
avoidance. Does nothing in 3D avoidance which uses radius spheres alone.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **keep_y_velocity** = `true`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_keep_y_velocity\>\`

- \|void\| **set_keep_y_velocity**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_keep_y_velocity**()

If `true`{.docutils .literal}, and the agent uses 2D avoidance, it will
remember the set y-axis velocity and reapply it after the avoidance
step. While 2D avoidance has no y-axis and simulates on a flat plane
this setting can help to soften the most obvious clipping on uneven 3D
geometry.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_neighbors** = `10`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_max_neighbors\>\`

- \|void\| **set_max_neighbors**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_neighbors**()

The maximum number of neighbors for the agent to consider.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **max_speed** = `10.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_max_speed\>\`

- \|void\| **set_max_speed**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_max_speed**()

The maximum speed that an agent can move.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **navigation_layers** = `1`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_navigation_layers\>\`

- \|void\| **set_navigation_layers**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_navigation_layers**()

A bitfield determining which navigation layers of navigation regions
this agent will use to calculate a path. Changing it during runtime will
clear the current navigation path and generate a new one, according to
the new navigation layers.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **neighbor_distance** = `50.0`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_neighbor_distance\>\`

- \|void\| **set_neighbor_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_neighbor_distance**()

The distance to search for other agents.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_desired_distance** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_path_desired_distance\>\`

- \|void\| **set_path_desired_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_path_desired_distance**()

The distance threshold before a path point is considered to be reached.
This allows agents to not have to hit a path point on the path exactly,
but only to reach its general area. If this value is set too high, the
NavigationAgent will skip points on the path, which can lead to it
leaving the navigation mesh. If this value is set too low, the
NavigationAgent will be stuck in a repath loop because it will
constantly overshoot the distance to the next point on each physics
frame update.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_height_offset** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_path_height_offset\>\`

- \|void\| **set_path_height_offset**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_path_height_offset**()

The height offset is subtracted from the y-axis value of any vector path
position for this NavigationAgent. The NavigationAgent height offset
does not change or influence the navigation mesh or pathfinding query
result. Additional navigation maps that use regions with navigation
meshes that the developer baked with appropriate agent radius or height
values are required to support different-sized agents.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_max_distance** = `5.0`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_path_max_distance\>\`

- \|void\| **set_path_max_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_path_max_distance**()

The maximum distance the agent is allowed away from the ideal path to
the final position. This can happen due to trying to avoid collisions.
When the maximum distance is exceeded, it recalculates the ideal path.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`\]
**path_metadata_flags** = `7`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_path_metadata_flags\>\`

- \|void\| **set_path_metadata_flags**(value:
  \|bitfield\|\[:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`\])
- \|bitfield\|\[:ref:\`PathMetadataFlags\<enum_NavigationPathQueryParameters3D_PathMetadataFlags\>\`\]
  **get_path_metadata_flags**()

Additional information to return with the navigation path.

------------------------------------------------------------------------

:ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`
**path_postprocessing** = `0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_path_postprocessing\>\`

- \|void\| **set_path_postprocessing**(value:
  :ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`)
- :ref:\`PathPostProcessing\<enum_NavigationPathQueryParameters3D_PathPostProcessing\>\`
  **get_path_postprocessing**()

The path postprocessing applied to the raw path corridor found by the
:ref:\`pathfinding_algorithm\<class_NavigationAgent3D_property_pathfinding_algorithm\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_return_max_length** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_path_return_max_length\>\`

- \|void\| **set_path_return_max_length**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_path_return_max_length**()

The maximum allowed length of the returned path in world units. A path
will be clipped when going over this length.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_return_max_radius** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_path_return_max_radius\>\`

- \|void\| **set_path_return_max_radius**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_path_return_max_radius**()

The maximum allowed radius in world units that the returned path can be
from the path start. The path will be clipped when going over this
radius. Compared to
:ref:\`path_return_max_length\<class_NavigationAgent3D_property_path_return_max_length\>\`,
this allows the agent to go that much further, if they need to walk
around a corner.

**Note:** This will perform a sphere clip considering only the actual
navigation mesh path points with the first path position being the
sphere\'s center.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **path_search_max_distance** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_path_search_max_distance\>\`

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
:ref:\`🔗\<class_NavigationAgent3D_property_path_search_max_polygons\>\`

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
:ref:\`🔗\<class_NavigationAgent3D_property_pathfinding_algorithm\>\`

- \|void\| **set_pathfinding_algorithm**(value:
  :ref:\`PathfindingAlgorithm\<enum_NavigationPathQueryParameters3D_PathfindingAlgorithm\>\`)
- :ref:\`PathfindingAlgorithm\<enum_NavigationPathQueryParameters3D_PathfindingAlgorithm\>\`
  **get_pathfinding_algorithm**()

The pathfinding algorithm used in the path query.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The radius of the avoidance agent. This is the \"body\" of the avoidance
agent and not the avoidance maneuver starting radius (which is
controlled by
:ref:\`neighbor_distance\<class_NavigationAgent3D_property_neighbor_distance\>\`).

Does not affect normal pathfinding. To change an actor\'s pathfinding
radius bake :ref:\`NavigationMesh\<class_NavigationMesh\>\` resources
with a different
:ref:\`NavigationMesh.agent_radius\<class_NavigationMesh_property_agent_radius\>\`
property and use different navigation maps for each actor size.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **simplify_epsilon** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_simplify_epsilon\>\`

- \|void\| **set_simplify_epsilon**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_simplify_epsilon**()

The path simplification amount in worlds units.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **simplify_path** = `false`{.docutils
.literal} :ref:\`🔗\<class_NavigationAgent3D_property_simplify_path\>\`

- \|void\| **set_simplify_path**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_simplify_path**()

If `true`{.docutils .literal} a simplified version of the path will be
returned with less critical path points removed. The simplification
amount is controlled by
:ref:\`simplify_epsilon\<class_NavigationAgent3D_property_simplify_epsilon\>\`.
The simplification uses a variant of Ramer-Douglas-Peucker algorithm for
curve point decimation.

Path simplification can be helpful to mitigate various path following
issues that can arise with certain agent types and script behaviors.
E.g. \"steering\" agents or avoidance in \"open fields\".

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **target_desired_distance** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_target_desired_distance\>\`

- \|void\| **set_target_desired_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_target_desired_distance**()

The distance threshold before the target is considered to be reached. On
reaching the target,
:ref:\`target_reached\<class_NavigationAgent3D_signal_target_reached\>\`
is emitted and navigation ends (see
:ref:\`is_navigation_finished()\<class_NavigationAgent3D_method_is_navigation_finished\>\`
and
:ref:\`navigation_finished\<class_NavigationAgent3D_signal_navigation_finished\>\`).

You can make navigation end early by setting this property to a value
greater than
:ref:\`path_desired_distance\<class_NavigationAgent3D_property_path_desired_distance\>\`
(navigation will end before reaching the last waypoint).

You can also make navigation end closer to the target than each
individual path position by setting this property to a value lower than
:ref:\`path_desired_distance\<class_NavigationAgent3D_property_path_desired_distance\>\`
(navigation won\'t immediately end when reaching the last waypoint).
However, if the value set is too low, the agent will be stuck in a
repath loop because it will constantly overshoot the distance to the
target on each physics frame update.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **target_position** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_target_position\>\`

- \|void\| **set_target_position**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_target_position**()

If set, a new navigation path from the current agent position to the
:ref:\`target_position\<class_NavigationAgent3D_property_target_position\>\`
is requested from the NavigationServer.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **time_horizon_agents** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_time_horizon_agents\>\`

- \|void\| **set_time_horizon_agents**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_time_horizon_agents**()

The minimal amount of time for which this agent\'s velocities, that are
computed with the collision avoidance algorithm, are safe with respect
to other agents. The larger the number, the sooner the agent will
respond to other agents, but less freedom in choosing its velocities. A
too high value will slow down agents movement considerably. Must be
positive.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **time_horizon_obstacles** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_time_horizon_obstacles\>\`

- \|void\| **set_time_horizon_obstacles**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_time_horizon_obstacles**()

The minimal amount of time for which this agent\'s velocities, that are
computed with the collision avoidance algorithm, are safe with respect
to static avoidance obstacles. The larger the number, the sooner the
agent will respond to static avoidance obstacles, but less freedom in
choosing its velocities. A too high value will slow down agents movement
considerably. Must be positive.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_3d_avoidance** = `false`{.docutils
.literal}
:ref:\`🔗\<class_NavigationAgent3D_property_use_3d_avoidance\>\`

- \|void\| **set_use_3d_avoidance**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_3d_avoidance**()

If `true`{.docutils .literal}, the agent calculates avoidance velocities
in 3D omnidirectionally, e.g. for games that take place in air,
underwater or space. Agents using 3D avoidance only avoid other agents
using 3D avoidance, and react to radius-based avoidance obstacles. They
ignore any vertex-based obstacles.

If `false`{.docutils .literal}, the agent calculates avoidance
velocities in 2D along the x and z-axes, ignoring the y-axis. Agents
using 2D avoidance only avoid other agents using 2D avoidance, and react
to radius-based avoidance obstacles or vertex-based avoidance obstacles.
Other agents using 2D avoidance that are below or above their current
position including
:ref:\`height\<class_NavigationAgent3D_property_height\>\` are ignored.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **velocity** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_NavigationAgent3D_property_velocity\>\`

- \|void\| **set_velocity**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_velocity**()

Sets the new wanted velocity for the agent. The avoidance simulation
will try to fulfill this velocity if possible but will modify it to
avoid collision with other agents and obstacles. When an agent is
teleported to a new position, use
:ref:\`set_velocity_forced()\<class_NavigationAgent3D_method_set_velocity_forced\>\`
as well to reset the internal simulation velocity.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **distance_to_target**() \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_distance_to_target\>\`

Returns the distance to the target position, using the agent\'s global
position. The user must set
:ref:\`target_position\<class_NavigationAgent3D_property_target_position\>\`
in order for this to be accurate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_avoidance_layer_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_get_avoidance_layer_value\>\`

Returns whether or not the specified layer of the
:ref:\`avoidance_layers\<class_NavigationAgent3D_property_avoidance_layers\>\`
bitmask is enabled, given a `layer_number`{.docutils .literal} between 1
and 32.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_avoidance_mask_value**(mask_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_get_avoidance_mask_value\>\`

Returns whether or not the specified mask of the
:ref:\`avoidance_mask\<class_NavigationAgent3D_property_avoidance_mask\>\`
bitmask is enabled, given a `mask_number`{.docutils .literal} between 1
and 32.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**get_current_navigation_path**() \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_get_current_navigation_path\>\`

Returns this agent\'s current path from start to finish in global
coordinates. The path only updates when the target position is changed
or the agent requires a repath. The path array is not intended to be
used in direct path movement as the agent has its own internal path
logic that would get corrupted by changing the path array manually. Use
the intended
:ref:\`get_next_path_position()\<class_NavigationAgent3D_method_get_next_path_position\>\`
once every physics frame to receive the next path point for the agents
movement as this function also updates the internal path logic.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_current_navigation_path_index**()
\|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_get_current_navigation_path_index\>\`

Returns which index the agent is currently on in the navigation path\'s
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`.

------------------------------------------------------------------------

:ref:\`NavigationPathQueryResult3D\<class_NavigationPathQueryResult3D\>\`
**get_current_navigation_result**() \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_get_current_navigation_result\>\`

Returns the path query result for the path the agent is currently
following.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_final_position**()
:ref:\`🔗\<class_NavigationAgent3D_method_get_final_position\>\`

Returns the reachable final position of the current navigation path in
global coordinates. This position can change if the agent needs to
update the navigation path which makes the agent emit the
:ref:\`path_changed\<class_NavigationAgent3D_signal_path_changed\>\`
signal.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_navigation_layer_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_get_navigation_layer_value\>\`

Returns whether or not the specified layer of the
:ref:\`navigation_layers\<class_NavigationAgent3D_property_navigation_layers\>\`
bitmask is enabled, given a `layer_number`{.docutils .literal} between 1
and 32.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_navigation_map**() \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_get_navigation_map\>\`

Returns the :ref:\`RID\<class_RID\>\` of the navigation map for this
NavigationAgent node. This function returns always the map set on the
NavigationAgent node and not the map of the abstract agent on the
NavigationServer. If the agent map is changed directly with the
NavigationServer API the NavigationAgent node will not be aware of the
map change. Use
:ref:\`set_navigation_map()\<class_NavigationAgent3D_method_set_navigation_map\>\`
to change the navigation map for the NavigationAgent and also update the
agent on the NavigationServer.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_next_path_position**()
:ref:\`🔗\<class_NavigationAgent3D_method_get_next_path_position\>\`

Returns the next position in global coordinates that can be moved to,
making sure that there are no static objects in the way. If the agent
does not have a navigation path, it will return the position of the
agent\'s parent. The use of this function once every physics frame is
required to update the internal path logic of the NavigationAgent.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_path_length**() \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_get_path_length\>\`

Returns the length of the currently calculated path. The returned value
is `0.0`{.docutils .literal}, if the path is still calculating or no
calculation has been requested yet.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_rid**() \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_get_rid\>\`

Returns the :ref:\`RID\<class_RID\>\` of this agent on the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_navigation_finished**()
:ref:\`🔗\<class_NavigationAgent3D_method_is_navigation_finished\>\`

Returns `true`{.docutils .literal} if the agent\'s navigation has
finished. If the target is reachable, navigation ends when the target is
reached. If the target is unreachable, navigation ends when the last
waypoint of the path is reached.

**Note:** While `true`{.docutils .literal} prefer to stop calling update
functions like
:ref:\`get_next_path_position()\<class_NavigationAgent3D_method_get_next_path_position\>\`.
This avoids jittering the standing agent due to calling repeated path
updates.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_target_reachable**()
:ref:\`🔗\<class_NavigationAgent3D_method_is_target_reachable\>\`

Returns `true`{.docutils .literal} if
:ref:\`get_final_position()\<class_NavigationAgent3D_method_get_final_position\>\`
is within
:ref:\`target_desired_distance\<class_NavigationAgent3D_property_target_desired_distance\>\`
of the
:ref:\`target_position\<class_NavigationAgent3D_property_target_position\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_target_reached**() \|const\|
:ref:\`🔗\<class_NavigationAgent3D_method_is_target_reached\>\`

Returns `true`{.docutils .literal} if the agent reached the target, i.e.
the agent moved within
:ref:\`target_desired_distance\<class_NavigationAgent3D_property_target_desired_distance\>\`
of the
:ref:\`target_position\<class_NavigationAgent3D_property_target_position\>\`.
It may not always be possible to reach the target but it should always
be possible to reach the final position. See
:ref:\`get_final_position()\<class_NavigationAgent3D_method_get_final_position\>\`.

------------------------------------------------------------------------

\|void\| **set_avoidance_layer_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NavigationAgent3D_method_set_avoidance_layer_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`avoidance_layers\<class_NavigationAgent3D_property_avoidance_layers\>\`
bitmask, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

\|void\| **set_avoidance_mask_value**(mask_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NavigationAgent3D_method_set_avoidance_mask_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
mask in the
:ref:\`avoidance_mask\<class_NavigationAgent3D_property_avoidance_mask\>\`
bitmask, given a `mask_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

\|void\| **set_navigation_layer_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_NavigationAgent3D_method_set_navigation_layer_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`navigation_layers\<class_NavigationAgent3D_property_navigation_layers\>\`
bitmask, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

\|void\| **set_navigation_map**(navigation_map:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_NavigationAgent3D_method_set_navigation_map\>\`

Sets the :ref:\`RID\<class_RID\>\` of the navigation map this
NavigationAgent node should use and also updates the `agent`{.docutils
.literal} on the NavigationServer.

------------------------------------------------------------------------

\|void\| **set_velocity_forced**(velocity:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_NavigationAgent3D_method_set_velocity_forced\>\`

Replaces the internal velocity in the collision avoidance simulation
with `velocity`{.docutils .literal}. When an agent is teleported to a
new position this function should be used in the same frame. If called
frequently this function can get agents stuck.
:::
::::::::::
:::::::::::
