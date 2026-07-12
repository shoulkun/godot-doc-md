::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#mesh .section}
[]{#class-mesh}

# Mesh

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`ArrayMesh\<class_ArrayMesh\>\`,
:ref:\`ImmediateMesh\<class_ImmediateMesh\>\`,
:ref:\`PlaceholderMesh\<class_PlaceholderMesh\>\`,
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`

A :ref:\`Resource\<class_Resource\>\` that contains vertex array-based
geometry.

::: {#description .classref-introduction-group .section}
## Description

Mesh is a type of :ref:\`Resource\<class_Resource\>\` that contains
vertex array-based geometry, divided in *surfaces*. Each surface
contains a completely separate array and a material used to draw it.
Design wise, a mesh with multiple surfaces is preferred to a single
surface, because objects created in 3D editing software commonly contain
multiple materials. The maximum number of surfaces per mesh is
:ref:\`RenderingServer.MAX_MESH_SURFACES\<class_RenderingServer_constant_MAX_MESH_SURFACES\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3D Material Testers
  Demo](https://godotengine.org/asset-library/asset/2742){.reference
  .external}
- [3D Kinematic Character
  Demo](https://godotengine.org/asset-library/asset/2739){.reference
  .external}
- [3D Platformer
  Demo](https://godotengine.org/asset-library/asset/2748){.reference
  .external}
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ----------------------------------------------------------------------- --------------------------------------
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`lightmap_size_hint\<class_Mesh_property_lightmap_size_hint\>\`   `Vector2i(0, 0)`{.docutils .literal}
  ------------------------------------- ----------------------------------------------------------------------- --------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AABB\<class_AABB\>\`                                      :ref:\`_get_aabb\<class_Mesh_private_method__get_aabb\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`_get_blend_shape_count\<class_Mesh_private_method__get_blend_shape_count\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`StringName\<class_StringName\>\`                          :ref:\`_get_blend_shape_name\<class_Mesh_private_method__get_blend_shape_name\>\`(index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`_get_surface_count\<class_Mesh_private_method__get_surface_count\>\`() \|virtual\| \|required\| \|const\|
  \|void\|                                                         :ref:\`_set_blend_shape_name\<class_Mesh_private_method__set_blend_shape_name\>\`(index: :ref:\`int\<class_int\>\`, name: :ref:\`StringName\<class_StringName\>\`) \|virtual\| \|required\|
  :ref:\`int\<class_int\>\`                                        :ref:\`_surface_get_array_index_len\<class_Mesh_private_method__surface_get_array_index_len\>\`(index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`_surface_get_array_len\<class_Mesh_private_method__surface_get_array_len\>\`(index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Array\<class_Array\>\`                                    :ref:\`_surface_get_arrays\<class_Mesh_private_method__surface_get_arrays\>\`(index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Array\<class_Array\>\`\]   :ref:\`_surface_get_blend_shape_arrays\<class_Mesh_private_method__surface_get_blend_shape_arrays\>\`(index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`_surface_get_format\<class_Mesh_private_method__surface_get_format\>\`(index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                          :ref:\`_surface_get_lods\<class_Mesh_private_method__surface_get_lods\>\`(index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Material\<class_Material\>\`                              :ref:\`_surface_get_material\<class_Mesh_private_method__surface_get_material\>\`(index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`_surface_get_primitive_type\<class_Mesh_private_method__surface_get_primitive_type\>\`(index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  \|void\|                                                         :ref:\`_surface_set_material\<class_Mesh_private_method__surface_set_material\>\`(index: :ref:\`int\<class_int\>\`, material: :ref:\`Material\<class_Material\>\`) \|virtual\| \|required\|
  :ref:\`ConvexPolygonShape3D\<class_ConvexPolygonShape3D\>\`      :ref:\`create_convex_shape\<class_Mesh_method_create_convex_shape\>\`(clean: :ref:\`bool\<class_bool\>\` = true, simplify: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Mesh\<class_Mesh\>\`                                      :ref:\`create_outline\<class_Mesh_method_create_outline\>\`(margin: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Resource\<class_Resource\>\`                              :ref:\`create_placeholder\<class_Mesh_method_create_placeholder\>\`() \|const\|
  :ref:\`ConcavePolygonShape3D\<class_ConcavePolygonShape3D\>\`    :ref:\`create_trimesh_shape\<class_Mesh_method_create_trimesh_shape\>\`() \|const\|
  :ref:\`TriangleMesh\<class_TriangleMesh\>\`                      :ref:\`generate_triangle_mesh\<class_Mesh_method_generate_triangle_mesh\>\`() \|const\|
  :ref:\`AABB\<class_AABB\>\`                                      :ref:\`get_aabb\<class_Mesh_method_get_aabb\>\`() \|const\|
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`          :ref:\`get_faces\<class_Mesh_method_get_faces\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_surface_count\<class_Mesh_method_get_surface_count\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`                                    :ref:\`surface_get_arrays\<class_Mesh_method_surface_get_arrays\>\`(surf_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Array\<class_Array\>\`\]   :ref:\`surface_get_blend_shape_arrays\<class_Mesh_method_surface_get_blend_shape_arrays\>\`(surf_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Material\<class_Material\>\`                              :ref:\`surface_get_material\<class_Mesh_method_surface_get_material\>\`(surf_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                         :ref:\`surface_set_material\<class_Mesh_method_surface_set_material\>\`(surf_idx: :ref:\`int\<class_int\>\`, material: :ref:\`Material\<class_Material\>\`)
  ---------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PrimitiveType**: :ref:\`🔗\<enum_Mesh_PrimitiveType\>\`

:ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\` **PRIMITIVE_POINTS** =
`0`{.docutils .literal}

Render array as points (one vertex equals one point).

:ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\` **PRIMITIVE_LINES** =
`1`{.docutils .literal}

Render array as lines (every two vertices a line is created).

:ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\`
**PRIMITIVE_LINE_STRIP** = `2`{.docutils .literal}

Render array as line strip.

:ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\`
**PRIMITIVE_TRIANGLES** = `3`{.docutils .literal}

Render array as triangles (every three vertices a triangle is created).

:ref:\`PrimitiveType\<enum_Mesh_PrimitiveType\>\`
**PRIMITIVE_TRIANGLE_STRIP** = `4`{.docutils .literal}

Render array as triangle strips.

------------------------------------------------------------------------

enum **ArrayType**: :ref:\`🔗\<enum_Mesh_ArrayType\>\`

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_VERTEX** =
`0`{.docutils .literal}

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`,
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, or
:ref:\`Array\<class_Array\>\` of vertex positions.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_NORMAL** =
`1`{.docutils .literal}

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` of vertex
normals.

**Note:** The array has to consist of normal vectors, otherwise they
will be normalized by the engine, potentially causing visual
discrepancies.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_TANGENT** =
`2`{.docutils .literal}

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` of vertex
tangents. Each element in groups of 4 floats, first 3 floats determine
the tangent, and the last the binormal direction as -1 or 1.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_COLOR** =
`3`{.docutils .literal}

:ref:\`PackedColorArray\<class_PackedColorArray\>\` of vertex colors.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_TEX_UV** =
`4`{.docutils .literal}

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for UV
coordinates.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_TEX_UV2** =
`5`{.docutils .literal}

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for second UV
coordinates.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_CUSTOM0** =
`6`{.docutils .literal}

Contains custom color channel 0.
:ref:\`PackedByteArray\<class_PackedByteArray\>\` if
`(format >> Mesh.ARRAY_FORMAT_CUSTOM0_SHIFT) & Mesh.ARRAY_FORMAT_CUSTOM_MASK`{.docutils
.literal} is
:ref:\`ARRAY_CUSTOM_RGBA8_UNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_UNORM\>\`,
:ref:\`ARRAY_CUSTOM_RGBA8_SNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_SNORM\>\`,
:ref:\`ARRAY_CUSTOM_RG_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RG_HALF\>\`,
or
:ref:\`ARRAY_CUSTOM_RGBA_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RGBA_HALF\>\`.
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` otherwise.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_CUSTOM1** =
`7`{.docutils .literal}

Contains custom color channel 1.
:ref:\`PackedByteArray\<class_PackedByteArray\>\` if
`(format >> Mesh.ARRAY_FORMAT_CUSTOM1_SHIFT) & Mesh.ARRAY_FORMAT_CUSTOM_MASK`{.docutils
.literal} is
:ref:\`ARRAY_CUSTOM_RGBA8_UNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_UNORM\>\`,
:ref:\`ARRAY_CUSTOM_RGBA8_SNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_SNORM\>\`,
:ref:\`ARRAY_CUSTOM_RG_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RG_HALF\>\`,
or
:ref:\`ARRAY_CUSTOM_RGBA_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RGBA_HALF\>\`.
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` otherwise.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_CUSTOM2** =
`8`{.docutils .literal}

Contains custom color channel 2.
:ref:\`PackedByteArray\<class_PackedByteArray\>\` if
`(format >> Mesh.ARRAY_FORMAT_CUSTOM2_SHIFT) & Mesh.ARRAY_FORMAT_CUSTOM_MASK`{.docutils
.literal} is
:ref:\`ARRAY_CUSTOM_RGBA8_UNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_UNORM\>\`,
:ref:\`ARRAY_CUSTOM_RGBA8_SNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_SNORM\>\`,
:ref:\`ARRAY_CUSTOM_RG_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RG_HALF\>\`,
or
:ref:\`ARRAY_CUSTOM_RGBA_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RGBA_HALF\>\`.
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` otherwise.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_CUSTOM3** =
`9`{.docutils .literal}

Contains custom color channel 3.
:ref:\`PackedByteArray\<class_PackedByteArray\>\` if
`(format >> Mesh.ARRAY_FORMAT_CUSTOM3_SHIFT) & Mesh.ARRAY_FORMAT_CUSTOM_MASK`{.docutils
.literal} is
:ref:\`ARRAY_CUSTOM_RGBA8_UNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_UNORM\>\`,
:ref:\`ARRAY_CUSTOM_RGBA8_SNORM\<class_Mesh_constant_ARRAY_CUSTOM_RGBA8_SNORM\>\`,
:ref:\`ARRAY_CUSTOM_RG_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RG_HALF\>\`,
or
:ref:\`ARRAY_CUSTOM_RGBA_HALF\<class_Mesh_constant_ARRAY_CUSTOM_RGBA_HALF\>\`.
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` otherwise.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_BONES** =
`10`{.docutils .literal}

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` or
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` of bone indices.
Contains either 4 or 8 numbers per vertex depending on the presence of
the
:ref:\`ARRAY_FLAG_USE_8_BONE_WEIGHTS\<class_Mesh_constant_ARRAY_FLAG_USE_8_BONE_WEIGHTS\>\`
flag.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_WEIGHTS** =
`11`{.docutils .literal}

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` or
:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\` of bone weights
in the range `0.0`{.docutils .literal} to `1.0`{.docutils .literal}
(inclusive). Contains either 4 or 8 numbers per vertex depending on the
presence of the
:ref:\`ARRAY_FLAG_USE_8_BONE_WEIGHTS\<class_Mesh_constant_ARRAY_FLAG_USE_8_BONE_WEIGHTS\>\`
flag.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_INDEX** =
`12`{.docutils .literal}

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` of integers used as
indices referencing vertices, colors, normals, tangents, and textures.
All of those arrays must have the same number of elements as the vertex
array. No index can be beyond the vertex array size. When this index
array is present, it puts the function into \"index mode,\" where the
index selects the *i*\'th vertex, normal, tangent, color, UV, etc. This
means if you want to have different normals or colors along an edge, you
have to duplicate the vertices.

For triangles, the index array is interpreted as triples, referring to
the vertices of each triangle. For lines, the index array is in pairs
indicating the start and end of each line.

:ref:\`ArrayType\<enum_Mesh_ArrayType\>\` **ARRAY_MAX** = `13`{.docutils
.literal}

Represents the size of the :ref:\`ArrayType\<enum_Mesh_ArrayType\>\`
enum.

------------------------------------------------------------------------

enum **ArrayCustomFormat**: :ref:\`🔗\<enum_Mesh_ArrayCustomFormat\>\`

:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`
**ARRAY_CUSTOM_RGBA8_UNORM** = `0`{.docutils .literal}

Indicates this custom channel contains unsigned normalized byte colors
from 0 to 1, encoded as
:ref:\`PackedByteArray\<class_PackedByteArray\>\`.

:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`
**ARRAY_CUSTOM_RGBA8_SNORM** = `1`{.docutils .literal}

Indicates this custom channel contains signed normalized byte colors
from -1 to 1, encoded as
:ref:\`PackedByteArray\<class_PackedByteArray\>\`.

:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`
**ARRAY_CUSTOM_RG_HALF** = `2`{.docutils .literal}

Indicates this custom channel contains half precision float colors,
encoded as :ref:\`PackedByteArray\<class_PackedByteArray\>\`. Only red
and green channels are used.

:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`
**ARRAY_CUSTOM_RGBA_HALF** = `3`{.docutils .literal}

Indicates this custom channel contains half precision float colors,
encoded as :ref:\`PackedByteArray\<class_PackedByteArray\>\`.

:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`
**ARRAY_CUSTOM_R_FLOAT** = `4`{.docutils .literal}

Indicates this custom channel contains full float colors, in a
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`. Only the red
channel is used.

:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`
**ARRAY_CUSTOM_RG_FLOAT** = `5`{.docutils .literal}

Indicates this custom channel contains full float colors, in a
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`. Only red and
green channels are used.

:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`
**ARRAY_CUSTOM_RGB_FLOAT** = `6`{.docutils .literal}

Indicates this custom channel contains full float colors, in a
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`. Only red, green
and blue channels are used.

:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`
**ARRAY_CUSTOM_RGBA_FLOAT** = `7`{.docutils .literal}

Indicates this custom channel contains full float colors, in a
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`.

:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`
**ARRAY_CUSTOM_MAX** = `8`{.docutils .literal}

Represents the size of the
:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\` enum.

------------------------------------------------------------------------

flags **ArrayFormat**: :ref:\`🔗\<enum_Mesh_ArrayFormat\>\`

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_VERTEX** =
`1`{.docutils .literal}

Mesh array contains vertices. All meshes require a vertex array so this
should always be present.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_NORMAL** =
`2`{.docutils .literal}

Mesh array contains normals.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_TANGENT** =
`4`{.docutils .literal}

Mesh array contains tangents.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_COLOR** =
`8`{.docutils .literal}

Mesh array contains colors.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_TEX_UV** =
`16`{.docutils .literal}

Mesh array contains UVs.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_TEX_UV2** =
`32`{.docutils .literal}

Mesh array contains second UV.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_CUSTOM0** =
`64`{.docutils .literal}

Mesh array contains custom channel index 0.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_CUSTOM1** =
`128`{.docutils .literal}

Mesh array contains custom channel index 1.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_CUSTOM2** =
`256`{.docutils .literal}

Mesh array contains custom channel index 2.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_CUSTOM3** =
`512`{.docutils .literal}

Mesh array contains custom channel index 3.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_BONES** =
`1024`{.docutils .literal}

Mesh array contains bones.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_WEIGHTS** =
`2048`{.docutils .literal}

Mesh array contains bone weights.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` **ARRAY_FORMAT_INDEX** =
`4096`{.docutils .literal}

Mesh array uses indices.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FORMAT_BLEND_SHAPE_MASK** = `7`{.docutils .literal}

Mask of mesh channels permitted in blend shapes.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FORMAT_CUSTOM_BASE** = `13`{.docutils .literal}

Shift of first custom channel.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FORMAT_CUSTOM_BITS** = `3`{.docutils .literal}

Number of format bits per custom channel. See
:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FORMAT_CUSTOM0_SHIFT** = `13`{.docutils .literal}

Amount to shift
:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\` for custom
channel index 0.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FORMAT_CUSTOM1_SHIFT** = `16`{.docutils .literal}

Amount to shift
:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\` for custom
channel index 1.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FORMAT_CUSTOM2_SHIFT** = `19`{.docutils .literal}

Amount to shift
:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\` for custom
channel index 2.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FORMAT_CUSTOM3_SHIFT** = `22`{.docutils .literal}

Amount to shift
:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\` for custom
channel index 3.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FORMAT_CUSTOM_MASK** = `7`{.docutils .literal}

Mask of custom format bits per custom channel. Must be shifted by one of
the SHIFT constants. See
:ref:\`ArrayCustomFormat\<enum_Mesh_ArrayCustomFormat\>\`.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_COMPRESS_FLAGS_BASE** = `25`{.docutils .literal}

Shift of first compress flag. Compress flags should be passed to
:ref:\`ArrayMesh.add_surface_from_arrays()\<class_ArrayMesh_method_add_surface_from_arrays\>\`
and :ref:\`SurfaceTool.commit()\<class_SurfaceTool_method_commit\>\`.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FLAG_USE_2D_VERTICES** = `33554432`{.docutils .literal}

Flag used to mark that the array contains 2D vertices.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FLAG_USE_DYNAMIC_UPDATE** = `67108864`{.docutils .literal}

Flag used to mark that the mesh data will use
`GL_DYNAMIC_DRAW`{.docutils .literal} on GLES. Unused on Vulkan.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FLAG_USE_8_BONE_WEIGHTS** = `134217728`{.docutils .literal}

Flag used to mark that the mesh contains up to 8 bone influences per
vertex. This flag indicates that
:ref:\`ARRAY_BONES\<class_Mesh_constant_ARRAY_BONES\>\` and
:ref:\`ARRAY_WEIGHTS\<class_Mesh_constant_ARRAY_WEIGHTS\>\` elements
will have double length.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FLAG_USES_EMPTY_VERTEX_ARRAY** = `268435456`{.docutils .literal}

Flag used to mark that the mesh intentionally contains no vertex array.

:ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\`
**ARRAY_FLAG_COMPRESS_ATTRIBUTES** = `536870912`{.docutils .literal}

Flag used to mark that a mesh is using compressed attributes (vertices,
normals, tangents, UVs). When this form of compression is enabled,
vertex positions will be packed into an RGBA16UNORM attribute and scaled
in the vertex shader. The normal and tangent will be packed into an
RG16UNORM representing an axis, and a 16-bit float stored in the
A-channel of the vertex. UVs will use 16-bit normalized floats instead
of full 32-bit signed floats. When using this compression mode you must
use either vertices, normals, and tangents or only vertices. You cannot
use normals without tangents. Importers will automatically enable this
compression if they can.

------------------------------------------------------------------------

enum **BlendShapeMode**: :ref:\`🔗\<enum_Mesh_BlendShapeMode\>\`

:ref:\`BlendShapeMode\<enum_Mesh_BlendShapeMode\>\`
**BLEND_SHAPE_MODE_NORMALIZED** = `0`{.docutils .literal}

Blend shapes are normalized.

:ref:\`BlendShapeMode\<enum_Mesh_BlendShapeMode\>\`
**BLEND_SHAPE_MODE_RELATIVE** = `1`{.docutils .literal}

Blend shapes are relative to base weight.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2i\<class_Vector2i\>\` **lightmap_size_hint** =
`Vector2i(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Mesh_property_lightmap_size_hint\>\`

- \|void\| **set_lightmap_size_hint**(value:
  :ref:\`Vector2i\<class_Vector2i\>\`)
- :ref:\`Vector2i\<class_Vector2i\>\` **get_lightmap_size_hint**()

Sets a hint to be used for lightmap resolution.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`AABB\<class_AABB\>\` **_get_aabb**() \|virtual\| \|required\|
\|const\| :ref:\`🔗\<class_Mesh_private_method__get_aabb\>\`

Virtual method to override the :ref:\`AABB\<class_AABB\>\` for a custom
class extending **Mesh**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_blend_shape_count**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__get_blend_shape_count\>\`

Virtual method to override the number of blend shapes for a custom class
extending **Mesh**.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\`
**_get_blend_shape_name**(index: :ref:\`int\<class_int\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__get_blend_shape_name\>\`

Virtual method to override the retrieval of blend shape names for a
custom class extending **Mesh**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_surface_count**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__get_surface_count\>\`

Virtual method to override the surface count for a custom class
extending **Mesh**.

------------------------------------------------------------------------

\|void\| **_set_blend_shape_name**(index: :ref:\`int\<class_int\>\`,
name: :ref:\`StringName\<class_StringName\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_Mesh_private_method__set_blend_shape_name\>\`

Virtual method to override the names of blend shapes for a custom class
extending **Mesh**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_surface_get_array_index_len**(index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__surface_get_array_index_len\>\`

Virtual method to override the surface array index length for a custom
class extending **Mesh**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_surface_get_array_len**(index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__surface_get_array_len\>\`

Virtual method to override the surface array length for a custom class
extending **Mesh**.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **_surface_get_arrays**(index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__surface_get_arrays\>\`

Virtual method to override the surface arrays for a custom class
extending **Mesh**.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Array\<class_Array\>\`\]
**_surface_get_blend_shape_arrays**(index: :ref:\`int\<class_int\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__surface_get_blend_shape_arrays\>\`

Virtual method to override the blend shape arrays for a custom class
extending **Mesh**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_surface_get_format**(index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__surface_get_format\>\`

Virtual method to override the surface format for a custom class
extending **Mesh**.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **_surface_get_lods**(index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__surface_get_lods\>\`

Virtual method to override the surface LODs for a custom class extending
**Mesh**.

------------------------------------------------------------------------

:ref:\`Material\<class_Material\>\` **_surface_get_material**(index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__surface_get_material\>\`

Virtual method to override the surface material for a custom class
extending **Mesh**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_surface_get_primitive_type**(index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_Mesh_private_method__surface_get_primitive_type\>\`

Virtual method to override the surface primitive type for a custom class
extending **Mesh**.

------------------------------------------------------------------------

\|void\| **_surface_set_material**(index: :ref:\`int\<class_int\>\`,
material: :ref:\`Material\<class_Material\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_Mesh_private_method__surface_set_material\>\`

Virtual method to override the setting of a `material`{.docutils
.literal} at the given `index`{.docutils .literal} for a custom class
extending **Mesh**.

------------------------------------------------------------------------

:ref:\`ConvexPolygonShape3D\<class_ConvexPolygonShape3D\>\`
**create_convex_shape**(clean: :ref:\`bool\<class_bool\>\` = true,
simplify: :ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Mesh_method_create_convex_shape\>\`

Calculate a :ref:\`ConvexPolygonShape3D\<class_ConvexPolygonShape3D\>\`
from the mesh.

If `clean`{.docutils .literal} is `true`{.docutils .literal} (default),
duplicate and interior vertices are removed automatically. You can set
it to `false`{.docutils .literal} to make the process faster if not
needed.

If `simplify`{.docutils .literal} is `true`{.docutils .literal}, the
geometry can be further simplified to reduce the number of vertices.
Disabled by default.

------------------------------------------------------------------------

:ref:\`Mesh\<class_Mesh\>\` **create_outline**(margin:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Mesh_method_create_outline\>\`

Calculate an outline mesh at a defined offset (margin) from the original
mesh.

**Note:** This method typically returns the vertices in reverse order
(e.g. clockwise to counterclockwise).

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\` **create_placeholder**() \|const\|
:ref:\`🔗\<class_Mesh_method_create_placeholder\>\`

Creates a placeholder version of this resource
(:ref:\`PlaceholderMesh\<class_PlaceholderMesh\>\`).

------------------------------------------------------------------------

:ref:\`ConcavePolygonShape3D\<class_ConcavePolygonShape3D\>\`
**create_trimesh_shape**() \|const\|
:ref:\`🔗\<class_Mesh_method_create_trimesh_shape\>\`

Calculate a
:ref:\`ConcavePolygonShape3D\<class_ConcavePolygonShape3D\>\` from the
mesh.

------------------------------------------------------------------------

:ref:\`TriangleMesh\<class_TriangleMesh\>\` **generate_triangle_mesh**()
\|const\| :ref:\`🔗\<class_Mesh_method_generate_triangle_mesh\>\`

Generate a :ref:\`TriangleMesh\<class_TriangleMesh\>\` from the mesh.
Considers only surfaces using one of these primitive types:
:ref:\`PRIMITIVE_TRIANGLES\<class_Mesh_constant_PRIMITIVE_TRIANGLES\>\`,
:ref:\`PRIMITIVE_TRIANGLE_STRIP\<class_Mesh_constant_PRIMITIVE_TRIANGLE_STRIP\>\`.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **get_aabb**() \|const\|
:ref:\`🔗\<class_Mesh_method_get_aabb\>\`

Returns the smallest :ref:\`AABB\<class_AABB\>\` enclosing this mesh in
local space. Not affected by `custom_aabb`{.docutils .literal}.

**Note:** This is only implemented for
:ref:\`ArrayMesh\<class_ArrayMesh\>\` and
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` **get_faces**()
\|const\| :ref:\`🔗\<class_Mesh_method_get_faces\>\`

Returns all the vertices that make up the faces of the mesh. Each three
vertices represent one triangle.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_surface_count**() \|const\|
:ref:\`🔗\<class_Mesh_method_get_surface_count\>\`

Returns the number of surfaces that the **Mesh** holds. This is
equivalent to
:ref:\`MeshInstance3D.get_surface_override_material_count()\<class_MeshInstance3D_method_get_surface_override_material_count\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **surface_get_arrays**(surf_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Mesh_method_surface_get_arrays\>\`

Returns the arrays for the vertices, normals, UVs, etc. that make up the
requested surface (see
:ref:\`ArrayMesh.add_surface_from_arrays()\<class_ArrayMesh_method_add_surface_from_arrays\>\`).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Array\<class_Array\>\`\]
**surface_get_blend_shape_arrays**(surf_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_Mesh_method_surface_get_blend_shape_arrays\>\`

Returns the blend shape arrays for the requested surface.

------------------------------------------------------------------------

:ref:\`Material\<class_Material\>\` **surface_get_material**(surf_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Mesh_method_surface_get_material\>\`

Returns a :ref:\`Material\<class_Material\>\` in a given surface.
Surface is rendered using this material.

**Note:** This returns the material within the **Mesh** resource, not
the :ref:\`Material\<class_Material\>\` associated to the
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\`\'s Surface Material
Override properties. To get the :ref:\`Material\<class_Material\>\`
associated to the :ref:\`MeshInstance3D\<class_MeshInstance3D\>\`\'s
Surface Material Override properties, use
:ref:\`MeshInstance3D.get_surface_override_material()\<class_MeshInstance3D_method_get_surface_override_material\>\`
instead.

------------------------------------------------------------------------

\|void\| **surface_set_material**(surf_idx: :ref:\`int\<class_int\>\`,
material: :ref:\`Material\<class_Material\>\`)
:ref:\`🔗\<class_Mesh_method_surface_set_material\>\`

Sets a :ref:\`Material\<class_Material\>\` for a given surface. Surface
will be rendered using this material.

**Note:** This assigns the material within the **Mesh** resource, not
the :ref:\`Material\<class_Material\>\` associated to the
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\`\'s Surface Material
Override properties. To set the :ref:\`Material\<class_Material\>\`
associated to the :ref:\`MeshInstance3D\<class_MeshInstance3D\>\`\'s
Surface Material Override properties, use
:ref:\`MeshInstance3D.set_surface_override_material()\<class_MeshInstance3D_method_set_surface_override_material\>\`
instead.
:::
::::::::::
:::::::::::
