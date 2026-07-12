:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#occluder3d .section}
[]{#class-occluder3d}

# Occluder3D

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`ArrayOccluder3D\<class_ArrayOccluder3D\>\`,
:ref:\`BoxOccluder3D\<class_BoxOccluder3D\>\`,
:ref:\`PolygonOccluder3D\<class_PolygonOccluder3D\>\`,
:ref:\`QuadOccluder3D\<class_QuadOccluder3D\>\`,
:ref:\`SphereOccluder3D\<class_SphereOccluder3D\>\`

Occluder shape resource for use with occlusion culling in
:ref:\`OccluderInstance3D\<class_OccluderInstance3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

**Occluder3D** stores an occluder shape that can be used by the
engine\'s occlusion culling system.

See :ref:\`OccluderInstance3D\<class_OccluderInstance3D\>\`\'s
documentation for instructions on setting up occlusion culling.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Occlusion culling \<../tutorials/3d/occlusion_culling\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ---------------------------------------------------------------------------
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`get_indices\<class_Occluder3D_method_get_indices\>\`() \|const\|
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`get_vertices\<class_Occluder3D_method_get_vertices\>\`() \|const\|
  --------------------------------------------------------- ---------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **get_indices**()
\|const\| :ref:\`🔗\<class_Occluder3D_method_get_indices\>\`

Returns the occluder shape\'s vertex indices.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**get_vertices**() \|const\|
:ref:\`🔗\<class_Occluder3D_method_get_vertices\>\`

Returns the occluder shape\'s vertex positions.
:::
:::::::
::::::::
