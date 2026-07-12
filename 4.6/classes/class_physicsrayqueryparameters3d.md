::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#physicsrayqueryparameters3d .section}
[]{#class-physicsrayqueryparameters3d}

# PhysicsRayQueryParameters3D

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides parameters for
:ref:\`PhysicsDirectSpaceState3D.intersect_ray()\<class_PhysicsDirectSpaceState3D_method_intersect_ray\>\`.

::: {#description .classref-introduction-group .section}
## Description

By changing various properties of this object, such as the ray position,
you can configure the parameters for
:ref:\`PhysicsDirectSpaceState3D.intersect_ray()\<class_PhysicsDirectSpaceState3D_method_intersect_ray\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ ------------------------------------------------------------------------------------------------ ----------------------------------------
  :ref:\`bool\<class_bool\>\`                                  :ref:\`collide_with_areas\<class_PhysicsRayQueryParameters3D_property_collide_with_areas\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                  :ref:\`collide_with_bodies\<class_PhysicsRayQueryParameters3D_property_collide_with_bodies\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`collision_mask\<class_PhysicsRayQueryParameters3D_property_collision_mask\>\`             `4294967295`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]   :ref:\`exclude\<class_PhysicsRayQueryParameters3D_property_exclude\>\`                           `[]`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                            :ref:\`from\<class_PhysicsRayQueryParameters3D_property_from\>\`                                 `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                  :ref:\`hit_back_faces\<class_PhysicsRayQueryParameters3D_property_hit_back_faces\>\`             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                  :ref:\`hit_from_inside\<class_PhysicsRayQueryParameters3D_property_hit_from_inside\>\`           `false`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                            :ref:\`to\<class_PhysicsRayQueryParameters3D_property_to\>\`                                     `Vector3(0, 0, 0)`{.docutils .literal}
  ------------------------------------------------------------ ------------------------------------------------------------------------------------------------ ----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PhysicsRayQueryParameters3D\<class_PhysicsRayQueryParameters3D\>\`   :ref:\`create\<class_PhysicsRayQueryParameters3D_method_create\>\`(from: :ref:\`Vector3\<class_Vector3\>\`, to: :ref:\`Vector3\<class_Vector3\>\`, collision_mask: :ref:\`int\<class_int\>\` = 4294967295, exclude: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] = \[\]) \|static\|
  --------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collide_with_areas** = `false`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters3D_property_collide_with_areas\>\`

- \|void\| **set_collide_with_areas**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_areas_enabled**()

If `true`{.docutils .literal}, the query will take
:ref:\`Area3D\<class_Area3D\>\`s into account.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **collide_with_bodies** = `true`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters3D_property_collide_with_bodies\>\`

- \|void\| **set_collide_with_bodies**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_bodies_enabled**()

If `true`{.docutils .literal}, the query will take
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`s into account.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask** = `4294967295`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters3D_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The physics layers the query will detect (as a bitmask). By default, all
collision layers are detected. See [Collision layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] **exclude** =
`[]`{.docutils .literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters3D_property_exclude\>\`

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

:ref:\`Vector3\<class_Vector3\>\` **from** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters3D_property_from\>\`

- \|void\| **set_from**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_from**()

The starting point of the ray being queried for, in global coordinates.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hit_back_faces** = `true`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters3D_property_hit_back_faces\>\`

- \|void\| **set_hit_back_faces**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hit_back_faces_enabled**()

If `true`{.docutils .literal}, the query will hit back faces with
concave polygon shapes with back face enabled or heightmap shapes.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hit_from_inside** = `false`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters3D_property_hit_from_inside\>\`

- \|void\| **set_hit_from_inside**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hit_from_inside_enabled**()

If `true`{.docutils .literal}, the query will detect a hit when starting
inside shapes. In this case the collision normal will be
`Vector3(0, 0, 0)`{.docutils .literal}. Does not affect concave polygon
shapes or heightmap shapes.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **to** = `Vector3(0, 0, 0)`{.docutils
.literal} :ref:\`🔗\<class_PhysicsRayQueryParameters3D_property_to\>\`

- \|void\| **set_to**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_to**()

The ending point of the ray being queried for, in global coordinates.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PhysicsRayQueryParameters3D\<class_PhysicsRayQueryParameters3D\>\`
**create**(from: :ref:\`Vector3\<class_Vector3\>\`, to:
:ref:\`Vector3\<class_Vector3\>\`, collision_mask:
:ref:\`int\<class_int\>\` = 4294967295, exclude:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] = \[\])
\|static\|
:ref:\`🔗\<class_PhysicsRayQueryParameters3D_method_create\>\`

Returns a new, pre-configured **PhysicsRayQueryParameters3D** object.
Use it to quickly create query parameters using the most common options.

``` literal-block

var query = PhysicsRayQueryParameters3D.create(position, position + Vector3(0, -10, 0))
var collision = get_world_3d().direct_space_state.intersect_ray(query)
```
:::
::::::::
:::::::::
