::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#prismmesh .section}
[]{#class-prismmesh}

# PrismMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Class representing a prism-shaped
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.

::: {#description .classref-introduction-group .section}
## Description

Class representing a prism-shaped
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------------ ----------------------------------------
  :ref:\`float\<class_float\>\`       :ref:\`left_to_right\<class_PrismMesh_property_left_to_right\>\`         `0.5`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`size\<class_PrismMesh_property_size\>\`                           `Vector3(1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`subdivide_depth\<class_PrismMesh_property_subdivide_depth\>\`     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`subdivide_height\<class_PrismMesh_property_subdivide_height\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`subdivide_width\<class_PrismMesh_property_subdivide_width\>\`     `0`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------------------------ ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **left_to_right** = `0.5`{.docutils
.literal} :ref:\`🔗\<class_PrismMesh_property_left_to_right\>\`

- \|void\| **set_left_to_right**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_left_to_right**()

Displacement of the upper edge along the X axis. 0.0 positions edge
straight above the bottom-left edge.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_PrismMesh_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

Size of the prism.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **subdivide_depth** = `0`{.docutils .literal}
:ref:\`🔗\<class_PrismMesh_property_subdivide_depth\>\`

- \|void\| **set_subdivide_depth**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_subdivide_depth**()

Number of added edge loops along the Z axis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **subdivide_height** = `0`{.docutils .literal}
:ref:\`🔗\<class_PrismMesh_property_subdivide_height\>\`

- \|void\| **set_subdivide_height**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_subdivide_height**()

Number of added edge loops along the Y axis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **subdivide_width** = `0`{.docutils .literal}
:ref:\`🔗\<class_PrismMesh_property_subdivide_width\>\`

- \|void\| **set_subdivide_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_subdivide_width**()

Number of added edge loops along the X axis.
:::
::::::
:::::::
