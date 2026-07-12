:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#arrayoccluder3d .section}
[]{#class-arrayoccluder3d}

# ArrayOccluder3D

**Inherits:** :ref:\`Occluder3D\<class_Occluder3D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

3D polygon shape for use with occlusion culling in
:ref:\`OccluderInstance3D\<class_OccluderInstance3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

**ArrayOccluder3D** stores an arbitrary 3D polygon shape that can be
used by the engine\'s occlusion culling system. This is analogous to
:ref:\`ArrayMesh\<class_ArrayMesh\>\`, but for occluders.

See :ref:\`OccluderInstance3D\<class_OccluderInstance3D\>\`\'s
documentation for instructions on setting up occlusion culling.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Occlusion culling \<../tutorials/3d/occlusion_culling\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- -------------------------------------------------------------- --------------------------------------------
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`indices\<class_ArrayOccluder3D_property_indices\>\`     `PackedInt32Array()`{.docutils .literal}
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`vertices\<class_ArrayOccluder3D_property_vertices\>\`   `PackedVector3Array()`{.docutils .literal}
  --------------------------------------------------------- -------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`set_arrays\<class_ArrayOccluder3D_method_set_arrays\>\`(vertices: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, indices: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
  ---------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **indices** =
`PackedInt32Array()`{.docutils .literal}
:ref:\`🔗\<class_ArrayOccluder3D_property_indices\>\`

- \|void\| **set_indices**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **get_indices**()

The occluder\'s index position. Indices determine which points from the
:ref:\`vertices\<class_ArrayOccluder3D_property_vertices\>\` array
should be drawn, and in which order.

**Note:** The occluder is always updated after setting this value. If
creating occluders procedurally, consider using
:ref:\`set_arrays()\<class_ArrayOccluder3D_method_set_arrays\>\` instead
to avoid updating the occluder twice when it\'s created.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` **vertices** =
`PackedVector3Array()`{.docutils .literal}
:ref:\`🔗\<class_ArrayOccluder3D_property_vertices\>\`

- \|void\| **set_vertices**(value:
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
- :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
  **get_vertices**()

The occluder\'s vertex positions in local 3D coordinates.

**Note:** The occluder is always updated after setting this value. If
creating occluders procedurally, consider using
:ref:\`set_arrays()\<class_ArrayOccluder3D_method_set_arrays\>\` instead
to avoid updating the occluder twice when it\'s created.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` for more
details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **set_arrays**(vertices:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, indices:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
:ref:\`🔗\<class_ArrayOccluder3D_method_set_arrays\>\`

Sets :ref:\`indices\<class_ArrayOccluder3D_property_indices\>\` and
:ref:\`vertices\<class_ArrayOccluder3D_property_vertices\>\`, while
updating the final occluder only once after both values are set.
:::
:::::::::
::::::::::
