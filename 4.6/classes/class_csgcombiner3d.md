:::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::: {#csgcombiner3d .section}
[]{#class-csgcombiner3d}

# CSGCombiner3D

**Inherits:** :ref:\`CSGShape3D\<class_CSGShape3D\>\` **\<**
:ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A CSG node that allows you to combine other CSG modifiers.

::: {#description .classref-introduction-group .section}
## Description

For complex arrangements of shapes, it is sometimes needed to add
structure to your CSG nodes. The CSGCombiner3D node allows you to create
this structure. The node encapsulates the result of the CSG operations
of its children. In this way, it is possible to do operations on one set
of shapes that are children of one CSGCombiner3D node, and a set of
separate operations on a second set of shapes that are children of a
second CSGCombiner3D node, and then do an operation that takes the two
end results as its input to create the final shape.

**Note:** CSG nodes are intended to be used for level prototyping.
Creating CSG nodes has a significant CPU cost compared to creating a
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\` with a
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`. Moving a CSG node within
another CSG node also has a significant CPU cost, so it should be
avoided during gameplay.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Prototyping levels with CSG \<../tutorials/3d/csg_tools\>\`
:::
:::::
::::::
