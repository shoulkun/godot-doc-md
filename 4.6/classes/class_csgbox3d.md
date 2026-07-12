:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#csgbox3d .section}
[]{#class-csgbox3d}

# CSGBox3D

**Inherits:** :ref:\`CSGPrimitive3D\<class_CSGPrimitive3D\>\` **\<**
:ref:\`CSGShape3D\<class_CSGShape3D\>\` **\<**
:ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A CSG Box shape.

::: {#description .classref-introduction-group .section}
## Description

This node allows you to create a box for use with the CSG system.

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

  ------------------------------------- ------------------------------------------------------- ----------------------------------------
  :ref:\`Material\<class_Material\>\`   :ref:\`material\<class_CSGBox3D_property_material\>\`    
  :ref:\`Vector3\<class_Vector3\>\`     :ref:\`size\<class_CSGBox3D_property_size\>\`           `Vector3(1, 1, 1)`{.docutils .literal}
  ------------------------------------- ------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Material\<class_Material\>\` **material**
:ref:\`🔗\<class_CSGBox3D_property_material\>\`

- \|void\| **set_material**(value: :ref:\`Material\<class_Material\>\`)
- :ref:\`Material\<class_Material\>\` **get_material**()

The material used to render the box.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_CSGBox3D_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

The box\'s width, height and depth.
:::
:::::::
::::::::
