::: {#using-immediatemesh .document}
[]{#doc-immediatemesh}

# Using ImmediateMesh {#using-immediatemesh .title}

The :ref:\`ImmediateMesh \<class_ImmediateMesh\>\` is a convenient tool
to create dynamic geometry using an OpenGL 1.x-style API. Which makes it
both approachable to use and efficient for meshes which need to be
updated every frame.

Generating complex geometry (several thousand vertices) with this tool
is inefficient, even if it\'s done only once. Instead, it is designed to
generate simple geometry that changes every frame.

First, you need to create a :ref:\`MeshInstance3D
\<class_meshinstance3d\>\` and add an :ref:\`ImmediateMesh
\<class_ImmediateMesh\>\` to it in the Inspector.

Next, add a script to the MeshInstance3D. The code for the ImmediateMesh
should go in the `_process()`{.docutils .literal} function if you want
it to update each frame, or in the `_ready()`{.docutils .literal}
function if you want to create the mesh once and not update it. If you
only generate a surface once, the ImmediateMesh is just as efficient as
any other kind of mesh as the generated mesh is cached and reused.

To begin generating geometry you must call `surface_begin()`{.docutils
.literal}. `surface_begin()`{.docutils .literal} takes a
`PrimitiveType`{.docutils .literal} as an argument.
`PrimitiveType`{.docutils .literal} instructs the GPU how to arrange the
primitive based on the vertices given whether it is triangles, lines,
points, etc. A complete list can be found under the :ref:\`Mesh
\<class_mesh\>\` class reference page.

Once you have called `surface_begin()`{.docutils .literal} you are ready
to start adding vertices. You add vertices one at a time. First you add
vertex specific attributes such as normals or UVs using
[`surface_set_****()`{.docutils .literal}](.pre) (e.g.
`surface_set_normal()`{.docutils .literal}). Then you call
`surface_add_vertex()`{.docutils .literal} to add a vertex with those
attributes. For example:

Only attributes added before the call to
`surface_add_vertex()`{.docutils .literal} will be included in that
vertex. If you add an attribute twice before calling
`surface_add_vertex()`{.docutils .literal}, only the second call will be
used.

Finally, once you have added all your vertices call
`surface_end()`{.docutils .literal} to signal that you have finished
generating the surface. You can call `surface_begin()`{.docutils
.literal} and `surface_end()`{.docutils .literal} multiple times to
generate multiple surfaces for the mesh.

The example code below draws a single triangle in the
`_ready()`{.docutils .literal} function.

The ImmediateMesh can also be used across frames. Each time you call
`surface_begin()`{.docutils .literal} and `surface_end()`{.docutils
.literal}, you are adding a new surface to the ImmediateMesh. If you
want to recreate the mesh from scratch each frame, call
`clear_surfaces()`{.docutils .literal} before calling
`surface_begin()`{.docutils .literal}.

The above code will dynamically create and draw a single surface each
frame.
:::
