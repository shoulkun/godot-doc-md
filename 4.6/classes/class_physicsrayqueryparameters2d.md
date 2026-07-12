::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#physicsrayqueryparameters2d .section}
[]{#class-physicsrayqueryparameters2d}

# PhysicsRayQueryParameters2D

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides parameters for
:ref:\`PhysicsDirectSpaceState2D.intersect_ray()\<class_PhysicsDirectSpaceState2D_method_intersect_ray\>\`.

::: {#description .classref-introduction-group .section}
## Description

By changing various properties of this object, such as the ray position,
you can configure the parameters for
:ref:\`PhysicsDirectSpaceState2D.intersect_ray()\<class_PhysicsDirectSpaceState2D_method_intersect_ray\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ ------------------------------------------------------------------------------------------------ -------------------------------------
  :ref:\`bool\<class_bool\>\`                                  :ref:\`collide_with_areas\<class_PhysicsRayQueryParameters2D_property_collide_with_areas\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                  :ref:\`collide_with_bodies\<class_PhysicsRayQueryParameters2D_property_collide_with_bodies\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`collision_mask\<class_PhysicsRayQueryParameters2D_property_collision_mask\>\`             `4294967295`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]   :ref:\`exclude\<class_PhysicsRayQueryParameters2D_property_exclude\>\`                           `[]`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                            :ref:\`from\<class_PhysicsRayQueryParameters2D_property_from\>\`                                 `Vector2(0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                  :ref:\`hit_from_inside\<class_PhysicsRayQueryParameters2D_property_hit_from_inside\>\`           `false`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                            :ref:\`to\<class_PhysicsRayQueryParameters2D_property_to\>\`                                     `Vector2(0, 0)`{.docutils .literal}
  ------------------------------------------------------------ ------------------------------------------------------------------------------------------------ -------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PhysicsRayQueryParameters2D\<class_PhysicsRayQueryParameters2D\>\`   :ref:\`create\<class_PhysicsRayQueryParameters2D_method_create\>\`(from: :ref:\`Vector2\<class_Vector2\>\`, to: :ref:\`Vector2\<class_Vector2\>\`, collision_mask: :ref:\`int\<class_int\>\` = 4294967295, exclude: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] = \[\]) \|static\|
  --------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collide_with_areas** = `false`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters2D_property_collide_with_areas\>\`

- \|void\| **set_collide_with_areas**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_areas_enabled**()

If `true`{.docutils .literal}, the query will take
:ref:\`Area2D\<class_Area2D\>\`s into account.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **collide_with_bodies** = `true`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters2D_property_collide_with_bodies\>\`

- \|void\| **set_collide_with_bodies**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_bodies_enabled**()

If `true`{.docutils .literal}, the query will take
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`s into account.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask** = `4294967295`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters2D_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The physics layers the query will detect (as a bitmask). By default, all
collision layers are detected. See [Collision layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] **exclude** =
`[]`{.docutils .literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters2D_property_exclude\>\`

- \|void\| **set_exclude**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]
  **get_exclude**()

The list of object :ref:\`RID\<class_RID\>\`s that will be excluded from
collisions. Use
:ref:\`CollisionObject2D.get_rid()\<class_CollisionObject2D_method_get_rid\>\`
to get the :ref:\`RID\<class_RID\>\` associated with a
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\`-derived node.

**Note:** The returned array is copied and any changes to it will not
update the original property value. To update the value you need to
modify the returned array, and then assign it to the property again.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **from** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_PhysicsRayQueryParameters2D_property_from\>\`

- \|void\| **set_from**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_from**()

The starting point of the ray being queried for, in global coordinates.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hit_from_inside** = `false`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsRayQueryParameters2D_property_hit_from_inside\>\`

- \|void\| **set_hit_from_inside**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hit_from_inside_enabled**()

If `true`{.docutils .literal}, the query will detect a hit when starting
inside shapes. In this case the collision normal will be
`Vector2(0, 0)`{.docutils .literal}. Does not affect concave polygon
shapes.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **to** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_PhysicsRayQueryParameters2D_property_to\>\`

- \|void\| **set_to**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_to**()

The ending point of the ray being queried for, in global coordinates.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PhysicsRayQueryParameters2D\<class_PhysicsRayQueryParameters2D\>\`
**create**(from: :ref:\`Vector2\<class_Vector2\>\`, to:
:ref:\`Vector2\<class_Vector2\>\`, collision_mask:
:ref:\`int\<class_int\>\` = 4294967295, exclude:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] = \[\])
\|static\|
:ref:\`🔗\<class_PhysicsRayQueryParameters2D_method_create\>\`

Returns a new, pre-configured **PhysicsRayQueryParameters2D** object.
Use it to quickly create query parameters using the most common options.

``` literal-block

var query = PhysicsRayQueryParameters2D.create(global_position, global_position + Vector2(0, 100))
var collision = get_world_2d().direct_space_state.intersect_ray(query)
```
:::
::::::::
:::::::::
