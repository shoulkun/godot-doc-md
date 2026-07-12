:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#csgprimitive3d .section}
[]{#class-csgprimitive3d}

# CSGPrimitive3D

**Inherits:** :ref:\`CSGShape3D\<class_CSGShape3D\>\` **\<**
:ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`CSGBox3D\<class_CSGBox3D\>\`,
:ref:\`CSGCylinder3D\<class_CSGCylinder3D\>\`,
:ref:\`CSGMesh3D\<class_CSGMesh3D\>\`,
:ref:\`CSGPolygon3D\<class_CSGPolygon3D\>\`,
:ref:\`CSGSphere3D\<class_CSGSphere3D\>\`,
:ref:\`CSGTorus3D\<class_CSGTorus3D\>\`

Base class for CSG primitives.

::: {#description .classref-introduction-group .section}
## Description

Parent class for various CSG primitives. It contains code and
functionality that is common between them. It cannot be used directly.
Instead use one of the various classes that inherit from it.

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

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ----------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`flip_faces\<class_CSGPrimitive3D_property_flip_faces\>\`   `false`{.docutils .literal}
  ----------------------------- ----------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **flip_faces** = `false`{.docutils .literal}
:ref:\`🔗\<class_CSGPrimitive3D_property_flip_faces\>\`

- \|void\| **set_flip_faces**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flip_faces**()

If set, the order of the vertices in each triangle are reversed
resulting in the backside of the mesh being drawn.
:::
:::::::
::::::::
