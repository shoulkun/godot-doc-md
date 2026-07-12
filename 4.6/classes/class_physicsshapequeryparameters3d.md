::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#physicsshapequeryparameters3d .section}
[]{#class-physicsshapequeryparameters3d}

# PhysicsShapeQueryParameters3D

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides parameters for
:ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\`\'s
methods.

::: {#description .classref-introduction-group .section}
## Description

By changing various properties of this object, such as the shape, you
can configure the parameters for
:ref:\`PhysicsDirectSpaceState3D\<class_PhysicsDirectSpaceState3D\>\`\'s
methods.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ -------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                  :ref:\`collide_with_areas\<class_PhysicsShapeQueryParameters3D_property_collide_with_areas\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                  :ref:\`collide_with_bodies\<class_PhysicsShapeQueryParameters3D_property_collide_with_bodies\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`collision_mask\<class_PhysicsShapeQueryParameters3D_property_collision_mask\>\`             `4294967295`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]   :ref:\`exclude\<class_PhysicsShapeQueryParameters3D_property_exclude\>\`                           `[]`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                :ref:\`margin\<class_PhysicsShapeQueryParameters3D_property_margin\>\`                             `0.0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                            :ref:\`motion\<class_PhysicsShapeQueryParameters3D_property_motion\>\`                             `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Resource\<class_Resource\>\`                          :ref:\`shape\<class_PhysicsShapeQueryParameters3D_property_shape\>\`                                
  :ref:\`RID\<class_RID\>\`                                    :ref:\`shape_rid\<class_PhysicsShapeQueryParameters3D_property_shape_rid\>\`                       `RID()`{.docutils .literal}
  :ref:\`Transform3D\<class_Transform3D\>\`                    :ref:\`transform\<class_PhysicsShapeQueryParameters3D_property_transform\>\`                       `Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
  ------------------------------------------------------------ -------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collide_with_areas** = `false`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsShapeQueryParameters3D_property_collide_with_areas\>\`

- \|void\| **set_collide_with_areas**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_areas_enabled**()

If `true`{.docutils .literal}, the query will take
:ref:\`Area3D\<class_Area3D\>\`s into account.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **collide_with_bodies** = `true`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsShapeQueryParameters3D_property_collide_with_bodies\>\`

- \|void\| **set_collide_with_bodies**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_bodies_enabled**()

If `true`{.docutils .literal}, the query will take
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`s into account.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask** = `4294967295`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsShapeQueryParameters3D_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The physics layers the query will detect (as a bitmask). By default, all
collision layers are detected. See [Collision layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] **exclude** =
`[]`{.docutils .literal}
:ref:\`🔗\<class_PhysicsShapeQueryParameters3D_property_exclude\>\`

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

:ref:\`float\<class_float\>\` **margin** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_PhysicsShapeQueryParameters3D_property_margin\>\`

- \|void\| **set_margin**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_margin**()

The collision margin for the shape.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **motion** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PhysicsShapeQueryParameters3D_property_motion\>\`

- \|void\| **set_motion**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_motion**()

The motion of the shape being queried for.

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\` **shape**
:ref:\`🔗\<class_PhysicsShapeQueryParameters3D_property_shape\>\`

- \|void\| **set_shape**(value: :ref:\`Resource\<class_Resource\>\`)
- :ref:\`Resource\<class_Resource\>\` **get_shape**()

The :ref:\`Shape3D\<class_Shape3D\>\` that will be used for
collision/intersection queries. This stores the actual reference which
avoids the shape to be released while being used for queries, so always
prefer using this over
:ref:\`shape_rid\<class_PhysicsShapeQueryParameters3D_property_shape_rid\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **shape_rid** = `RID()`{.docutils .literal}
:ref:\`🔗\<class_PhysicsShapeQueryParameters3D_property_shape_rid\>\`

- \|void\| **set_shape_rid**(value: :ref:\`RID\<class_RID\>\`)
- :ref:\`RID\<class_RID\>\` **get_shape_rid**()

The queried shape\'s :ref:\`RID\<class_RID\>\` that will be used for
collision/intersection queries. Use this over
:ref:\`shape\<class_PhysicsShapeQueryParameters3D_property_shape\>\` if
you want to optimize for performance using the Servers API:

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **transform** =
`Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PhysicsShapeQueryParameters3D_property_transform\>\`

- \|void\| **set_transform**(value:
  :ref:\`Transform3D\<class_Transform3D\>\`)
- :ref:\`Transform3D\<class_Transform3D\>\` **get_transform**()

The queried shape\'s transform matrix.
:::
::::::
:::::::
