::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#pointmesh .section}
[]{#class-pointmesh}

# PointMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Mesh with a single point primitive.

::: {#description .classref-introduction-group .section}
## Description

A **PointMesh** is a primitive mesh composed of a single point. Instead
of relying on triangles, points are rendered as a single rectangle on
the screen with a constant size. They are intended to be used with
particle systems, but can also be used as a cheap way to render
billboarded sprites (for example in a point cloud).

In order to be displayed, point meshes must be used with a material that
has a point size. The point size can be accessed in a shader with the
`POINT_SIZE`{.docutils .literal} built-in, or in a
:ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\` by setting the
:ref:\`BaseMaterial3D.use_point_size\<class_BaseMaterial3D_property_use_point_size\>\`
and
:ref:\`BaseMaterial3D.point_size\<class_BaseMaterial3D_property_point_size\>\`
properties.

**Note:** When using point meshes, properties that normally affect
vertices will be ignored, including
:ref:\`BaseMaterial3D.billboard_mode\<class_BaseMaterial3D_property_billboard_mode\>\`,
:ref:\`BaseMaterial3D.grow\<class_BaseMaterial3D_property_grow\>\`, and
:ref:\`BaseMaterial3D.cull_mode\<class_BaseMaterial3D_property_cull_mode\>\`.
:::
::::
:::::
