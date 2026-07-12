:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#skeletonprofile .section}
[]{#class-skeletonprofile}

# SkeletonProfile

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`SkeletonProfileHumanoid\<class_SkeletonProfileHumanoid\>\`

Base class for a profile of a virtual skeleton used as a target for
retargeting.

::: {#description .classref-introduction-group .section}
## Description

This resource is used in
:ref:\`EditorScenePostImport\<class_EditorScenePostImport\>\`. Some
parameters are referring to bones in
:ref:\`Skeleton3D\<class_Skeleton3D\>\`, :ref:\`Skin\<class_Skin\>\`,
:ref:\`Animation\<class_Animation\>\`, and some other nodes are
rewritten based on the parameters of **SkeletonProfile**.

**Note:** These parameters need to be set only when creating a custom
profile. In
:ref:\`SkeletonProfileHumanoid\<class_SkeletonProfileHumanoid\>\`, they
are defined internally as read-only values.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Retargeting 3D Skeletons
  \<../tutorials/assets_pipeline/retargeting_3d_skeletons\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ---------------------------------------------------------------------------- ---------------------------
  :ref:\`int\<class_int\>\`                 :ref:\`bone_size\<class_SkeletonProfile_property_bone_size\>\`               `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                 :ref:\`group_size\<class_SkeletonProfile_property_group_size\>\`             `0`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`   :ref:\`root_bone\<class_SkeletonProfile_property_root_bone\>\`               `&""`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`   :ref:\`scale_base_bone\<class_SkeletonProfile_property_scale_base_bone\>\`   `&""`{.docutils .literal}
  ----------------------------------------- ---------------------------------------------------------------------------- ---------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                      :ref:\`find_bone\<class_SkeletonProfile_method_find_bone\>\`(bone_name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                        :ref:\`get_bone_name\<class_SkeletonProfile_method_get_bone_name\>\`(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                        :ref:\`get_bone_parent\<class_SkeletonProfile_method_get_bone_parent\>\`(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                        :ref:\`get_bone_tail\<class_SkeletonProfile_method_get_bone_tail\>\`(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                        :ref:\`get_group\<class_SkeletonProfile_method_get_group\>\`(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                        :ref:\`get_group_name\<class_SkeletonProfile_method_get_group_name\>\`(group_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                              :ref:\`get_handle_offset\<class_SkeletonProfile_method_get_handle_offset\>\`(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                      :ref:\`get_reference_pose\<class_SkeletonProfile_method_get_reference_pose\>\`(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TailDirection\<enum_SkeletonProfile_TailDirection\>\`   :ref:\`get_tail_direction\<class_SkeletonProfile_method_get_tail_direction\>\`(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                          :ref:\`get_texture\<class_SkeletonProfile_method_get_texture\>\`(group_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                    :ref:\`is_required\<class_SkeletonProfile_method_is_required\>\`(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                       :ref:\`set_bone_name\<class_SkeletonProfile_method_set_bone_name\>\`(bone_idx: :ref:\`int\<class_int\>\`, bone_name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                       :ref:\`set_bone_parent\<class_SkeletonProfile_method_set_bone_parent\>\`(bone_idx: :ref:\`int\<class_int\>\`, bone_parent: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                       :ref:\`set_bone_tail\<class_SkeletonProfile_method_set_bone_tail\>\`(bone_idx: :ref:\`int\<class_int\>\`, bone_tail: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                       :ref:\`set_group\<class_SkeletonProfile_method_set_group\>\`(bone_idx: :ref:\`int\<class_int\>\`, group: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                       :ref:\`set_group_name\<class_SkeletonProfile_method_set_group_name\>\`(group_idx: :ref:\`int\<class_int\>\`, group_name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                       :ref:\`set_handle_offset\<class_SkeletonProfile_method_set_handle_offset\>\`(bone_idx: :ref:\`int\<class_int\>\`, handle_offset: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                       :ref:\`set_reference_pose\<class_SkeletonProfile_method_set_reference_pose\>\`(bone_idx: :ref:\`int\<class_int\>\`, bone_name: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                       :ref:\`set_required\<class_SkeletonProfile_method_set_required\>\`(bone_idx: :ref:\`int\<class_int\>\`, required: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                       :ref:\`set_tail_direction\<class_SkeletonProfile_method_set_tail_direction\>\`(bone_idx: :ref:\`int\<class_int\>\`, tail_direction: :ref:\`TailDirection\<enum_SkeletonProfile_TailDirection\>\`)
  \|void\|                                                       :ref:\`set_texture\<class_SkeletonProfile_method_set_texture\>\`(group_idx: :ref:\`int\<class_int\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`)
  -------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**profile_updated**()
:ref:\`🔗\<class_SkeletonProfile_signal_profile_updated\>\`

This signal is emitted when change the value in profile. This is used to
update key name in the :ref:\`BoneMap\<class_BoneMap\>\` and to redraw
the :ref:\`BoneMap\<class_BoneMap\>\` editor.

**Note:** This signal is not connected directly to editor to simplify
the reference, instead it is passed on to editor through the
:ref:\`BoneMap\<class_BoneMap\>\`.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TailDirection**:
:ref:\`🔗\<enum_SkeletonProfile_TailDirection\>\`

:ref:\`TailDirection\<enum_SkeletonProfile_TailDirection\>\`
**TAIL_DIRECTION_AVERAGE_CHILDREN** = `0`{.docutils .literal}

Direction to the average coordinates of bone children.

:ref:\`TailDirection\<enum_SkeletonProfile_TailDirection\>\`
**TAIL_DIRECTION_SPECIFIC_CHILD** = `1`{.docutils .literal}

Direction to the coordinates of specified bone child.

:ref:\`TailDirection\<enum_SkeletonProfile_TailDirection\>\`
**TAIL_DIRECTION_END** = `2`{.docutils .literal}

Direction is not calculated.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **bone_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_SkeletonProfile_property_bone_size\>\`

- \|void\| **set_bone_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_bone_size**()

The amount of bones in retargeting section\'s
:ref:\`BoneMap\<class_BoneMap\>\` editor. For example,
:ref:\`SkeletonProfileHumanoid\<class_SkeletonProfileHumanoid\>\` has 56
bones.

The size of elements in :ref:\`BoneMap\<class_BoneMap\>\` updates when
changing this property in it\'s assigned **SkeletonProfile**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **group_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_SkeletonProfile_property_group_size\>\`

- \|void\| **set_group_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_group_size**()

The amount of groups of bones in retargeting section\'s
:ref:\`BoneMap\<class_BoneMap\>\` editor. For example,
:ref:\`SkeletonProfileHumanoid\<class_SkeletonProfileHumanoid\>\` has 4
groups.

This property exists to separate the bone list into several sections in
the editor.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **root_bone** = `&""`{.docutils
.literal} :ref:\`🔗\<class_SkeletonProfile_property_root_bone\>\`

- \|void\| **set_root_bone**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_root_bone**()

A bone name that will be used as the root bone in
:ref:\`AnimationTree\<class_AnimationTree\>\`. This should be the bone
of the parent of hips that exists at the world origin.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **scale_base_bone** =
`&""`{.docutils .literal}
:ref:\`🔗\<class_SkeletonProfile_property_scale_base_bone\>\`

- \|void\| **set_scale_base_bone**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_scale_base_bone**()

A bone name which will use model\'s height as the coefficient for
normalization. For example,
:ref:\`SkeletonProfileHumanoid\<class_SkeletonProfileHumanoid\>\`
defines it as `Hips`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **find_bone**(bone_name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_find_bone\>\`

Returns the bone index that matches `bone_name`{.docutils .literal} as
its name.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_bone_name**(bone_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_get_bone_name\>\`

Returns the name of the bone at `bone_idx`{.docutils .literal} that will
be the key name in the :ref:\`BoneMap\<class_BoneMap\>\`.

In the retargeting process, the returned bone name is the bone name of
the target skeleton.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_bone_parent**(bone_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_get_bone_parent\>\`

Returns the name of the bone which is the parent to the bone at
`bone_idx`{.docutils .literal}. The result is empty if the bone has no
parent.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_bone_tail**(bone_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_get_bone_tail\>\`

Returns the name of the bone which is the tail of the bone at
`bone_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_group**(bone_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_get_group\>\`

Returns the group of the bone at `bone_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_group_name**(group_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_get_group_name\>\`

Returns the name of the group at `group_idx`{.docutils .literal} that
will be the drawing group in the :ref:\`BoneMap\<class_BoneMap\>\`
editor.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_handle_offset**(bone_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_get_handle_offset\>\`

Returns the offset of the bone at `bone_idx`{.docutils .literal} that
will be the button position in the :ref:\`BoneMap\<class_BoneMap\>\`
editor.

This is the offset with origin at the top left corner of the square.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\`
**get_reference_pose**(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_get_reference_pose\>\`

Returns the reference pose transform for bone `bone_idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`TailDirection\<enum_SkeletonProfile_TailDirection\>\`
**get_tail_direction**(bone_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_get_tail_direction\>\`

Returns the tail direction of the bone at `bone_idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(group_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_get_texture\>\`

Returns the texture of the group at `group_idx`{.docutils .literal} that
will be the drawing group background image in the
:ref:\`BoneMap\<class_BoneMap\>\` editor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_required**(bone_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonProfile_method_is_required\>\`

Returns whether the bone at `bone_idx`{.docutils .literal} is required
for retargeting.

This value is used by the bone map editor. If this method returns
`true`{.docutils .literal}, and no bone is assigned, the handle color
will be red on the bone map editor.

------------------------------------------------------------------------

\|void\| **set_bone_name**(bone_idx: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_bone_name\>\`

Sets the name of the bone at `bone_idx`{.docutils .literal} that will be
the key name in the :ref:\`BoneMap\<class_BoneMap\>\`.

In the retargeting process, the setting bone name is the bone name of
the target skeleton.

------------------------------------------------------------------------

\|void\| **set_bone_parent**(bone_idx: :ref:\`int\<class_int\>\`,
bone_parent: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_bone_parent\>\`

Sets the bone with name `bone_parent`{.docutils .literal} as the parent
of the bone at `bone_idx`{.docutils .literal}. If an empty string is
passed, then the bone has no parent.

------------------------------------------------------------------------

\|void\| **set_bone_tail**(bone_idx: :ref:\`int\<class_int\>\`,
bone_tail: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_bone_tail\>\`

Sets the bone with name `bone_tail`{.docutils .literal} as the tail of
the bone at `bone_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_group**(bone_idx: :ref:\`int\<class_int\>\`, group:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_group\>\`

Sets the group of the bone at `bone_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_group_name**(group_idx: :ref:\`int\<class_int\>\`,
group_name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_group_name\>\`

Sets the name of the group at `group_idx`{.docutils .literal} that will
be the drawing group in the :ref:\`BoneMap\<class_BoneMap\>\` editor.

------------------------------------------------------------------------

\|void\| **set_handle_offset**(bone_idx: :ref:\`int\<class_int\>\`,
handle_offset: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_handle_offset\>\`

Sets the offset of the bone at `bone_idx`{.docutils .literal} that will
be the button position in the :ref:\`BoneMap\<class_BoneMap\>\` editor.

This is the offset with origin at the top left corner of the square.

------------------------------------------------------------------------

\|void\| **set_reference_pose**(bone_idx: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_reference_pose\>\`

Sets the reference pose transform for bone `bone_idx`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_required**(bone_idx: :ref:\`int\<class_int\>\`, required:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_required\>\`

Sets the required status for bone `bone_idx`{.docutils .literal} to
`required`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_tail_direction**(bone_idx: :ref:\`int\<class_int\>\`,
tail_direction:
:ref:\`TailDirection\<enum_SkeletonProfile_TailDirection\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_tail_direction\>\`

Sets the tail direction of the bone at `bone_idx`{.docutils .literal}.

**Note:** This only specifies the method of calculation. The actual
coordinates required should be stored in an external skeleton, so the
calculation itself needs to be done externally.

------------------------------------------------------------------------

\|void\| **set_texture**(group_idx: :ref:\`int\<class_int\>\`, texture:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_SkeletonProfile_method_set_texture\>\`

Sets the texture of the group at `group_idx`{.docutils .literal} that
will be the drawing group background image in the
:ref:\`BoneMap\<class_BoneMap\>\` editor.
:::
:::::::::::
::::::::::::
