:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#concavepolygonshape3d .section}
[]{#class-concavepolygonshape3d}

# ConcavePolygonShape3D

**Inherits:** :ref:\`Shape3D\<class_Shape3D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 3D trimesh shape used for physics collision.

::: {#description .classref-introduction-group .section}
## Description

A 3D trimesh shape, intended for use in physics. Usually used to provide
a shape for a :ref:\`CollisionShape3D\<class_CollisionShape3D\>\`.

Being just a collection of interconnected triangles,
**ConcavePolygonShape3D** is the most freely configurable single 3D
shape. It can be used to form polyhedra of any nature, or even shapes
that don\'t enclose a volume. However, **ConcavePolygonShape3D** is
*hollow* even if the interconnected triangles do enclose a volume, which
often makes it unsuitable for physics or detection.

**Note:** When used for collision, **ConcavePolygonShape3D** is intended
to work with static :ref:\`CollisionShape3D\<class_CollisionShape3D\>\`
nodes like :ref:\`StaticBody3D\<class_StaticBody3D\>\` and will likely
not behave well for :ref:\`CharacterBody3D\<class_CharacterBody3D\>\`s
or :ref:\`RigidBody3D\<class_RigidBody3D\>\`s in a mode other than
Static.

**Warning:** Physics bodies that are small have a chance to clip through
this shape when moving fast. This happens because on one frame, the
physics body may be on the \"outside\" of the shape, and on the next
frame it may be \"inside\" it. **ConcavePolygonShape3D** is hollow, so
it won\'t detect a collision.

**Performance:** Due to its complexity, **ConcavePolygonShape3D** is the
slowest 3D collision shape to check collisions against. Its use should
generally be limited to level geometry. For convex geometry,
:ref:\`ConvexPolygonShape3D\<class_ConvexPolygonShape3D\>\` should be
used. For dynamic physics bodies that need concave collision, several
:ref:\`ConvexPolygonShape3D\<class_ConvexPolygonShape3D\>\`s can be used
to represent its collision by using convex decomposition; see
:ref:\`ConvexPolygonShape3D\<class_ConvexPolygonShape3D\>\`\'s
documentation for instructions.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3D Physics Tests
  Demo](https://godotengine.org/asset-library/asset/2747){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ---------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`backface_collision\<class_ConcavePolygonShape3D_property_backface_collision\>\`   `false`{.docutils .literal}
  ----------------------------- ---------------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`get_faces\<class_ConcavePolygonShape3D_method_get_faces\>\`() \|const\|
  \|void\|                                                  :ref:\`set_faces\<class_ConcavePolygonShape3D_method_set_faces\>\`(faces: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
  --------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **backface_collision** = `false`{.docutils
.literal}
:ref:\`🔗\<class_ConcavePolygonShape3D_property_backface_collision\>\`

- \|void\| **set_backface_collision_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_backface_collision_enabled**()

If set to `true`{.docutils .literal}, collisions occur on both sides of
the concave shape faces. Otherwise they occur only along the face
normals.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` **get_faces**()
\|const\| :ref:\`🔗\<class_ConcavePolygonShape3D_method_get_faces\>\`

Returns the faces of the trimesh shape as an array of vertices. The
array (of length divisible by three) is naturally divided into triples;
each triple of vertices defines a triangle.

------------------------------------------------------------------------

\|void\| **set_faces**(faces:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
:ref:\`🔗\<class_ConcavePolygonShape3D_method_set_faces\>\`

Sets the faces of the trimesh shape from an array of vertices. The
`faces`{.docutils .literal} array should be composed of triples such
that each triple of vertices defines a triangle.
:::
:::::::::
::::::::::
