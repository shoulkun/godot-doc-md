:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#capsuleshape3d .section}
[]{#class-capsuleshape3d}

# CapsuleShape3D

**Inherits:** :ref:\`Shape3D\<class_Shape3D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 3D capsule shape used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

A 3D capsule shape, intended for use in physics. Usually used to provide
a shape for a :ref:\`CollisionShape3D\<class_CollisionShape3D\>\`.

**Performance:** **CapsuleShape3D** is fast to check collisions against.
It is faster than :ref:\`CylinderShape3D\<class_CylinderShape3D\>\`, but
slower than :ref:\`SphereShape3D\<class_SphereShape3D\>\` and
:ref:\`BoxShape3D\<class_BoxShape3D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3D Physics Tests
  Demo](https://godotengine.org/asset-library/asset/2747){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ----------------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`height\<class_CapsuleShape3D_property_height\>\`           `2.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`mid_height\<class_CapsuleShape3D_property_mid_height\>\`    
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_CapsuleShape3D_property_radius\>\`           `0.5`{.docutils .literal}
  ------------------------------- ----------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **height** = `2.0`{.docutils .literal}
:ref:\`🔗\<class_CapsuleShape3D_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

The capsule\'s full height, including the hemispheres.

**Note:** The :ref:\`height\<class_CapsuleShape3D_property_height\>\` of
a capsule must be at least twice its
:ref:\`radius\<class_CapsuleShape3D_property_radius\>\`. Otherwise, the
capsule becomes a sphere. If the
:ref:\`height\<class_CapsuleShape3D_property_height\>\` is less than
twice the :ref:\`radius\<class_CapsuleShape3D_property_radius\>\`, the
properties adjust to a valid value.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **mid_height**
:ref:\`🔗\<class_CapsuleShape3D_property_mid_height\>\`

- \|void\| **set_mid_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_mid_height**()

The capsule\'s height, excluding the hemispheres. This is the height of
the central cylindrical part in the middle of the capsule, and is the
distance between the centers of the two hemispheres. This is a wrapper
for :ref:\`height\<class_CapsuleShape3D_property_height\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_CapsuleShape3D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The capsule\'s radius.

**Note:** The :ref:\`radius\<class_CapsuleShape3D_property_radius\>\` of
a capsule cannot be greater than half of its
:ref:\`height\<class_CapsuleShape3D_property_height\>\`. Otherwise, the
capsule becomes a sphere. If the
:ref:\`radius\<class_CapsuleShape3D_property_radius\>\` is greater than
half of the :ref:\`height\<class_CapsuleShape3D_property_height\>\`, the
properties adjust to a valid value.
:::
:::::::
::::::::
