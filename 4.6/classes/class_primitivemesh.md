::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#primitivemesh .section}
[]{#class-primitivemesh}

# PrimitiveMesh

**Inherits:** :ref:\`Mesh\<class_Mesh\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`BoxMesh\<class_BoxMesh\>\`,
:ref:\`CapsuleMesh\<class_CapsuleMesh\>\`,
:ref:\`CylinderMesh\<class_CylinderMesh\>\`,
:ref:\`PlaneMesh\<class_PlaneMesh\>\`,
:ref:\`PointMesh\<class_PointMesh\>\`,
:ref:\`PrismMesh\<class_PrismMesh\>\`,
:ref:\`RibbonTrailMesh\<class_RibbonTrailMesh\>\`,
:ref:\`SphereMesh\<class_SphereMesh\>\`,
:ref:\`TextMesh\<class_TextMesh\>\`,
:ref:\`TorusMesh\<class_TorusMesh\>\`,
:ref:\`TubeTrailMesh\<class_TubeTrailMesh\>\`

Base class for all primitive meshes. Handles applying a
:ref:\`Material\<class_Material\>\` to a primitive mesh.

::: {#description .classref-introduction-group .section}
## Description

Base class for all primitive meshes. Handles applying a
:ref:\`Material\<class_Material\>\` to a primitive mesh. Examples
include :ref:\`BoxMesh\<class_BoxMesh\>\`,
:ref:\`CapsuleMesh\<class_CapsuleMesh\>\`,
:ref:\`CylinderMesh\<class_CylinderMesh\>\`,
:ref:\`PlaneMesh\<class_PlaneMesh\>\`,
:ref:\`PrismMesh\<class_PrismMesh\>\`, and
:ref:\`SphereMesh\<class_SphereMesh\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ------------------------------------------------------------------ ----------------------------------------------
  :ref:\`bool\<class_bool\>\`           :ref:\`add_uv2\<class_PrimitiveMesh_property_add_uv2\>\`           `false`{.docutils .literal}
  :ref:\`AABB\<class_AABB\>\`           :ref:\`custom_aabb\<class_PrimitiveMesh_property_custom_aabb\>\`   `AABB(0, 0, 0, 0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`           :ref:\`flip_faces\<class_PrimitiveMesh_property_flip_faces\>\`     `false`{.docutils .literal}
  :ref:\`Material\<class_Material\>\`   :ref:\`material\<class_PrimitiveMesh_property_material\>\`          
  :ref:\`float\<class_float\>\`         :ref:\`uv2_padding\<class_PrimitiveMesh_property_uv2_padding\>\`   `2.0`{.docutils .literal}
  ------------------------------------- ------------------------------------------------------------------ ----------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- -----------------------------------------------------------------------------------------------------------------
  :ref:\`Array\<class_Array\>\`   :ref:\`_create_mesh_array\<class_PrimitiveMesh_private_method__create_mesh_array\>\`() \|virtual\| \|const\|
  :ref:\`Array\<class_Array\>\`   :ref:\`get_mesh_arrays\<class_PrimitiveMesh_method_get_mesh_arrays\>\`() \|const\|
  \|void\|                        :ref:\`request_update\<class_PrimitiveMesh_method_request_update\>\`()
  ------------------------------- -----------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **add_uv2** = `false`{.docutils .literal}
:ref:\`🔗\<class_PrimitiveMesh_property_add_uv2\>\`

- \|void\| **set_add_uv2**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_add_uv2**()

If set, generates UV2 UV coordinates applying a padding using the
:ref:\`uv2_padding\<class_PrimitiveMesh_property_uv2_padding\>\`
setting. UV2 is needed for lightmapping.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **custom_aabb** =
`AABB(0, 0, 0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PrimitiveMesh_property_custom_aabb\>\`

- \|void\| **set_custom_aabb**(value: :ref:\`AABB\<class_AABB\>\`)
- :ref:\`AABB\<class_AABB\>\` **get_custom_aabb**()

Overrides the :ref:\`AABB\<class_AABB\>\` with one defined by user for
use with frustum culling. Especially useful to avoid unexpected culling
when using a shader to offset vertices.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flip_faces** = `false`{.docutils .literal}
:ref:\`🔗\<class_PrimitiveMesh_property_flip_faces\>\`

- \|void\| **set_flip_faces**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flip_faces**()

If `true`{.docutils .literal}, the order of the vertices in each
triangle is reversed, resulting in the backside of the mesh being drawn.

This gives the same result as using
:ref:\`BaseMaterial3D.CULL_FRONT\<class_BaseMaterial3D_constant_CULL_FRONT\>\`
in
:ref:\`BaseMaterial3D.cull_mode\<class_BaseMaterial3D_property_cull_mode\>\`.

------------------------------------------------------------------------

:ref:\`Material\<class_Material\>\` **material**
:ref:\`🔗\<class_PrimitiveMesh_property_material\>\`

- \|void\| **set_material**(value: :ref:\`Material\<class_Material\>\`)
- :ref:\`Material\<class_Material\>\` **get_material**()

The current :ref:\`Material\<class_Material\>\` of the primitive mesh.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **uv2_padding** = `2.0`{.docutils
.literal} :ref:\`🔗\<class_PrimitiveMesh_property_uv2_padding\>\`

- \|void\| **set_uv2_padding**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_uv2_padding**()

If :ref:\`add_uv2\<class_PrimitiveMesh_property_add_uv2\>\` is set,
specifies the padding in pixels applied along seams of the mesh. Lower
padding values allow making better use of the lightmap texture
(resulting in higher texel density), but may introduce visible lightmap
bleeding along edges.

If the size of the lightmap texture can\'t be determined when generating
the mesh, UV2 is calculated assuming a texture size of 1024x1024.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Array\<class_Array\>\` **_create_mesh_array**() \|virtual\|
\|const\|
:ref:\`🔗\<class_PrimitiveMesh_private_method__create_mesh_array\>\`

Override this method to customize how this primitive mesh should be
generated. Should return an :ref:\`Array\<class_Array\>\` where each
element is another Array of values required for the mesh (see the
:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` constants).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_mesh_arrays**() \|const\|
:ref:\`🔗\<class_PrimitiveMesh_method_get_mesh_arrays\>\`

Returns the mesh arrays used to make up the surface of this primitive
mesh.

**Example:** Pass the result to
:ref:\`ArrayMesh.add_surface_from_arrays()\<class_ArrayMesh_method_add_surface_from_arrays\>\`
to create a new surface:

------------------------------------------------------------------------

\|void\| **request_update**()
:ref:\`🔗\<class_PrimitiveMesh_method_request_update\>\`

Request an update of this primitive mesh based on its properties.
:::
::::::::
:::::::::
