:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#meshdatatool .section}
[]{#class-meshdatatool}

# MeshDataTool

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Helper tool to access and edit :ref:\`Mesh\<class_Mesh\>\` data.

::: {#description .classref-introduction-group .section}
## Description

MeshDataTool provides access to individual vertices in a
:ref:\`Mesh\<class_Mesh\>\`. It allows users to read and edit vertex
data of meshes. It also creates an array of faces and edges.

To use MeshDataTool, load a mesh with
:ref:\`create_from_surface()\<class_MeshDataTool_method_create_from_surface\>\`.
When you are finished editing the data commit the data to a mesh with
:ref:\`commit_to_surface()\<class_MeshDataTool_method_commit_to_surface\>\`.

Below is an example of how MeshDataTool may be used.

See also :ref:\`ArrayMesh\<class_ArrayMesh\>\`,
:ref:\`ImmediateMesh\<class_ImmediateMesh\>\` and
:ref:\`SurfaceTool\<class_SurfaceTool\>\` for procedural geometry
generation.

**Note:** Godot uses clockwise [winding
order](https://learnopengl.com/Advanced-OpenGL/Face-culling){.reference
.external} for front faces of triangle primitive modes.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using the MeshDataTool
  \<../tutorials/3d/procedural_geometry/meshdatatool\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                  :ref:\`clear\<class_MeshDataTool_method_clear\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                :ref:\`commit_to_surface\<class_MeshDataTool_method_commit_to_surface\>\`(mesh: :ref:\`ArrayMesh\<class_ArrayMesh\>\`, compression_flags: :ref:\`int\<class_int\>\` = 0)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                :ref:\`create_from_surface\<class_MeshDataTool_method_create_from_surface\>\`(mesh: :ref:\`ArrayMesh\<class_ArrayMesh\>\`, surface: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`get_edge_count\<class_MeshDataTool_method_get_edge_count\>\`() \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`get_edge_faces\<class_MeshDataTool_method_get_edge_faces\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                         :ref:\`get_edge_meta\<class_MeshDataTool_method_get_edge_meta\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_edge_vertex\<class_MeshDataTool_method_get_edge_vertex\>\`(idx: :ref:\`int\<class_int\>\`, vertex: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_face_count\<class_MeshDataTool_method_get_face_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_face_edge\<class_MeshDataTool_method_get_face_edge\>\`(idx: :ref:\`int\<class_int\>\`, edge: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                         :ref:\`get_face_meta\<class_MeshDataTool_method_get_face_meta\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`get_face_normal\<class_MeshDataTool_method_get_face_normal\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_face_vertex\<class_MeshDataTool_method_get_face_vertex\>\`(idx: :ref:\`int\<class_int\>\`, vertex: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_format\<class_MeshDataTool_method_get_format\>\`() \|const\|
  :ref:\`Material\<class_Material\>\`                       :ref:\`get_material\<class_MeshDataTool_method_get_material\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`get_vertex\<class_MeshDataTool_method_get_vertex\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`get_vertex_bones\<class_MeshDataTool_method_get_vertex_bones\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                             :ref:\`get_vertex_color\<class_MeshDataTool_method_get_vertex_color\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_vertex_count\<class_MeshDataTool_method_get_vertex_count\>\`() \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`get_vertex_edges\<class_MeshDataTool_method_get_vertex_edges\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`       :ref:\`get_vertex_faces\<class_MeshDataTool_method_get_vertex_faces\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                         :ref:\`get_vertex_meta\<class_MeshDataTool_method_get_vertex_meta\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`get_vertex_normal\<class_MeshDataTool_method_get_vertex_normal\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Plane\<class_Plane\>\`                             :ref:\`get_vertex_tangent\<class_MeshDataTool_method_get_vertex_tangent\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`get_vertex_uv\<class_MeshDataTool_method_get_vertex_uv\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`get_vertex_uv2\<class_MeshDataTool_method_get_vertex_uv2\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`   :ref:\`get_vertex_weights\<class_MeshDataTool_method_get_vertex_weights\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                  :ref:\`set_edge_meta\<class_MeshDataTool_method_set_edge_meta\>\`(idx: :ref:\`int\<class_int\>\`, meta: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                  :ref:\`set_face_meta\<class_MeshDataTool_method_set_face_meta\>\`(idx: :ref:\`int\<class_int\>\`, meta: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                  :ref:\`set_material\<class_MeshDataTool_method_set_material\>\`(material: :ref:\`Material\<class_Material\>\`)
  \|void\|                                                  :ref:\`set_vertex\<class_MeshDataTool_method_set_vertex\>\`(idx: :ref:\`int\<class_int\>\`, vertex: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                  :ref:\`set_vertex_bones\<class_MeshDataTool_method_set_vertex_bones\>\`(idx: :ref:\`int\<class_int\>\`, bones: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
  \|void\|                                                  :ref:\`set_vertex_color\<class_MeshDataTool_method_set_vertex_color\>\`(idx: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                  :ref:\`set_vertex_meta\<class_MeshDataTool_method_set_vertex_meta\>\`(idx: :ref:\`int\<class_int\>\`, meta: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                  :ref:\`set_vertex_normal\<class_MeshDataTool_method_set_vertex_normal\>\`(idx: :ref:\`int\<class_int\>\`, normal: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                  :ref:\`set_vertex_tangent\<class_MeshDataTool_method_set_vertex_tangent\>\`(idx: :ref:\`int\<class_int\>\`, tangent: :ref:\`Plane\<class_Plane\>\`)
  \|void\|                                                  :ref:\`set_vertex_uv\<class_MeshDataTool_method_set_vertex_uv\>\`(idx: :ref:\`int\<class_int\>\`, uv: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                  :ref:\`set_vertex_uv2\<class_MeshDataTool_method_set_vertex_uv2\>\`(idx: :ref:\`int\<class_int\>\`, uv2: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                  :ref:\`set_vertex_weights\<class_MeshDataTool_method_set_vertex_weights\>\`(idx: :ref:\`int\<class_int\>\`, weights: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear**() :ref:\`🔗\<class_MeshDataTool_method_clear\>\`

Clears all data currently in MeshDataTool.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **commit_to_surface**(mesh:
:ref:\`ArrayMesh\<class_ArrayMesh\>\`, compression_flags:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_MeshDataTool_method_commit_to_surface\>\`

Adds a new surface to specified :ref:\`Mesh\<class_Mesh\>\` with edited
data.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **create_from_surface**(mesh:
:ref:\`ArrayMesh\<class_ArrayMesh\>\`, surface:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_MeshDataTool_method_create_from_surface\>\`

Uses specified surface of given :ref:\`Mesh\<class_Mesh\>\` to populate
data for MeshDataTool.

Requires :ref:\`Mesh\<class_Mesh\>\` with primitive type
:ref:\`Mesh.PRIMITIVE_TRIANGLES\<class_Mesh_constant_PRIMITIVE_TRIANGLES\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_edge_count**() \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_edge_count\>\`

Returns the number of edges in this :ref:\`Mesh\<class_Mesh\>\`.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_edge_faces**(idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_edge_faces\>\`

Returns array of faces that touch given edge.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_edge_meta**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_edge_meta\>\`

Returns meta information assigned to given edge.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_edge_vertex**(idx:
:ref:\`int\<class_int\>\`, vertex: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_edge_vertex\>\`

Returns the index of the specified `vertex`{.docutils .literal}
connected to the edge at index `idx`{.docutils .literal}.

`vertex`{.docutils .literal} can only be `0`{.docutils .literal} or
`1`{.docutils .literal}, as edges are composed of two vertices.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_face_count**() \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_face_count\>\`

Returns the number of faces in this :ref:\`Mesh\<class_Mesh\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_face_edge**(idx:
:ref:\`int\<class_int\>\`, edge: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_face_edge\>\`

Returns the edge associated with the face at index `idx`{.docutils
.literal}.

`edge`{.docutils .literal} argument must be either `0`{.docutils
.literal}, `1`{.docutils .literal}, or `2`{.docutils .literal} because a
face only has three edges.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_face_meta**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_face_meta\>\`

Returns the metadata associated with the given face.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_face_normal**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_face_normal\>\`

Calculates and returns the face normal of the given face.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_face_vertex**(idx:
:ref:\`int\<class_int\>\`, vertex: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_face_vertex\>\`

Returns the specified vertex index of the given face.

`vertex`{.docutils .literal} must be either `0`{.docutils .literal},
`1`{.docutils .literal}, or `2`{.docutils .literal} because faces
contain three vertices.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_format**() \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_format\>\`

Returns the :ref:\`Mesh\<class_Mesh\>\`\'s format as a combination of
the :ref:\`ArrayFormat\<enum_Mesh_ArrayFormat\>\` flags. For example, a
mesh containing both vertices and normals would return a format of
`3`{.docutils .literal} because
:ref:\`Mesh.ARRAY_FORMAT_VERTEX\<class_Mesh_constant_ARRAY_FORMAT_VERTEX\>\`
is `1`{.docutils .literal} and
:ref:\`Mesh.ARRAY_FORMAT_NORMAL\<class_Mesh_constant_ARRAY_FORMAT_NORMAL\>\`
is `2`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Material\<class_Material\>\` **get_material**() \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_material\>\`

Returns the material assigned to the :ref:\`Mesh\<class_Mesh\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_vertex**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex\>\`

Returns the position of the given vertex.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_vertex_bones**(idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_bones\>\`

Returns the bones of the given vertex.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_vertex_color**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_color\>\`

Returns the color of the given vertex.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_vertex_count**() \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_count\>\`

Returns the total number of vertices in :ref:\`Mesh\<class_Mesh\>\`.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_vertex_edges**(idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_edges\>\`

Returns an array of edges that share the given vertex.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_vertex_faces**(idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_faces\>\`

Returns an array of faces that share the given vertex.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_vertex_meta**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_meta\>\`

Returns the metadata associated with the given vertex.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_vertex_normal**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_normal\>\`

Returns the normal of the given vertex.

------------------------------------------------------------------------

:ref:\`Plane\<class_Plane\>\` **get_vertex_tangent**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_tangent\>\`

Returns the tangent of the given vertex.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_vertex_uv**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_uv\>\`

Returns the UV of the given vertex.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_vertex_uv2**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_uv2\>\`

Returns the UV2 of the given vertex.

------------------------------------------------------------------------

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`
**get_vertex_weights**(idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshDataTool_method_get_vertex_weights\>\`

Returns bone weights of the given vertex.

------------------------------------------------------------------------

\|void\| **set_edge_meta**(idx: :ref:\`int\<class_int\>\`, meta:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_edge_meta\>\`

Sets the metadata of the given edge.

------------------------------------------------------------------------

\|void\| **set_face_meta**(idx: :ref:\`int\<class_int\>\`, meta:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_face_meta\>\`

Sets the metadata of the given face.

------------------------------------------------------------------------

\|void\| **set_material**(material: :ref:\`Material\<class_Material\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_material\>\`

Sets the material to be used by newly-constructed
:ref:\`Mesh\<class_Mesh\>\`.

------------------------------------------------------------------------

\|void\| **set_vertex**(idx: :ref:\`int\<class_int\>\`, vertex:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_vertex\>\`

Sets the position of the given vertex.

------------------------------------------------------------------------

\|void\| **set_vertex_bones**(idx: :ref:\`int\<class_int\>\`, bones:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_vertex_bones\>\`

Sets the bones of the given vertex.

------------------------------------------------------------------------

\|void\| **set_vertex_color**(idx: :ref:\`int\<class_int\>\`, color:
:ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_vertex_color\>\`

Sets the color of the given vertex.

------------------------------------------------------------------------

\|void\| **set_vertex_meta**(idx: :ref:\`int\<class_int\>\`, meta:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_vertex_meta\>\`

Sets the metadata associated with the given vertex.

------------------------------------------------------------------------

\|void\| **set_vertex_normal**(idx: :ref:\`int\<class_int\>\`, normal:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_vertex_normal\>\`

Sets the normal of the given vertex.

------------------------------------------------------------------------

\|void\| **set_vertex_tangent**(idx: :ref:\`int\<class_int\>\`, tangent:
:ref:\`Plane\<class_Plane\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_vertex_tangent\>\`

Sets the tangent of the given vertex.

**Note:** Even though `tangent`{.docutils .literal} is a
:ref:\`Plane\<class_Plane\>\`, it does not directly represent the
tangent plane. Its :ref:\`Plane.x\<class_Plane_property_x\>\`,
:ref:\`Plane.y\<class_Plane_property_y\>\`, and
:ref:\`Plane.z\<class_Plane_property_z\>\` represent the tangent vector
and :ref:\`Plane.d\<class_Plane_property_d\>\` should be either
[`-1`{.docutils .literal}](.pre) or `1`{.docutils .literal}. See also
:ref:\`Mesh.ARRAY_TANGENT\<class_Mesh_constant_ARRAY_TANGENT\>\`.

------------------------------------------------------------------------

\|void\| **set_vertex_uv**(idx: :ref:\`int\<class_int\>\`, uv:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_vertex_uv\>\`

Sets the UV of the given vertex.

------------------------------------------------------------------------

\|void\| **set_vertex_uv2**(idx: :ref:\`int\<class_int\>\`, uv2:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_vertex_uv2\>\`

Sets the UV2 of the given vertex.

------------------------------------------------------------------------

\|void\| **set_vertex_weights**(idx: :ref:\`int\<class_int\>\`, weights:
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
:ref:\`🔗\<class_MeshDataTool_method_set_vertex_weights\>\`

Sets the bone weights of the given vertex.
:::
:::::::
::::::::
