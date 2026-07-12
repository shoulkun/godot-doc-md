::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#capsuleshape2d .section}
[]{#class-capsuleshape2d}

# CapsuleShape2D

**Inherits:** :ref:\`Shape2D\<class_Shape2D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 2D capsule shape used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

A 2D capsule shape, intended for use in physics. Usually used to provide
a shape for a :ref:\`CollisionShape2D\<class_CollisionShape2D\>\`.

**Performance:** **CapsuleShape2D** is fast to check collisions against,
but it is slower than
:ref:\`RectangleShape2D\<class_RectangleShape2D\>\` and
:ref:\`CircleShape2D\<class_CircleShape2D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ----------------------------------------------------------------- ----------------------------
  :ref:\`float\<class_float\>\`   :ref:\`height\<class_CapsuleShape2D_property_height\>\`           `30.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`mid_height\<class_CapsuleShape2D_property_mid_height\>\`    
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_CapsuleShape2D_property_radius\>\`           `10.0`{.docutils .literal}
  ------------------------------- ----------------------------------------------------------------- ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **height** = `30.0`{.docutils .literal}
:ref:\`🔗\<class_CapsuleShape2D_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

The capsule\'s full height, including the semicircles.

**Note:** The :ref:\`height\<class_CapsuleShape2D_property_height\>\` of
a capsule must be at least twice its
:ref:\`radius\<class_CapsuleShape2D_property_radius\>\`. Otherwise, the
capsule becomes a circle. If the
:ref:\`height\<class_CapsuleShape2D_property_height\>\` is less than
twice the :ref:\`radius\<class_CapsuleShape2D_property_radius\>\`, the
properties adjust to a valid value.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **mid_height**
:ref:\`🔗\<class_CapsuleShape2D_property_mid_height\>\`

- \|void\| **set_mid_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_mid_height**()

The capsule\'s height, excluding the semicircles. This is the height of
the central rectangular part in the middle of the capsule, and is the
distance between the centers of the two semicircles. This is a wrapper
for :ref:\`height\<class_CapsuleShape2D_property_height\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `10.0`{.docutils .literal}
:ref:\`🔗\<class_CapsuleShape2D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The capsule\'s radius.

**Note:** The :ref:\`radius\<class_CapsuleShape2D_property_radius\>\` of
a capsule cannot be greater than half of its
:ref:\`height\<class_CapsuleShape2D_property_height\>\`. Otherwise, the
capsule becomes a circle. If the
:ref:\`radius\<class_CapsuleShape2D_property_radius\>\` is greater than
half of the :ref:\`height\<class_CapsuleShape2D_property_height\>\`, the
properties adjust to a valid value.
:::
::::::
:::::::
