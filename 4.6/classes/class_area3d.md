:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#area3d .section}
[]{#class-area3d}

# Area3D

**Inherits:** :ref:\`CollisionObject3D\<class_CollisionObject3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A region of 3D space that detects other
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\`s entering or
exiting it.

::: {#description .classref-introduction-group .section}
## Description

**Area3D** is a region of 3D space defined by one or multiple
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` or
:ref:\`CollisionPolygon3D\<class_CollisionPolygon3D\>\` child nodes. It
detects when other
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\`s enter or exit it,
and it also keeps track of which collision objects haven\'t exited it
yet (i.e. which one are overlapping it).

This node can also locally alter or override physics parameters
(gravity, damping) and route audio to custom audio buses.

**Note:** Areas and bodies created with
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\` might not interact as
expected with **Area3D**s, and might not emit signals or track objects
correctly.

**Warning:** Using a
:ref:\`ConcavePolygonShape3D\<class_ConcavePolygonShape3D\>\` inside a
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` child of this node
(created e.g. by using the **Create Trimesh Collision Sibling** option
in the **Mesh** menu that appears when selecting a
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\` node) may give
unexpected results, since this collision shape is hollow. If this is not
desired, it has to be split into multiple
:ref:\`ConvexPolygonShape3D\<class_ConvexPolygonShape3D\>\`s or
primitive shapes like :ref:\`BoxShape3D\<class_BoxShape3D\>\`, or in
some cases it may be replaceable by a
:ref:\`CollisionPolygon3D\<class_CollisionPolygon3D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Area2D \<../tutorials/physics/using_area_2d\>\`
- [3D Platformer
  Demo](https://godotengine.org/asset-library/asset/2748){.reference
  .external}
- [GUI in 3D Viewport
  Demo](https://godotengine.org/asset-library/asset/2807){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- ------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`                         :ref:\`angular_damp\<class_Area3D_property_angular_damp\>\`                                 `0.1`{.docutils .literal}
  :ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`   :ref:\`angular_damp_space_override\<class_Area3D_property_angular_damp_space_override\>\`   `0`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`               :ref:\`audio_bus_name\<class_Area3D_property_audio_bus_name\>\`                             `&"Master"`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`audio_bus_override\<class_Area3D_property_audio_bus_override\>\`                     `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`gravity\<class_Area3D_property_gravity\>\`                                           `9.8`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                     :ref:\`gravity_direction\<class_Area3D_property_gravity_direction\>\`                       `Vector3(0, `{.docutils .literal}[`-1,`{.docutils .literal}](.pre)` 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`gravity_point\<class_Area3D_property_gravity_point\>\`                               `false`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                     :ref:\`gravity_point_center\<class_Area3D_property_gravity_point_center\>\`                 `Vector3(0, `{.docutils .literal}[`-1,`{.docutils .literal}](.pre)` 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`gravity_point_unit_distance\<class_Area3D_property_gravity_point_unit_distance\>\`   `0.0`{.docutils .literal}
  :ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`   :ref:\`gravity_space_override\<class_Area3D_property_gravity_space_override\>\`             `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`linear_damp\<class_Area3D_property_linear_damp\>\`                                   `0.1`{.docutils .literal}
  :ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`   :ref:\`linear_damp_space_override\<class_Area3D_property_linear_damp_space_override\>\`     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`monitorable\<class_Area3D_property_monitorable\>\`                                   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`monitoring\<class_Area3D_property_monitoring\>\`                                     `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                             :ref:\`priority\<class_Area3D_property_priority\>\`                                         `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`reverb_bus_amount\<class_Area3D_property_reverb_bus_amount\>\`                       `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`reverb_bus_enabled\<class_Area3D_property_reverb_bus_enabled\>\`                     `false`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`               :ref:\`reverb_bus_name\<class_Area3D_property_reverb_bus_name\>\`                           `&"Master"`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`reverb_bus_uniformity\<class_Area3D_property_reverb_bus_uniformity\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`wind_attenuation_factor\<class_Area3D_property_wind_attenuation_factor\>\`           `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`wind_force_magnitude\<class_Area3D_property_wind_force_magnitude\>\`                 `0.0`{.docutils .literal}
  :ref:\`NodePath\<class_NodePath\>\`                   :ref:\`wind_source_path\<class_Area3D_property_wind_source_path\>\`                         [`NodePath("")`{.docutils .literal}](.pre)
  ----------------------------------------------------- ------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`Area3D\<class_Area3D\>\`\]   :ref:\`get_overlapping_areas\<class_Area3D_method_get_overlapping_areas\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Node3D\<class_Node3D\>\`\]   :ref:\`get_overlapping_bodies\<class_Area3D_method_get_overlapping_bodies\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                        :ref:\`has_overlapping_areas\<class_Area3D_method_has_overlapping_areas\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                        :ref:\`has_overlapping_bodies\<class_Area3D_method_has_overlapping_bodies\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                        :ref:\`overlaps_area\<class_Area3D_method_overlaps_area\>\`(area: :ref:\`Node\<class_Node\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                        :ref:\`overlaps_body\<class_Area3D_method_overlaps_body\>\`(body: :ref:\`Node\<class_Node\>\`) \|const\|
  ------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**area_entered**(area: :ref:\`Area3D\<class_Area3D\>\`)
:ref:\`🔗\<class_Area3D_signal_area_entered\>\`

Emitted when the received `area`{.docutils .literal} enters this area.
Requires :ref:\`monitoring\<class_Area3D_property_monitoring\>\` to be
set to `true`{.docutils .literal}.

------------------------------------------------------------------------

**area_exited**(area: :ref:\`Area3D\<class_Area3D\>\`)
:ref:\`🔗\<class_Area3D_signal_area_exited\>\`

Emitted when the received `area`{.docutils .literal} exits this area.
Requires :ref:\`monitoring\<class_Area3D_property_monitoring\>\` to be
set to `true`{.docutils .literal}.

------------------------------------------------------------------------

**area_shape_entered**(area_rid: :ref:\`RID\<class_RID\>\`, area:
:ref:\`Area3D\<class_Area3D\>\`, area_shape_index:
:ref:\`int\<class_int\>\`, local_shape_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Area3D_signal_area_shape_entered\>\`

Emitted when a :ref:\`Shape3D\<class_Shape3D\>\` of the received
`area`{.docutils .literal} enters a shape of this area. Requires
:ref:\`monitoring\<class_Area3D_property_monitoring\>\` to be set to
`true`{.docutils .literal}.

`local_shape_index`{.docutils .literal} and `area_shape_index`{.docutils
.literal} contain indices of the interacting shapes from this area and
the other area, respectively. `area_rid`{.docutils .literal} contains
the :ref:\`RID\<class_RID\>\` of the other area. These values can be
used with the :ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`.

**Example:** Get the :ref:\`CollisionShape3D\<class_CollisionShape3D\>\`
node from the shape index:

------------------------------------------------------------------------

**area_shape_exited**(area_rid: :ref:\`RID\<class_RID\>\`, area:
:ref:\`Area3D\<class_Area3D\>\`, area_shape_index:
:ref:\`int\<class_int\>\`, local_shape_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Area3D_signal_area_shape_exited\>\`

Emitted when a :ref:\`Shape3D\<class_Shape3D\>\` of the received
`area`{.docutils .literal} exits a shape of this area. Requires
:ref:\`monitoring\<class_Area3D_property_monitoring\>\` to be set to
`true`{.docutils .literal}.

See also
:ref:\`area_shape_entered\<class_Area3D_signal_area_shape_entered\>\`.

------------------------------------------------------------------------

**body_entered**(body: :ref:\`Node3D\<class_Node3D\>\`)
:ref:\`🔗\<class_Area3D_signal_body_entered\>\`

Emitted when the received `body`{.docutils .literal} enters this area.
`body`{.docutils .literal} can be a
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or a
:ref:\`GridMap\<class_GridMap\>\`. :ref:\`GridMap\<class_GridMap\>\`s
are detected if their :ref:\`MeshLibrary\<class_MeshLibrary\>\` has
collision shapes configured. Requires
:ref:\`monitoring\<class_Area3D_property_monitoring\>\` to be set to
`true`{.docutils .literal}.

------------------------------------------------------------------------

**body_exited**(body: :ref:\`Node3D\<class_Node3D\>\`)
:ref:\`🔗\<class_Area3D_signal_body_exited\>\`

Emitted when the received `body`{.docutils .literal} exits this area.
`body`{.docutils .literal} can be a
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or a
:ref:\`GridMap\<class_GridMap\>\`. :ref:\`GridMap\<class_GridMap\>\`s
are detected if their :ref:\`MeshLibrary\<class_MeshLibrary\>\` has
collision shapes configured. Requires
:ref:\`monitoring\<class_Area3D_property_monitoring\>\` to be set to
`true`{.docutils .literal}.

------------------------------------------------------------------------

**body_shape_entered**(body_rid: :ref:\`RID\<class_RID\>\`, body:
:ref:\`Node3D\<class_Node3D\>\`, body_shape_index:
:ref:\`int\<class_int\>\`, local_shape_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Area3D_signal_body_shape_entered\>\`

Emitted when a :ref:\`Shape3D\<class_Shape3D\>\` of the received
`body`{.docutils .literal} enters a shape of this area. `body`{.docutils
.literal} can be a :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or a
:ref:\`GridMap\<class_GridMap\>\`. :ref:\`GridMap\<class_GridMap\>\`s
are detected if their :ref:\`MeshLibrary\<class_MeshLibrary\>\` has
collision shapes configured. Requires
:ref:\`monitoring\<class_Area3D_property_monitoring\>\` to be set to
`true`{.docutils .literal}.

`local_shape_index`{.docutils .literal} and `body_shape_index`{.docutils
.literal} contain indices of the interacting shapes from this area and
the interacting body, respectively. `body_rid`{.docutils .literal}
contains the :ref:\`RID\<class_RID\>\` of the body. These values can be
used with the :ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`.

**Example:** Get the :ref:\`CollisionShape3D\<class_CollisionShape3D\>\`
node from the shape index:

------------------------------------------------------------------------

**body_shape_exited**(body_rid: :ref:\`RID\<class_RID\>\`, body:
:ref:\`Node3D\<class_Node3D\>\`, body_shape_index:
:ref:\`int\<class_int\>\`, local_shape_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Area3D_signal_body_shape_exited\>\`

Emitted when a :ref:\`Shape3D\<class_Shape3D\>\` of the received
`body`{.docutils .literal} exits a shape of this area. `body`{.docutils
.literal} can be a :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or a
:ref:\`GridMap\<class_GridMap\>\`. :ref:\`GridMap\<class_GridMap\>\`s
are detected if their :ref:\`MeshLibrary\<class_MeshLibrary\>\` has
collision shapes configured. Requires
:ref:\`monitoring\<class_Area3D_property_monitoring\>\` to be set to
`true`{.docutils .literal}.

See also
:ref:\`body_shape_entered\<class_Area3D_signal_body_shape_entered\>\`.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **SpaceOverride**: :ref:\`🔗\<enum_Area3D_SpaceOverride\>\`

:ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
**SPACE_OVERRIDE_DISABLED** = `0`{.docutils .literal}

This area does not affect gravity/damping.

:ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
**SPACE_OVERRIDE_COMBINE** = `1`{.docutils .literal}

This area adds its gravity/damping values to whatever has been
calculated so far (in
:ref:\`priority\<class_Area3D_property_priority\>\` order).

:ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
**SPACE_OVERRIDE_COMBINE_REPLACE** = `2`{.docutils .literal}

This area adds its gravity/damping values to whatever has been
calculated so far (in
:ref:\`priority\<class_Area3D_property_priority\>\` order), ignoring any
lower priority areas.

:ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
**SPACE_OVERRIDE_REPLACE** = `3`{.docutils .literal}

This area replaces any gravity/damping, even the defaults, ignoring any
lower priority areas.

:ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
**SPACE_OVERRIDE_REPLACE_COMBINE** = `4`{.docutils .literal}

This area replaces any gravity/damping calculated so far (in
:ref:\`priority\<class_Area3D_property_priority\>\` order), but keeps
calculating the rest of the areas.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **angular_damp** = `0.1`{.docutils
.literal} :ref:\`🔗\<class_Area3D_property_angular_damp\>\`

- \|void\| **set_angular_damp**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_angular_damp**()

The rate at which objects stop spinning in this area. Represents the
angular velocity lost per second.

See
:ref:\`ProjectSettings.physics/3d/default_angular_damp\<class_ProjectSettings_property_physics/3d/default_angular_damp\>\`
for more details about damping.

------------------------------------------------------------------------

:ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
**angular_damp_space_override** = `0`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_angular_damp_space_override\>\`

- \|void\| **set_angular_damp_space_override_mode**(value:
  :ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`)
- :ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
  **get_angular_damp_space_override_mode**()

Override mode for angular damping calculations within this area.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **audio_bus_name** =
`&"Master"`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_audio_bus_name\>\`

- \|void\| **set_audio_bus_name**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_audio_bus_name**()

The name of the area\'s audio bus.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **audio_bus_override** = `false`{.docutils
.literal} :ref:\`🔗\<class_Area3D_property_audio_bus_override\>\`

- \|void\| **set_audio_bus_override**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_overriding_audio_bus**()

If `true`{.docutils .literal}, the area\'s audio bus overrides the
default audio bus.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **gravity** = `9.8`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_gravity\>\`

- \|void\| **set_gravity**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_gravity**()

The area\'s gravity intensity (in meters per second squared). This value
multiplies the gravity direction. This is useful to alter the force of
gravity without altering its direction.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **gravity_direction** =
`Vector3(0, `{.docutils .literal}[`-1,`{.docutils
.literal}](.pre)` 0)`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_gravity_direction\>\`

- \|void\| **set_gravity_direction**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_gravity_direction**()

The area\'s gravity vector (not normalized).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **gravity_point** = `false`{.docutils
.literal} :ref:\`🔗\<class_Area3D_property_gravity_point\>\`

- \|void\| **set_gravity_is_point**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_gravity_a_point**()

If `true`{.docutils .literal}, gravity is calculated from a point (set
via
:ref:\`gravity_point_center\<class_Area3D_property_gravity_point_center\>\`).
See also
:ref:\`gravity_space_override\<class_Area3D_property_gravity_space_override\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **gravity_point_center** =
`Vector3(0, `{.docutils .literal}[`-1,`{.docutils
.literal}](.pre)` 0)`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_gravity_point_center\>\`

- \|void\| **set_gravity_point_center**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_gravity_point_center**()

If gravity is a point (see
:ref:\`gravity_point\<class_Area3D_property_gravity_point\>\`), this
will be the point of attraction.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **gravity_point_unit_distance** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_gravity_point_unit_distance\>\`

- \|void\| **set_gravity_point_unit_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_gravity_point_unit_distance**()

The distance at which the gravity strength is equal to
:ref:\`gravity\<class_Area3D_property_gravity\>\`. For example, on a
planet 100 meters in radius with a surface gravity of 4.0 m/s², set the
:ref:\`gravity\<class_Area3D_property_gravity\>\` to 4.0 and the unit
distance to 100.0. The gravity will have falloff according to the
inverse square law, so in the example, at 200 meters from the center the
gravity will be 1.0 m/s² (twice the distance, 1/4th the gravity), at 50
meters it will be 16.0 m/s² (half the distance, 4x the gravity), and so
on.

The above is true only when the unit distance is a positive number. When
this is set to 0.0, the gravity will be constant regardless of distance.

------------------------------------------------------------------------

:ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
**gravity_space_override** = `0`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_gravity_space_override\>\`

- \|void\| **set_gravity_space_override_mode**(value:
  :ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`)
- :ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
  **get_gravity_space_override_mode**()

Override mode for gravity calculations within this area.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_damp** = `0.1`{.docutils
.literal} :ref:\`🔗\<class_Area3D_property_linear_damp\>\`

- \|void\| **set_linear_damp**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_linear_damp**()

The rate at which objects stop moving in this area. Represents the
linear velocity lost per second.

See
:ref:\`ProjectSettings.physics/3d/default_linear_damp\<class_ProjectSettings_property_physics/3d/default_linear_damp\>\`
for more details about damping.

------------------------------------------------------------------------

:ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
**linear_damp_space_override** = `0`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_linear_damp_space_override\>\`

- \|void\| **set_linear_damp_space_override_mode**(value:
  :ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`)
- :ref:\`SpaceOverride\<enum_Area3D_SpaceOverride\>\`
  **get_linear_damp_space_override_mode**()

Override mode for linear damping calculations within this area.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **monitorable** = `true`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_monitorable\>\`

- \|void\| **set_monitorable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_monitorable**()

If `true`{.docutils .literal}, other monitoring areas can detect this
area.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **monitoring** = `true`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_monitoring\>\`

- \|void\| **set_monitoring**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_monitoring**()

If `true`{.docutils .literal}, the area detects bodies or areas entering
and exiting it.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **priority** = `0`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_priority\>\`

- \|void\| **set_priority**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_priority**()

The area\'s priority. Higher priority areas are processed first. The
:ref:\`World3D\<class_World3D\>\`\'s physics is always processed last,
after all areas.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **reverb_bus_amount** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_Area3D_property_reverb_bus_amount\>\`

- \|void\| **set_reverb_amount**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_reverb_amount**()

The degree to which this area applies reverb to its associated audio.
Ranges from `0`{.docutils .literal} to `1`{.docutils .literal} with
`0.1`{.docutils .literal} precision.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **reverb_bus_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_Area3D_property_reverb_bus_enabled\>\`

- \|void\| **set_use_reverb_bus**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_reverb_bus**()

If `true`{.docutils .literal}, the area applies reverb to its associated
audio.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **reverb_bus_name** =
`&"Master"`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_reverb_bus_name\>\`

- \|void\| **set_reverb_bus_name**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_reverb_bus_name**()

The name of the reverb bus to use for this area\'s associated audio.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **reverb_bus_uniformity** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_reverb_bus_uniformity\>\`

- \|void\| **set_reverb_uniformity**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_reverb_uniformity**()

The degree to which this area\'s reverb is a uniform effect. Ranges from
`0`{.docutils .literal} to `1`{.docutils .literal} with `0.1`{.docutils
.literal} precision.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **wind_attenuation_factor** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_Area3D_property_wind_attenuation_factor\>\`

- \|void\| **set_wind_attenuation_factor**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_wind_attenuation_factor**()

The exponential rate at which wind force decreases with distance from
its origin.

**Note:** This wind force only applies to
:ref:\`SoftBody3D\<class_SoftBody3D\>\` nodes. Other physics bodies are
currently not affected by wind.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **wind_force_magnitude** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_Area3D_property_wind_force_magnitude\>\`

- \|void\| **set_wind_force_magnitude**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_wind_force_magnitude**()

The magnitude of area-specific wind force.

**Note:** This wind force only applies to
:ref:\`SoftBody3D\<class_SoftBody3D\>\` nodes. Other physics bodies are
currently not affected by wind.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **wind_source_path** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_Area3D_property_wind_source_path\>\`

- \|void\| **set_wind_source_path**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_wind_source_path**()

The :ref:\`Node3D\<class_Node3D\>\` which is used to specify the
direction and origin of an area-specific wind force. The direction is
opposite to the z-axis of the :ref:\`Node3D\<class_Node3D\>\`\'s local
transform, and its origin is the origin of the
:ref:\`Node3D\<class_Node3D\>\`\'s local transform.

**Note:** This wind force only applies to
:ref:\`SoftBody3D\<class_SoftBody3D\>\` nodes. Other physics bodies are
currently not affected by wind.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`Area3D\<class_Area3D\>\`\]
**get_overlapping_areas**() \|const\|
:ref:\`🔗\<class_Area3D_method_get_overlapping_areas\>\`

Returns a list of intersecting **Area3D**s. The overlapping area\'s
:ref:\`CollisionObject3D.collision_layer\<class_CollisionObject3D_property_collision_layer\>\`
must be part of this area\'s
:ref:\`CollisionObject3D.collision_mask\<class_CollisionObject3D_property_collision_mask\>\`
in order to be detected.

For performance reasons (collisions are all processed at the same time)
this list is modified once during the physics step, not immediately
after objects are moved. Consider using signals instead.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Node3D\<class_Node3D\>\`\]
**get_overlapping_bodies**() \|const\|
:ref:\`🔗\<class_Area3D_method_get_overlapping_bodies\>\`

Returns a list of intersecting
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`s and
:ref:\`GridMap\<class_GridMap\>\`s. The overlapping body\'s
:ref:\`CollisionObject3D.collision_layer\<class_CollisionObject3D_property_collision_layer\>\`
must be part of this area\'s
:ref:\`CollisionObject3D.collision_mask\<class_CollisionObject3D_property_collision_mask\>\`
in order to be detected.

For performance reasons (collisions are all processed at the same time)
this list is modified once during the physics step, not immediately
after objects are moved. Consider using signals instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_overlapping_areas**() \|const\|
:ref:\`🔗\<class_Area3D_method_has_overlapping_areas\>\`

Returns `true`{.docutils .literal} if intersecting any **Area3D**s,
otherwise returns `false`{.docutils .literal}. The overlapping area\'s
:ref:\`CollisionObject3D.collision_layer\<class_CollisionObject3D_property_collision_layer\>\`
must be part of this area\'s
:ref:\`CollisionObject3D.collision_mask\<class_CollisionObject3D_property_collision_mask\>\`
in order to be detected.

For performance reasons (collisions are all processed at the same time)
the list of overlapping areas is modified once during the physics step,
not immediately after objects are moved. Consider using signals instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_overlapping_bodies**() \|const\|
:ref:\`🔗\<class_Area3D_method_has_overlapping_bodies\>\`

Returns `true`{.docutils .literal} if intersecting any
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`s or
:ref:\`GridMap\<class_GridMap\>\`s, otherwise returns `false`{.docutils
.literal}. The overlapping body\'s
:ref:\`CollisionObject3D.collision_layer\<class_CollisionObject3D_property_collision_layer\>\`
must be part of this area\'s
:ref:\`CollisionObject3D.collision_mask\<class_CollisionObject3D_property_collision_mask\>\`
in order to be detected.

For performance reasons (collisions are all processed at the same time)
the list of overlapping bodies is modified once during the physics step,
not immediately after objects are moved. Consider using signals instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **overlaps_area**(area:
:ref:\`Node\<class_Node\>\`) \|const\|
:ref:\`🔗\<class_Area3D_method_overlaps_area\>\`

Returns `true`{.docutils .literal} if the given **Area3D** intersects or
overlaps this **Area3D**, `false`{.docutils .literal} otherwise.

**Note:** The result of this test is not immediate after moving objects.
For performance, list of overlaps is updated once per frame and before
the physics step. Consider using signals instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **overlaps_body**(body:
:ref:\`Node\<class_Node\>\`) \|const\|
:ref:\`🔗\<class_Area3D_method_overlaps_body\>\`

Returns `true`{.docutils .literal} if the given physics body intersects
or overlaps this **Area3D**, `false`{.docutils .literal} otherwise.

**Note:** The result of this test is not immediate after moving objects.
For performance, list of overlaps is updated once per frame and before
the physics step. Consider using signals instead.

The `body`{.docutils .literal} argument can either be a
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or a
:ref:\`GridMap\<class_GridMap\>\` instance. While GridMaps are not
physics body themselves, they register their tiles with collision shapes
as a virtual physics body.
:::
:::::::::::
::::::::::::
