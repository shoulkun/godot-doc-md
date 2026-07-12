:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#resourceimporterobj .section}
[]{#class-resourceimporterobj}

# ResourceImporterOBJ

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Imports an OBJ 3D model as an independent :ref:\`Mesh\<class_Mesh\>\` or
scene.

::: {#description .classref-introduction-group .section}
## Description

Unlike :ref:\`ResourceImporterScene\<class_ResourceImporterScene\>\`,
**ResourceImporterOBJ** will import a single :ref:\`Mesh\<class_Mesh\>\`
resource by default instead of importing a
:ref:\`PackedScene\<class_PackedScene\>\`. This makes it easier to use
the :ref:\`Mesh\<class_Mesh\>\` resource in nodes that expect direct
:ref:\`Mesh\<class_Mesh\>\` resources, such as
:ref:\`GridMap\<class_GridMap\>\`,
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` or
:ref:\`CPUParticles3D\<class_CPUParticles3D\>\`. Note that it is still
possible to save mesh resources from 3D scenes using the **Advanced
Import Settings** dialog, regardless of the source format.

See also :ref:\`ResourceImporterScene\<class_ResourceImporterScene\>\`,
which is used for more advanced 3D formats such as glTF.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Importing 3D scenes
  \<../tutorials/assets_pipeline/importing_3d_scenes/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------------------------------------------------------ ----------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`force_disable_mesh_compression\<class_ResourceImporterOBJ_property_force_disable_mesh_compression\>\`       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`generate_lightmap_uv2\<class_ResourceImporterOBJ_property_generate_lightmap_uv2\>\`                         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`       :ref:\`generate_lightmap_uv2_texel_size\<class_ResourceImporterOBJ_property_generate_lightmap_uv2_texel_size\>\`   `0.2`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`generate_lods\<class_ResourceImporterOBJ_property_generate_lods\>\`                                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`generate_shadow_mesh\<class_ResourceImporterOBJ_property_generate_shadow_mesh\>\`                           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`generate_tangents\<class_ResourceImporterOBJ_property_generate_tangents\>\`                                 `true`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`offset_mesh\<class_ResourceImporterOBJ_property_offset_mesh\>\`                                             `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`scale_mesh\<class_ResourceImporterOBJ_property_scale_mesh\>\`                                               `Vector3(1, 1, 1)`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------ ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **force_disable_mesh_compression** =
`false`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterOBJ_property_force_disable_mesh_compression\>\`

If `true`{.docutils .literal}, mesh compression will not be used.
Consider enabling if you notice blocky artifacts in your mesh normals or
UVs, or if you have meshes that are larger than a few thousand meters in
each direction.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **generate_lightmap_uv2** =
`false`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterOBJ_property_generate_lightmap_uv2\>\`

If `true`{.docutils .literal}, generates UV2 on import for
:ref:\`LightmapGI\<class_LightmapGI\>\` baking.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **generate_lightmap_uv2_texel_size** =
`0.2`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterOBJ_property_generate_lightmap_uv2_texel_size\>\`

Controls the size of each texel on the baked lightmap. A smaller value
results in more precise lightmaps, at the cost of larger lightmap sizes
and longer bake times.

**Note:** Only effective if
:ref:\`generate_lightmap_uv2\<class_ResourceImporterOBJ_property_generate_lightmap_uv2\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **generate_lods** = `true`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterOBJ_property_generate_lods\>\`

If `true`{.docutils .literal}, generates lower detail variants of the
mesh which will be displayed in the distance to improve rendering
performance. Not all meshes benefit from LOD, especially if they are
never rendered from far away. Disabling this can reduce output file size
and speed up importing. See [Mesh level of detail
(LOD)](../tutorials/3d/mesh_lod.html#doc-mesh-lod){.reference .external}
for more information.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **generate_shadow_mesh** = `true`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterOBJ_property_generate_shadow_mesh\>\`

If `true`{.docutils .literal}, enables the generation of shadow meshes
on import. This optimizes shadow rendering without reducing quality by
welding vertices together when possible. This in turn reduces the memory
bandwidth required to render shadows. Shadow mesh generation currently
doesn\'t support using a lower detail level than the source mesh (but
shadow rendering will make use of LODs when relevant).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **generate_tangents** = `true`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterOBJ_property_generate_tangents\>\`

If `true`{.docutils .literal}, generate vertex tangents using
[Mikktspace](http://www.mikktspace.com/){.reference .external} if the
source mesh doesn\'t have tangent data. When possible, it\'s recommended
to let the 3D modeling software generate tangents on export instead on
relying on this option. Tangents are required for correct display of
normal and height maps, along with any material/shader features that
require tangents.

If you don\'t need material features that require tangents, disabling
this can reduce output file size and speed up importing if the source 3D
file doesn\'t contain tangents.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **offset_mesh** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterOBJ_property_offset_mesh\>\`

Offsets the mesh\'s data by the specified value. This can be used to
work around misaligned meshes without having to modify the source file.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **scale_mesh** =
`Vector3(1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterOBJ_property_scale_mesh\>\`

Scales the mesh\'s data by the specified value. This can be used to work
around misscaled meshes without having to modify the source file.
:::
:::::::
::::::::
