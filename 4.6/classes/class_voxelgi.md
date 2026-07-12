::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#voxelgi .section}
[]{#class-voxelgi}

# VoxelGI

**Inherits:** :ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Real-time global illumination (GI) probe.

::: {#description .classref-introduction-group .section}
## Description

**VoxelGI**s are used to provide high-quality real-time indirect light
and reflections to scenes. They precompute the effect of objects that
emit light and the effect of static geometry to simulate the behavior of
complex light in real-time. **VoxelGI**s need to be baked before having
a visible effect. However, once baked, dynamic objects will receive
light from them. Furthermore, lights can be fully dynamic or baked.

**Note:** **VoxelGI** is only supported in the Forward+ rendering
method, not Mobile or Compatibility.

**Procedural generation:** **VoxelGI** can be baked in an exported
project, which makes it suitable for procedurally generated or
user-built levels as long as all the geometry is generated in advance.
For games where geometry is generated at any time during gameplay, SDFGI
is more suitable (see
:ref:\`Environment.sdfgi_enabled\<class_Environment_property_sdfgi_enabled\>\`).

**Performance:** **VoxelGI** is relatively demanding on the GPU and is
not suited to low-end hardware such as integrated graphics (consider
:ref:\`LightmapGI\<class_LightmapGI\>\` instead). To improve
performance, adjust
:ref:\`ProjectSettings.rendering/global_illumination/voxel_gi/quality\<class_ProjectSettings_property_rendering/global_illumination/voxel_gi/quality\>\`
and enable
:ref:\`ProjectSettings.rendering/global_illumination/gi/use_half_resolution\<class_ProjectSettings_property_rendering/global_illumination/gi/use_half_resolution\>\`
in the Project Settings. To provide a fallback for low-end hardware,
consider adding an option to disable **VoxelGI** in your project\'s
options menus. A **VoxelGI** node can be disabled by hiding it.

**Note:** Meshes should have sufficiently thick walls to avoid light
leaks (avoid one-sided walls). For interior levels, enclose your level
geometry in a sufficiently large box and bridge the loops to close the
mesh. To further prevent light leaks, you can also strategically place
temporary :ref:\`MeshInstance3D\<class_MeshInstance3D\>\` nodes with
their
:ref:\`GeometryInstance3D.gi_mode\<class_GeometryInstance3D_property_gi_mode\>\`
set to
:ref:\`GeometryInstance3D.GI_MODE_STATIC\<class_GeometryInstance3D_constant_GI_MODE_STATIC\>\`.
These temporary nodes can then be hidden after baking the **VoxelGI**
node.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Voxel global illumination
  \<../tutorials/3d/global_illumination/using_voxel_gi\>\`
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- ------------------------------------------------------------------------ -------------------------------------------
  :ref:\`CameraAttributes\<class_CameraAttributes\>\`   :ref:\`camera_attributes\<class_VoxelGI_property_camera_attributes\>\`    
  :ref:\`VoxelGIData\<class_VoxelGIData\>\`             :ref:\`data\<class_VoxelGI_property_data\>\`                              
  :ref:\`Vector3\<class_Vector3\>\`                     :ref:\`size\<class_VoxelGI_property_size\>\`                             `Vector3(20, 20, 20)`{.docutils .literal}
  :ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\`                :ref:\`subdiv\<class_VoxelGI_property_subdiv\>\`                         `1`{.docutils .literal}
  ----------------------------------------------------- ------------------------------------------------------------------------ -------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- -----------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`bake\<class_VoxelGI_method_bake\>\`(from_node: :ref:\`Node\<class_Node\>\` = null, create_visual_debug: :ref:\`bool\<class_bool\>\` = false)
  \|void\|   :ref:\`debug_bake\<class_VoxelGI_method_debug_bake\>\`()
  ---------- -----------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Subdiv**: :ref:\`🔗\<enum_VoxelGI_Subdiv\>\`

:ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\` **SUBDIV_64** = `0`{.docutils
.literal}

Use 64 subdivisions. This is the lowest quality setting, but the
fastest. Use it if you can, but especially use it on lower-end hardware.

:ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\` **SUBDIV_128** = `1`{.docutils
.literal}

Use 128 subdivisions. This is the default quality setting.

:ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\` **SUBDIV_256** = `2`{.docutils
.literal}

Use 256 subdivisions.

:ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\` **SUBDIV_512** = `3`{.docutils
.literal}

Use 512 subdivisions. This is the highest quality setting, but the
slowest. On lower-end hardware, this could cause the GPU to stall.

:ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\` **SUBDIV_MAX** = `4`{.docutils
.literal}

Represents the size of the :ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`CameraAttributes\<class_CameraAttributes\>\`
**camera_attributes**
:ref:\`🔗\<class_VoxelGI_property_camera_attributes\>\`

- \|void\| **set_camera_attributes**(value:
  :ref:\`CameraAttributes\<class_CameraAttributes\>\`)
- :ref:\`CameraAttributes\<class_CameraAttributes\>\`
  **get_camera_attributes**()

The :ref:\`CameraAttributes\<class_CameraAttributes\>\` resource that
specifies exposure levels to bake at. Auto-exposure and non exposure
properties will be ignored. Exposure settings should be used to reduce
the dynamic range present when baking. If exposure is too high, the
**VoxelGI** will have banding artifacts or may have over-exposure
artifacts.

------------------------------------------------------------------------

:ref:\`VoxelGIData\<class_VoxelGIData\>\` **data**
:ref:\`🔗\<class_VoxelGI_property_data\>\`

- \|void\| **set_probe_data**(value:
  :ref:\`VoxelGIData\<class_VoxelGIData\>\`)
- :ref:\`VoxelGIData\<class_VoxelGIData\>\` **get_probe_data**()

The :ref:\`VoxelGIData\<class_VoxelGIData\>\` resource that holds the
data for this **VoxelGI**.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(20, 20, 20)`{.docutils .literal}
:ref:\`🔗\<class_VoxelGI_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

The size of the area covered by the **VoxelGI**. This must be
`1.0`{.docutils .literal} or greater on each axis.

**Note:** If you make the size larger without increasing the number of
subdivisions with :ref:\`subdiv\<class_VoxelGI_property_subdiv\>\`, the
size of each cell will increase and result in less detailed lighting.

------------------------------------------------------------------------

:ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\` **subdiv** = `1`{.docutils
.literal} :ref:\`🔗\<class_VoxelGI_property_subdiv\>\`

- \|void\| **set_subdiv**(value: :ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\`)
- :ref:\`Subdiv\<enum_VoxelGI_Subdiv\>\` **get_subdiv**()

Number of times to subdivide the grid that the **VoxelGI** operates on.
A higher number results in finer detail and thus higher visual quality,
while lower numbers result in better performance.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **bake**(from_node: :ref:\`Node\<class_Node\>\` = null,
create_visual_debug: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_VoxelGI_method_bake\>\`

Bakes the effect from all
:ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\`s marked with
:ref:\`GeometryInstance3D.GI_MODE_STATIC\<class_GeometryInstance3D_constant_GI_MODE_STATIC\>\`
and :ref:\`Light3D\<class_Light3D\>\`s marked with either
:ref:\`Light3D.BAKE_STATIC\<class_Light3D_constant_BAKE_STATIC\>\` or
:ref:\`Light3D.BAKE_DYNAMIC\<class_Light3D_constant_BAKE_DYNAMIC\>\`. If
`create_visual_debug`{.docutils .literal} is `true`{.docutils .literal},
after baking the light, this will generate a
:ref:\`MultiMesh\<class_MultiMesh\>\` that has a cube representing each
solid cell with each cube colored to the cell\'s albedo color. This can
be used to visualize the **VoxelGI**\'s data and debug any issues that
may be occurring.

**Note:** :ref:\`bake()\<class_VoxelGI_method_bake\>\` works from the
editor and in exported projects. This makes it suitable for procedurally
generated or user-built levels. Baking a **VoxelGI** node generally
takes from 5 to 20 seconds in most scenes. Reducing
:ref:\`subdiv\<class_VoxelGI_property_subdiv\>\` can speed up baking.

**Note:** :ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\`s and
:ref:\`Light3D\<class_Light3D\>\`s must be fully ready before
:ref:\`bake()\<class_VoxelGI_method_bake\>\` is called. If you are
procedurally creating those and some meshes or lights are missing from
your baked **VoxelGI**, use [`call_deferred("bake")`{.docutils
.literal}](.pre) instead of calling
:ref:\`bake()\<class_VoxelGI_method_bake\>\` directly.

------------------------------------------------------------------------

\|void\| **debug_bake**() :ref:\`🔗\<class_VoxelGI_method_debug_bake\>\`

Calls :ref:\`bake()\<class_VoxelGI_method_bake\>\` with
`create_visual_debug`{.docutils .literal} enabled.
:::
::::::::::
:::::::::::
