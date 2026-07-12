::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#bonemap .section}
[]{#class-bonemap}

# BoneMap

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Describes a mapping of bone names for retargeting
:ref:\`Skeleton3D\<class_Skeleton3D\>\` into common names defined by a
:ref:\`SkeletonProfile\<class_SkeletonProfile\>\`.

::: {#description .classref-introduction-group .section}
## Description

This class contains a dictionary that uses a list of bone names in
:ref:\`SkeletonProfile\<class_SkeletonProfile\>\` as key names.

By assigning the actual :ref:\`Skeleton3D\<class_Skeleton3D\>\` bone
name as the key value, it maps the
:ref:\`Skeleton3D\<class_Skeleton3D\>\` to the
:ref:\`SkeletonProfile\<class_SkeletonProfile\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Retargeting 3D Skeletons
  \<../tutorials/assets_pipeline/retargeting_3d_skeletons\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- ----------------------------------------------------
  :ref:\`SkeletonProfile\<class_SkeletonProfile\>\`   :ref:\`profile\<class_BoneMap_property_profile\>\`
  --------------------------------------------------- ----------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`StringName\<class_StringName\>\`   :ref:\`find_profile_bone_name\<class_BoneMap_method_find_profile_bone_name\>\`(skeleton_bone_name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`   :ref:\`get_skeleton_bone_name\<class_BoneMap_method_get_skeleton_bone_name\>\`(profile_bone_name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                  :ref:\`set_skeleton_bone_name\<class_BoneMap_method_set_skeleton_bone_name\>\`(profile_bone_name: :ref:\`StringName\<class_StringName\>\`, skeleton_bone_name: :ref:\`StringName\<class_StringName\>\`)
  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**bone_map_updated**()
:ref:\`🔗\<class_BoneMap_signal_bone_map_updated\>\`

This signal is emitted when change the key value in the **BoneMap**.
This is used to validate mapping and to update **BoneMap** editor.

------------------------------------------------------------------------

**profile_updated**()
:ref:\`🔗\<class_BoneMap_signal_profile_updated\>\`

This signal is emitted when change the value in profile or change the
reference of profile. This is used to update key names in the
**BoneMap** and to redraw the **BoneMap** editor.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`SkeletonProfile\<class_SkeletonProfile\>\` **profile**
:ref:\`🔗\<class_BoneMap_property_profile\>\`

- \|void\| **set_profile**(value:
  :ref:\`SkeletonProfile\<class_SkeletonProfile\>\`)
- :ref:\`SkeletonProfile\<class_SkeletonProfile\>\` **get_profile**()

A :ref:\`SkeletonProfile\<class_SkeletonProfile\>\` of the mapping
target. Key names in the **BoneMap** are synchronized with it.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`StringName\<class_StringName\>\`
**find_profile_bone_name**(skeleton_bone_name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_BoneMap_method_find_profile_bone_name\>\`

Returns a profile bone name having `skeleton_bone_name`{.docutils
.literal}. If not found, an empty
:ref:\`StringName\<class_StringName\>\` will be returned.

In the retargeting process, the returned bone name is the bone name of
the target skeleton.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\`
**get_skeleton_bone_name**(profile_bone_name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_BoneMap_method_get_skeleton_bone_name\>\`

Returns a skeleton bone name is mapped to `profile_bone_name`{.docutils
.literal}.

In the retargeting process, the returned bone name is the bone name of
the source skeleton.

------------------------------------------------------------------------

\|void\| **set_skeleton_bone_name**(profile_bone_name:
:ref:\`StringName\<class_StringName\>\`, skeleton_bone_name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_BoneMap_method_set_skeleton_bone_name\>\`

Maps a skeleton bone name to `profile_bone_name`{.docutils .literal}.

In the retargeting process, the setting bone name is the bone name of
the source skeleton.
:::
::::::::::
:::::::::::
