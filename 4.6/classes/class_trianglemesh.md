::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#trianglemesh .section}
[]{#class-trianglemesh}

# TriangleMesh

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Triangle geometry for efficient, physicsless intersection queries.

::: {#description .classref-introduction-group .section}
## Description

Creates a bounding volume hierarchy (BVH) tree structure around triangle
geometry.

The triangle BVH tree can be used for efficient intersection queries
without involving a physics engine.

For example, this can be used in editor tools to select objects with
complex shapes based on the mouse cursor position.

**Performance:** Creating the BVH tree for complex geometry is a slow
process and best done in a background thread.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`create_from_faces\<class_TriangleMesh_method_create_from_faces\>\`(faces: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`get_faces\<class_TriangleMesh_method_get_faces\>\`() \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                   :ref:\`intersect_ray\<class_TriangleMesh_method_intersect_ray\>\`(begin: :ref:\`Vector3\<class_Vector3\>\`, dir: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                   :ref:\`intersect_segment\<class_TriangleMesh_method_intersect_segment\>\`(begin: :ref:\`Vector3\<class_Vector3\>\`, end: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  --------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **create_from_faces**(faces:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
:ref:\`🔗\<class_TriangleMesh_method_create_from_faces\>\`

Creates the BVH tree from an array of faces. Each 3 vertices of the
input `faces`{.docutils .literal} array represent one triangle (face).

Returns `true`{.docutils .literal} if the tree is successfully built,
`false`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` **get_faces**()
\|const\| :ref:\`🔗\<class_TriangleMesh_method_get_faces\>\`

Returns a copy of the geometry faces. Each 3 vertices of the array
represent one triangle (face).

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **intersect_ray**(begin:
:ref:\`Vector3\<class_Vector3\>\`, dir:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_TriangleMesh_method_intersect_ray\>\`

Tests for intersection with a ray starting at `begin`{.docutils
.literal} and facing `dir`{.docutils .literal} and extending toward
infinity.

If an intersection with a triangle happens, returns a
:ref:\`Dictionary\<class_Dictionary\>\` with the following fields:

`position`{.docutils .literal}: The position on the intersected
triangle.

`normal`{.docutils .literal}: The normal of the intersected triangle.

`face_index`{.docutils .literal}: The index of the intersected triangle.

Returns an empty :ref:\`Dictionary\<class_Dictionary\>\` if no
intersection happens.

See also
:ref:\`intersect_segment()\<class_TriangleMesh_method_intersect_segment\>\`,
which is similar but uses a finite-length segment.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **intersect_segment**(begin:
:ref:\`Vector3\<class_Vector3\>\`, end:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_TriangleMesh_method_intersect_segment\>\`

Tests for intersection with a segment going from `begin`{.docutils
.literal} to `end`{.docutils .literal}.

If an intersection with a triangle happens returns a
:ref:\`Dictionary\<class_Dictionary\>\` with the following fields:

`position`{.docutils .literal}: The position on the intersected
triangle.

`normal`{.docutils .literal}: The normal of the intersected triangle.

`face_index`{.docutils .literal}: The index of the intersected triangle.

Returns an empty :ref:\`Dictionary\<class_Dictionary\>\` if no
intersection happens.

See also
:ref:\`intersect_ray()\<class_TriangleMesh_method_intersect_ray\>\`,
which is similar but uses an infinite-length ray.
:::
::::::
:::::::
