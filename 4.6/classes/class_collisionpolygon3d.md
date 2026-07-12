::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#collisionpolygon3d .section}
[]{#class-collisionpolygon3d}

# CollisionPolygon3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node that provides a thickened polygon shape (a prism) to a
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` parent.

::: {#description .classref-introduction-group .section}
## Description

A node that provides a thickened polygon shape (a prism) to a
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` parent and allows
it to be edited. The polygon can be concave or convex. This can give a
detection shape to an :ref:\`Area3D\<class_Area3D\>\` or turn a
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` into a solid object.

**Warning:** A non-uniformly scaled
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` will likely not
behave as expected. Make sure to keep its scale the same on all axes and
adjust its shape resource instead.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ----------------------------------------------------------------------- --------------------------------------------
  :ref:\`Color\<class_Color\>\`                             :ref:\`debug_color\<class_CollisionPolygon3D_property_debug_color\>\`   `Color(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`debug_fill\<class_CollisionPolygon3D_property_debug_fill\>\`     `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`depth\<class_CollisionPolygon3D_property_depth\>\`               `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`disabled\<class_CollisionPolygon3D_property_disabled\>\`         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`margin\<class_CollisionPolygon3D_property_margin\>\`             `0.04`{.docutils .literal}
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`polygon\<class_CollisionPolygon3D_property_polygon\>\`           `PackedVector2Array()`{.docutils .literal}
  --------------------------------------------------------- ----------------------------------------------------------------------- --------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **debug_color** =
`Color(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_CollisionPolygon3D_property_debug_color\>\`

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
:ref:\`🔗\<class_CollisionPolygon3D_property_debug_fill\>\`

- \|void\| **set_enable_debug_fill**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_enable_debug_fill**()

If `true`{.docutils .literal}, when the shape is displayed, it will show
a solid fill color in addition to its wireframe.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **depth** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_CollisionPolygon3D_property_depth\>\`

- \|void\| **set_depth**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_depth**()

Length that the resulting collision extends in either direction
perpendicular to its 2D polygon.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disabled** = `false`{.docutils .literal}
:ref:\`🔗\<class_CollisionPolygon3D_property_disabled\>\`

- \|void\| **set_disabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_disabled**()

If `true`{.docutils .literal}, no collision will be produced. This
property should be changed with
:ref:\`Object.set_deferred()\<class_Object_method_set_deferred\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **margin** = `0.04`{.docutils .literal}
:ref:\`🔗\<class_CollisionPolygon3D_property_margin\>\`

- \|void\| **set_margin**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_margin**()

The collision margin for the generated
:ref:\`Shape3D\<class_Shape3D\>\`. See
:ref:\`Shape3D.margin\<class_Shape3D_property_margin\>\` for more
details.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **polygon** =
`PackedVector2Array()`{.docutils .literal}
:ref:\`🔗\<class_CollisionPolygon3D_property_polygon\>\`

- \|void\| **set_polygon**(value:
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
- :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
  **get_polygon**()

Array of vertices which define the 2D polygon in the local XY plane.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for more
details.
:::
::::::
:::::::
