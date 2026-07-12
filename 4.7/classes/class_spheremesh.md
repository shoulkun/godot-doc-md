github_url
:   hide

# SphereMesh {#class_SphereMesh}

**Inherits:** [PrimitiveMesh](#class_PrimitiveMesh) **\<** [Mesh](#class_Mesh) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Class representing a spherical [PrimitiveMesh](#class_PrimitiveMesh).

## Description

Class representing a spherical [PrimitiveMesh](#class_PrimitiveMesh).

## Properties

------------------------------------------------------------------------

## Property Descriptions

::: {#class_SphereMesh_property_height}
:::

[float](#class_float) **height** = `1.0` [🔗](#class_SphereMesh_property_height)

- void (No return value.) **set_height**(value: [float](#class_float))
- [float](#class_float) **get_height**()

Full height of the sphere.

------------------------------------------------------------------------

::: {#class_SphereMesh_property_is_hemisphere}
:::

[bool](#class_bool) **is_hemisphere** = `false` [🔗](#class_SphereMesh_property_is_hemisphere)

- void (No return value.) **set_is_hemisphere**(value: [bool](#class_bool))
- [bool](#class_bool) **get_is_hemisphere**()

If `true`, a hemisphere is created rather than a full sphere.

\*\*Note:\*\* To get a regular hemisphere, the height and radius of the sphere must be equal.

------------------------------------------------------------------------

::: {#class_SphereMesh_property_radial_segments}
:::

[int](#class_int) **radial_segments** = `64` [🔗](#class_SphereMesh_property_radial_segments)

- void (No return value.) **set_radial_segments**(value: [int](#class_int))
- [int](#class_int) **get_radial_segments**()

Number of radial segments on the sphere.

------------------------------------------------------------------------

::: {#class_SphereMesh_property_radius}
:::

[float](#class_float) **radius** = `0.5` [🔗](#class_SphereMesh_property_radius)

- void (No return value.) **set_radius**(value: [float](#class_float))
- [float](#class_float) **get_radius**()

Radius of sphere.

------------------------------------------------------------------------

::: {#class_SphereMesh_property_rings}
:::

[int](#class_int) **rings** = `32` [🔗](#class_SphereMesh_property_rings)

- void (No return value.) **set_rings**(value: [int](#class_int))
- [int](#class_int) **get_rings**()

Number of segments along the height of the sphere.
