::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#quadmesh .section}
[]{#class-quadmesh}

# QuadMesh

**Inherits:** :ref:\`PlaneMesh\<class_PlaneMesh\>\` **\<**
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Class representing a square mesh facing the camera.

::: {#description .classref-introduction-group .section}
## Description

Class representing a square
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`. This flat mesh does not
have a thickness. By default, this mesh is aligned on the X and Y axes;
this rotation is more suited for use with billboarded materials. A
**QuadMesh** is equivalent to a :ref:\`PlaneMesh\<class_PlaneMesh\>\`
except its default
:ref:\`PlaneMesh.orientation\<class_PlaneMesh_property_orientation\>\`
is :ref:\`PlaneMesh.FACE_Z\<class_PlaneMesh_constant_FACE_Z\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [GUI in 3D Viewport
  Demo](https://godotengine.org/asset-library/asset/2807){.reference
  .external}
- [2D in 3D Viewport
  Demo](https://godotengine.org/asset-library/asset/2803){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------- ------------- -----------------------------------------------------------------------------------------------------
  :ref:\`Orientation\<enum_PlaneMesh_Orientation\>\`   orientation   `2`{.docutils .literal} (overrides :ref:\`PlaneMesh\<class_PlaneMesh_property_orientation\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                    size          `Vector2(1, 1)`{.docutils .literal} (overrides :ref:\`PlaneMesh\<class_PlaneMesh_property_size\>\`)
  ---------------------------------------------------- ------------- -----------------------------------------------------------------------------------------------------
:::
::::::
:::::::
