:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#sphereshape3d .section}
[]{#class-sphereshape3d}

# SphereShape3D

**Inherits:** :ref:\`Shape3D\<class_Shape3D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 3D sphere shape used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

A 3D sphere shape, intended for use in physics. Usually used to provide
a shape for a :ref:\`CollisionShape3D\<class_CollisionShape3D\>\`.

**Performance:** **SphereShape3D** is fast to check collisions against.
It is faster than :ref:\`BoxShape3D\<class_BoxShape3D\>\`,
:ref:\`CapsuleShape3D\<class_CapsuleShape3D\>\`, and
:ref:\`CylinderShape3D\<class_CylinderShape3D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3D Physics Tests
  Demo](https://godotengine.org/asset-library/asset/2747){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- -------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_SphereShape3D_property_radius\>\`   `0.5`{.docutils .literal}
  ------------------------------- -------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_SphereShape3D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The sphere\'s radius. The shape\'s diameter is double the radius.
:::
:::::::
::::::::
