::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#boxmesh .section}
[]{#class-boxmesh}

# BoxMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Generate an axis-aligned box
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.

::: {#description .classref-introduction-group .section}
## Description

Generate an axis-aligned box
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.

The box\'s UV layout is arranged in a 3×2 layout that allows texturing
each face individually. To apply the same texture on all faces, change
the material\'s UV property to `Vector3(3, 2, 1)`{.docutils .literal}.
This is equivalent to adding `UV *= vec2(3.0, 2.0)`{.docutils .literal}
in a vertex shader.

**Note:** When using a large textured **BoxMesh** (e.g. as a floor), you
may stumble upon UV jittering issues depending on the camera angle. To
solve this, increase
:ref:\`subdivide_depth\<class_BoxMesh_property_subdivide_depth\>\`,
:ref:\`subdivide_height\<class_BoxMesh_property_subdivide_height\>\` and
:ref:\`subdivide_width\<class_BoxMesh_property_subdivide_width\>\` until
you no longer notice UV jittering.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ---------------------------------------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`size\<class_BoxMesh_property_size\>\`                           `Vector3(1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`subdivide_depth\<class_BoxMesh_property_subdivide_depth\>\`     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`subdivide_height\<class_BoxMesh_property_subdivide_height\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`subdivide_width\<class_BoxMesh_property_subdivide_width\>\`     `0`{.docutils .literal}
  ----------------------------------- ---------------------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_BoxMesh_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

The box\'s width, height and depth.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **subdivide_depth** = `0`{.docutils .literal}
:ref:\`🔗\<class_BoxMesh_property_subdivide_depth\>\`

- \|void\| **set_subdivide_depth**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_subdivide_depth**()

Number of extra edge loops inserted along the Z axis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **subdivide_height** = `0`{.docutils .literal}
:ref:\`🔗\<class_BoxMesh_property_subdivide_height\>\`

- \|void\| **set_subdivide_height**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_subdivide_height**()

Number of extra edge loops inserted along the Y axis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **subdivide_width** = `0`{.docutils .literal}
:ref:\`🔗\<class_BoxMesh_property_subdivide_width\>\`

- \|void\| **set_subdivide_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_subdivide_width**()

Number of extra edge loops inserted along the X axis.
:::
::::::
:::::::
