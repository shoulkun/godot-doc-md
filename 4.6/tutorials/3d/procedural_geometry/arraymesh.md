:::::::: {#using-the-arraymesh .document}
[]{#doc-arraymesh}

# Using the ArrayMesh {#using-the-arraymesh .title}

This tutorial will present the basics of using an :ref:\`ArrayMesh
\<class_arraymesh\>\`.

To do so, we will use the function :ref:\`add_surface_from_arrays()
\<class_ArrayMesh_method_add_surface_from_arrays\>\`, which takes up to
five parameters. The first two are required, while the last three are
optional.

The first parameter is the `PrimitiveType`{.docutils .literal}, an
OpenGL concept that instructs the GPU how to arrange the primitive based
on the vertices given, i.e. whether they represent triangles, lines,
points, etc. See :ref:\`Mesh.PrimitiveType \<enum_Mesh_PrimitiveType\>\`
for the options available.

The second parameter, `arrays`{.docutils .literal}, is the actual Array
that stores the mesh information. The array is a normal Godot array that
is constructed with empty brackets `[]`{.docutils .literal}. It stores a
[`Packed**Array`{.docutils .literal}](.pre) (e.g. PackedVector3Array,
PackedInt32Array, etc.) for each type of information that will be used
to build the surface.

Common elements of `arrays`{.docutils .literal} are listed below,
together with the position they must have within `arrays`{.docutils
.literal}. See :ref:\`Mesh.ArrayType \<enum_Mesh_ArrayType\>\` for a
full list.

  Index   Mesh.ArrayType Enum                   Array type
  ------- ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  0       `ARRAY_VERTEX`{.docutils .literal}    :ref:\`PackedVector3Array \<class_PackedVector3Array\>\` or :ref:\`PackedVector2Array \<class_PackedVector2Array\>\`
  1       `ARRAY_NORMAL`{.docutils .literal}    :ref:\`PackedVector3Array \<class_PackedVector3Array\>\`
  2       `ARRAY_TANGENT`{.docutils .literal}   :ref:\`PackedFloat32Array \<class_PackedFloat32Array\>\` or :ref:\`PackedFloat64Array \<class_PackedFloat64Array\>\` of groups of 4 floats. The first 3 floats determine the tangent, and the last float the binormal direction as -1 or 1.
  3       `ARRAY_COLOR`{.docutils .literal}     :ref:\`PackedColorArray \<class_PackedColorArray\>\`
  4       `ARRAY_TEX_UV`{.docutils .literal}    :ref:\`PackedVector2Array \<class_PackedVector2Array\>\` or :ref:\`PackedVector3Array \<class_PackedVector3Array\>\`
  5       `ARRAY_TEX_UV2`{.docutils .literal}   :ref:\`PackedVector2Array \<class_PackedVector2Array\>\` or :ref:\`PackedVector3Array \<class_PackedVector3Array\>\`
  10      `ARRAY_BONES`{.docutils .literal}     :ref:\`PackedFloat32Array \<class_PackedFloat32Array\>\` of groups of 4 floats or :ref:\`PackedInt32Array \<class_PackedInt32Array\>\` of groups of 4 ints. Each group lists indexes of 4 bones that affects a given vertex.
  11      `ARRAY_WEIGHTS`{.docutils .literal}   :ref:\`PackedFloat32Array \<class_PackedFloat32Array\>\` or :ref:\`PackedFloat64Array \<class_PackedFloat64Array\>\` of groups of 4 floats. Each float lists the amount of weight the corresponding bone in `ARRAY_BONES`{.docutils .literal} has on a given vertex.
  12      `ARRAY_INDEX`{.docutils .literal}     :ref:\`PackedInt32Array \<class_PackedInt32Array\>\`

In most cases when creating a mesh, we define it by its vertex
positions. So usually, the array of vertices (at index 0) is required,
while the index array (at index 12) is optional and will only be used if
included. It is also possible to create a mesh with only the index array
and no vertex array, but that\'s beyond the scope of this tutorial.

All the other arrays carry information about the vertices. They are
optional and will only be used if included. Some of these arrays (e.g.
`ARRAY_COLOR`{.docutils .literal}) use one entry per vertex to provide
extra information about vertices. They must have the same size as the
vertex array. Other arrays (e.g. `ARRAY_TANGENT`{.docutils .literal})
use four entries to describe a single vertex. These must be exactly four
times larger than the vertex array.

For normal usage, the last three parameters in
:ref:\`add_surface_from_arrays()
\<class_arraymesh_method_add_surface_from_arrays\>\` are typically left
empty.

:::: {#setting-up-the-arraymesh .section}
# Setting up the ArrayMesh

In the editor, create a :ref:\`MeshInstance3D \<class_meshinstance3d\>\`
and add an :ref:\`ArrayMesh \<class_arraymesh\>\` to it in the
Inspector. Normally, adding an ArrayMesh in the editor is not useful,
but in this case it allows us to access the ArrayMesh from code without
creating one.

Next, add a script to the MeshInstance3D.

Under `_ready()`{.docutils .literal}, create a new Array.

This will be the array that we keep our surface information in - it will
hold all the arrays of data that the surface needs. Godot will expect it
to be of size `Mesh.ARRAY_MAX`{.docutils .literal}, so resize it
accordingly.

Next create the arrays for each data type you will use.

Once you have filled your data arrays with your geometry you can create
a mesh by adding each array to `surface_array`{.docutils .literal} and
then committing to the mesh.

::: {.admonition .note}
Note

In this example, we used `Mesh.PRIMITIVE_TRIANGLES`{.docutils .literal},
but you can use any primitive type available from mesh.
:::

Put together, the full code looks like:

The code that goes in the middle can be whatever you want. Below we will
present some example code for generating shapes, starting with a
rectangle.
::::

::: {#generating-a-rectangle .section}
# Generating a rectangle

Since we are using `Mesh.PRIMITIVE_TRIANGLES`{.docutils .literal} to
render, we will construct a rectangle with triangles.

A rectangle is formed by two triangles sharing four vertices. For our
example, we will create a rectangle with its top left point at
`(0, 0, 0)`{.docutils .literal} with a width and length of one as shown
below:

![A rectangle made of two triangles sharing four
vertices.](../tutorials/img/array_mesh_rectangle_as_triangles.webp)

To draw this rectangle, define the coordinates of each vertex in the
`verts`{.docutils .literal} array.

The `uvs`{.docutils .literal} array helps describe where parts of a
texture should go onto the mesh. The values range from 0 to 1. Depending
on your texture, you may want to change these values.

The `normals`{.docutils .literal} array is used to describe the
direction the vertices face and is used in lighting calculations. For
this example, we will default to the `Vector3.UP`{.docutils .literal}
direction.

The `indices`{.docutils .literal} array defines the order vertices are
drawn. Godot renders in a *clockwise* direction, meaning that we must
specify the vertices of a triangle we want to draw in clockwise order.

For example, to draw the first triangle, we will want to draw the
vertices `(0, 0, 0)`{.docutils .literal}, `(1, 0, 0)`{.docutils
.literal}, and `(0, 0, 1)`{.docutils .literal} in that order. This is
the same as drawing `vert[0]`{.docutils .literal}, `vert[2]`{.docutils
.literal}, and `vert[1]`{.docutils .literal}, i.e., indices 0, 2, and 1,
in the `verts`{.docutils .literal} array. These index values are what
the `indices`{.docutils .literal} array defines.

  Index   `verts[Index]`{.docutils .literal}   `uvs[Index]`{.docutils .literal}   `normals[Index]`{.docutils .literal}
  ------- ------------------------------------ ---------------------------------- --------------------------------------
  0       (0, 0, 0)                            (0, 0)                             Vector3.UP
  1       (0, 0, 1)                            (1, 0)                             Vector3.UP
  2       (1, 0, 0)                            (0, 1)                             Vector3.UP
  3       (1, 0, 1)                            (1, 1)                             Vector3.UP

Put together, the rectangle generation code looks like:

For a more complex example, see the sphere generation section below.
:::

::: {#generating-a-sphere .section}
# Generating a sphere

Here is sample code for generating a sphere. Although the code is
presented in GDScript, there is nothing Godot specific about the
approach to generating it. This implementation has nothing in particular
to do with ArrayMeshes and is just a generic approach to generating a
sphere. If you are having trouble understanding it or want to learn more
about procedural geometry in general, you can use any tutorial that you
find online.
:::

::: {#saving .section}
# Saving

Finally, we can use the :ref:\`ResourceSaver \<class_resourcesaver\>\`
class to save the ArrayMesh. This is useful when you want to generate a
mesh and then use it later without having to re-generate it.
:::
::::::::
