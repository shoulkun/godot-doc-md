:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#collisionpolygon2d .section}
[]{#class-collisionpolygon2d}

# CollisionPolygon2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node that provides a polygon shape to a
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\` parent.

::: {#description .classref-introduction-group .section}
## Description

A node that provides a polygon shape to a
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\` parent and allows
it to be edited. The polygon can be concave or convex. This can give a
detection shape to an :ref:\`Area2D\<class_Area2D\>\`, turn a
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` into a solid object, or
give a hollow shape to a :ref:\`StaticBody2D\<class_StaticBody2D\>\`.

**Warning:** A non-uniformly scaled **CollisionPolygon2D** will likely
not behave as expected. Make sure to keep its scale the same on all axes
and adjust its polygon instead.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ------------------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`BuildMode\<enum_CollisionPolygon2D_BuildMode\>\`   :ref:\`build_mode\<class_CollisionPolygon2D_property_build_mode\>\`                               `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`disabled\<class_CollisionPolygon2D_property_disabled\>\`                                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                               :ref:\`one_way_collision\<class_CollisionPolygon2D_property_one_way_collision\>\`                 `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                             :ref:\`one_way_collision_margin\<class_CollisionPolygon2D_property_one_way_collision_margin\>\`   `1.0`{.docutils .literal}
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`polygon\<class_CollisionPolygon2D_property_polygon\>\`                                     `PackedVector2Array()`{.docutils .literal}
  --------------------------------------------------------- ------------------------------------------------------------------------------------------------- --------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **BuildMode**: :ref:\`🔗\<enum_CollisionPolygon2D_BuildMode\>\`

:ref:\`BuildMode\<enum_CollisionPolygon2D_BuildMode\>\` **BUILD_SOLIDS**
= `0`{.docutils .literal}

Collisions will include the polygon and its contained area. In this mode
the node has the same effect as several
:ref:\`ConvexPolygonShape2D\<class_ConvexPolygonShape2D\>\` nodes, one
for each convex shape in the convex decomposition of the polygon (but
without the overhead of multiple nodes).

:ref:\`BuildMode\<enum_CollisionPolygon2D_BuildMode\>\`
**BUILD_SEGMENTS** = `1`{.docutils .literal}

Collisions will only include the polygon edges. In this mode the node
has the same effect as a single
:ref:\`ConcavePolygonShape2D\<class_ConcavePolygonShape2D\>\` made of
segments, with the restriction that each segment (after the first one)
starts where the previous one ends, and the last one ends where the
first one starts (forming a closed but hollow polygon).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`BuildMode\<enum_CollisionPolygon2D_BuildMode\>\` **build_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_CollisionPolygon2D_property_build_mode\>\`

- \|void\| **set_build_mode**(value:
  :ref:\`BuildMode\<enum_CollisionPolygon2D_BuildMode\>\`)
- :ref:\`BuildMode\<enum_CollisionPolygon2D_BuildMode\>\`
  **get_build_mode**()

Collision build mode.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disabled** = `false`{.docutils .literal}
:ref:\`🔗\<class_CollisionPolygon2D_property_disabled\>\`

- \|void\| **set_disabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_disabled**()

If `true`{.docutils .literal}, no collisions will be detected. This
property should be changed with
:ref:\`Object.set_deferred()\<class_Object_method_set_deferred\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **one_way_collision** = `false`{.docutils
.literal}
:ref:\`🔗\<class_CollisionPolygon2D_property_one_way_collision\>\`

- \|void\| **set_one_way_collision**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_one_way_collision_enabled**()

If `true`{.docutils .literal}, only edges that face up, relative to
**CollisionPolygon2D**\'s rotation, will collide with other objects.

**Note:** This property has no effect if this **CollisionPolygon2D** is
a child of an :ref:\`Area2D\<class_Area2D\>\` node.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **one_way_collision_margin** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_CollisionPolygon2D_property_one_way_collision_margin\>\`

- \|void\| **set_one_way_collision_margin**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_one_way_collision_margin**()

The margin used for one-way collision (in pixels). Higher values will
make the shape thicker, and work better for colliders that enter the
polygon at a high velocity.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` **polygon** =
`PackedVector2Array()`{.docutils .literal}
:ref:\`🔗\<class_CollisionPolygon2D_property_polygon\>\`

- \|void\| **set_polygon**(value:
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
- :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
  **get_polygon**()

The polygon\'s list of vertices. Each point will be connected to the
next, and the final point will be connected to the first.

**Note:** The returned vertices are in the local coordinate space of the
given **CollisionPolygon2D**.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for more
details.
:::
:::::::
::::::::
