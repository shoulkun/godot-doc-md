:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#shape2d .section}
[]{#class-shape2d}

# Shape2D

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`CapsuleShape2D\<class_CapsuleShape2D\>\`,
:ref:\`CircleShape2D\<class_CircleShape2D\>\`,
:ref:\`ConcavePolygonShape2D\<class_ConcavePolygonShape2D\>\`,
:ref:\`ConvexPolygonShape2D\<class_ConvexPolygonShape2D\>\`,
:ref:\`RectangleShape2D\<class_RectangleShape2D\>\`,
:ref:\`SegmentShape2D\<class_SegmentShape2D\>\`,
:ref:\`SeparationRayShape2D\<class_SeparationRayShape2D\>\`,
:ref:\`WorldBoundaryShape2D\<class_WorldBoundaryShape2D\>\`

Abstract base class for 2D shapes used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

Abstract base class for all 2D shapes, intended for use in physics.

**Performance:** Primitive shapes, especially
:ref:\`CircleShape2D\<class_CircleShape2D\>\`, are fast to check
collisions against.
:ref:\`ConvexPolygonShape2D\<class_ConvexPolygonShape2D\>\` is slower,
and :ref:\`ConcavePolygonShape2D\<class_ConcavePolygonShape2D\>\` is the
slowest.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Physics introduction
  \<../tutorials/physics/physics_introduction\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- -------------------------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`custom_solver_bias\<class_Shape2D_property_custom_solver_bias\>\`   `0.0`{.docutils .literal}
  ------------------------------- -------------------------------------------------------------------------- ---------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`collide\<class_Shape2D_method_collide\>\`(local_xform: :ref:\`Transform2D\<class_Transform2D\>\`, with_shape: :ref:\`Shape2D\<class_Shape2D\>\`, shape_xform: :ref:\`Transform2D\<class_Transform2D\>\`)
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`collide_and_get_contacts\<class_Shape2D_method_collide_and_get_contacts\>\`(local_xform: :ref:\`Transform2D\<class_Transform2D\>\`, with_shape: :ref:\`Shape2D\<class_Shape2D\>\`, shape_xform: :ref:\`Transform2D\<class_Transform2D\>\`)
  :ref:\`bool\<class_bool\>\`                               :ref:\`collide_with_motion\<class_Shape2D_method_collide_with_motion\>\`(local_xform: :ref:\`Transform2D\<class_Transform2D\>\`, local_motion: :ref:\`Vector2\<class_Vector2\>\`, with_shape: :ref:\`Shape2D\<class_Shape2D\>\`, shape_xform: :ref:\`Transform2D\<class_Transform2D\>\`, shape_motion: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`collide_with_motion_and_get_contacts\<class_Shape2D_method_collide_with_motion_and_get_contacts\>\`(local_xform: :ref:\`Transform2D\<class_Transform2D\>\`, local_motion: :ref:\`Vector2\<class_Vector2\>\`, with_shape: :ref:\`Shape2D\<class_Shape2D\>\`, shape_xform: :ref:\`Transform2D\<class_Transform2D\>\`, shape_motion: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                  :ref:\`draw\<class_Shape2D_method_draw\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, color: :ref:\`Color\<class_Color\>\`)
  :ref:\`Rect2\<class_Rect2\>\`                             :ref:\`get_rect\<class_Shape2D_method_get_rect\>\`() \|const\|
  --------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **custom_solver_bias** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_Shape2D_property_custom_solver_bias\>\`

- \|void\| **set_custom_solver_bias**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_custom_solver_bias**()

The shape\'s custom solver bias. Defines how much bodies react to
enforce contact separation when this shape is involved.

When set to `0`{.docutils .literal}, the default value from
:ref:\`ProjectSettings.physics/2d/solver/default_contact_bias\<class_ProjectSettings_property_physics/2d/solver/default_contact_bias\>\`
is used.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **collide**(local_xform:
:ref:\`Transform2D\<class_Transform2D\>\`, with_shape:
:ref:\`Shape2D\<class_Shape2D\>\`, shape_xform:
:ref:\`Transform2D\<class_Transform2D\>\`)
:ref:\`🔗\<class_Shape2D_method_collide\>\`

Returns `true`{.docutils .literal} if this shape is colliding with
another.

This method needs the transformation matrix for this shape
(`local_xform`{.docutils .literal}), the shape to check collisions with
(`with_shape`{.docutils .literal}), and the transformation matrix of
that shape (`shape_xform`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**collide_and_get_contacts**(local_xform:
:ref:\`Transform2D\<class_Transform2D\>\`, with_shape:
:ref:\`Shape2D\<class_Shape2D\>\`, shape_xform:
:ref:\`Transform2D\<class_Transform2D\>\`)
:ref:\`🔗\<class_Shape2D_method_collide_and_get_contacts\>\`

Returns a list of contact point pairs where this shape touches another.

If there are no collisions, the returned list is empty. Otherwise, the
returned list contains contact points arranged in pairs, with entries
alternating between points on the boundary of this shape and points on
the boundary of `with_shape`{.docutils .literal}.

A collision pair A, B can be used to calculate the collision normal with
`(B - `{.docutils .literal}[`A).normalized()`{.docutils
.literal}](.pre), and the collision depth with `(B - `{.docutils
.literal}[`A).length()`{.docutils .literal}](.pre). This information is
typically used to separate shapes, particularly in collision solvers.

This method needs the transformation matrix for this shape
(`local_xform`{.docutils .literal}), the shape to check collisions with
(`with_shape`{.docutils .literal}), and the transformation matrix of
that shape (`shape_xform`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **collide_with_motion**(local_xform:
:ref:\`Transform2D\<class_Transform2D\>\`, local_motion:
:ref:\`Vector2\<class_Vector2\>\`, with_shape:
:ref:\`Shape2D\<class_Shape2D\>\`, shape_xform:
:ref:\`Transform2D\<class_Transform2D\>\`, shape_motion:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Shape2D_method_collide_with_motion\>\`

Returns whether this shape would collide with another, if a given
movement was applied.

This method needs the transformation matrix for this shape
(`local_xform`{.docutils .literal}), the movement to test on this shape
(`local_motion`{.docutils .literal}), the shape to check collisions with
(`with_shape`{.docutils .literal}), the transformation matrix of that
shape (`shape_xform`{.docutils .literal}), and the movement to test onto
the other object (`shape_motion`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**collide_with_motion_and_get_contacts**(local_xform:
:ref:\`Transform2D\<class_Transform2D\>\`, local_motion:
:ref:\`Vector2\<class_Vector2\>\`, with_shape:
:ref:\`Shape2D\<class_Shape2D\>\`, shape_xform:
:ref:\`Transform2D\<class_Transform2D\>\`, shape_motion:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Shape2D_method_collide_with_motion_and_get_contacts\>\`

Returns a list of contact point pairs where this shape would touch
another, if a given movement was applied.

If there would be no collisions, the returned list is empty. Otherwise,
the returned list contains contact points arranged in pairs, with
entries alternating between points on the boundary of this shape and
points on the boundary of `with_shape`{.docutils .literal}.

A collision pair A, B can be used to calculate the collision normal with
`(B - `{.docutils .literal}[`A).normalized()`{.docutils
.literal}](.pre), and the collision depth with `(B - `{.docutils
.literal}[`A).length()`{.docutils .literal}](.pre). This information is
typically used to separate shapes, particularly in collision solvers.

This method needs the transformation matrix for this shape
(`local_xform`{.docutils .literal}), the movement to test on this shape
(`local_motion`{.docutils .literal}), the shape to check collisions with
(`with_shape`{.docutils .literal}), the transformation matrix of that
shape (`shape_xform`{.docutils .literal}), and the movement to test onto
the other object (`shape_motion`{.docutils .literal}).

------------------------------------------------------------------------

\|void\| **draw**(canvas_item: :ref:\`RID\<class_RID\>\`, color:
:ref:\`Color\<class_Color\>\`) :ref:\`🔗\<class_Shape2D_method_draw\>\`

Draws a solid shape onto a :ref:\`CanvasItem\<class_CanvasItem\>\` with
the :ref:\`RenderingServer\<class_RenderingServer\>\` API filled with
the specified `color`{.docutils .literal}. The exact drawing method is
specific for each shape and cannot be configured.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **get_rect**() \|const\|
:ref:\`🔗\<class_Shape2D_method_get_rect\>\`

Returns a :ref:\`Rect2\<class_Rect2\>\` representing the shapes
boundary.
:::
:::::::::
::::::::::
