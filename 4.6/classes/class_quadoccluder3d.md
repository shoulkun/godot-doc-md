:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#quadoccluder3d .section}
[]{#class-quadoccluder3d}

# QuadOccluder3D

**Inherits:** :ref:\`Occluder3D\<class_Occluder3D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Flat plane shape for use with occlusion culling in
:ref:\`OccluderInstance3D\<class_OccluderInstance3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

**QuadOccluder3D** stores a flat plane shape that can be used by the
engine\'s occlusion culling system. See also
:ref:\`PolygonOccluder3D\<class_PolygonOccluder3D\>\` if you need to
customize the quad\'s shape.

See :ref:\`OccluderInstance3D\<class_OccluderInstance3D\>\`\'s
documentation for instructions on setting up occlusion culling.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Occlusion culling \<../tutorials/3d/occlusion_culling\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ----------------------------------------------------- -------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`size\<class_QuadOccluder3D_property_size\>\`   `Vector2(1, 1)`{.docutils .literal}
  ----------------------------------- ----------------------------------------------------- -------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **size** = `Vector2(1, 1)`{.docutils
.literal} :ref:\`🔗\<class_QuadOccluder3D_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_size**()

The quad\'s size in 3D units.
:::
:::::::
::::::::
