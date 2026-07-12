::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#springbonecollision3d .section}
[]{#class-springbonecollision3d}

# SpringBoneCollision3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`SpringBoneCollisionCapsule3D\<class_SpringBoneCollisionCapsule3D\>\`,
:ref:\`SpringBoneCollisionPlane3D\<class_SpringBoneCollisionPlane3D\>\`,
:ref:\`SpringBoneCollisionSphere3D\<class_SpringBoneCollisionSphere3D\>\`

A base class of the collision that interacts with
:ref:\`SpringBoneSimulator3D\<class_SpringBoneSimulator3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

A collision can be a child of
:ref:\`SpringBoneSimulator3D\<class_SpringBoneSimulator3D\>\`. If it is
not a child of
:ref:\`SpringBoneSimulator3D\<class_SpringBoneSimulator3D\>\`, it has no
effect.

The colliding and sliding are done in the
:ref:\`SpringBoneSimulator3D\<class_SpringBoneSimulator3D\>\`\'s
modification process in order of its collision list which is set by
:ref:\`SpringBoneSimulator3D.set_collision_path()\<class_SpringBoneSimulator3D_method_set_collision_path\>\`.
If
:ref:\`SpringBoneSimulator3D.are_all_child_collisions_enabled()\<class_SpringBoneSimulator3D_method_are_all_child_collisions_enabled\>\`
is `true`{.docutils .literal}, the order matches
:ref:\`SceneTree\<class_SceneTree\>\`.

If :ref:\`bone\<class_SpringBoneCollision3D_property_bone\>\` is set, it
synchronizes with the bone pose of the ancestor
:ref:\`Skeleton3D\<class_Skeleton3D\>\`, which is done in before the
:ref:\`SpringBoneSimulator3D\<class_SpringBoneSimulator3D\>\`\'s
modification process as the pre-process.

**Warning:** A scaled **SpringBoneCollision3D** will likely not behave
as expected. Make sure that the parent
:ref:\`Skeleton3D\<class_Skeleton3D\>\` and its bones are not scaled.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ---------------------------------------------------------------------------------- ----------------------------------
  :ref:\`int\<class_int\>\`                 :ref:\`bone\<class_SpringBoneCollision3D_property_bone\>\`                         [`-1`{.docutils .literal}](.pre)
  :ref:\`String\<class_String\>\`           :ref:\`bone_name\<class_SpringBoneCollision3D_property_bone_name\>\`               `""`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`         :ref:\`position_offset\<class_SpringBoneCollision3D_property_position_offset\>\`    
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`rotation_offset\<class_SpringBoneCollision3D_property_rotation_offset\>\`    
  ----------------------------------------- ---------------------------------------------------------------------------------- ----------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- --------------------------------------------------------------------------------------
  :ref:\`Skeleton3D\<class_Skeleton3D\>\`   :ref:\`get_skeleton\<class_SpringBoneCollision3D_method_get_skeleton\>\`() \|const\|
  ----------------------------------------- --------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **bone** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_SpringBoneCollision3D_property_bone\>\`

- \|void\| **set_bone**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_bone**()

The index of the attached bone.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **bone_name** = `""`{.docutils .literal}
:ref:\`🔗\<class_SpringBoneCollision3D_property_bone_name\>\`

- \|void\| **set_bone_name**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_bone_name**()

The name of the attached bone.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **position_offset**
:ref:\`🔗\<class_SpringBoneCollision3D_property_position_offset\>\`

- \|void\| **set_position_offset**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_position_offset**()

The offset of the position from
:ref:\`Skeleton3D\<class_Skeleton3D\>\`\'s
:ref:\`bone\<class_SpringBoneCollision3D_property_bone\>\` pose
position.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **rotation_offset**
:ref:\`🔗\<class_SpringBoneCollision3D_property_rotation_offset\>\`

- \|void\| **set_rotation_offset**(value:
  :ref:\`Quaternion\<class_Quaternion\>\`)
- :ref:\`Quaternion\<class_Quaternion\>\` **get_rotation_offset**()

The offset of the rotation from
:ref:\`Skeleton3D\<class_Skeleton3D\>\`\'s
:ref:\`bone\<class_SpringBoneCollision3D_property_bone\>\` pose
rotation.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Skeleton3D\<class_Skeleton3D\>\` **get_skeleton**() \|const\|
:ref:\`🔗\<class_SpringBoneCollision3D_method_get_skeleton\>\`

Get parent :ref:\`Skeleton3D\<class_Skeleton3D\>\` node of the parent
:ref:\`SpringBoneSimulator3D\<class_SpringBoneSimulator3D\>\` if found.
:::
::::::::
:::::::::
