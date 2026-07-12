::::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::::: {#gltfskeleton .section}
[]{#class-gltfskeleton}

# GLTFSkeleton

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

::: {.contribute .docutils .container}
There is currently no description for this class. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- ------------------------------------------------------- ------------------------------------------
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`joints\<class_GLTFSkeleton_property_joints\>\`   `PackedInt32Array()`{.docutils .literal}
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`   :ref:\`roots\<class_GLTFSkeleton_property_roots\>\`     `PackedInt32Array()`{.docutils .literal}
  ----------------------------------------------------- ------------------------------------------------------- ------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------ ---------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`BoneAttachment3D\<class_BoneAttachment3D\>\`                :ref:\`get_bone_attachment\<class_GLTFSkeleton_method_get_bone_attachment\>\`(idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                          :ref:\`get_bone_attachment_count\<class_GLTFSkeleton_method_get_bone_attachment_count\>\`()
  :ref:\`Dictionary\<class_Dictionary\>\`                            :ref:\`get_godot_bone_node\<class_GLTFSkeleton_method_get_godot_bone_node\>\`()
  :ref:\`Skeleton3D\<class_Skeleton3D\>\`                            :ref:\`get_godot_skeleton\<class_GLTFSkeleton_method_get_godot_skeleton\>\`()
  :ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\]   :ref:\`get_unique_names\<class_GLTFSkeleton_method_get_unique_names\>\`()
  \|void\|                                                           :ref:\`set_godot_bone_node\<class_GLTFSkeleton_method_set_godot_bone_node\>\`(godot_bone_node: :ref:\`Dictionary\<class_Dictionary\>\`)
  \|void\|                                                           :ref:\`set_unique_names\<class_GLTFSkeleton_method_set_unique_names\>\`(unique_names: :ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\])
  ------------------------------------------------------------------ ---------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **joints** =
`PackedInt32Array()`{.docutils .literal}
:ref:\`🔗\<class_GLTFSkeleton_property_joints\>\`

- \|void\| **set_joints**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **get_joints**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **roots** =
`PackedInt32Array()`{.docutils .literal}
:ref:\`🔗\<class_GLTFSkeleton_property_roots\>\`

- \|void\| **set_roots**(value:
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
- :ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **get_roots**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` for more details.
:::::

------------------------------------------------------------------------

:::::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`BoneAttachment3D\<class_BoneAttachment3D\>\`
**get_bone_attachment**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_GLTFSkeleton_method_get_bone_attachment\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_bone_attachment_count**()
:ref:\`🔗\<class_GLTFSkeleton_method_get_bone_attachment_count\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_godot_bone_node**()
:ref:\`🔗\<class_GLTFSkeleton_method_get_godot_bone_node\>\`

Returns a :ref:\`Dictionary\<class_Dictionary\>\` that maps skeleton
bone indices to the indices of glTF nodes. This property is unused
during import, and only set during export. In a glTF file, a bone is a
node, so Godot converts skeleton bones to glTF nodes.

------------------------------------------------------------------------

:ref:\`Skeleton3D\<class_Skeleton3D\>\` **get_godot_skeleton**()
:ref:\`🔗\<class_GLTFSkeleton_method_get_godot_skeleton\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\]
**get_unique_names**()
:ref:\`🔗\<class_GLTFSkeleton_method_get_unique_names\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **set_godot_bone_node**(godot_bone_node:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_GLTFSkeleton_method_set_godot_bone_node\>\`

Sets a :ref:\`Dictionary\<class_Dictionary\>\` that maps skeleton bone
indices to the indices of glTF nodes. This property is unused during
import, and only set during export. In a glTF file, a bone is a node, so
Godot converts skeleton bones to glTF nodes.

------------------------------------------------------------------------

\|void\| **set_unique_names**(unique_names:
:ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\])
:ref:\`🔗\<class_GLTFSkeleton_method_set_unique_names\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::::::
::::::::::::::::
:::::::::::::::::
