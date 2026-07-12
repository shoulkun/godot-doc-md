::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#springbonecollisioncapsule3d .section}
[]{#class-springbonecollisioncapsule3d}

# SpringBoneCollisionCapsule3D

**Inherits:**
:ref:\`SpringBoneCollision3D\<class_SpringBoneCollision3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A capsule shape collision that interacts with
:ref:\`SpringBoneSimulator3D\<class_SpringBoneSimulator3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

A capsule shape collision that interacts with
:ref:\`SpringBoneSimulator3D\<class_SpringBoneSimulator3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------------- -----------------------------
  :ref:\`float\<class_float\>\`   :ref:\`height\<class_SpringBoneCollisionCapsule3D_property_height\>\`           `0.5`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`inside\<class_SpringBoneCollisionCapsule3D_property_inside\>\`           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`mid_height\<class_SpringBoneCollisionCapsule3D_property_mid_height\>\`    
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_SpringBoneCollisionCapsule3D_property_radius\>\`           `0.1`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **height** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_SpringBoneCollisionCapsule3D_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

The capsule\'s full height, including the hemispheres.

**Note:** The
:ref:\`height\<class_SpringBoneCollisionCapsule3D_property_height\>\` of
a capsule must be at least twice its
:ref:\`radius\<class_SpringBoneCollisionCapsule3D_property_radius\>\`.
Otherwise, the capsule becomes a sphere. If the
:ref:\`height\<class_SpringBoneCollisionCapsule3D_property_height\>\` is
less than twice the
:ref:\`radius\<class_SpringBoneCollisionCapsule3D_property_radius\>\`,
the properties adjust to a valid value.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **inside** = `false`{.docutils .literal}
:ref:\`🔗\<class_SpringBoneCollisionCapsule3D_property_inside\>\`

- \|void\| **set_inside**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_inside**()

If `true`{.docutils .literal}, the collision acts to trap the joint
within the collision.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **mid_height**
:ref:\`🔗\<class_SpringBoneCollisionCapsule3D_property_mid_height\>\`

- \|void\| **set_mid_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_mid_height**()

The capsule\'s height, excluding the hemispheres. This is the height of
the central cylindrical part in the middle of the capsule, and is the
distance between the centers of the two hemispheres. This is a wrapper
for
:ref:\`height\<class_SpringBoneCollisionCapsule3D_property_height\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.1`{.docutils .literal}
:ref:\`🔗\<class_SpringBoneCollisionCapsule3D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The capsule\'s radius.

**Note:** The
:ref:\`radius\<class_SpringBoneCollisionCapsule3D_property_radius\>\` of
a capsule cannot be greater than half of its
:ref:\`height\<class_SpringBoneCollisionCapsule3D_property_height\>\`.
Otherwise, the capsule becomes a sphere. If the
:ref:\`radius\<class_SpringBoneCollisionCapsule3D_property_radius\>\` is
greater than half of the
:ref:\`height\<class_SpringBoneCollisionCapsule3D_property_height\>\`,
the properties adjust to a valid value.
:::
::::::
:::::::
