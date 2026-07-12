::: {#using-the-surfacetool .document}
[]{#doc-surfacetool}

# Using the SurfaceTool {#using-the-surfacetool .title}

The :ref:\`SurfaceTool \<class_surfacetool\>\` provides a useful
interface for constructing geometry. The interface is similar to the
:ref:\`ImmediateMesh \<class_ImmediateMesh\>\` class. You set each
per-vertex attribute (e.g. normal, uv, color) and then when you add a
vertex it captures the attributes.

The SurfaceTool also provides some useful helper functions like
`index()`{.docutils .literal} and `generate_normals()`{.docutils
.literal}.

Attributes are added before each vertex is added:

When finished generating your geometry with the :ref:\`SurfaceTool
\<class_surfacetool\>\`, call `commit()`{.docutils .literal} to finish
generating the mesh. If an :ref:\`ArrayMesh \<class_ArrayMesh\>\` is
passed to `commit()`{.docutils .literal}, then it appends a new surface
to the end of the ArrayMesh. While if nothing is passed in,
`commit()`{.docutils .literal} returns an ArrayMesh.

The code below creates a triangle without indices.

You can optionally add an index array, either by calling
`add_index()`{.docutils .literal} and adding vertices to the index array
manually, or by calling `index()`{.docutils .literal} once, which
generates the index array automatically and shrinks the vertex array to
remove duplicate vertices.

Similarly, if you have an index array, but you want each vertex to be
unique (e.g. because you want to use unique normals or colors per face
instead of per-vertex), you can call `deindex()`{.docutils .literal}.

If you don\'t add custom normals yourself, you can add them using
`generate_normals()`{.docutils .literal}, which should be called after
generating geometry and before committing the mesh using
`commit()`{.docutils .literal} or `commit_to_arrays()`{.docutils
.literal}. Calling `generate_normals(true)`{.docutils .literal} will
flip the resulting normals. As a side note,
`generate_normals()`{.docutils .literal} only works if the primitive
type is set to `Mesh.PRIMITIVE_TRIANGLES`{.docutils .literal}.

You may notice that normal mapping or other material properties look
broken on the generated mesh. This is because normal mapping
**requires** the mesh to feature *tangents*, which are separate from
*normals*. You can either add custom tangents manually, or generate them
automatically with `generate_tangents()`{.docutils .literal}. This
method requires that each vertex have UVs and normals set already.

By default, when generating normals, they will be calculated on a
per-vertex basis (i.e. they will be \"smooth normals\"). If you want
flat vertex normals (i.e. a single normal vector per face), when adding
vertices, call `add_smooth_group(i)`{.docutils .literal} where
`i`{.docutils .literal} is a unique number per vertex.
`add_smooth_group()`{.docutils .literal} needs to be called while
building the geometry, e.g. before the call to `add_vertex()`{.docutils
.literal}.
:::
