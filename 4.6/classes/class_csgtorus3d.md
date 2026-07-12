:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#csgtorus3d .section}
[]{#class-csgtorus3d}

# CSGTorus3D

**Inherits:** :ref:\`CSGPrimitive3D\<class_CSGPrimitive3D\>\` **\<**
:ref:\`CSGShape3D\<class_CSGShape3D\>\` **\<**
:ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A CSG Torus shape.

::: {#description .classref-introduction-group .section}
## Description

This node allows you to create a torus for use with the CSG system.

**Note:** CSG nodes are intended to be used for level prototyping.
Creating CSG nodes has a significant CPU cost compared to creating a
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\` with a
:ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\`. Moving a CSG node within
another CSG node also has a significant CPU cost, so it should be
avoided during gameplay.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Prototyping levels with CSG \<../tutorials/3d/csg_tools\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ----------------------------------------------------------------- ----------------------------
  :ref:\`float\<class_float\>\`         :ref:\`inner_radius\<class_CSGTorus3D_property_inner_radius\>\`   `0.5`{.docutils .literal}
  :ref:\`Material\<class_Material\>\`   :ref:\`material\<class_CSGTorus3D_property_material\>\`            
  :ref:\`float\<class_float\>\`         :ref:\`outer_radius\<class_CSGTorus3D_property_outer_radius\>\`   `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`ring_sides\<class_CSGTorus3D_property_ring_sides\>\`       `6`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`sides\<class_CSGTorus3D_property_sides\>\`                 `8`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`           :ref:\`smooth_faces\<class_CSGTorus3D_property_smooth_faces\>\`   `true`{.docutils .literal}
  ------------------------------------- ----------------------------------------------------------------- ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **inner_radius** = `0.5`{.docutils
.literal} :ref:\`🔗\<class_CSGTorus3D_property_inner_radius\>\`

- \|void\| **set_inner_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_inner_radius**()

The inner radius of the torus.

------------------------------------------------------------------------

:ref:\`Material\<class_Material\>\` **material**
:ref:\`🔗\<class_CSGTorus3D_property_material\>\`

- \|void\| **set_material**(value: :ref:\`Material\<class_Material\>\`)
- :ref:\`Material\<class_Material\>\` **get_material**()

The material used to render the torus.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **outer_radius** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_CSGTorus3D_property_outer_radius\>\`

- \|void\| **set_outer_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_outer_radius**()

The outer radius of the torus.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **ring_sides** = `6`{.docutils .literal}
:ref:\`🔗\<class_CSGTorus3D_property_ring_sides\>\`

- \|void\| **set_ring_sides**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_ring_sides**()

The number of edges each ring of the torus is constructed of.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **sides** = `8`{.docutils .literal}
:ref:\`🔗\<class_CSGTorus3D_property_sides\>\`

- \|void\| **set_sides**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sides**()

The number of slices the torus is constructed of.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **smooth_faces** = `true`{.docutils
.literal} :ref:\`🔗\<class_CSGTorus3D_property_smooth_faces\>\`

- \|void\| **set_smooth_faces**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_smooth_faces**()

If `true`{.docutils .literal} the normals of the torus are set to give a
smooth effect making the torus seem rounded. If `false`{.docutils
.literal} the torus will have a flat shaded look.
:::
:::::::
::::::::
