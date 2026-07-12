:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#meshconvexdecompositionsettings .section}
[]{#class-meshconvexdecompositionsettings}

# MeshConvexDecompositionSettings

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Parameters to be used with a :ref:\`Mesh\<class_Mesh\>\` convex
decomposition operation.

::: {#description .classref-introduction-group .section}
## Description

Parameters to be used with a :ref:\`Mesh\<class_Mesh\>\` convex
decomposition operation.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------ ------------------------------
  :ref:\`bool\<class_bool\>\`                                  :ref:\`convex_hull_approximation\<class_MeshConvexDecompositionSettings_property_convex_hull_approximation\>\`                 `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`convex_hull_downsampling\<class_MeshConvexDecompositionSettings_property_convex_hull_downsampling\>\`                   `4`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                :ref:\`max_concavity\<class_MeshConvexDecompositionSettings_property_max_concavity\>\`                                         `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`max_convex_hulls\<class_MeshConvexDecompositionSettings_property_max_convex_hulls\>\`                                   `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`max_num_vertices_per_convex_hull\<class_MeshConvexDecompositionSettings_property_max_num_vertices_per_convex_hull\>\`   `32`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                :ref:\`min_volume_per_convex_hull\<class_MeshConvexDecompositionSettings_property_min_volume_per_convex_hull\>\`               `0.0001`{.docutils .literal}
  :ref:\`Mode\<enum_MeshConvexDecompositionSettings_Mode\>\`   :ref:\`mode\<class_MeshConvexDecompositionSettings_property_mode\>\`                                                           `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                  :ref:\`normalize_mesh\<class_MeshConvexDecompositionSettings_property_normalize_mesh\>\`                                       `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`plane_downsampling\<class_MeshConvexDecompositionSettings_property_plane_downsampling\>\`                               `4`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                  :ref:\`project_hull_vertices\<class_MeshConvexDecompositionSettings_property_project_hull_vertices\>\`                         `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`resolution\<class_MeshConvexDecompositionSettings_property_resolution\>\`                                               `10000`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                :ref:\`revolution_axes_clipping_bias\<class_MeshConvexDecompositionSettings_property_revolution_axes_clipping_bias\>\`         `0.05`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                :ref:\`symmetry_planes_clipping_bias\<class_MeshConvexDecompositionSettings_property_symmetry_planes_clipping_bias\>\`         `0.05`{.docutils .literal}
  ------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------ ------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Mode**: :ref:\`🔗\<enum_MeshConvexDecompositionSettings_Mode\>\`

:ref:\`Mode\<enum_MeshConvexDecompositionSettings_Mode\>\`
**CONVEX_DECOMPOSITION_MODE_VOXEL** = `0`{.docutils .literal}

Constant for voxel-based approximate convex decomposition.

:ref:\`Mode\<enum_MeshConvexDecompositionSettings_Mode\>\`
**CONVEX_DECOMPOSITION_MODE_TETRAHEDRON** = `1`{.docutils .literal}

Constant for tetrahedron-based approximate convex decomposition.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **convex_hull_approximation** =
`true`{.docutils .literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_convex_hull_approximation\>\`

- \|void\| **set_convex_hull_approximation**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_convex_hull_approximation**()

If `true`{.docutils .literal}, uses approximation for computing convex
hulls.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **convex_hull_downsampling** = `4`{.docutils
.literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_convex_hull_downsampling\>\`

- \|void\| **set_convex_hull_downsampling**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_convex_hull_downsampling**()

Controls the precision of the convex-hull generation process during the
clipping plane selection stage. Ranges from `1`{.docutils .literal} to
`16`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **max_concavity** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_max_concavity\>\`

- \|void\| **set_max_concavity**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_max_concavity**()

Maximum concavity. Ranges from `0.0`{.docutils .literal} to
`1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_convex_hulls** = `1`{.docutils .literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_max_convex_hulls\>\`

- \|void\| **set_max_convex_hulls**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_convex_hulls**()

The maximum number of convex hulls to produce from the merge operation.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_num_vertices_per_convex_hull** =
`32`{.docutils .literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_max_num_vertices_per_convex_hull\>\`

- \|void\| **set_max_num_vertices_per_convex_hull**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_num_vertices_per_convex_hull**()

Controls the maximum number of triangles per convex-hull. Ranges from
`4`{.docutils .literal} to `1024`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **min_volume_per_convex_hull** =
`0.0001`{.docutils .literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_min_volume_per_convex_hull\>\`

- \|void\| **set_min_volume_per_convex_hull**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_min_volume_per_convex_hull**()

Controls the adaptive sampling of the generated convex-hulls. Ranges
from `0.0`{.docutils .literal} to `0.01`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Mode\<enum_MeshConvexDecompositionSettings_Mode\>\` **mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_mode\>\`

- \|void\| **set_mode**(value:
  :ref:\`Mode\<enum_MeshConvexDecompositionSettings_Mode\>\`)
- :ref:\`Mode\<enum_MeshConvexDecompositionSettings_Mode\>\`
  **get_mode**()

Mode for the approximate convex decomposition.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **normalize_mesh** = `false`{.docutils
.literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_normalize_mesh\>\`

- \|void\| **set_normalize_mesh**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_normalize_mesh**()

If `true`{.docutils .literal}, normalizes the mesh before applying the
convex decomposition.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **plane_downsampling** = `4`{.docutils
.literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_plane_downsampling\>\`

- \|void\| **set_plane_downsampling**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_plane_downsampling**()

Controls the granularity of the search for the \"best\" clipping plane.
Ranges from `1`{.docutils .literal} to `16`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **project_hull_vertices** = `true`{.docutils
.literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_project_hull_vertices\>\`

- \|void\| **set_project_hull_vertices**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_project_hull_vertices**()

If `true`{.docutils .literal}, projects output convex hull vertices onto
the original source mesh to increase floating-point accuracy of the
results.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **resolution** = `10000`{.docutils .literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_resolution\>\`

- \|void\| **set_resolution**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_resolution**()

Maximum number of voxels generated during the voxelization stage.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **revolution_axes_clipping_bias** =
`0.05`{.docutils .literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_revolution_axes_clipping_bias\>\`

- \|void\| **set_revolution_axes_clipping_bias**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_revolution_axes_clipping_bias**()

Controls the bias toward clipping along revolution axes. Ranges from
`0.0`{.docutils .literal} to `1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **symmetry_planes_clipping_bias** =
`0.05`{.docutils .literal}
:ref:\`🔗\<class_MeshConvexDecompositionSettings_property_symmetry_planes_clipping_bias\>\`

- \|void\| **set_symmetry_planes_clipping_bias**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_symmetry_planes_clipping_bias**()

Controls the bias toward clipping along symmetry planes. Ranges from
`0.0`{.docutils .literal} to `1.0`{.docutils .literal}.
:::
:::::::
::::::::
