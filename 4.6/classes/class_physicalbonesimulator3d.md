::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#physicalbonesimulator3d .section}
[]{#class-physicalbonesimulator3d}

# PhysicalBoneSimulator3D

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Node that can be the parent of
:ref:\`PhysicalBone3D\<class_PhysicalBone3D\>\` and can apply the
simulation results to :ref:\`Skeleton3D\<class_Skeleton3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

Node that can be the parent of
:ref:\`PhysicalBone3D\<class_PhysicalBone3D\>\` and can apply the
simulation results to :ref:\`Skeleton3D\<class_Skeleton3D\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`is_simulating_physics\<class_PhysicalBoneSimulator3D_method_is_simulating_physics\>\`() \|const\|
  \|void\|                      :ref:\`physical_bones_add_collision_exception\<class_PhysicalBoneSimulator3D_method_physical_bones_add_collision_exception\>\`(exception: :ref:\`RID\<class_RID\>\`)
  \|void\|                      :ref:\`physical_bones_remove_collision_exception\<class_PhysicalBoneSimulator3D_method_physical_bones_remove_collision_exception\>\`(exception: :ref:\`RID\<class_RID\>\`)
  \|void\|                      :ref:\`physical_bones_start_simulation\<class_PhysicalBoneSimulator3D_method_physical_bones_start_simulation\>\`(bones: :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\] = \[\])
  \|void\|                      :ref:\`physical_bones_stop_simulation\<class_PhysicalBoneSimulator3D_method_physical_bones_stop_simulation\>\`()
  ----------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_simulating_physics**() \|const\|
:ref:\`🔗\<class_PhysicalBoneSimulator3D_method_is_simulating_physics\>\`

Returns a boolean that indicates whether the **PhysicalBoneSimulator3D**
is running and simulating.

------------------------------------------------------------------------

\|void\| **physical_bones_add_collision_exception**(exception:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicalBoneSimulator3D_method_physical_bones_add_collision_exception\>\`

Adds a collision exception to the physical bone.

Works just like the :ref:\`RigidBody3D\<class_RigidBody3D\>\` node.

------------------------------------------------------------------------

\|void\| **physical_bones_remove_collision_exception**(exception:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_PhysicalBoneSimulator3D_method_physical_bones_remove_collision_exception\>\`

Removes a collision exception to the physical bone.

Works just like the :ref:\`RigidBody3D\<class_RigidBody3D\>\` node.

------------------------------------------------------------------------

\|void\| **physical_bones_start_simulation**(bones:
:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
= \[\])
:ref:\`🔗\<class_PhysicalBoneSimulator3D_method_physical_bones_start_simulation\>\`

Tells the :ref:\`PhysicalBone3D\<class_PhysicalBone3D\>\` nodes in the
Skeleton to start simulating and reacting to the physics world.

Optionally, a list of bone names can be passed-in, allowing only the
passed-in bones to be simulated.

------------------------------------------------------------------------

\|void\| **physical_bones_stop_simulation**()
:ref:\`🔗\<class_PhysicalBoneSimulator3D_method_physical_bones_stop_simulation\>\`

Tells the :ref:\`PhysicalBone3D\<class_PhysicalBone3D\>\` nodes in the
Skeleton to stop simulating.
:::
::::::
:::::::
