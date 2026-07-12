::::::::::::::::::::::::: document
+-----------+-----------+
| article_outdated:     |
+-----------+-----------+
|           | True      |
+-----------+-----------+

:::::::::::::::::::::::: {#prototyping-levels-with-csg .section}
[]{#doc-csg-tools}

# Prototyping levels with CSG

CSG stands for **Constructive Solid Geometry**, and is a tool to combine
basic shapes or custom meshes to create more complex shapes. In 3D
modeling software, CSG is mostly known as \"Boolean Operators\".

Level prototyping is one of the main uses of CSG in Godot. This
technique allows users to create the most common shapes by combining
primitives. Interior environments can be created by using inverted
primitives.

::: {.admonition .note}
Note

The CSG nodes in Godot are mainly intended for prototyping. There is no
built-in support for UV mapping or editing 3D polygons (though extruded
2D polygons can be used with the CSGPolygon3D node).

If you\'re looking for an easy to use level design tool for a project,
you may want to use
[FuncGodot](https://github.com/func-godot/func_godot_plugin){.reference
.external} or [Cyclops Level
Builder](https://github.com/blackears/cyclopsLevelBuilder){.reference
.external} instead.
:::

::::::::::: {#introduction-to-csg-nodes .section}
## Introduction to CSG nodes

Like other features of Godot, CSG is supported in the form of nodes.
These are the CSG nodes:

- :ref:\`CSGBox3D \<class_CSGBox3D\>\`
- :ref:\`CSGCylinder3D \<class_CSGCylinder3D\>\` (also supports cone)
- :ref:\`CSGSphere3D \<class_CSGSphere3D\>\`
- :ref:\`CSGTorus3D \<class_CSGTorus3D\>\`
- :ref:\`CSGPolygon3D \<class_CSGPolygon3D\>\`
- :ref:\`CSGMesh3D \<class_CSGMesh3D\>\`
- :ref:\`CSGCombiner3D \<class_CSGCombiner3D\>\`

![](../tutorials/img/csg_nodes.png) ![](../tutorials/img/csg_mesh.png)

::: {#csg-tools-features .section}
### CSG tools features

Every CSG node supports 3 kinds of boolean operations:

- **Union:** Geometry of both primitives is merged, intersecting
  geometry is removed.
- **Intersection:** Only intersecting geometry remains, the rest is
  removed.
- **Subtraction:** The second shape is subtracted from the first,
  leaving a dent with its shape.

![](../tutorials/img/csg_operation_menu.png) ![](../tutorials/img/csg_operation.png)
:::

:::: {#csgpolygon .section}
### CSGPolygon

The :ref:\`CSGPolygon3D \<class_CSGPolygon3D\>\` node extrude along a
Polygon drawn in 2D (in X, Y coordinates) in the following ways:

- **Depth:** Extruded back a given amount.
- **Spin:** Extruded while spinning around its origin.
- **Path:** Extruded along a Path node. This operation is commonly
  called lofting.

![](../tutorials/img/csg_poly_mode.png) ![](../tutorials/img/csg_poly.png)

::: {.admonition .note}
Note

The **Path** mode must be provided with a :ref:\`Path3D
\<class_Path3D\>\` node to work. In the Path node, draw the path and the
polygon in CSGPolygon3D will extrude along the given path.
:::
::::

:::: {#custom-meshes .section}
### Custom meshes

Custom meshes can be used for :ref:\`CSGMesh3D \<class_CSGMesh3D\>\` as
long as the mesh is *manifold*. The mesh can be modeled in other
software and imported into Godot. Multiple materials are supported.

For a mesh to be used as a CSG mesh, it is required to:

- be closed
- have each edge connect to only two faces
- have volume

And it is recommended to avoid:

- negative volume
- self-intersection
- interior faces

Godot uses the
[manifold](https://github.com/elalish/manifold){.reference .external}
library to implement CSG meshes. The technical definition of
\"manifold\" used by Godot is the following, adapted from that
library\'s [definition of
\"manifold\"](https://github.com/elalish/manifold/wiki/Manifold-Library#manifoldness-definition){.reference
.external}:

> Every edge of every triangle must contain the same two vertices (by
> index) as exactly one other triangle edge, and the start and end
> vertices must switch places between these two edges. The triangle
> vertices must appear in clockwise order when viewed from the outside
> of the Godot Engine manifold mesh.

![](../tutorials/img/csg_custom_mesh.png)

::: {#making-an-existing-mesh-manifold-with-blender .section}
#### Making an existing mesh manifold with Blender

If you have an existing mesh that is not already manifold, you can make
it manifold using Blender.

In Blender, install and enable the [3D Print
Toolbox](https://extensions.blender.org/add-ons/print3d-toolbox/){.reference
.external} addon.

Select the mesh you want to make manifold. Open the sidebar by clicking
on the arrow:

![](../tutorials/img/csg_manifold_step_1.webp)

In the **3D Print** tab, under **Clean Up**, click the **Make Manifold**
button:

![](../tutorials/img/csg_manifold_step_2.webp)

The mesh should now be manifold, and can be used as a custom mesh.
:::
::::

::: {#csgcombiner3d .section}
### CSGCombiner3D

The :ref:\`CSGCombiner3D \<class_CSGCombiner3D\>\` node is an empty
shape used for organization. It will only combine children nodes.
:::

:::: {#processing-order .section}
### Processing order

Every CSG node will first process its children nodes and their
operations: union, intersection, or subtraction, in tree order, and
apply them to itself one after the other.

::: {.admonition .note}
Note

In the interest of performance, make sure CSG geometry remains
relatively simple, as complex meshes can take a while to process. If
adding objects together (such as table and room objects), create them as
separate CSG trees. Forcing too many objects in a single tree will
eventually start affecting performance. Only use binary operations where
you actually need them.
:::
::::
:::::::::::

::::::: {#prototyping-a-level .section}
## Prototyping a level

We will prototype a room to practice the use of CSG tools.

::: {.admonition .tip}
Tip

Working in **Orthogonal** projection gives a better view when combining
the CSG shapes.
:::

Our level will contain these objects:

- a room,
- a bed,
- a lamp,
- a desk,
- a bookshelf.

Create a scene with a Node3D node as root node.

::: {.admonition .tip}
Tip

The default lighting of the environment doesn\'t provide clear shading
at some angles. Change the display mode using **Display Overdraw** in
the 3D viewport menu, or add a DirectionalLight node to help you see
clearly.
:::

![](../tutorials/img/csg_overdraw.png)

Create a CSGBox3D and name it `room`{.docutils .literal}, enable
**Invert Faces** and change the dimensions of your room.

![](../tutorials/img/csg_room.png) ![](../tutorials/img/csg_room_invert.png)

Next, create a CSGCombiner3D and name it `desk`{.docutils .literal}.

A desk has one surface and 4 legs:

- Create 1 CSGBox3D children node in **Union** mode for the surface and
  adjust the dimensions.
- Create 4 CSGBox3D children nodes in **Union** mode for the legs and
  adjust the dimensions.

Adjust their placement to resemble a desk.

![](../tutorials/img/csg_desk.png)

::: {.admonition .note}
Note

CSG nodes inside a CSGCombiner3D will only process their operation
within the combiner. Therefore, CSGCombiner3Ds are used to organize CSG
nodes.
:::

Create a CSGCombiner3D and name it `bed`{.docutils .literal}.

Our bed consists of 3 parts: the bed, the mattress and a pillow. Create
a CSGBox3D and adjust its dimension for the bed. Create another CSGBox3D
and adjust its dimension for the mattress.

![](../tutorials/img/csg_bed_mat.png)

We will create another CSGCombiner3D named `pillow`{.docutils .literal}
as the child of `bed`{.docutils .literal}. The scene tree should look
like this:

![](../tutorials/img/csg_bed_tree.png)

We will combine 3 CSGSphere3D nodes in **Union** mode to form a pillow.
Scale the Y axis of the spheres and enable **Smooth Faces**.

![](../tutorials/img/csg_pillow_smooth.png)

Select the `pillow`{.docutils .literal} node and switch the mode to
**Subtraction**; the combined spheres will cut a hole into the mattress.

![](../tutorials/img/csg_pillow_hole.png)

Try to re-parent the `pillow`{.docutils .literal} node to the root
`Node3D`{.docutils .literal} node; the hole will disappear.

::: {.admonition .note}
Note

This is to illustrate the effect of CSG processing order. Since the root
node is not a CSG node, the CSGCombiner3D nodes are the end of the
operations; this shows the use of CSGCombiner3D to organize the CSG
scene.
:::

Undo the re-parent after observing the effect. The bed you\'ve built
should look like this:

![](../tutorials/img/csg_bed.png)

Create a CSGCombiner3D and name it `lamp`{.docutils .literal}.

A lamp consists of 3 parts: the stand, the pole and the lampshade.
Create a CSGCylinder3D, enable the **Cone** option and make it the
stand. Create another CSGCylinder3D and adjust the dimensions to use it
as a pole.

![](../tutorials/img/csg_lamp_pole_stand.png)

We will use a CSGPolygon3D for the lampshade. Use the **Spin** mode for
the CSGPolygon3D and draw a
[trapezoid](https://en.wikipedia.org/wiki/Trapezoid){.reference
.external} while in **Front View** (numeric keypad 1); this shape will
extrude around the origin and form the lampshade.

![](../tutorials/img/csg_lamp_spin.png) ![](../tutorials/img/csg_lamp_polygon.png)
![](../tutorials/img/csg_lamp_extrude.png)

Adjust the placement of the 3 parts to make it look like a lamp.

![](../tutorials/img/csg_lamp.png)

Create a CSGCombiner3D and name it `bookshelf`{.docutils .literal}.

We will use 3 CSGBox3D nodes for the bookshelf. Create a CSGBox3D and
adjust its dimensions; this will be the size of the bookshelf.

![](../tutorials/img/csg_shelf_big.png)

Duplicate the CSGBox3D and shorten the dimensions of each axis and
change the mode to **Subtraction**.

![](../tutorials/img/csg_shelf_subtract.png) ![](../tutorials/img/csg_shelf_subtract_menu.png)

You\'ve almost built a shelf. Create one more CSGBox3D for dividing the
shelf into two levels.

![](../tutorials/img/csg_shelf.png)

Position your furniture in your room as you like and your scene should
look this:

![](../tutorials/img/csg_room_result.png)

You\'ve successfully prototyped a room level with the CSG tools in
Godot. CSG tools can be used for designing all kinds of levels, such as
a maze or a city; explore its limitations when designing your game.
:::::::

::::: {#using-prototype-textures .section}
## Using prototype textures

Godot\'s :ref:\`doc_standard_material_3d\` supports *triplanar mapping*,
which can be used to automatically apply a texture to arbitrary objects
without distortion. This is handy when using CSG as Godot doesn\'t
support editing UV maps on CSG nodes yet. Triplanar mapping is
relatively slow, which usually restricts its usage to organic surfaces
like terrain. Still, when prototyping, it can be used to quickly apply
textures to CSG-based levels.

::: {.admonition .note}
Note

If you need some textures for prototyping, Kenney made a [set of
CC0-licensed prototype
textures](https://kenney.nl/assets/prototype-textures){.reference
.external}.
:::

There are two ways to apply a material to a CSG node:

- Applying it to a CSGCombiner3D node as a material override (**Geometry
  \> Material Override** in the Inspector). This will affect its
  children automatically, but will make it impossible to change the
  material in individual children.
- Applying a material to individual nodes (**Material** in the
  Inspector). This way, each CSG node can have its own appearance.
  Subtractive CSG nodes will apply their material to the nodes they\'re
  \"digging\" into.

To apply triplanar mapping to a CSG node, select it, go to the
Inspector, click the **\[empty\]** text next to **Material Override**
(or **Material** for individual CSG nodes). Choose **New
StandardMaterial3D**. Click the newly created material\'s icon to edit
it. Unfold the **Albedo** section and load a texture into the
**Texture** property. Now, unfold the **Uv1** section and check
**Triplanar**. You can change the texture offset and scale on each axis
by playing with the **Scale** and **Offset** properties just above.
Higher values in the **Scale** property will cause the texture to repeat
more often.

::: {.admonition .tip}
Tip

You can copy a StandardMaterial3D to reuse it across CSG nodes. To do
so, click the dropdown arrow next to a material property in the
Inspector and choose **Copy**. To paste it, select the node you\'d like
to apply the material onto, click the dropdown arrow next to its
material property then choose **Paste**.
:::
:::::

:::: {#converting-to-meshinstance3d .section}
[]{#doc-csg-tools-converting-to-mesh-instance-3d}

## Converting to MeshInstance3D

Since Godot 4.4, you can convert a CSG node and its children to a
:ref:\`class_MeshInstance3D\` node.

This has several benefits:

- Bake lightmaps, since UV2 can be generated on a MeshInstance3D.
- Bake occlusion culling, since the occlusion culling bake process only
  takes MeshInstance3D into account.
- Faster loading times, since the CSG mesh no longer needs to be rebuilt
  when the scene loads.
- Better performance when updating the node\'s transform if using the
  mesh within another CSG node.

To convert a CSG node to a MeshInstance3D node, select it, then choose
**CSG \> Bake Mesh Instance** in the toolbar. The MeshInstance3D node
will be created as a sibling. Note that the CSG node that was used for
baking is **not** hidden automatically, so remember to hide it to
prevent its geometry from overlapping with the newly created
MeshInstance3D.

You can also create a trimesh collision shape using **CSG \> Bake
Collision Shape**. The generated :ref:\`class_CollisionShape3D\` node
must be a child of a :ref:\`class_StaticBody3D\` or
:ref:\`class_AnimatableBody3D\` node to be effective.

::: {.admonition .tip}
Tip

Remember to keep the original CSG node in the scene tree, so that you
can perform changes to the geometry later if needed. To make changes to
the geometry, remove the MeshInstance3D node and make the root CSG node
visible again.
:::
::::

::: {#exporting-as-gltf .section}
## Exporting as glTF

It can be useful to block out a level using CSG, then export it as a 3d
model, to import into 3D modeling software. You can do this by selecting
**Scene \> Export As\... \> glTF 2.0 Scene**.

![](../tutorials/img/export_as_gltf.webp)
:::
::::::::::::::::::::::::
:::::::::::::::::::::::::
