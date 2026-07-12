github_url
:   hide

# GLTFSkeleton {#class_GLTFSkeleton}

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

::: {.container .contribute}
There is currently no description for this class. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

## Tutorials

- [Runtime file loading and saving](tutorials/io/runtime_file_loading_and_saving.md)

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_GLTFSkeleton_property_joints}
:::

[PackedInt32Array](#class_PackedInt32Array) **joints** = `PackedInt32Array()` [🔗](#class_GLTFSkeleton_property_joints)

- void (No return value.) **set_joints**(value: [PackedInt32Array](#class_PackedInt32Array))
- [PackedInt32Array](#class_PackedInt32Array) **get_joints**()

::: {.container .contribute}
There is currently no description for this property. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedInt32Array](#class_PackedInt32Array) for more details.

------------------------------------------------------------------------

::: {#class_GLTFSkeleton_property_roots}
:::

[PackedInt32Array](#class_PackedInt32Array) **roots** = `PackedInt32Array()` [🔗](#class_GLTFSkeleton_property_roots)

- void (No return value.) **set_roots**(value: [PackedInt32Array](#class_PackedInt32Array))
- [PackedInt32Array](#class_PackedInt32Array) **get_roots**()

::: {.container .contribute}
There is currently no description for this property. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedInt32Array](#class_PackedInt32Array) for more details.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_GLTFSkeleton_method_get_bone_attachment}
:::

[BoneAttachment3D](#class_BoneAttachment3D) **get_bone_attachment**(idx: [int](#class_int)) [🔗](#class_GLTFSkeleton_method_get_bone_attachment)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_GLTFSkeleton_method_get_bone_attachment_count}
:::

[int](#class_int) **get_bone_attachment_count**() [🔗](#class_GLTFSkeleton_method_get_bone_attachment_count)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_GLTFSkeleton_method_get_godot_bone_node}
:::

[Dictionary](#class_Dictionary) **get_godot_bone_node**() [🔗](#class_GLTFSkeleton_method_get_godot_bone_node)

Returns a [Dictionary](#class_Dictionary) that maps skeleton bone indices to the indices of glTF nodes. This property is unused during import, and only set during export. In a glTF file, a bone is a node, so Godot converts skeleton bones to glTF nodes.

------------------------------------------------------------------------

::: {#class_GLTFSkeleton_method_get_godot_skeleton}
:::

[Skeleton3D](#class_Skeleton3D) **get_godot_skeleton**() [🔗](#class_GLTFSkeleton_method_get_godot_skeleton)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_GLTFSkeleton_method_get_unique_names}
:::

[Array](#class_Array)\[[String](#class_String)\] **get_unique_names**() [🔗](#class_GLTFSkeleton_method_get_unique_names)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_GLTFSkeleton_method_set_godot_bone_node}
:::

void (No return value.) **set_godot_bone_node**(godot_bone_node: [Dictionary](#class_Dictionary)) [🔗](#class_GLTFSkeleton_method_set_godot_bone_node)

Sets a [Dictionary](#class_Dictionary) that maps skeleton bone indices to the indices of glTF nodes. This property is unused during import, and only set during export. In a glTF file, a bone is a node, so Godot converts skeleton bones to glTF nodes.

------------------------------------------------------------------------

::: {#class_GLTFSkeleton_method_set_unique_names}
:::

void (No return value.) **set_unique_names**(unique_names: [Array](#class_Array)\[[String](#class_String)\]) [🔗](#class_GLTFSkeleton_method_set_unique_names)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::
