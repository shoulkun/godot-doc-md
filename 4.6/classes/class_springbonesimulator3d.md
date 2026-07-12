:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#springbonesimulator3d .section}
[]{#class-springbonesimulator3d}

# SpringBoneSimulator3D

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` to apply
inertial wavering to bone chains.

::: {#description .classref-introduction-group .section}
## Description

This :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` can be used
to wiggle hair, cloth, and tails. This modifier behaves differently from
:ref:\`PhysicalBoneSimulator3D\<class_PhysicalBoneSimulator3D\>\` as it
attempts to return the original pose after modification.

If you setup
:ref:\`set_root_bone()\<class_SpringBoneSimulator3D_method_set_root_bone\>\`
and
:ref:\`set_end_bone()\<class_SpringBoneSimulator3D_method_set_end_bone\>\`,
it is treated as one bone chain. Note that it does not support a
branched chain like Y-shaped chains.

When a bone chain is created, an array is generated from the bones that
exist in between and listed in the joint list.

Several properties can be applied to each joint, such as
:ref:\`set_joint_stiffness()\<class_SpringBoneSimulator3D_method_set_joint_stiffness\>\`,
:ref:\`set_joint_drag()\<class_SpringBoneSimulator3D_method_set_joint_drag\>\`,
and
:ref:\`set_joint_gravity()\<class_SpringBoneSimulator3D_method_set_joint_gravity\>\`.

For simplicity, you can set values to all joints at the same time by
using a :ref:\`Curve\<class_Curve\>\`. If you want to specify detailed
values individually, set
:ref:\`set_individual_config()\<class_SpringBoneSimulator3D_method_set_individual_config\>\`
to `true`{.docutils .literal}.

For physical simulation, **SpringBoneSimulator3D** can have children as
self-standing collisions that are not related to
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`, see also
:ref:\`SpringBoneCollision3D\<class_SpringBoneCollision3D\>\`.

**Warning:** A scaled **SpringBoneSimulator3D** will likely not behave
as expected. Make sure that the parent
:ref:\`Skeleton3D\<class_Skeleton3D\>\` and its bones are not scaled.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- -------------------------------------------------------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`external_force\<class_SpringBoneSimulator3D_property_external_force\>\`         `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`mutable_bone_axes\<class_SpringBoneSimulator3D_property_mutable_bone_axes\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`setting_count\<class_SpringBoneSimulator3D_property_setting_count\>\`           `0`{.docutils .literal}
  ----------------------------------- -------------------------------------------------------------------------------------- ----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                       :ref:\`are_all_child_collisions_enabled\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                          :ref:\`clear_collisions\<class_SpringBoneSimulator3D_method_clear_collisions\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`clear_exclude_collisions\<class_SpringBoneSimulator3D_method_clear_exclude_collisions\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`clear_settings\<class_SpringBoneSimulator3D_method_clear_settings\>\`()
  :ref:\`int\<class_int\>\`                                         :ref:\`get_center_bone\<class_SpringBoneSimulator3D_method_get_center_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_center_bone_name\<class_SpringBoneSimulator3D_method_get_center_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`CenterFrom\<enum_SpringBoneSimulator3D_CenterFrom\>\`      :ref:\`get_center_from\<class_SpringBoneSimulator3D_method_get_center_from\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                               :ref:\`get_center_node\<class_SpringBoneSimulator3D_method_get_center_node\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_collision_count\<class_SpringBoneSimulator3D_method_get_collision_count\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                               :ref:\`get_collision_path\<class_SpringBoneSimulator3D_method_get_collision_path\>\`(index: :ref:\`int\<class_int\>\`, collision: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_drag\<class_SpringBoneSimulator3D_method_get_drag\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Curve\<class_Curve\>\`                                     :ref:\`get_drag_damping_curve\<class_SpringBoneSimulator3D_method_get_drag_damping_curve\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_end_bone\<class_SpringBoneSimulator3D_method_get_end_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`   :ref:\`get_end_bone_direction\<class_SpringBoneSimulator3D_method_get_end_bone_direction\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_end_bone_length\<class_SpringBoneSimulator3D_method_get_end_bone_length\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_end_bone_name\<class_SpringBoneSimulator3D_method_get_end_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_exclude_collision_count\<class_SpringBoneSimulator3D_method_get_exclude_collision_count\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                               :ref:\`get_exclude_collision_path\<class_SpringBoneSimulator3D_method_get_exclude_collision_path\>\`(index: :ref:\`int\<class_int\>\`, collision: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_gravity\<class_SpringBoneSimulator3D_method_get_gravity\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Curve\<class_Curve\>\`                                     :ref:\`get_gravity_damping_curve\<class_SpringBoneSimulator3D_method_get_gravity_damping_curve\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                 :ref:\`get_gravity_direction\<class_SpringBoneSimulator3D_method_get_gravity_direction\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_joint_bone\<class_SpringBoneSimulator3D_method_get_joint_bone\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_joint_bone_name\<class_SpringBoneSimulator3D_method_get_joint_bone_name\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_joint_count\<class_SpringBoneSimulator3D_method_get_joint_count\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_joint_drag\<class_SpringBoneSimulator3D_method_get_joint_drag\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_joint_gravity\<class_SpringBoneSimulator3D_method_get_joint_gravity\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                 :ref:\`get_joint_gravity_direction\<class_SpringBoneSimulator3D_method_get_joint_gravity_direction\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_joint_radius\<class_SpringBoneSimulator3D_method_get_joint_radius\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`     :ref:\`get_joint_rotation_axis\<class_SpringBoneSimulator3D_method_get_joint_rotation_axis\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                 :ref:\`get_joint_rotation_axis_vector\<class_SpringBoneSimulator3D_method_get_joint_rotation_axis_vector\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_joint_stiffness\<class_SpringBoneSimulator3D_method_get_joint_stiffness\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_radius\<class_SpringBoneSimulator3D_method_get_radius\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Curve\<class_Curve\>\`                                     :ref:\`get_radius_damping_curve\<class_SpringBoneSimulator3D_method_get_radius_damping_curve\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_root_bone\<class_SpringBoneSimulator3D_method_get_root_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_root_bone_name\<class_SpringBoneSimulator3D_method_get_root_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`     :ref:\`get_rotation_axis\<class_SpringBoneSimulator3D_method_get_rotation_axis\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                 :ref:\`get_rotation_axis_vector\<class_SpringBoneSimulator3D_method_get_rotation_axis_vector\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_stiffness\<class_SpringBoneSimulator3D_method_get_stiffness\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Curve\<class_Curve\>\`                                     :ref:\`get_stiffness_damping_curve\<class_SpringBoneSimulator3D_method_get_stiffness_damping_curve\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                       :ref:\`is_config_individual\<class_SpringBoneSimulator3D_method_is_config_individual\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                       :ref:\`is_end_bone_extended\<class_SpringBoneSimulator3D_method_is_end_bone_extended\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                          :ref:\`reset\<class_SpringBoneSimulator3D_method_reset\>\`()
  \|void\|                                                          :ref:\`set_center_bone\<class_SpringBoneSimulator3D_method_set_center_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`set_center_bone_name\<class_SpringBoneSimulator3D_method_set_center_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                          :ref:\`set_center_from\<class_SpringBoneSimulator3D_method_set_center_from\>\`(index: :ref:\`int\<class_int\>\`, center_from: :ref:\`CenterFrom\<enum_SpringBoneSimulator3D_CenterFrom\>\`)
  \|void\|                                                          :ref:\`set_center_node\<class_SpringBoneSimulator3D_method_set_center_node\>\`(index: :ref:\`int\<class_int\>\`, node_path: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                                                          :ref:\`set_collision_count\<class_SpringBoneSimulator3D_method_set_collision_count\>\`(index: :ref:\`int\<class_int\>\`, count: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`set_collision_path\<class_SpringBoneSimulator3D_method_set_collision_path\>\`(index: :ref:\`int\<class_int\>\`, collision: :ref:\`int\<class_int\>\`, node_path: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                                                          :ref:\`set_drag\<class_SpringBoneSimulator3D_method_set_drag\>\`(index: :ref:\`int\<class_int\>\`, drag: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_drag_damping_curve\<class_SpringBoneSimulator3D_method_set_drag_damping_curve\>\`(index: :ref:\`int\<class_int\>\`, curve: :ref:\`Curve\<class_Curve\>\`)
  \|void\|                                                          :ref:\`set_enable_all_child_collisions\<class_SpringBoneSimulator3D_method_set_enable_all_child_collisions\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                          :ref:\`set_end_bone\<class_SpringBoneSimulator3D_method_set_end_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`set_end_bone_direction\<class_SpringBoneSimulator3D_method_set_end_bone_direction\>\`(index: :ref:\`int\<class_int\>\`, bone_direction: :ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`)
  \|void\|                                                          :ref:\`set_end_bone_length\<class_SpringBoneSimulator3D_method_set_end_bone_length\>\`(index: :ref:\`int\<class_int\>\`, length: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_end_bone_name\<class_SpringBoneSimulator3D_method_set_end_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                          :ref:\`set_exclude_collision_count\<class_SpringBoneSimulator3D_method_set_exclude_collision_count\>\`(index: :ref:\`int\<class_int\>\`, count: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`set_exclude_collision_path\<class_SpringBoneSimulator3D_method_set_exclude_collision_path\>\`(index: :ref:\`int\<class_int\>\`, collision: :ref:\`int\<class_int\>\`, node_path: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                                                          :ref:\`set_extend_end_bone\<class_SpringBoneSimulator3D_method_set_extend_end_bone\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                          :ref:\`set_gravity\<class_SpringBoneSimulator3D_method_set_gravity\>\`(index: :ref:\`int\<class_int\>\`, gravity: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_gravity_damping_curve\<class_SpringBoneSimulator3D_method_set_gravity_damping_curve\>\`(index: :ref:\`int\<class_int\>\`, curve: :ref:\`Curve\<class_Curve\>\`)
  \|void\|                                                          :ref:\`set_gravity_direction\<class_SpringBoneSimulator3D_method_set_gravity_direction\>\`(index: :ref:\`int\<class_int\>\`, gravity_direction: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                          :ref:\`set_individual_config\<class_SpringBoneSimulator3D_method_set_individual_config\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                          :ref:\`set_joint_drag\<class_SpringBoneSimulator3D_method_set_joint_drag\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`, drag: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_joint_gravity\<class_SpringBoneSimulator3D_method_set_joint_gravity\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`, gravity: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_joint_gravity_direction\<class_SpringBoneSimulator3D_method_set_joint_gravity_direction\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`, gravity_direction: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                          :ref:\`set_joint_radius\<class_SpringBoneSimulator3D_method_set_joint_radius\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`, radius: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_joint_rotation_axis\<class_SpringBoneSimulator3D_method_set_joint_rotation_axis\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`, axis: :ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`)
  \|void\|                                                          :ref:\`set_joint_rotation_axis_vector\<class_SpringBoneSimulator3D_method_set_joint_rotation_axis_vector\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`, vector: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                          :ref:\`set_joint_stiffness\<class_SpringBoneSimulator3D_method_set_joint_stiffness\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`, stiffness: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_radius\<class_SpringBoneSimulator3D_method_set_radius\>\`(index: :ref:\`int\<class_int\>\`, radius: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_radius_damping_curve\<class_SpringBoneSimulator3D_method_set_radius_damping_curve\>\`(index: :ref:\`int\<class_int\>\`, curve: :ref:\`Curve\<class_Curve\>\`)
  \|void\|                                                          :ref:\`set_root_bone\<class_SpringBoneSimulator3D_method_set_root_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`set_root_bone_name\<class_SpringBoneSimulator3D_method_set_root_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                          :ref:\`set_rotation_axis\<class_SpringBoneSimulator3D_method_set_rotation_axis\>\`(index: :ref:\`int\<class_int\>\`, axis: :ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`)
  \|void\|                                                          :ref:\`set_rotation_axis_vector\<class_SpringBoneSimulator3D_method_set_rotation_axis_vector\>\`(index: :ref:\`int\<class_int\>\`, vector: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                          :ref:\`set_stiffness\<class_SpringBoneSimulator3D_method_set_stiffness\>\`(index: :ref:\`int\<class_int\>\`, stiffness: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_stiffness_damping_curve\<class_SpringBoneSimulator3D_method_set_stiffness_damping_curve\>\`(index: :ref:\`int\<class_int\>\`, curve: :ref:\`Curve\<class_Curve\>\`)
  ----------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **CenterFrom**:
:ref:\`🔗\<enum_SpringBoneSimulator3D_CenterFrom\>\`

:ref:\`CenterFrom\<enum_SpringBoneSimulator3D_CenterFrom\>\`
**CENTER_FROM_WORLD_ORIGIN** = `0`{.docutils .literal}

The world origin is defined as center.

:ref:\`CenterFrom\<enum_SpringBoneSimulator3D_CenterFrom\>\`
**CENTER_FROM_NODE** = `1`{.docutils .literal}

The :ref:\`Node3D\<class_Node3D\>\` specified by
:ref:\`set_center_node()\<class_SpringBoneSimulator3D_method_set_center_node\>\`
is defined as center.

If :ref:\`Node3D\<class_Node3D\>\` is not found, the parent
:ref:\`Skeleton3D\<class_Skeleton3D\>\` is treated as center.

:ref:\`CenterFrom\<enum_SpringBoneSimulator3D_CenterFrom\>\`
**CENTER_FROM_BONE** = `2`{.docutils .literal}

The bone pose origin of the parent
:ref:\`Skeleton3D\<class_Skeleton3D\>\` specified by
:ref:\`set_center_bone()\<class_SpringBoneSimulator3D_method_set_center_bone\>\`
is defined as center.

If :ref:\`Node3D\<class_Node3D\>\` is not found, the parent
:ref:\`Skeleton3D\<class_Skeleton3D\>\` is treated as center.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **external_force** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_SpringBoneSimulator3D_property_external_force\>\`

- \|void\| **set_external_force**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_external_force**()

The constant force that always affected bones. It is equal to the result
when the parent :ref:\`Skeleton3D\<class_Skeleton3D\>\` moves at this
speed in the opposite direction.

This is useful for effects such as wind and anti-gravity.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **mutable_bone_axes** = `true`{.docutils
.literal}
:ref:\`🔗\<class_SpringBoneSimulator3D_property_mutable_bone_axes\>\`

- \|void\| **set_mutable_bone_axes**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **are_bone_axes_mutable**()

If `true`{.docutils .literal}, the solver retrieves the bone axis from
the bone pose every frame.

If `false`{.docutils .literal}, the solver retrieves the bone axis from
the bone rest and caches it, which increases performance slightly, but
position changes in the bone pose made before processing this
**SpringBoneSimulator3D** are ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **setting_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_SpringBoneSimulator3D_property_setting_count\>\`

- \|void\| **set_setting_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_setting_count**()

The number of settings.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **are_all_child_collisions_enabled**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`

Returns `true`{.docutils .literal} if all child
:ref:\`SpringBoneCollision3D\<class_SpringBoneCollision3D\>\`s are
contained in the collision list at `index`{.docutils .literal} in the
settings.

------------------------------------------------------------------------

\|void\| **clear_collisions**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_clear_collisions\>\`

Clears all collisions from the collision list at `index`{.docutils
.literal} in the settings when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `false`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **clear_exclude_collisions**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_clear_exclude_collisions\>\`

Clears all exclude collisions from the collision list at
`index`{.docutils .literal} in the settings when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **clear_settings**()
:ref:\`🔗\<class_SpringBoneSimulator3D_method_clear_settings\>\`

Clears all settings.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_center_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_center_bone\>\`

Returns the center bone index of the bone chain.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_center_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_center_bone_name\>\`

Returns the center bone name of the bone chain.

------------------------------------------------------------------------

:ref:\`CenterFrom\<enum_SpringBoneSimulator3D_CenterFrom\>\`
**get_center_from**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_center_from\>\`

Returns what the center originates from in the bone chain.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_center_node**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_center_node\>\`

Returns the center node path of the bone chain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collision_count**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_collision_count\>\`

Returns the collision count of the bone chain\'s collision list when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_collision_path**(index:
:ref:\`int\<class_int\>\`, collision: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_collision_path\>\`

Returns the node path of the
:ref:\`SpringBoneCollision3D\<class_SpringBoneCollision3D\>\` at
`collision`{.docutils .literal} in the bone chain\'s collision list when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_drag**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_drag\>\`

Returns the drag force damping curve of the bone chain.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **get_drag_damping_curve**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_drag_damping_curve\>\`

Returns the drag force damping curve of the bone chain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_end_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_end_bone\>\`

Returns the end bone index of the bone chain.

------------------------------------------------------------------------

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**get_end_bone_direction**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_end_bone_direction\>\`

Returns the tail direction of the end bone of the bone chain when
:ref:\`is_end_bone_extended()\<class_SpringBoneSimulator3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_end_bone_length**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_end_bone_length\>\`

Returns the end bone tail length of the bone chain when
:ref:\`is_end_bone_extended()\<class_SpringBoneSimulator3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_end_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_end_bone_name\>\`

Returns the end bone name of the bone chain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_exclude_collision_count**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_exclude_collision_count\>\`

Returns the exclude collision count of the bone chain\'s exclude
collision list when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\`
**get_exclude_collision_path**(index: :ref:\`int\<class_int\>\`,
collision: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_exclude_collision_path\>\`

Returns the node path of the
:ref:\`SpringBoneCollision3D\<class_SpringBoneCollision3D\>\` at
`collision`{.docutils .literal} in the bone chain\'s exclude collision
list when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_gravity**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_gravity\>\`

Returns the gravity amount of the bone chain.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **get_gravity_damping_curve**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_gravity_damping_curve\>\`

Returns the gravity amount damping curve of the bone chain.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_gravity_direction**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_gravity_direction\>\`

Returns the gravity direction of the bone chain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_joint_bone**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_bone\>\`

Returns the bone index at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_joint_bone_name**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_bone_name\>\`

Returns the bone name at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_joint_count**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_count\>\`

Returns the joint count of the bone chain\'s joint list.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_joint_drag**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_drag\>\`

Returns the drag force at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_joint_gravity**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_gravity\>\`

Returns the gravity amount at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_joint_gravity_direction**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_gravity_direction\>\`

Returns the gravity direction at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_joint_radius**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_radius\>\`

Returns the radius at `joint`{.docutils .literal} in the bone chain\'s
joint list.

------------------------------------------------------------------------

:ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`
**get_joint_rotation_axis**(index: :ref:\`int\<class_int\>\`, joint:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_rotation_axis\>\`

Returns the rotation axis at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_joint_rotation_axis_vector**(index: :ref:\`int\<class_int\>\`,
joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_rotation_axis_vector\>\`

Returns the rotation axis vector for the specified joint in the bone
chain. This vector represents the axis around which the joint can
rotate. It is determined based on the rotation axis set for the joint.

If
:ref:\`get_joint_rotation_axis()\<class_SpringBoneSimulator3D_method_get_joint_rotation_axis\>\`
is
:ref:\`SkeletonModifier3D.ROTATION_AXIS_ALL\<class_SkeletonModifier3D_constant_ROTATION_AXIS_ALL\>\`,
this method returns `Vector3(0, 0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_joint_stiffness**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_joint_stiffness\>\`

Returns the stiffness force at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_radius**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_radius\>\`

Returns the joint radius of the bone chain.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **get_radius_damping_curve**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_radius_damping_curve\>\`

Returns the joint radius damping curve of the bone chain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_root_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_root_bone\>\`

Returns the root bone index of the bone chain.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_root_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_root_bone_name\>\`

Returns the root bone name of the bone chain.

------------------------------------------------------------------------

:ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`
**get_rotation_axis**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_rotation_axis\>\`

Returns the rotation axis of the bone chain.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_rotation_axis_vector**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_rotation_axis_vector\>\`

Returns the rotation axis vector of the bone chain. This vector
represents the axis around which the bone chain can rotate. It is
determined based on the rotation axis set for the bone chain.

If
:ref:\`get_rotation_axis()\<class_SpringBoneSimulator3D_method_get_rotation_axis\>\`
is
:ref:\`SkeletonModifier3D.ROTATION_AXIS_ALL\<class_SkeletonModifier3D_constant_ROTATION_AXIS_ALL\>\`,
this method returns `Vector3(0, 0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_stiffness**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_stiffness\>\`

Returns the stiffness force of the bone chain.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **get_stiffness_damping_curve**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_get_stiffness_damping_curve\>\`

Returns the stiffness force damping curve of the bone chain.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_config_individual**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_is_config_individual\>\`

Returns `true`{.docutils .literal} if the config can be edited
individually for each joint.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_end_bone_extended**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SpringBoneSimulator3D_method_is_end_bone_extended\>\`

Returns `true`{.docutils .literal} if the end bone is extended to have a
tail.

------------------------------------------------------------------------

\|void\| **reset**()
:ref:\`🔗\<class_SpringBoneSimulator3D_method_reset\>\`

Resets a simulating state with respect to the current bone pose.

It is useful to prevent the simulation result getting violent. For
example, calling this immediately after a call to
:ref:\`AnimationPlayer.play()\<class_AnimationPlayer_method_play\>\`
without a fading, or within the previous
:ref:\`SkeletonModifier3D.modification_processed\<class_SkeletonModifier3D_signal_modification_processed\>\`
signal if it\'s condition changes significantly.

------------------------------------------------------------------------

\|void\| **set_center_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_center_bone\>\`

Sets the center bone index of the bone chain.

------------------------------------------------------------------------

\|void\| **set_center_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_center_bone_name\>\`

Sets the center bone name of the bone chain.

------------------------------------------------------------------------

\|void\| **set_center_from**(index: :ref:\`int\<class_int\>\`,
center_from:
:ref:\`CenterFrom\<enum_SpringBoneSimulator3D_CenterFrom\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_center_from\>\`

Sets what the center originates from in the bone chain.

Bone movement is calculated based on the difference in relative distance
between center and bone in the previous and next frames.

For example, if the parent :ref:\`Skeleton3D\<class_Skeleton3D\>\` is
used as the center, the bones are considered to have not moved if the
:ref:\`Skeleton3D\<class_Skeleton3D\>\` moves in the world.

In this case, only a change in the bone pose is considered to be a bone
movement.

------------------------------------------------------------------------

\|void\| **set_center_node**(index: :ref:\`int\<class_int\>\`,
node_path: :ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_center_node\>\`

Sets the center node path of the bone chain.

------------------------------------------------------------------------

\|void\| **set_collision_count**(index: :ref:\`int\<class_int\>\`,
count: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_collision_count\>\`

Sets the number of collisions in the collision list at `index`{.docutils
.literal} in the settings when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `false`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_collision_path**(index: :ref:\`int\<class_int\>\`,
collision: :ref:\`int\<class_int\>\`, node_path:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_collision_path\>\`

Sets the node path of the
:ref:\`SpringBoneCollision3D\<class_SpringBoneCollision3D\>\` at
`collision`{.docutils .literal} in the bone chain\'s collision list when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `false`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_drag**(index: :ref:\`int\<class_int\>\`, drag:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_drag\>\`

Sets the drag force of the bone chain. The greater the value, the more
suppressed the wiggling.

The value is scaled by
:ref:\`set_drag_damping_curve()\<class_SpringBoneSimulator3D_method_set_drag_damping_curve\>\`
and cached in each joint setting in the joint list.

------------------------------------------------------------------------

\|void\| **set_drag_damping_curve**(index: :ref:\`int\<class_int\>\`,
curve: :ref:\`Curve\<class_Curve\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_drag_damping_curve\>\`

Sets the drag force damping curve of the bone chain.

------------------------------------------------------------------------

\|void\| **set_enable_all_child_collisions**(index:
:ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_enable_all_child_collisions\>\`

If `enabled`{.docutils .literal} is `true`{.docutils .literal}, all
child :ref:\`SpringBoneCollision3D\<class_SpringBoneCollision3D\>\`s are
colliding and
:ref:\`set_exclude_collision_path()\<class_SpringBoneSimulator3D_method_set_exclude_collision_path\>\`
is enabled as an exclusion list at `index`{.docutils .literal} in the
settings.

If `enabled`{.docutils .literal} is `false`{.docutils .literal}, you
need to manually register all valid collisions with
:ref:\`set_collision_path()\<class_SpringBoneSimulator3D_method_set_collision_path\>\`.

------------------------------------------------------------------------

\|void\| **set_end_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_end_bone\>\`

Sets the end bone index of the bone chain.

------------------------------------------------------------------------

\|void\| **set_end_bone_direction**(index: :ref:\`int\<class_int\>\`,
bone_direction:
:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_end_bone_direction\>\`

Sets the end bone tail direction of the bone chain when
:ref:\`is_end_bone_extended()\<class_SpringBoneSimulator3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_end_bone_length**(index: :ref:\`int\<class_int\>\`,
length: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_end_bone_length\>\`

Sets the end bone tail length of the bone chain when
:ref:\`is_end_bone_extended()\<class_SpringBoneSimulator3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_end_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_end_bone_name\>\`

Sets the end bone name of the bone chain.

**Note:** End bone must be the root bone or a child of the root bone. If
they are the same, the tail must be extended by
:ref:\`set_extend_end_bone()\<class_SpringBoneSimulator3D_method_set_extend_end_bone\>\`
to jiggle the bone.

------------------------------------------------------------------------

\|void\| **set_exclude_collision_count**(index:
:ref:\`int\<class_int\>\`, count: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_exclude_collision_count\>\`

Sets the number of exclude collisions in the exclude collision list at
`index`{.docutils .literal} in the settings when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_exclude_collision_path**(index:
:ref:\`int\<class_int\>\`, collision: :ref:\`int\<class_int\>\`,
node_path: :ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_exclude_collision_path\>\`

Sets the node path of the
:ref:\`SpringBoneCollision3D\<class_SpringBoneCollision3D\>\` at
`collision`{.docutils .literal} in the bone chain\'s exclude collision
list when
:ref:\`are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_extend_end_bone**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_extend_end_bone\>\`

If `enabled`{.docutils .literal} is `true`{.docutils .literal}, the end
bone is extended to have a tail.

The extended tail config is allocated to the last element in the joint
list. In other words, if you set `enabled`{.docutils .literal} to
`false`{.docutils .literal}, the config of the last element in the joint
list has no effect in the simulated result.

------------------------------------------------------------------------

\|void\| **set_gravity**(index: :ref:\`int\<class_int\>\`, gravity:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_gravity\>\`

Sets the gravity amount of the bone chain. This value is not an
acceleration, but a constant velocity of movement in
:ref:\`set_gravity_direction()\<class_SpringBoneSimulator3D_method_set_gravity_direction\>\`.

If `gravity`{.docutils .literal} is not `0`{.docutils .literal}, the
modified pose will not return to the original pose since it is always
affected by gravity.

The value is scaled by
:ref:\`set_gravity_damping_curve()\<class_SpringBoneSimulator3D_method_set_gravity_damping_curve\>\`
and cached in each joint setting in the joint list.

------------------------------------------------------------------------

\|void\| **set_gravity_damping_curve**(index: :ref:\`int\<class_int\>\`,
curve: :ref:\`Curve\<class_Curve\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_gravity_damping_curve\>\`

Sets the gravity amount damping curve of the bone chain.

------------------------------------------------------------------------

\|void\| **set_gravity_direction**(index: :ref:\`int\<class_int\>\`,
gravity_direction: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_gravity_direction\>\`

Sets the gravity direction of the bone chain. This value is internally
normalized and then multiplied by
:ref:\`set_gravity()\<class_SpringBoneSimulator3D_method_set_gravity\>\`.

The value is cached in each joint setting in the joint list.

------------------------------------------------------------------------

\|void\| **set_individual_config**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_individual_config\>\`

If `enabled`{.docutils .literal} is `true`{.docutils .literal}, the
config can be edited individually for each joint.

------------------------------------------------------------------------

\|void\| **set_joint_drag**(index: :ref:\`int\<class_int\>\`, joint:
:ref:\`int\<class_int\>\`, drag: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_joint_drag\>\`

Sets the drag force at `joint`{.docutils .literal} in the bone chain\'s
joint list when
:ref:\`is_config_individual()\<class_SpringBoneSimulator3D_method_is_config_individual\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_joint_gravity**(index: :ref:\`int\<class_int\>\`, joint:
:ref:\`int\<class_int\>\`, gravity: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_joint_gravity\>\`

Sets the gravity amount at `joint`{.docutils .literal} in the bone
chain\'s joint list when
:ref:\`is_config_individual()\<class_SpringBoneSimulator3D_method_is_config_individual\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_joint_gravity_direction**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`,
gravity_direction: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_joint_gravity_direction\>\`

Sets the gravity direction at `joint`{.docutils .literal} in the bone
chain\'s joint list when
:ref:\`is_config_individual()\<class_SpringBoneSimulator3D_method_is_config_individual\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_joint_radius**(index: :ref:\`int\<class_int\>\`, joint:
:ref:\`int\<class_int\>\`, radius: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_joint_radius\>\`

Sets the joint radius at `joint`{.docutils .literal} in the bone
chain\'s joint list when
:ref:\`is_config_individual()\<class_SpringBoneSimulator3D_method_is_config_individual\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_joint_rotation_axis**(index: :ref:\`int\<class_int\>\`,
joint: :ref:\`int\<class_int\>\`, axis:
:ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_joint_rotation_axis\>\`

Sets the rotation axis at `joint`{.docutils .literal} in the bone
chain\'s joint list when
:ref:\`is_config_individual()\<class_SpringBoneSimulator3D_method_is_config_individual\>\`
is `true`{.docutils .literal}.

The axes are based on the
:ref:\`Skeleton3D.get_bone_rest()\<class_Skeleton3D_method_get_bone_rest\>\`\'s
space, if `axis`{.docutils .literal} is
:ref:\`SkeletonModifier3D.ROTATION_AXIS_CUSTOM\<class_SkeletonModifier3D_constant_ROTATION_AXIS_CUSTOM\>\`,
you can specify any axis.

**Note:** The rotation axis and the forward vector shouldn\'t be
colinear to avoid unintended rotation since **SpringBoneSimulator3D**
does not factor in twisting forces.

------------------------------------------------------------------------

\|void\| **set_joint_rotation_axis_vector**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`, vector:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_joint_rotation_axis_vector\>\`

Sets the rotation axis vector for the specified joint in the bone chain.

This vector is normalized by an internal process and represents the axis
around which the bone chain can rotate.

If the vector length is `0`{.docutils .literal}, it is considered
synonymous with
:ref:\`SkeletonModifier3D.ROTATION_AXIS_ALL\<class_SkeletonModifier3D_constant_ROTATION_AXIS_ALL\>\`.

------------------------------------------------------------------------

\|void\| **set_joint_stiffness**(index: :ref:\`int\<class_int\>\`,
joint: :ref:\`int\<class_int\>\`, stiffness:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_joint_stiffness\>\`

Sets the stiffness force at `joint`{.docutils .literal} in the bone
chain\'s joint list when
:ref:\`is_config_individual()\<class_SpringBoneSimulator3D_method_is_config_individual\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_radius**(index: :ref:\`int\<class_int\>\`, radius:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_radius\>\`

Sets the joint radius of the bone chain. It is used to move and slide
with the :ref:\`SpringBoneCollision3D\<class_SpringBoneCollision3D\>\`
in the collision list.

The value is scaled by
:ref:\`set_radius_damping_curve()\<class_SpringBoneSimulator3D_method_set_radius_damping_curve\>\`
and cached in each joint setting in the joint list.

------------------------------------------------------------------------

\|void\| **set_radius_damping_curve**(index: :ref:\`int\<class_int\>\`,
curve: :ref:\`Curve\<class_Curve\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_radius_damping_curve\>\`

Sets the joint radius damping curve of the bone chain.

------------------------------------------------------------------------

\|void\| **set_root_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_root_bone\>\`

Sets the root bone index of the bone chain.

------------------------------------------------------------------------

\|void\| **set_root_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_root_bone_name\>\`

Sets the root bone name of the bone chain.

------------------------------------------------------------------------

\|void\| **set_rotation_axis**(index: :ref:\`int\<class_int\>\`, axis:
:ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_rotation_axis\>\`

Sets the rotation axis of the bone chain. If set to a specific axis, it
acts like a hinge joint. The value is cached in each joint setting in
the joint list.

The axes are based on the
:ref:\`Skeleton3D.get_bone_rest()\<class_Skeleton3D_method_get_bone_rest\>\`\'s
space, if `axis`{.docutils .literal} is
:ref:\`SkeletonModifier3D.ROTATION_AXIS_CUSTOM\<class_SkeletonModifier3D_constant_ROTATION_AXIS_CUSTOM\>\`,
you can specify any axis.

**Note:** The rotation axis vector and the forward vector shouldn\'t be
colinear to avoid unintended rotation since **SpringBoneSimulator3D**
does not factor in twisting forces.

------------------------------------------------------------------------

\|void\| **set_rotation_axis_vector**(index: :ref:\`int\<class_int\>\`,
vector: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_rotation_axis_vector\>\`

Sets the rotation axis vector of the bone chain. The value is cached in
each joint setting in the joint list.

This vector is normalized by an internal process and represents the axis
around which the bone chain can rotate.

If the vector length is `0`{.docutils .literal}, it is considered
synonymous with
:ref:\`SkeletonModifier3D.ROTATION_AXIS_ALL\<class_SkeletonModifier3D_constant_ROTATION_AXIS_ALL\>\`.

------------------------------------------------------------------------

\|void\| **set_stiffness**(index: :ref:\`int\<class_int\>\`, stiffness:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_stiffness\>\`

Sets the stiffness force of the bone chain. The greater the value, the
faster it recovers to its initial pose.

If `stiffness`{.docutils .literal} is `0`{.docutils .literal}, the
modified pose will not return to the original pose.

The value is scaled by
:ref:\`set_stiffness_damping_curve()\<class_SpringBoneSimulator3D_method_set_stiffness_damping_curve\>\`
and cached in each joint setting in the joint list.

------------------------------------------------------------------------

\|void\| **set_stiffness_damping_curve**(index:
:ref:\`int\<class_int\>\`, curve: :ref:\`Curve\<class_Curve\>\`)
:ref:\`🔗\<class_SpringBoneSimulator3D_method_set_stiffness_damping_curve\>\`

Sets the stiffness force damping curve of the bone chain.
:::
:::::::::
::::::::::
