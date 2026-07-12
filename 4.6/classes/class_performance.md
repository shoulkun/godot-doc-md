:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#performance .section}
[]{#class-performance}

# Performance

**Inherits:** :ref:\`Object\<class_Object\>\`

Exposes performance-related data.

::: {#description .classref-introduction-group .section}
## Description

This class provides access to a number of different monitors related to
performance, such as memory usage, draw calls, and FPS. These are the
same as the values displayed in the **Monitor** tab in the editor\'s
**Debugger** panel. By using the
:ref:\`get_monitor()\<class_Performance_method_get_monitor\>\` method of
this class, you can access this data from your code.

You can add custom monitors using the
:ref:\`add_custom_monitor()\<class_Performance_method_add_custom_monitor\>\`
method. Custom monitors are available in **Monitor** tab in the
editor\'s **Debugger** panel together with built-in monitors.

**Note:** Some of the built-in monitors are only available in debug mode
and will always return `0`{.docutils .literal} when used in a project
exported in release mode.

**Note:** Some of the built-in monitors are not updated in real-time for
performance reasons, so there may be a delay of up to 1 second between
changes.

**Note:** Custom monitors do not support negative values. Negative
values are clamped to 0.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                   :ref:\`add_custom_monitor\<class_Performance_method_add_custom_monitor\>\`(id: :ref:\`StringName\<class_StringName\>\`, callable: :ref:\`Callable\<class_Callable\>\`, arguments: :ref:\`Array\<class_Array\>\` = \[\], type: :ref:\`MonitorType\<enum_Performance_MonitorType\>\` = 0)
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`get_custom_monitor\<class_Performance_method_get_custom_monitor\>\`(id: :ref:\`StringName\<class_StringName\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]   :ref:\`get_custom_monitor_names\<class_Performance_method_get_custom_monitor_names\>\`()
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`get_custom_monitor_types\<class_Performance_method_get_custom_monitor_types\>\`()
  :ref:\`float\<class_float\>\`                                              :ref:\`get_monitor\<class_Performance_method_get_monitor\>\`(monitor: :ref:\`Monitor\<enum_Performance_Monitor\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_monitor_modification_time\<class_Performance_method_get_monitor_modification_time\>\`()
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_custom_monitor\<class_Performance_method_has_custom_monitor\>\`(id: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                   :ref:\`remove_custom_monitor\<class_Performance_method_remove_custom_monitor\>\`(id: :ref:\`StringName\<class_StringName\>\`)
  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Monitor**: :ref:\`🔗\<enum_Performance_Monitor\>\`

:ref:\`Monitor\<enum_Performance_Monitor\>\` **TIME_FPS** =
`0`{.docutils .literal}

The number of frames rendered in the last second. This metric is only
updated once per second, even if queried more often. *Higher is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **TIME_PROCESS** =
`1`{.docutils .literal}

Time it took to complete one frame, in seconds. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **TIME_PHYSICS_PROCESS** =
`2`{.docutils .literal}

Time it took to complete one physics frame, in seconds. *Lower is
better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **TIME_NAVIGATION_PROCESS**
= `3`{.docutils .literal}

Time it took to complete one navigation step, in seconds. This includes
navigation map updates as well as agent avoidance calculations. *Lower
is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **MEMORY_STATIC** =
`4`{.docutils .literal}

Static memory currently used, in bytes. Not available in release builds.
*Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **MEMORY_STATIC_MAX** =
`5`{.docutils .literal}

Available static memory. Not available in release builds. *Lower is
better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**MEMORY_MESSAGE_BUFFER_MAX** = `6`{.docutils .literal}

Largest amount of memory the message queue buffer has used, in bytes.
The message queue is used for deferred functions calls and
notifications. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **OBJECT_COUNT** =
`7`{.docutils .literal}

Number of objects currently instantiated (including nodes). *Lower is
better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **OBJECT_RESOURCE_COUNT** =
`8`{.docutils .literal}

Number of resources currently used. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **OBJECT_NODE_COUNT** =
`9`{.docutils .literal}

Number of nodes currently instantiated in the scene tree. This also
includes the root node. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**OBJECT_ORPHAN_NODE_COUNT** = `10`{.docutils .literal}

Number of orphan nodes, i.e. nodes which are not parented to a node of
the scene tree. *Lower is better.*

**Note:** This is only available in debug mode and will always return
`0`{.docutils .literal} when used in a project exported in release mode.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**RENDER_TOTAL_OBJECTS_IN_FRAME** = `11`{.docutils .literal}

The total number of objects in the last rendered frame. This metric
doesn\'t include culled objects (either via hiding nodes, frustum
culling or occlusion culling). *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**RENDER_TOTAL_PRIMITIVES_IN_FRAME** = `12`{.docutils .literal}

The total number of vertices or indices rendered in the last rendered
frame. This metric doesn\'t include primitives from culled objects
(either via hiding nodes, frustum culling or occlusion culling). Due to
the depth prepass and shadow passes, the number of primitives is always
higher than the actual number of vertices in the scene (typically double
or triple the original vertex count). *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**RENDER_TOTAL_DRAW_CALLS_IN_FRAME** = `13`{.docutils .literal}

The total number of draw calls performed in the last rendered frame.
This metric doesn\'t include culled objects (either via hiding nodes,
frustum culling or occlusion culling), since they do not result in draw
calls. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **RENDER_VIDEO_MEM_USED** =
`14`{.docutils .literal}

The amount of video memory used (texture and vertex memory combined, in
bytes). Since this metric also includes miscellaneous allocations, this
value is always greater than the sum of
:ref:\`RENDER_TEXTURE_MEM_USED\<class_Performance_constant_RENDER_TEXTURE_MEM_USED\>\`
and
:ref:\`RENDER_BUFFER_MEM_USED\<class_Performance_constant_RENDER_BUFFER_MEM_USED\>\`.
*Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **RENDER_TEXTURE_MEM_USED**
= `15`{.docutils .literal}

The amount of texture memory used (in bytes). *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **RENDER_BUFFER_MEM_USED**
= `16`{.docutils .literal}

The amount of render buffer memory used (in bytes). *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**PHYSICS_2D_ACTIVE_OBJECTS** = `17`{.docutils .literal}

Number of active :ref:\`RigidBody2D\<class_RigidBody2D\>\` nodes in the
game. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**PHYSICS_2D_COLLISION_PAIRS** = `18`{.docutils .literal}

Number of collision pairs in the 2D physics engine. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **PHYSICS_2D_ISLAND_COUNT**
= `19`{.docutils .literal}

Number of islands in the 2D physics engine. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**PHYSICS_3D_ACTIVE_OBJECTS** = `20`{.docutils .literal}

Number of active :ref:\`RigidBody3D\<class_RigidBody3D\>\` and
:ref:\`VehicleBody3D\<class_VehicleBody3D\>\` nodes in the game. *Lower
is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**PHYSICS_3D_COLLISION_PAIRS** = `21`{.docutils .literal}

Number of collision pairs in the 3D physics engine. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **PHYSICS_3D_ISLAND_COUNT**
= `22`{.docutils .literal}

Number of islands in the 3D physics engine. *Lower is better.*

:ref:\`Monitor\<enum_Performance_Monitor\>\` **AUDIO_OUTPUT_LATENCY** =
`23`{.docutils .literal}

Output latency of the :ref:\`AudioServer\<class_AudioServer\>\`.
Equivalent to calling
:ref:\`AudioServer.get_output_latency()\<class_AudioServer_method_get_output_latency\>\`,
it is not recommended to call this every frame.

:ref:\`Monitor\<enum_Performance_Monitor\>\` **NAVIGATION_ACTIVE_MAPS**
= `24`{.docutils .literal}

Number of active navigation maps in
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`. This also
includes the empty default navigation maps created by
:ref:\`World2D\<class_World2D\>\` and :ref:\`World3D\<class_World3D\>\`
instances.

:ref:\`Monitor\<enum_Performance_Monitor\>\` **NAVIGATION_REGION_COUNT**
= `25`{.docutils .literal}

Number of active navigation regions in
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\` **NAVIGATION_AGENT_COUNT**
= `26`{.docutils .literal}

Number of active navigation agents processing avoidance in
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\` **NAVIGATION_LINK_COUNT** =
`27`{.docutils .literal}

Number of active navigation links in
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_POLYGON_COUNT** = `28`{.docutils .literal}

Number of navigation mesh polygons in
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\` **NAVIGATION_EDGE_COUNT** =
`29`{.docutils .literal}

Number of navigation mesh polygon edges in
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_EDGE_MERGE_COUNT** = `30`{.docutils .literal}

Number of navigation mesh polygon edges that were merged due to edge key
overlap in :ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_EDGE_CONNECTION_COUNT** = `31`{.docutils .literal}

Number of polygon edges that are considered connected by edge proximity
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_EDGE_FREE_COUNT** = `32`{.docutils .literal}

Number of navigation mesh polygon edges that could not be merged in
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`. The edges still
may be connected by edge proximity or with links.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_OBSTACLE_COUNT** = `33`{.docutils .literal}

Number of active navigation obstacles in the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\` and
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**PIPELINE_COMPILATIONS_CANVAS** = `34`{.docutils .literal}

Number of pipeline compilations that were triggered by the 2D canvas
renderer.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**PIPELINE_COMPILATIONS_MESH** = `35`{.docutils .literal}

Number of pipeline compilations that were triggered by loading meshes.
These compilations will show up as longer loading times the first time a
user runs the game and the pipeline is required.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**PIPELINE_COMPILATIONS_SURFACE** = `36`{.docutils .literal}

Number of pipeline compilations that were triggered by building the
surface cache before rendering the scene. These compilations will show
up as a stutter when loading a scene the first time a user runs the game
and the pipeline is required.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**PIPELINE_COMPILATIONS_DRAW** = `37`{.docutils .literal}

Number of pipeline compilations that were triggered while drawing the
scene. These compilations will show up as stutters during gameplay the
first time a user runs the game and the pipeline is required.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**PIPELINE_COMPILATIONS_SPECIALIZATION** = `38`{.docutils .literal}

Number of pipeline compilations that were triggered to optimize the
current scene. These compilations are done in the background and should
not cause any stutters whatsoever.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_ACTIVE_MAPS** = `39`{.docutils .literal}

Number of active navigation maps in the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`. This also
includes the empty default navigation maps created by
:ref:\`World2D\<class_World2D\>\` instances.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_REGION_COUNT** = `40`{.docutils .literal}

Number of active navigation regions in the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_AGENT_COUNT** = `41`{.docutils .literal}

Number of active navigation agents processing avoidance in the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_LINK_COUNT** = `42`{.docutils .literal}

Number of active navigation links in the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_POLYGON_COUNT** = `43`{.docutils .literal}

Number of navigation mesh polygons in the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_EDGE_COUNT** = `44`{.docutils .literal}

Number of navigation mesh polygon edges in the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_EDGE_MERGE_COUNT** = `45`{.docutils .literal}

Number of navigation mesh polygon edges that were merged due to edge key
overlap in the :ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_EDGE_CONNECTION_COUNT** = `46`{.docutils .literal}

Number of polygon edges that are considered connected by edge proximity
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_EDGE_FREE_COUNT** = `47`{.docutils .literal}

Number of navigation mesh polygon edges that could not be merged in the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`. The edges still
may be connected by edge proximity or with links.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_2D_OBSTACLE_COUNT** = `48`{.docutils .literal}

Number of active navigation obstacles in the
:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_ACTIVE_MAPS** = `49`{.docutils .literal}

Number of active navigation maps in the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`. This also
includes the empty default navigation maps created by
:ref:\`World3D\<class_World3D\>\` instances.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_REGION_COUNT** = `50`{.docutils .literal}

Number of active navigation regions in the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_AGENT_COUNT** = `51`{.docutils .literal}

Number of active navigation agents processing avoidance in the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_LINK_COUNT** = `52`{.docutils .literal}

Number of active navigation links in the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_POLYGON_COUNT** = `53`{.docutils .literal}

Number of navigation mesh polygons in the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_EDGE_COUNT** = `54`{.docutils .literal}

Number of navigation mesh polygon edges in the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_EDGE_MERGE_COUNT** = `55`{.docutils .literal}

Number of navigation mesh polygon edges that were merged due to edge key
overlap in the :ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_EDGE_CONNECTION_COUNT** = `56`{.docutils .literal}

Number of polygon edges that are considered connected by edge proximity
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_EDGE_FREE_COUNT** = `57`{.docutils .literal}

Number of navigation mesh polygon edges that could not be merged in the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`. The edges still
may be connected by edge proximity or with links.

:ref:\`Monitor\<enum_Performance_Monitor\>\`
**NAVIGATION_3D_OBSTACLE_COUNT** = `58`{.docutils .literal}

Number of active navigation obstacles in the
:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`.

:ref:\`Monitor\<enum_Performance_Monitor\>\` **MONITOR_MAX** =
`59`{.docutils .literal}

Represents the size of the :ref:\`Monitor\<enum_Performance_Monitor\>\`
enum.

------------------------------------------------------------------------

enum **MonitorType**: :ref:\`🔗\<enum_Performance_MonitorType\>\`

:ref:\`MonitorType\<enum_Performance_MonitorType\>\`
**MONITOR_TYPE_QUANTITY** = `0`{.docutils .literal}

Monitor output is formatted as an integer value.

:ref:\`MonitorType\<enum_Performance_MonitorType\>\`
**MONITOR_TYPE_MEMORY** = `1`{.docutils .literal}

Monitor output is formatted as computer memory. Submitted values should
represent a number of bytes.

:ref:\`MonitorType\<enum_Performance_MonitorType\>\`
**MONITOR_TYPE_TIME** = `2`{.docutils .literal}

Monitor output is formatted as time in milliseconds. Submitted values
should represent a time in seconds (not milliseconds).

:ref:\`MonitorType\<enum_Performance_MonitorType\>\`
**MONITOR_TYPE_PERCENTAGE** = `3`{.docutils .literal}

Monitor output is formatted as a percentage. Submitted values should
represent a fractional value rather than the percentage directly, e.g.
`0.5`{.docutils .literal} for `50.00%`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_custom_monitor**(id:
:ref:\`StringName\<class_StringName\>\`, callable:
:ref:\`Callable\<class_Callable\>\`, arguments:
:ref:\`Array\<class_Array\>\` = \[\], type:
:ref:\`MonitorType\<enum_Performance_MonitorType\>\` = 0)
:ref:\`🔗\<class_Performance_method_add_custom_monitor\>\`

Adds a custom monitor with the name `id`{.docutils .literal}. You can
specify the category of the monitor using slash delimiters in
`id`{.docutils .literal} (for example: `"Game/NumberOfNPCs"`{.docutils
.literal}). If there is more than one slash delimiter, then the default
category is used. The default category is `"Custom"`{.docutils
.literal}. Prints an error if given `id`{.docutils .literal} is already
present.

The debugger calls the callable to get the value of custom monitor. The
callable must return a zero or positive integer or floating-point
number.

Callables are called with arguments supplied in argument array.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_custom_monitor**(id:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Performance_method_get_custom_monitor\>\`

Returns the value of custom monitor with given `id`{.docutils .literal}.
The callable is called to get the value of custom monitor. See also
:ref:\`has_custom_monitor()\<class_Performance_method_has_custom_monitor\>\`.
Prints an error if the given `id`{.docutils .literal} is absent.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
**get_custom_monitor_names**()
:ref:\`🔗\<class_Performance_method_get_custom_monitor_names\>\`

Returns the names of active custom monitors in an
:ref:\`Array\<class_Array\>\`.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_custom_monitor_types**()
:ref:\`🔗\<class_Performance_method_get_custom_monitor_types\>\`

Returns the :ref:\`MonitorType\<enum_Performance_MonitorType\>\` values
of active custom monitors in an :ref:\`Array\<class_Array\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_monitor**(monitor:
:ref:\`Monitor\<enum_Performance_Monitor\>\`) \|const\|
:ref:\`🔗\<class_Performance_method_get_monitor\>\`

Returns the value of one of the available built-in monitors. You should
provide one of the :ref:\`Monitor\<enum_Performance_Monitor\>\`
constants as the argument, like this:

See
:ref:\`get_custom_monitor()\<class_Performance_method_get_custom_monitor\>\`
to query custom performance monitors\' values.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_monitor_modification_time**()
:ref:\`🔗\<class_Performance_method_get_monitor_modification_time\>\`

Returns the last tick in which custom monitor was added/removed (in
microseconds since the engine started). This is set to
:ref:\`Time.get_ticks_usec()\<class_Time_method_get_ticks_usec\>\` when
the monitor is updated.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_custom_monitor**(id:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Performance_method_has_custom_monitor\>\`

Returns `true`{.docutils .literal} if custom monitor with the given
`id`{.docutils .literal} is present, `false`{.docutils .literal}
otherwise.

------------------------------------------------------------------------

\|void\| **remove_custom_monitor**(id:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Performance_method_remove_custom_monitor\>\`

Removes the custom monitor with given `id`{.docutils .literal}. Prints
an error if the given `id`{.docutils .literal} is already absent.
:::
:::::::
::::::::
