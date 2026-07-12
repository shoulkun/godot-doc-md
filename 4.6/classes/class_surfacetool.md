::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#surfacetool .section}
[]{#class-surfacetool}

# SurfaceTool

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Helper tool to create geometry.

::: {#description .classref-introduction-group .section}
## Description

The **SurfaceTool** is used to construct a :ref:\`Mesh\<class_Mesh\>\`
by specifying vertex attributes individually. It can be used to
construct a :ref:\`Mesh\<class_Mesh\>\` from a script. All properties
except indices need to be added before calling
:ref:\`add_vertex()\<class_SurfaceTool_method_add_vertex\>\`. For
example, to add vertex colors and UVs:

The above **SurfaceTool** now contains one vertex of a triangle which
has a UV coordinate and a specified :ref:\`Color\<class_Color\>\`. If
another vertex were added without calling
:ref:\`set_uv()\<class_SurfaceTool_method_set_uv\>\` or
:ref:\`set_color()\<class_SurfaceTool_method_set_color\>\`, then the
last values would be used.

Vertex attributes must be passed **before** calling
:ref:\`add_vertex()\<class_SurfaceTool_method_add_vertex\>\`. Failure to
do so will result in an error when committing the vertex information to
a mesh.

Additionally, the attributes used before the first vertex is added
determine the format of the mesh. For example, if you only add UVs to
the first vertex, you cannot add color to any of the subsequent
vertices.

See also :ref:\`ArrayMesh\<class_ArrayMesh\>\`,
:ref:\`ImmediateMesh\<class_ImmediateMesh\>\` and
:ref:\`MeshDataTool\<class_MeshDataTool\>\` for procedural geometry
generation.

**Note:** Godot uses clockwise [winding
order](https://learnopengl.com/Advanced-OpenGL/Face-culling){.reference
.external} for front faces of triangle primitive modes.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using the SurfaceTool
  \<../tutorials/3d/procedural_geometry/surfacetool\>\`
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                       :ref:\`add_index\<class_SurfaceTool_method_add_index\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                                       :ref:\`add_triangle_fan\<class_SurfaceTool_method_add_triangle_fan\>\`(vertices: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, uvs: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\` = PackedVector2Array(), colors: :ref:\`PackedColorArray\<class_PackedColorArray\>\` = PackedColorArray(), uv2s: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\` = PackedVector2Array(), normals: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\` = PackedVector3Array(), tangents: :ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\] = \[\])
  \|void\|                                                       :ref:\`add_vertex\<class_SurfaceTool_method_add_vertex\>\`(vertex: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                       :ref:\`append_from\<class_SurfaceTool_method_append_from\>\`(existing: :ref:\`Mesh\<class_Mesh\>\`, surface: :ref:\`int\<class_int\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                       :ref:\`begin\<class_SurfaceTool_method_begin\>\`(primitive: :ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\`)
  \|void\|                                                       :ref:\`clear\<class_SurfaceTool_method_clear\>\`()
  :ref:\`ArrayMesh\<class_ArrayMesh\>\`                          :ref:\`commit\<class_SurfaceTool_method_commit\>\`(existing: :ref:\`ArrayMesh\<class_ArrayMesh\>\` = null, flags: :ref:\`int\<class_int\>\` = 0)
  :ref:\`Array\<class_Array\>\`                                  :ref:\`commit_to_arrays\<class_SurfaceTool_method_commit_to_arrays\>\`()
  \|void\|                                                       :ref:\`create_from\<class_SurfaceTool_method_create_from\>\`(existing: :ref:\`Mesh\<class_Mesh\>\`, surface: :ref:\`int\<class_int\>\`)
  \|void\|                                                       :ref:\`create_from_arrays\<class_SurfaceTool_method_create_from_arrays\>\`(arrays: :ref:\`Array\<class_Array\>\`, primitive_type: :ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\` = 3)
  \|void\|                                                       :ref:\`create_from_blend_shape\<class_SurfaceTool_method_create_from_blend_shape\>\`(existing: :ref:\`Mesh\<class_Mesh\>\`, surface: :ref:\`int\<class_int\>\`, blend_shape: :ref:\`String\<class_String\>\`)
  \|void\|                                                       :ref:\`deindex\<class_SurfaceTool_method_deindex\>\`()
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`            :ref:\`generate_lod\<class_SurfaceTool_method_generate_lod\>\`(nd_threshold: :ref:\`float\<class_float\>\`, target_index_count: :ref:\`int\<class_int\>\` = 3)
  \|void\|                                                       :ref:\`generate_normals\<class_SurfaceTool_method_generate_normals\>\`(flip: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                       :ref:\`generate_tangents\<class_SurfaceTool_method_generate_tangents\>\`()
  :ref:\`AABB\<class_AABB\>\`                                    :ref:\`get_aabb\<class_SurfaceTool_method_get_aabb\>\`() \|const\|
  :ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`         :ref:\`get_custom_format\<class_SurfaceTool_method_get_custom_format\>\`(channel_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\`              :ref:\`get_primitive_type\<class_SurfaceTool_method_get_primitive_type\>\`() \|const\|
  :ref:\`SkinWeightCount\<enum_SurfaceTool_SkinWeightCount\>\`   :ref:\`get_skin_weight_count\<class_SurfaceTool_method_get_skin_weight_count\>\`() \|const\|
  \|void\|                                                       :ref:\`index\<class_SurfaceTool_method_index\>\`()
  \|void\|                                                       :ref:\`optimize_indices_for_cache\<class_SurfaceTool_method_optimize_indices_for_cache\>\`()
  \|void\|                                                       :ref:\`set_bones\<class_SurfaceTool_method_set_bones\>\`(bones: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
  \|void\|                                                       :ref:\`set_color\<class_SurfaceTool_method_set_color\>\`(color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                       :ref:\`set_custom\<class_SurfaceTool_method_set_custom\>\`(channel_index: :ref:\`int\<class_int\>\`, custom_color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                       :ref:\`set_custom_format\<class_SurfaceTool_method_set_custom_format\>\`(channel_index: :ref:\`int\<class_int\>\`, format: :ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`)
  \|void\|                                                       :ref:\`set_material\<class_SurfaceTool_method_set_material\>\`(material: :ref:\`Material\<class_Material\>\`)
  \|void\|                                                       :ref:\`set_normal\<class_SurfaceTool_method_set_normal\>\`(normal: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                       :ref:\`set_skin_weight_count\<class_SurfaceTool_method_set_skin_weight_count\>\`(count: :ref:\`SkinWeightCount\<enum_SurfaceTool_SkinWeightCount\>\`)
  \|void\|                                                       :ref:\`set_smooth_group\<class_SurfaceTool_method_set_smooth_group\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                                       :ref:\`set_tangent\<class_SurfaceTool_method_set_tangent\>\`(tangent: :ref:\`Plane\<class_Plane\>\`)
  \|void\|                                                       :ref:\`set_uv\<class_SurfaceTool_method_set_uv\>\`(uv: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                       :ref:\`set_uv2\<class_SurfaceTool_method_set_uv2\>\`(uv2: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                       :ref:\`set_weights\<class_SurfaceTool_method_set_weights\>\`(weights: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
  -------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **CustomFormat**: :ref:\`🔗\<enum_SurfaceTool_CustomFormat\>\`

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`
**CUSTOM_RGBA8_UNORM** = `0`{.docutils .literal}

Limits range of data passed to
:ref:\`set_custom()\<class_SurfaceTool_method_set_custom\>\` to unsigned
normalized 0 to 1 stored in 8 bits per channel. See
:ref:\`Mesh.ARRAY_CUSTOM_RGBA8_UNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_UNORM\>\`.

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`
**CUSTOM_RGBA8_SNORM** = `1`{.docutils .literal}

Limits range of data passed to
:ref:\`set_custom()\<class_SurfaceTool_method_set_custom\>\` to signed
normalized -1 to 1 stored in 8 bits per channel. See
:ref:\`Mesh.ARRAY_CUSTOM_RGBA8_SNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_SNORM\>\`.

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`
**CUSTOM_RG_HALF** = `2`{.docutils .literal}

Stores data passed to
:ref:\`set_custom()\<class_SurfaceTool_method_set_custom\>\` as half
precision floats, and uses only red and green color channels. See
:ref:\`Mesh.ARRAY_CUSTOM_RG_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RG_HALF\>\`.

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`
**CUSTOM_RGBA_HALF** = `3`{.docutils .literal}

Stores data passed to
:ref:\`set_custom()\<class_SurfaceTool_method_set_custom\>\` as half
precision floats and uses all color channels. See
:ref:\`Mesh.ARRAY_CUSTOM_RGBA_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RGBA_HALF\>\`.

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`
**CUSTOM_R_FLOAT** = `4`{.docutils .literal}

Stores data passed to
:ref:\`set_custom()\<class_SurfaceTool_method_set_custom\>\` as full
precision floats, and uses only red color channel. See
:ref:\`Mesh.ARRAY_CUSTOM_R_FLOAT\<class_Mesh_constant_ARRAY_CUSTOM_R_FLOAT\>\`.

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`
**CUSTOM_RG_FLOAT** = `5`{.docutils .literal}

Stores data passed to
:ref:\`set_custom()\<class_SurfaceTool_method_set_custom\>\` as full
precision floats, and uses only red and green color channels. See
:ref:\`Mesh.ARRAY_CUSTOM_RG_FLOAT\<class_Mesh_constant_ARRAY_CUSTOM_RG_FLOAT\>\`.

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`
**CUSTOM_RGB_FLOAT** = `6`{.docutils .literal}

Stores data passed to
:ref:\`set_custom()\<class_SurfaceTool_method_set_custom\>\` as full
precision floats, and uses only red, green and blue color channels. See
:ref:\`Mesh.ARRAY_CUSTOM_RGB_FLOAT\<class_Mesh_constant_ARRAY_CUSTOM_RGB_FLOAT\>\`.

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`
**CUSTOM_RGBA_FLOAT** = `7`{.docutils .literal}

Stores data passed to
:ref:\`set_custom()\<class_SurfaceTool_method_set_custom\>\` as full
precision floats, and uses all color channels. See
:ref:\`Mesh.ARRAY_CUSTOM_RGBA_FLOAT\<class_Mesh_constant_ARRAY_CUSTOM_RGBA_FLOAT\>\`.

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\` **CUSTOM_MAX** =
`8`{.docutils .literal}

Used to indicate a disabled custom channel.

------------------------------------------------------------------------

enum **SkinWeightCount**:
:ref:\`🔗\<enum_SurfaceTool_SkinWeightCount\>\`

:ref:\`SkinWeightCount\<enum_SurfaceTool_SkinWeightCount\>\`
**SKIN_4_WEIGHTS** = `0`{.docutils .literal}

Each individual vertex can be influenced by only 4 bone weights.

:ref:\`SkinWeightCount\<enum_SurfaceTool_SkinWeightCount\>\`
**SKIN_8_WEIGHTS** = `1`{.docutils .literal}

Each individual vertex can be influenced by up to 8 bone weights.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_index**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SurfaceTool_method_add_index\>\`

Adds a vertex to index array if you are using indexed vertices. Does not
need to be called before adding vertices.

------------------------------------------------------------------------

\|void\| **add_triangle_fan**(vertices:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, uvs:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` =
PackedVector2Array(), colors:
:ref:\`PackedColorArray\<class_PackedColorArray\>\` =
PackedColorArray(), uv2s:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` =
PackedVector2Array(), normals:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` =
PackedVector3Array(), tangents:
:ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\] = \[\])
:ref:\`🔗\<class_SurfaceTool_method_add_triangle_fan\>\`

Inserts a triangle fan made of array data into
:ref:\`Mesh\<class_Mesh\>\` being constructed.

Requires the primitive type be set to
:ref:\`Mesh.PRIMITIVE_TRIANGLES\<class_Mesh_constant_PRIMITIVE_TRIANGLES\>\`.

------------------------------------------------------------------------

\|void\| **add_vertex**(vertex: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_SurfaceTool_method_add_vertex\>\`

Specifies the position of current vertex. Should be called after
specifying other vertex properties (e.g. Color, UV).

------------------------------------------------------------------------

\|void\| **append_from**(existing: :ref:\`Mesh\<class_Mesh\>\`, surface:
:ref:\`int\<class_int\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_SurfaceTool_method_append_from\>\`

Append vertices from a given :ref:\`Mesh\<class_Mesh\>\` surface onto
the current vertex array with specified
:ref:\`Transform3D\<class_Transform3D\>\`.

------------------------------------------------------------------------

\|void\| **begin**(primitive:
:ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\`)
:ref:\`🔗\<class_SurfaceTool_method_begin\>\`

Called before adding any vertices. Takes the primitive type as an
argument (e.g.
:ref:\`Mesh.PRIMITIVE_TRIANGLES\<class_Mesh_constant_PRIMITIVE_TRIANGLES\>\`).

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_SurfaceTool_method_clear\>\`

Clear all information passed into the surface tool so far.

------------------------------------------------------------------------

:ref:\`ArrayMesh\<class_ArrayMesh\>\` **commit**(existing:
:ref:\`ArrayMesh\<class_ArrayMesh\>\` = null, flags:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_SurfaceTool_method_commit\>\`

Returns a constructed :ref:\`ArrayMesh\<class_ArrayMesh\>\` from current
information passed in. If an existing
:ref:\`ArrayMesh\<class_ArrayMesh\>\` is passed in as an argument, will
add an extra surface to the existing
:ref:\`ArrayMesh\<class_ArrayMesh\>\`.

The `flags`{.docutils .literal} argument can be the bitwise OR of
:ref:\`Mesh.ARRAY_FLAG_USE_DYNAMIC_UPDATE\<class_Mesh_constant_ARRAY_FLAG_USE_DYNAMIC_UPDATE\>\`,
:ref:\`Mesh.ARRAY_FLAG_USE_8_BONE_WEIGHTS\<class_Mesh_constant_ARRAY_FLAG_USE_8_BONE_WEIGHTS\>\`,
or
:ref:\`Mesh.ARRAY_FLAG_USES_EMPTY_VERTEX_ARRAY\<class_Mesh_constant_ARRAY_FLAG_USES_EMPTY_VERTEX_ARRAY\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **commit_to_arrays**()
:ref:\`🔗\<class_SurfaceTool_method_commit_to_arrays\>\`

Commits the data to the same format used by
:ref:\`ArrayMesh.add_surface_from_arrays()\<class_ArrayMesh_method_add_surface_from_arrays\>\`,
:ref:\`ImporterMesh.add_surface()\<class_ImporterMesh_method_add_surface\>\`,
and
:ref:\`create_from_arrays()\<class_SurfaceTool_method_create_from_arrays\>\`.
This way you can further process the mesh data using the
:ref:\`ArrayMesh\<class_ArrayMesh\>\` or
:ref:\`ImporterMesh\<class_ImporterMesh\>\` APIs.

------------------------------------------------------------------------

\|void\| **create_from**(existing: :ref:\`Mesh\<class_Mesh\>\`, surface:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SurfaceTool_method_create_from\>\`

Creates a vertex array from an existing :ref:\`Mesh\<class_Mesh\>\`.

------------------------------------------------------------------------

\|void\| **create_from_arrays**(arrays: :ref:\`Array\<class_Array\>\`,
primitive_type: :ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\` = 3)
:ref:\`🔗\<class_SurfaceTool_method_create_from_arrays\>\`

Creates this SurfaceTool from existing vertex arrays such as returned by
:ref:\`commit_to_arrays()\<class_SurfaceTool_method_commit_to_arrays\>\`,
:ref:\`Mesh.surface_get_arrays()\<class_Mesh_method_surface_get_arrays\>\`,
:ref:\`Mesh.surface_get_blend_shape_arrays()\<class_Mesh_method_surface_get_blend_shape_arrays\>\`,
:ref:\`ImporterMesh.get_surface_arrays()\<class_ImporterMesh_method_get_surface_arrays\>\`,
and
:ref:\`ImporterMesh.get_surface_blend_shape_arrays()\<class_ImporterMesh_method_get_surface_blend_shape_arrays\>\`.
`primitive_type`{.docutils .literal} controls the type of mesh data,
defaulting to
:ref:\`Mesh.PRIMITIVE_TRIANGLES\<class_Mesh_constant_PRIMITIVE_TRIANGLES\>\`.

------------------------------------------------------------------------

\|void\| **create_from_blend_shape**(existing:
:ref:\`Mesh\<class_Mesh\>\`, surface: :ref:\`int\<class_int\>\`,
blend_shape: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_SurfaceTool_method_create_from_blend_shape\>\`

Creates a vertex array from the specified blend shape of an existing
:ref:\`Mesh\<class_Mesh\>\`. This can be used to extract a specific pose
from a blend shape.

------------------------------------------------------------------------

\|void\| **deindex**() :ref:\`🔗\<class_SurfaceTool_method_deindex\>\`

Removes the index array by expanding the vertex array.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**generate_lod**(nd_threshold: :ref:\`float\<class_float\>\`,
target_index_count: :ref:\`int\<class_int\>\` = 3)
:ref:\`🔗\<class_SurfaceTool_method_generate_lod\>\`

**Deprecated:** This method is unused internally, as it does not
preserve normals or UVs. Consider using
:ref:\`ImporterMesh.generate_lods()\<class_ImporterMesh_method_generate_lods\>\`
instead.

Generates an LOD for a given `nd_threshold`{.docutils .literal} in
linear units (square root of quadric error metric), using at most
`target_index_count`{.docutils .literal} indices.

------------------------------------------------------------------------

\|void\| **generate_normals**(flip: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_SurfaceTool_method_generate_normals\>\`

Generates normals from vertices so you do not have to do it manually. If
`flip`{.docutils .literal} is `true`{.docutils .literal}, the resulting
normals will be inverted.
:ref:\`generate_normals()\<class_SurfaceTool_method_generate_normals\>\`
should be called *after* generating geometry and *before* committing the
mesh using :ref:\`commit()\<class_SurfaceTool_method_commit\>\` or
:ref:\`commit_to_arrays()\<class_SurfaceTool_method_commit_to_arrays\>\`.
For correct display of normal-mapped surfaces, you will also have to
generate tangents using
:ref:\`generate_tangents()\<class_SurfaceTool_method_generate_tangents\>\`.

**Note:**
:ref:\`generate_normals()\<class_SurfaceTool_method_generate_normals\>\`
only works if the primitive type is set to
:ref:\`Mesh.PRIMITIVE_TRIANGLES\<class_Mesh_constant_PRIMITIVE_TRIANGLES\>\`.

**Note:**
:ref:\`generate_normals()\<class_SurfaceTool_method_generate_normals\>\`
takes smooth groups into account. To generate smooth normals, set the
smooth group to a value greater than or equal to `0`{.docutils .literal}
using
:ref:\`set_smooth_group()\<class_SurfaceTool_method_set_smooth_group\>\`
or leave the smooth group at the default of `0`{.docutils .literal}. To
generate flat normals, set the smooth group to [`-1`{.docutils
.literal}](.pre) using
:ref:\`set_smooth_group()\<class_SurfaceTool_method_set_smooth_group\>\`
prior to adding vertices.

------------------------------------------------------------------------

\|void\| **generate_tangents**()
:ref:\`🔗\<class_SurfaceTool_method_generate_tangents\>\`

Generates a tangent vector for each vertex. Requires that each vertex
already has UVs and normals set (see
:ref:\`generate_normals()\<class_SurfaceTool_method_generate_normals\>\`).

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **get_aabb**() \|const\|
:ref:\`🔗\<class_SurfaceTool_method_get_aabb\>\`

Returns the axis-aligned bounding box of the vertex positions.

------------------------------------------------------------------------

:ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`
**get_custom_format**(channel_index: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_SurfaceTool_method_get_custom_format\>\`

Returns the format for custom `channel_index`{.docutils .literal}
(currently up to 4). Returns
:ref:\`CUSTOM_MAX\<class_SurfaceTool_constant_CUSTOM_MAX\>\` if this
custom channel is unused.

------------------------------------------------------------------------

:ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\`
**get_primitive_type**() \|const\|
:ref:\`🔗\<class_SurfaceTool_method_get_primitive_type\>\`

Returns the type of mesh geometry, such as
:ref:\`Mesh.PRIMITIVE_TRIANGLES\<class_Mesh_constant_PRIMITIVE_TRIANGLES\>\`.

------------------------------------------------------------------------

:ref:\`SkinWeightCount\<enum_SurfaceTool_SkinWeightCount\>\`
**get_skin_weight_count**() \|const\|
:ref:\`🔗\<class_SurfaceTool_method_get_skin_weight_count\>\`

By default, returns
:ref:\`SKIN_4_WEIGHTS\<class_SurfaceTool_constant_SKIN_4_WEIGHTS\>\` to
indicate only 4 bone influences per vertex are used.

Returns
:ref:\`SKIN_8_WEIGHTS\<class_SurfaceTool_constant_SKIN_8_WEIGHTS\>\` if
up to 8 influences are used.

**Note:** This function returns an enum, not the exact number of
weights.

------------------------------------------------------------------------

\|void\| **index**() :ref:\`🔗\<class_SurfaceTool_method_index\>\`

Shrinks the vertex array by creating an index array. This can improve
performance by avoiding vertex reuse.

------------------------------------------------------------------------

\|void\| **optimize_indices_for_cache**()
:ref:\`🔗\<class_SurfaceTool_method_optimize_indices_for_cache\>\`

Optimizes triangle sorting for performance. Requires that
:ref:\`get_primitive_type()\<class_SurfaceTool_method_get_primitive_type\>\`
is
:ref:\`Mesh.PRIMITIVE_TRIANGLES\<class_Mesh_constant_PRIMITIVE_TRIANGLES\>\`.

------------------------------------------------------------------------

\|void\| **set_bones**(bones:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_bones\>\`

Specifies an array of bones to use for the *next* vertex.
`bones`{.docutils .literal} must contain 4 integers.

------------------------------------------------------------------------

\|void\| **set_color**(color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_color\>\`

Specifies a :ref:\`Color\<class_Color\>\` to use for the *next* vertex.
If every vertex needs to have this information set and you fail to
submit it for the first vertex, this information may not be used at all.

**Note:** The material must have
:ref:\`BaseMaterial3D.vertex_color_use_as_albedo\<class_BaseMaterial3D_property_vertex_color_use_as_albedo\>\`
enabled for the vertex color to be visible.

------------------------------------------------------------------------

\|void\| **set_custom**(channel_index: :ref:\`int\<class_int\>\`,
custom_color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_custom\>\`

Sets the custom value on this vertex for `channel_index`{.docutils
.literal}.

:ref:\`set_custom_format()\<class_SurfaceTool_method_set_custom_format\>\`
must be called first for this `channel_index`{.docutils .literal}.
Formats which are not RGBA will ignore other color channels.

------------------------------------------------------------------------

\|void\| **set_custom_format**(channel_index: :ref:\`int\<class_int\>\`,
format: :ref:\`CustomFormat\<enum_SurfaceTool_CustomFormat\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_custom_format\>\`

Sets the color format for this custom `channel_index`{.docutils
.literal}. Use
:ref:\`CUSTOM_MAX\<class_SurfaceTool_constant_CUSTOM_MAX\>\` to disable.

Must be invoked after :ref:\`begin()\<class_SurfaceTool_method_begin\>\`
and should be set before
:ref:\`commit()\<class_SurfaceTool_method_commit\>\` or
:ref:\`commit_to_arrays()\<class_SurfaceTool_method_commit_to_arrays\>\`.

------------------------------------------------------------------------

\|void\| **set_material**(material: :ref:\`Material\<class_Material\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_material\>\`

Sets :ref:\`Material\<class_Material\>\` to be used by the
:ref:\`Mesh\<class_Mesh\>\` you are constructing.

------------------------------------------------------------------------

\|void\| **set_normal**(normal: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_normal\>\`

Specifies a normal to use for the *next* vertex. If every vertex needs
to have this information set and you fail to submit it for the first
vertex, this information may not be used at all.

------------------------------------------------------------------------

\|void\| **set_skin_weight_count**(count:
:ref:\`SkinWeightCount\<enum_SurfaceTool_SkinWeightCount\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_skin_weight_count\>\`

Set to
:ref:\`SKIN_8_WEIGHTS\<class_SurfaceTool_constant_SKIN_8_WEIGHTS\>\` to
indicate that up to 8 bone influences per vertex may be used.

By default, only 4 bone influences are used
(:ref:\`SKIN_4_WEIGHTS\<class_SurfaceTool_constant_SKIN_4_WEIGHTS\>\`).

**Note:** This function takes an enum, not the exact number of weights.

------------------------------------------------------------------------

\|void\| **set_smooth_group**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_smooth_group\>\`

Specifies the smooth group to use for the *next* vertex. If this is
never called, all vertices will have the default smooth group of
`0`{.docutils .literal} and will be smoothed with adjacent vertices of
the same group. To produce a mesh with flat normals, set the smooth
group to [`-1`{.docutils .literal}](.pre).

**Note:** This function actually takes a `uint32_t`{.docutils .literal},
so C# users should use `uint32.MaxValue`{.docutils .literal} instead of
[`-1`{.docutils .literal}](.pre) to produce a mesh with flat normals.

------------------------------------------------------------------------

\|void\| **set_tangent**(tangent: :ref:\`Plane\<class_Plane\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_tangent\>\`

Specifies a tangent to use for the *next* vertex. If every vertex needs
to have this information set and you fail to submit it for the first
vertex, this information may not be used at all.

**Note:** Even though `tangent`{.docutils .literal} is a
:ref:\`Plane\<class_Plane\>\`, it does not directly represent the
tangent plane. Its :ref:\`Plane.x\<class_Plane_property_x\>\`,
:ref:\`Plane.y\<class_Plane_property_y\>\`, and
:ref:\`Plane.z\<class_Plane_property_z\>\` represent the tangent vector
and :ref:\`Plane.d\<class_Plane_property_d\>\` should be either
[`-1`{.docutils .literal}](.pre) or `1`{.docutils .literal}. See also
:ref:\`Mesh.ARRAY_TANGENT\<class_Mesh_constant_ARRAY_TANGENT\>\`.

------------------------------------------------------------------------

\|void\| **set_uv**(uv: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_uv\>\`

Specifies a set of UV coordinates to use for the *next* vertex. If every
vertex needs to have this information set and you fail to submit it for
the first vertex, this information may not be used at all.

------------------------------------------------------------------------

\|void\| **set_uv2**(uv2: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_uv2\>\`

Specifies an optional second set of UV coordinates to use for the *next*
vertex. If every vertex needs to have this information set and you fail
to submit it for the first vertex, this information may not be used at
all.

------------------------------------------------------------------------

\|void\| **set_weights**(weights:
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
:ref:\`🔗\<class_SurfaceTool_method_set_weights\>\`

Specifies weight values to use for the *next* vertex.
`weights`{.docutils .literal} must contain 4 values. If every vertex
needs to have this information set and you fail to submit it for the
first vertex, this information may not be used at all.
:::
::::::::
:::::::::
