::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#physicspointqueryparameters3d .section}
[]{#class-physicspointqueryparameters3d}

# PhysicsPointQueryParameters3D

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides parameters for
:ref:\`PhysicsDirectSpaceState3D.intersect_point()\<class_PhysicsDirectSpaceState3D_method_intersect_point\>\`.

::: {#description .classref-introduction-group .section}
## Description

By changing various properties of this object, such as the point
position, you can configure the parameters for
:ref:\`PhysicsDirectSpaceState3D.intersect_point()\<class_PhysicsDirectSpaceState3D_method_intersect_point\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ -------------------------------------------------------------------------------------------------- ----------------------------------------
  :ref:\`bool\<class_bool\>\`                                  :ref:\`collide_with_areas\<class_PhysicsPointQueryParameters3D_property_collide_with_areas\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                  :ref:\`collide_with_bodies\<class_PhysicsPointQueryParameters3D_property_collide_with_bodies\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`collision_mask\<class_PhysicsPointQueryParameters3D_property_collision_mask\>\`             `4294967295`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]   :ref:\`exclude\<class_PhysicsPointQueryParameters3D_property_exclude\>\`                           `[]`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                            :ref:\`position\<class_PhysicsPointQueryParameters3D_property_position\>\`                         `Vector3(0, 0, 0)`{.docutils .literal}
  ------------------------------------------------------------ -------------------------------------------------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collide_with_areas** = `false`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsPointQueryParameters3D_property_collide_with_areas\>\`

- \|void\| **set_collide_with_areas**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_areas_enabled**()

If `true`{.docutils .literal}, the query will take
:ref:\`Area3D\<class_Area3D\>\`s into account.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **collide_with_bodies** = `true`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsPointQueryParameters3D_property_collide_with_bodies\>\`

- \|void\| **set_collide_with_bodies**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_bodies_enabled**()

If `true`{.docutils .literal}, the query will take
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`s into account.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask** = `4294967295`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsPointQueryParameters3D_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The physics layers the query will detect (as a bitmask). By default, all
collision layers are detected. See [Collision layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] **exclude** =
`[]`{.docutils .literal}
:ref:\`🔗\<class_PhysicsPointQueryParameters3D_property_exclude\>\`

- \|void\| **set_exclude**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]
  **get_exclude**()

The list of object :ref:\`RID\<class_RID\>\`s that will be excluded from
collisions. Use
:ref:\`CollisionObject3D.get_rid()\<class_CollisionObject3D_method_get_rid\>\`
to get the :ref:\`RID\<class_RID\>\` associated with a
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\`-derived node.

**Note:** The returned array is copied and any changes to it will not
update the original property value. To update the value you need to
modify the returned array, and then assign it to the property again.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **position** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PhysicsPointQueryParameters3D_property_position\>\`

- \|void\| **set_position**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_position**()

The position being queried for, in global coordinates.
:::
::::::
:::::::
