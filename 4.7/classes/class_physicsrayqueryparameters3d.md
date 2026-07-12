github_url
:   hide

# PhysicsRayQueryParameters3D {#class_PhysicsRayQueryParameters3D}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Provides parameters for [PhysicsDirectSpaceState3D.intersect_ray()](#class_PhysicsDirectSpaceState3D_method_intersect_ray).

## Description

By changing various properties of this object, such as the ray position, you can configure the parameters for [PhysicsDirectSpaceState3D.intersect_ray()](#class_PhysicsDirectSpaceState3D_method_intersect_ray).

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_PhysicsRayQueryParameters3D_property_collide_with_areas}
:::

[bool](#class_bool) **collide_with_areas** = `false` [🔗](#class_PhysicsRayQueryParameters3D_property_collide_with_areas)

- void (No return value.) **set_collide_with_areas**(value: [bool](#class_bool))
- [bool](#class_bool) **is_collide_with_areas_enabled**()

If `true`, the query will take [Area3D](#class_Area3D)s into account.

------------------------------------------------------------------------

::: {#class_PhysicsRayQueryParameters3D_property_collide_with_bodies}
:::

[bool](#class_bool) **collide_with_bodies** = `true` [🔗](#class_PhysicsRayQueryParameters3D_property_collide_with_bodies)

- void (No return value.) **set_collide_with_bodies**(value: [bool](#class_bool))
- [bool](#class_bool) **is_collide_with_bodies_enabled**()

If `true`, the query will take [PhysicsBody3D](#class_PhysicsBody3D)s into account.

------------------------------------------------------------------------

::: {#class_PhysicsRayQueryParameters3D_property_collision_mask}
:::

[int](#class_int) **collision_mask** = `4294967295` [🔗](#class_PhysicsRayQueryParameters3D_property_collision_mask)

- void (No return value.) **set_collision_mask**(value: [int](#class_int))
- [int](#class_int) **get_collision_mask**()

The physics layers the query will detect (as a bitmask). By default, all collision layers are detected. See [Collision layers and masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks) in the documentation for more information.

------------------------------------------------------------------------

::: {#class_PhysicsRayQueryParameters3D_property_exclude}
:::

[Array](#class_Array)\[[RID](#class_RID)\] **exclude** = `[]` [🔗](#class_PhysicsRayQueryParameters3D_property_exclude)

- void (No return value.) **set_exclude**(value: [Array](#class_Array)\[[RID](#class_RID)\])
- [Array](#class_Array)\[[RID](#class_RID)\] **get_exclude**()

The list of object [RID](#class_RID)s that will be excluded from collisions. Use [CollisionObject3D.get_rid()](#class_CollisionObject3D_method_get_rid) to get the [RID](#class_RID) associated with a [CollisionObject3D](#class_CollisionObject3D)-derived node.

\*\*Note:\*\* The returned array is copied and any changes to it will not update the original property value. To update the value you need to modify the returned array, and then assign it to the property again.

------------------------------------------------------------------------

::: {#class_PhysicsRayQueryParameters3D_property_from}
:::

[Vector3](#class_Vector3) **from** = `Vector3(0, 0, 0)` [🔗](#class_PhysicsRayQueryParameters3D_property_from)

- void (No return value.) **set_from**(value: [Vector3](#class_Vector3))
- [Vector3](#class_Vector3) **get_from**()

The starting point of the ray being queried for, in global coordinates.

------------------------------------------------------------------------

::: {#class_PhysicsRayQueryParameters3D_property_hit_back_faces}
:::

[bool](#class_bool) **hit_back_faces** = `true` [🔗](#class_PhysicsRayQueryParameters3D_property_hit_back_faces)

- void (No return value.) **set_hit_back_faces**(value: [bool](#class_bool))
- [bool](#class_bool) **is_hit_back_faces_enabled**()

If `true`, the query will hit back faces with concave polygon shapes with back face enabled or heightmap shapes.

------------------------------------------------------------------------

::: {#class_PhysicsRayQueryParameters3D_property_hit_from_inside}
:::

[bool](#class_bool) **hit_from_inside** = `false` [🔗](#class_PhysicsRayQueryParameters3D_property_hit_from_inside)

- void (No return value.) **set_hit_from_inside**(value: [bool](#class_bool))
- [bool](#class_bool) **is_hit_from_inside_enabled**()

If `true`, the query will detect a hit when starting inside shapes. In this case the collision normal will be `Vector3(0, 0, 0)`. Does not affect concave polygon shapes or heightmap shapes.

------------------------------------------------------------------------

::: {#class_PhysicsRayQueryParameters3D_property_to}
:::

[Vector3](#class_Vector3) **to** = `Vector3(0, 0, 0)` [🔗](#class_PhysicsRayQueryParameters3D_property_to)

- void (No return value.) **set_to**(value: [Vector3](#class_Vector3))
- [Vector3](#class_Vector3) **get_to**()

The ending point of the ray being queried for, in global coordinates.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_PhysicsRayQueryParameters3D_method_create}
:::

[PhysicsRayQueryParameters3D](#class_PhysicsRayQueryParameters3D) **create**(from: [Vector3](#class_Vector3), to: [Vector3](#class_Vector3), collision_mask: [int](#class_int) = 4294967295, exclude: [Array](#class_Array)\[[RID](#class_RID)\] = \[\]) static (This method doesn\'t need an instance to be called, so it can be called directly using the class name.) [🔗](#class_PhysicsRayQueryParameters3D_method_create)

Returns a new, pre-configured **PhysicsRayQueryParameters3D** object. Use it to quickly create query parameters using the most common options.

    var query = PhysicsRayQueryParameters3D.create(position, position + Vector3(0, -10, 0))
    var collision = get_world_3d().direct_space_state.intersect_ray(query)
