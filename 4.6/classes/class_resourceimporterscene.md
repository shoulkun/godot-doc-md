:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#resourceimporterscene .section}
[]{#class-resourceimporterscene}

# ResourceImporterScene

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Imports a glTF, FBX, COLLADA, or Blender 3D scene.

::: {#description .classref-introduction-group .section}
## Description

See also :ref:\`ResourceImporterOBJ\<class_ResourceImporterOBJ\>\`,
which is used for OBJ models that can be imported as an independent
:ref:\`Mesh\<class_Mesh\>\` or a scene.

Additional options (such as extracting individual meshes or materials to
files) are available in the **Advanced Import Settings** dialog. This
dialog can be accessed by double-clicking a 3D scene in the FileSystem
dock or by selecting a 3D scene in the FileSystem dock, going to the
Import dock and choosing **Advanced**.

**Note:** **ResourceImporterScene** is *not* used for
:ref:\`PackedScene\<class_PackedScene\>\`s, such as `.tscn`{.docutils
.literal} and `.scn`{.docutils .literal} files.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Importing 3D scenes
  \<../tutorials/assets_pipeline/importing_3d_scenes/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`_subresources\<class_ResourceImporterScene_property__subresources\>\`                                        `{}`{.docutils .literal}
  :ref:\`float\<class_float\>\`             :ref:\`animation/fps\<class_ResourceImporterScene_property_animation/fps\>\`                                           `30`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`animation/import\<class_ResourceImporterScene_property_animation/import\>\`                                     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`animation/import_rest_as_RESET\<class_ResourceImporterScene_property_animation/import_rest_as_RESET\>\`         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`animation/remove_immutable_tracks\<class_ResourceImporterScene_property_animation/remove_immutable_tracks\>\`   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`animation/trimming\<class_ResourceImporterScene_property_animation/trimming\>\`                                 `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`           :ref:\`import_script/path\<class_ResourceImporterScene_property_import_script/path\>\`                                 `""`{.docutils .literal}
  :ref:\`int\<class_int\>\`                 :ref:\`materials/extract\<class_ResourceImporterScene_property_materials/extract\>\`                                   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                 :ref:\`materials/extract_format\<class_ResourceImporterScene_property_materials/extract_format\>\`                     `0`{.docutils .literal}
  :ref:\`String\<class_String\>\`           :ref:\`materials/extract_path\<class_ResourceImporterScene_property_materials/extract_path\>\`                         `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`meshes/create_shadow_meshes\<class_ResourceImporterScene_property_meshes/create_shadow_meshes\>\`               `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`meshes/ensure_tangents\<class_ResourceImporterScene_property_meshes/ensure_tangents\>\`                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`meshes/force_disable_compression\<class_ResourceImporterScene_property_meshes/force_disable_compression\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`meshes/generate_lods\<class_ResourceImporterScene_property_meshes/generate_lods\>\`                             `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                 :ref:\`meshes/light_baking\<class_ResourceImporterScene_property_meshes/light_baking\>\`                               `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`             :ref:\`meshes/lightmap_texel_size\<class_ResourceImporterScene_property_meshes/lightmap_texel_size\>\`                 `0.2`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`nodes/apply_root_scale\<class_ResourceImporterScene_property_nodes/apply_root_scale\>\`                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`nodes/import_as_skeleton_bones\<class_ResourceImporterScene_property_nodes/import_as_skeleton_bones\>\`         `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`           :ref:\`nodes/root_name\<class_ResourceImporterScene_property_nodes/root_name\>\`                                       `""`{.docutils .literal}
  :ref:\`float\<class_float\>\`             :ref:\`nodes/root_scale\<class_ResourceImporterScene_property_nodes/root_scale\>\`                                     `1.0`{.docutils .literal}
  :ref:\`Script\<class_Script\>\`           :ref:\`nodes/root_script\<class_ResourceImporterScene_property_nodes/root_script\>\`                                   `null`{.docutils .literal}
  :ref:\`String\<class_String\>\`           :ref:\`nodes/root_type\<class_ResourceImporterScene_property_nodes/root_type\>\`                                       `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`nodes/use_name_suffixes\<class_ResourceImporterScene_property_nodes/use_name_suffixes\>\`                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`nodes/use_node_type_suffixes\<class_ResourceImporterScene_property_nodes/use_node_type_suffixes\>\`             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`skins/use_named_skins\<class_ResourceImporterScene_property_skins/use_named_skins\>\`                           `true`{.docutils .literal}
  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Dictionary\<class_Dictionary\>\` **_subresources** =
`{}`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property__subresources\>\`

Contains properties for the scene\'s subresources. This is an internal
option which is not visible in the Import dock.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **animation/fps** = `30`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_animation/fps\>\`

The number of frames per second to use for baking animation curves to a
series of points with linear interpolation. It\'s recommended to
configure this value to match the value you\'re using as a baseline in
your 3D modeling software. Higher values result in more precise
animation with fast movement changes, at the cost of higher file sizes
and memory usage. Thanks to interpolation, there is usually not much
benefit in going above 30 FPS (as the animation will still appear smooth
at higher rendering framerates).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **animation/import** = `true`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_animation/import\>\`

If `true`{.docutils .literal}, import animations from the 3D scene.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **animation/import_rest_as_RESET** =
`false`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_animation/import_rest_as_RESET\>\`

If `true`{.docutils .literal}, adds an
:ref:\`Animation\<class_Animation\>\` named `RESET`{.docutils .literal},
containing the
:ref:\`Skeleton3D.get_bone_rest()\<class_Skeleton3D_method_get_bone_rest\>\`
from :ref:\`Skeleton3D\<class_Skeleton3D\>\` nodes. This can be useful
to extract an animation in the reference pose.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **animation/remove_immutable_tracks** =
`true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_animation/remove_immutable_tracks\>\`

If `true`{.docutils .literal}, remove animation tracks that only contain
default values. This can reduce output file size and memory usage with
certain 3D scenes, depending on the contents of their animation tracks.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **animation/trimming** = `false`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_animation/trimming\>\`

If `true`{.docutils .literal}, trim the beginning and end of animations
if there are no keyframe changes. This can reduce output file size and
memory usage with certain 3D scenes, depending on the contents of their
animation tracks.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **import_script/path** = `""`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_import_script/path\>\`

Path to an import script, which can run code after the import process
has completed for custom processing. See [Using import scripts for
automation](../tutorials/assets_pipeline/importing_3d_scenes/import_configuration.html#using-import-scripts-for-automation){.reference
.external} for more information.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **materials/extract** = `0`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_materials/extract\>\`

Material extraction mode.

- `0 (Keep Internal)`{.docutils .literal}, materials are not extracted.
- `1 (Extract Once)`{.docutils .literal}, materials are extracted once
  and reused on subsequent import.
- `2 (Extract and Overwrite)`{.docutils .literal}, materials are
  extracted and overwritten on every import.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **materials/extract_format** = `0`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_materials/extract_format\>\`

Extracted material file format.

- `0 (Text)`{.docutils .literal}, text file format (`*.tres`{.docutils
  .literal}).
- `1 (Binary)`{.docutils .literal}, binary file format
  (`*.res`{.docutils .literal}).
- `2 (Material)`{.docutils .literal}, binary file format
  (`*.material`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **materials/extract_path** =
`""`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_materials/extract_path\>\`

Path extracted materials are saved to. If empty, source scene path is
used.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **meshes/create_shadow_meshes** =
`true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_meshes/create_shadow_meshes\>\`

If `true`{.docutils .literal}, enables the generation of shadow meshes
on import. This optimizes shadow rendering without reducing quality by
welding vertices together when possible. This in turn reduces the memory
bandwidth required to render shadows. Shadow mesh generation currently
doesn\'t support using a lower detail level than the source mesh (but
shadow rendering will make use of LODs when relevant).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **meshes/ensure_tangents** =
`true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_meshes/ensure_tangents\>\`

If `true`{.docutils .literal}, generate vertex tangents using
[Mikktspace](http://www.mikktspace.com/){.reference .external} if the
input meshes don\'t have tangent data. When possible, it\'s recommended
to let the 3D modeling software generate tangents on export instead on
relying on this option. Tangents are required for correct display of
normal and height maps, along with any material/shader features that
require tangents.

If you don\'t need material features that require tangents, disabling
this can reduce output file size and speed up importing if the source 3D
file doesn\'t contain tangents.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **meshes/force_disable_compression** =
`false`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_meshes/force_disable_compression\>\`

If `true`{.docutils .literal}, mesh compression will not be used.
Consider enabling if you notice blocky artifacts in your mesh normals or
UVs, or if you have meshes that are larger than a few thousand meters in
each direction.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **meshes/generate_lods** = `true`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_meshes/generate_lods\>\`

If `true`{.docutils .literal}, generates lower detail variants of the
mesh which will be displayed in the distance to improve rendering
performance. Not all meshes benefit from LOD, especially if they are
never rendered from far away. Disabling this can reduce output file size
and speed up importing. See [Mesh level of detail
(LOD)](../tutorials/3d/mesh_lod.html#doc-mesh-lod){.reference .external}
for more information.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **meshes/light_baking** = `1`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_meshes/light_baking\>\`

Configures the meshes\'
:ref:\`GeometryInstance3D.gi_mode\<class_GeometryInstance3D_property_gi_mode\>\`
in the 3D scene. If set to **Static Lightmaps**, sets the meshes\' GI
mode to Static and generates UV2 on import for
:ref:\`LightmapGI\<class_LightmapGI\>\` baking.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **meshes/lightmap_texel_size** =
`0.2`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_meshes/lightmap_texel_size\>\`

Controls the size of each texel on the baked lightmap. A smaller value
results in more precise lightmaps, at the cost of larger lightmap sizes
and longer bake times.

**Note:** Only effective if
:ref:\`meshes/light_baking\<class_ResourceImporterScene_property_meshes/light_baking\>\`
is set to **Static Lightmaps**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **nodes/apply_root_scale** =
`true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_nodes/apply_root_scale\>\`

If `true`{.docutils .literal},
:ref:\`nodes/root_scale\<class_ResourceImporterScene_property_nodes/root_scale\>\`
will be applied to the descendant nodes, meshes, animations, bones, etc.
This means that if you add a child node later on within the imported
scene, it won\'t be scaled. If `false`{.docutils .literal},
:ref:\`nodes/root_scale\<class_ResourceImporterScene_property_nodes/root_scale\>\`
will multiply the scale of the root node instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **nodes/import_as_skeleton_bones** =
`false`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_nodes/import_as_skeleton_bones\>\`

Treat all nodes in the imported scene as if they are bones within a
single :ref:\`Skeleton3D\<class_Skeleton3D\>\`. Can be used to guarantee
that imported animations target skeleton bones rather than nodes. May
also be used to assign the `"Root"`{.docutils .literal} bone in a
:ref:\`BoneMap\<class_BoneMap\>\`. See :doc:\`Retargeting 3D Skeletons
\<../tutorials/assets_pipeline/retargeting_3d_skeletons\>\` for more
information.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **nodes/root_name** = `""`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_nodes/root_name\>\`

Override for the root node name. If empty, the root node will use what
the scene specifies, or the file name if the scene does not specify a
root name.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **nodes/root_scale** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_nodes/root_scale\>\`

The uniform scale to use for the scene root. The default value of
`1.0`{.docutils .literal} will not perform any rescaling. See
:ref:\`nodes/apply_root_scale\<class_ResourceImporterScene_property_nodes/apply_root_scale\>\`
for details of how this scale is applied.

------------------------------------------------------------------------

:ref:\`Script\<class_Script\>\` **nodes/root_script** = `null`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_nodes/root_script\>\`

If set to a valid script, attaches the script to the root node of the
imported scene. If the type of the root node is not compatible with the
script, the root node will be replaced with a type that is compatible
with the script. This setting can also be used on other non-mesh nodes
in the scene to attach scripts to them.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **nodes/root_type** = `""`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_nodes/root_type\>\`

Override for the root node type. If empty, the root node will use what
the scene specifies, or :ref:\`Node3D\<class_Node3D\>\` if the scene
does not specify a root type. Using a node type that inherits from
:ref:\`Node3D\<class_Node3D\>\` is recommended. Otherwise, you\'ll lose
the ability to position the node directly in the 3D editor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **nodes/use_name_suffixes** =
`true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_nodes/use_name_suffixes\>\`

If `true`{.docutils .literal}, will use suffixes in the names of
imported objects such as nodes and resources to determine types and
properties, such as [`-noimp`{.docutils .literal}](.pre) to skip import
of a node or animation, [`-alpha`{.docutils .literal}](.pre) to enable
alpha transparency on a material, and [`-vcol`{.docutils
.literal}](.pre) to enable vertex colors on a material. Disabling this
makes editor-imported files more similar to the original files, and more
similar to files imported at runtime. See :doc:\`Node type customization
using name suffixes
\<../tutorials/assets_pipeline/importing_3d_scenes/node_type_customization\>\`
for more information.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **nodes/use_node_type_suffixes** =
`true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterScene_property_nodes/use_node_type_suffixes\>\`

If `true`{.docutils .literal}, will use suffixes in the node names to
determine the node type, such as [`-col`{.docutils .literal}](.pre) for
collision shapes. This is only used when
:ref:\`nodes/use_name_suffixes\<class_ResourceImporterScene_property_nodes/use_name_suffixes\>\`
is `true`{.docutils .literal}. Disabling this makes editor-imported
files more similar to the original files, and more similar to files
imported at runtime. See :doc:\`Node type customization using name
suffixes
\<../tutorials/assets_pipeline/importing_3d_scenes/node_type_customization\>\`
for more information.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **skins/use_named_skins** = `true`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterScene_property_skins/use_named_skins\>\`

If checked, use named :ref:\`Skin\<class_Skin\>\`s for animation. The
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\` node contains 3
properties of relevance here: a skeleton
:ref:\`NodePath\<class_NodePath\>\` pointing to the
:ref:\`Skeleton3D\<class_Skeleton3D\>\` node (usually `..`{.docutils
.literal}), a mesh, and a skin:

- The :ref:\`Skeleton3D\<class_Skeleton3D\>\` node contains a list of
  bones with names, their pose and rest, a name and a parent bone.
- The mesh is all of the raw vertex data needed to display a mesh. In
  terms of the mesh, it knows how vertices are weight-painted and uses
  some internal numbering often imported from 3D modeling software.
- The skin contains the information necessary to bind this mesh onto
  this Skeleton3D. For every one of the internal bone IDs chosen by the
  3D modeling software, it contains two things. Firstly, a matrix known
  as the Bind Pose Matrix, Inverse Bind Matrix, or IBM for short.
  Secondly, the :ref:\`Skin\<class_Skin\>\` contains each bone\'s name
  (if
  :ref:\`skins/use_named_skins\<class_ResourceImporterScene_property_skins/use_named_skins\>\`
  is `true`{.docutils .literal}), or the bone\'s index within the
  :ref:\`Skeleton3D\<class_Skeleton3D\>\` list (if
  :ref:\`skins/use_named_skins\<class_ResourceImporterScene_property_skins/use_named_skins\>\`
  is `false`{.docutils .literal}).

Together, this information is enough to tell Godot how to use the bone
poses in the :ref:\`Skeleton3D\<class_Skeleton3D\>\` node to render the
mesh from each :ref:\`MeshInstance3D\<class_MeshInstance3D\>\`. Note
that each :ref:\`MeshInstance3D\<class_MeshInstance3D\>\` may share
binds, as is common in models exported from Blender, or each
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\` may use a separate
:ref:\`Skin\<class_Skin\>\` object, as is common in models exported from
other tools such as Maya.
:::
:::::::
::::::::
