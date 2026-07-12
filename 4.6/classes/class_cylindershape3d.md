:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#cylindershape3d .section}
[]{#class-cylindershape3d}

# CylinderShape3D

**Inherits:** :ref:\`Shape3D\<class_Shape3D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 3D cylinder shape used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

A 3D cylinder shape, intended for use in physics. Usually used to
provide a shape for a
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\`.

**Note:** There are several known bugs with cylinder collision shapes.
Using :ref:\`CapsuleShape3D\<class_CapsuleShape3D\>\` or
:ref:\`BoxShape3D\<class_BoxShape3D\>\` instead is recommended.

**Performance:** **CylinderShape3D** is fast to check collisions
against, but it is slower than
:ref:\`CapsuleShape3D\<class_CapsuleShape3D\>\`,
:ref:\`BoxShape3D\<class_BoxShape3D\>\`, and
:ref:\`SphereShape3D\<class_SphereShape3D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
- [3D Physics Tests
  Demo](https://godotengine.org/asset-library/asset/2747){.reference
  .external}
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`height\<class_CylinderShape3D_property_height\>\`   `2.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_CylinderShape3D_property_radius\>\`   `0.5`{.docutils .literal}
  ------------------------------- ---------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **height** = `2.0`{.docutils .literal}
:ref:\`🔗\<class_CylinderShape3D_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

The cylinder\'s height.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_CylinderShape3D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The cylinder\'s radius.
:::
:::::::
::::::::
