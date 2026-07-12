:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#collisionshape3d .section}
[]{#class-collisionshape3d}

# CollisionShape3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node that provides a :ref:\`Shape3D\<class_Shape3D\>\` to a
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` parent.

::: {#description .classref-introduction-group .section}
## Description

A node that provides a :ref:\`Shape3D\<class_Shape3D\>\` to a
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` parent and allows
it to be edited. This can give a detection shape to an
:ref:\`Area3D\<class_Area3D\>\` or turn a
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` into a solid object.

**Warning:** A non-uniformly scaled **CollisionShape3D** will likely not
behave as expected. Make sure to keep its scale the same on all axes and
adjust its :ref:\`shape\<class_CollisionShape3D_property_shape\>\`
resource instead.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Physics introduction
  \<../tutorials/physics/physics_introduction\>\`
- [3D Kinematic Character
  Demo](https://godotengine.org/asset-library/asset/2739){.reference
  .external}
- [3D Platformer
  Demo](https://godotengine.org/asset-library/asset/2748){.reference
  .external}
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- --------------------------------------------------------------------- -----------------------------------------
  :ref:\`Color\<class_Color\>\`       :ref:\`debug_color\<class_CollisionShape3D_property_debug_color\>\`   `Color(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`debug_fill\<class_CollisionShape3D_property_debug_fill\>\`     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`disabled\<class_CollisionShape3D_property_disabled\>\`         `false`{.docutils .literal}
  :ref:\`Shape3D\<class_Shape3D\>\`   :ref:\`shape\<class_CollisionShape3D_property_shape\>\`                
  ----------------------------------- --------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ----------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`make_convex_from_siblings\<class_CollisionShape3D_method_make_convex_from_siblings\>\`()
  \|void\|   :ref:\`resource_changed\<class_CollisionShape3D_method_resource_changed\>\`(resource: :ref:\`Resource\<class_Resource\>\`)
  ---------- ----------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **debug_color** =
`Color(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_CollisionShape3D_property_debug_color\>\`

- \|void\| **set_debug_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_debug_color**()

The collision shape color that is displayed in the editor, or in the
running project if **Debug \> Visible Collision Shapes** is checked at
the top of the editor.

**Note:** The default value is
:ref:\`ProjectSettings.debug/shapes/collision/shape_color\<class_ProjectSettings_property_debug/shapes/collision/shape_color\>\`.
The `Color(0, 0, 0, 0)`{.docutils .literal} value documented here is a
placeholder, and not the actual default debug color.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **debug_fill** = `true`{.docutils .literal}
:ref:\`🔗\<class_CollisionShape3D_property_debug_fill\>\`

- \|void\| **set_enable_debug_fill**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_enable_debug_fill**()

If `true`{.docutils .literal}, when the shape is displayed, it will show
a solid fill color in addition to its wireframe.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disabled** = `false`{.docutils .literal}
:ref:\`🔗\<class_CollisionShape3D_property_disabled\>\`

- \|void\| **set_disabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_disabled**()

A disabled collision shape has no effect in the world. This property
should be changed with
:ref:\`Object.set_deferred()\<class_Object_method_set_deferred\>\`.

------------------------------------------------------------------------

:ref:\`Shape3D\<class_Shape3D\>\` **shape**
:ref:\`🔗\<class_CollisionShape3D_property_shape\>\`

- \|void\| **set_shape**(value: :ref:\`Shape3D\<class_Shape3D\>\`)
- :ref:\`Shape3D\<class_Shape3D\>\` **get_shape**()

The actual shape owned by this collision shape.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **make_convex_from_siblings**()
:ref:\`🔗\<class_CollisionShape3D_method_make_convex_from_siblings\>\`

Sets the collision shape\'s shape to the addition of all its convexed
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\` siblings geometry.

------------------------------------------------------------------------

\|void\| **resource_changed**(resource:
:ref:\`Resource\<class_Resource\>\`)
:ref:\`🔗\<class_CollisionShape3D_method_resource_changed\>\`

**Deprecated:** Use
:ref:\`Resource.changed\<class_Resource_signal_changed\>\` instead.

This method does nothing.
:::
:::::::::
::::::::::
