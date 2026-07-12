github_url
:   hide

# RDAccelerationStructureInstance {#class_RDAccelerationStructureInstance}

**Experimental:** This class may be changed or removed in future versions.

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Acceleration structure instance (used by [RenderingDevice](#class_RenderingDevice)).

## Description

**RDAccelerationStructureInstance** describes an instance of a Bottom-Level Acceleration Structure (BLAS) used in the [RenderingDevice.tlas_build()](#class_RenderingDevice_method_tlas_build) method.

## Properties

------------------------------------------------------------------------

## Property Descriptions

::: {#class_RDAccelerationStructureInstance_property_blas}
:::

[RID](#class_RID) **blas** = `RID()` [🔗](#class_RDAccelerationStructureInstance_property_blas)

- void (No return value.) **set_blas**(value: [RID](#class_RID))
- [RID](#class_RID) **get_blas**()

The BLAS referenced by this instance. If `null`, the instance is treated as a placeholder but still contributes to `gl_InstanceIndex` in GLSL.

------------------------------------------------------------------------

::: {#class_RDAccelerationStructureInstance_property_flags}
:::

BitField (This value is an integer composed as a bitmask of the following flags.)\[[AccelerationStructureInstanceFlagBits](#enum_RenderingDevice_AccelerationStructureInstanceFlagBits)\] **flags** = `0` [🔗](#class_RDAccelerationStructureInstance_property_flags)

- void (No return value.) **set_flags**(value: BitField (This value is an integer composed as a bitmask of the following flags.)\[[AccelerationStructureInstanceFlagBits](#enum_RenderingDevice_AccelerationStructureInstanceFlagBits)\])
- BitField (This value is an integer composed as a bitmask of the following flags.)\[[AccelerationStructureInstanceFlagBits](#enum_RenderingDevice_AccelerationStructureInstanceFlagBits)\] **get_flags**()

Flags for the instance.

------------------------------------------------------------------------

::: {#class_RDAccelerationStructureInstance_property_hit_sbt_range}
:::

[int](#class_int) **hit_sbt_range** = `0` [🔗](#class_RDAccelerationStructureInstance_property_hit_sbt_range)

- void (No return value.) **set_hit_sbt_range**(value: [int](#class_int))
- [int](#class_int) **get_hit_sbt_range**()

Hit shader binding table range used for this instance, allocated using the [RenderingDevice.hit_sbt_range_alloc()](#class_RenderingDevice_method_hit_sbt_range_alloc) method.

------------------------------------------------------------------------

::: {#class_RDAccelerationStructureInstance_property_id}
:::

[int](#class_int) **id** = `0` [🔗](#class_RDAccelerationStructureInstance_property_id)

- void (No return value.) **set_id**(value: [int](#class_int))
- [int](#class_int) **get_id**()

Custom instance ID that can be accessed in GLSL using `gl_InstanceCustomIndexEXT`.

------------------------------------------------------------------------

::: {#class_RDAccelerationStructureInstance_property_mask}
:::

[int](#class_int) **mask** = `255` [🔗](#class_RDAccelerationStructureInstance_property_mask)

- void (No return value.) **set_mask**(value: [int](#class_int))
- [int](#class_int) **get_mask**()

Visibility mask used to control which rays can intersect this instance.

------------------------------------------------------------------------

::: {#class_RDAccelerationStructureInstance_property_transform}
:::

[Transform3D](#class_Transform3D) **transform** = `Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)` [🔗](#class_RDAccelerationStructureInstance_property_transform)

- void (No return value.) **set_transform**(value: [Transform3D](#class_Transform3D))
- [Transform3D](#class_Transform3D) **get_transform**()

Transform applied to the referenced BLAS for this instance.
