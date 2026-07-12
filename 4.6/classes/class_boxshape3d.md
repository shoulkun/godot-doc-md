:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#boxshape3d .section}
[]{#class-boxshape3d}

# BoxShape3D

**Inherits:** :ref:\`Shape3D\<class_Shape3D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 3D box shape used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

A 3D box shape, intended for use in physics. Usually used to provide a
shape for a :ref:\`CollisionShape3D\<class_CollisionShape3D\>\`.

**Performance:** **BoxShape3D** is fast to check collisions against. It
is faster than :ref:\`CapsuleShape3D\<class_CapsuleShape3D\>\` and
:ref:\`CylinderShape3D\<class_CylinderShape3D\>\`, but slower than
:ref:\`SphereShape3D\<class_SphereShape3D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3D Physics Tests
  Demo](https://godotengine.org/asset-library/asset/2747){.reference
  .external}
- [3D Kinematic Character
  Demo](https://godotengine.org/asset-library/asset/2739){.reference
  .external}
- [3D Platformer
  Demo](https://godotengine.org/asset-library/asset/2748){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`size\<class_BoxShape3D_property_size\>\`   `Vector3(1, 1, 1)`{.docutils .literal}
  ----------------------------------- ------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_BoxShape3D_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

The box\'s width, height and depth.
:::
:::::::
::::::::
