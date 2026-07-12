:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#csgcylinder3d .section}
[]{#class-csgcylinder3d}

# CSGCylinder3D

**Inherits:** :ref:\`CSGPrimitive3D\<class_CSGPrimitive3D\>\` **\<**
:ref:\`CSGShape3D\<class_CSGShape3D\>\` **\<**
:ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A CSG Cylinder shape.

::: {#description .classref-introduction-group .section}
## Description

This node allows you to create a cylinder (or cone) for use with the CSG
system.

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

  ------------------------------------- -------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`           :ref:\`cone\<class_CSGCylinder3D_property_cone\>\`                   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`         :ref:\`height\<class_CSGCylinder3D_property_height\>\`               `2.0`{.docutils .literal}
  :ref:\`Material\<class_Material\>\`   :ref:\`material\<class_CSGCylinder3D_property_material\>\`            
  :ref:\`float\<class_float\>\`         :ref:\`radius\<class_CSGCylinder3D_property_radius\>\`               `0.5`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`sides\<class_CSGCylinder3D_property_sides\>\`                 `8`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`           :ref:\`smooth_faces\<class_CSGCylinder3D_property_smooth_faces\>\`   `true`{.docutils .literal}
  ------------------------------------- -------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **cone** = `false`{.docutils .literal}
:ref:\`🔗\<class_CSGCylinder3D_property_cone\>\`

- \|void\| **set_cone**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_cone**()

If `true`{.docutils .literal} a cone is created, the
:ref:\`radius\<class_CSGCylinder3D_property_radius\>\` will only apply
to one side.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **height** = `2.0`{.docutils .literal}
:ref:\`🔗\<class_CSGCylinder3D_property_height\>\`

- \|void\| **set_height**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height**()

The height of the cylinder.

------------------------------------------------------------------------

:ref:\`Material\<class_Material\>\` **material**
:ref:\`🔗\<class_CSGCylinder3D_property_material\>\`

- \|void\| **set_material**(value: :ref:\`Material\<class_Material\>\`)
- :ref:\`Material\<class_Material\>\` **get_material**()

The material used to render the cylinder.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_CSGCylinder3D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The radius of the cylinder.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **sides** = `8`{.docutils .literal}
:ref:\`🔗\<class_CSGCylinder3D_property_sides\>\`

- \|void\| **set_sides**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sides**()

The number of sides of the cylinder, the higher this number the more
detail there will be in the cylinder.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **smooth_faces** = `true`{.docutils
.literal} :ref:\`🔗\<class_CSGCylinder3D_property_smooth_faces\>\`

- \|void\| **set_smooth_faces**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_smooth_faces**()

If `true`{.docutils .literal} the normals of the cylinder are set to
give a smooth effect making the cylinder seem rounded. If
`false`{.docutils .literal} the cylinder will have a flat shaded look.
:::
:::::::
::::::::
