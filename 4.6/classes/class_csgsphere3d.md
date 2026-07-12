:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#csgsphere3d .section}
[]{#class-csgsphere3d}

# CSGSphere3D

**Inherits:** :ref:\`CSGPrimitive3D\<class_CSGPrimitive3D\>\` **\<**
:ref:\`CSGShape3D\<class_CSGShape3D\>\` **\<**
:ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A CSG Sphere shape.

::: {#description .classref-introduction-group .section}
## Description

This node allows you to create a sphere for use with the CSG system.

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

  ------------------------------------- ------------------------------------------------------------------------ ----------------------------
  :ref:\`Material\<class_Material\>\`   :ref:\`material\<class_CSGSphere3D_property_material\>\`                  
  :ref:\`int\<class_int\>\`             :ref:\`radial_segments\<class_CSGSphere3D_property_radial_segments\>\`   `12`{.docutils .literal}
  :ref:\`float\<class_float\>\`         :ref:\`radius\<class_CSGSphere3D_property_radius\>\`                     `0.5`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`rings\<class_CSGSphere3D_property_rings\>\`                       `6`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`           :ref:\`smooth_faces\<class_CSGSphere3D_property_smooth_faces\>\`         `true`{.docutils .literal}
  ------------------------------------- ------------------------------------------------------------------------ ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Material\<class_Material\>\` **material**
:ref:\`🔗\<class_CSGSphere3D_property_material\>\`

- \|void\| **set_material**(value: :ref:\`Material\<class_Material\>\`)
- :ref:\`Material\<class_Material\>\` **get_material**()

The material used to render the sphere.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **radial_segments** = `12`{.docutils .literal}
:ref:\`🔗\<class_CSGSphere3D_property_radial_segments\>\`

- \|void\| **set_radial_segments**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_radial_segments**()

Number of vertical slices for the sphere.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radius** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_CSGSphere3D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

Radius of the sphere.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rings** = `6`{.docutils .literal}
:ref:\`🔗\<class_CSGSphere3D_property_rings\>\`

- \|void\| **set_rings**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_rings**()

Number of horizontal slices for the sphere.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **smooth_faces** = `true`{.docutils
.literal} :ref:\`🔗\<class_CSGSphere3D_property_smooth_faces\>\`

- \|void\| **set_smooth_faces**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_smooth_faces**()

If `true`{.docutils .literal} the normals of the sphere are set to give
a smooth effect making the sphere seem rounded. If `false`{.docutils
.literal} the sphere will have a flat shaded look.
:::
:::::::
::::::::
