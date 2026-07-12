::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#chainik3d .section}
[]{#class-chainik3d}

# ChainIK3D

**Inherits:** :ref:\`IKModifier3D\<class_IKModifier3D\>\` **\<**
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`IterateIK3D\<class_IterateIK3D\>\`,
:ref:\`SplineIK3D\<class_SplineIK3D\>\`

A :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` to apply
inverse kinematics to bone chains containing an arbitrary number of
bones.

::: {#description .classref-introduction-group .section}
## Description

Base class of :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
that automatically generates a joint list from the bones between the
root bone and the end bone.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                         :ref:\`get_end_bone\<class_ChainIK3D_method_get_end_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`   :ref:\`get_end_bone_direction\<class_ChainIK3D_method_get_end_bone_direction\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_end_bone_length\<class_ChainIK3D_method_get_end_bone_length\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_end_bone_name\<class_ChainIK3D_method_get_end_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_joint_bone\<class_ChainIK3D_method_get_joint_bone\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_joint_bone_name\<class_ChainIK3D_method_get_joint_bone_name\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_joint_count\<class_ChainIK3D_method_get_joint_count\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_root_bone\<class_ChainIK3D_method_get_root_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_root_bone_name\<class_ChainIK3D_method_get_root_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                       :ref:\`is_end_bone_extended\<class_ChainIK3D_method_is_end_bone_extended\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                          :ref:\`set_end_bone\<class_ChainIK3D_method_set_end_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`set_end_bone_direction\<class_ChainIK3D_method_set_end_bone_direction\>\`(index: :ref:\`int\<class_int\>\`, bone_direction: :ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`)
  \|void\|                                                          :ref:\`set_end_bone_length\<class_ChainIK3D_method_set_end_bone_length\>\`(index: :ref:\`int\<class_int\>\`, length: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_end_bone_name\<class_ChainIK3D_method_set_end_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                          :ref:\`set_extend_end_bone\<class_ChainIK3D_method_set_extend_end_bone\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                          :ref:\`set_root_bone\<class_ChainIK3D_method_set_root_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`set_root_bone_name\<class_ChainIK3D_method_set_root_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  ----------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_end_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_get_end_bone\>\`

Returns the end bone index of the bone chain.

------------------------------------------------------------------------

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**get_end_bone_direction**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_get_end_bone_direction\>\`

Returns the tail direction of the end bone of the bone chain when
:ref:\`is_end_bone_extended()\<class_ChainIK3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_end_bone_length**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_get_end_bone_length\>\`

Returns the end bone tail length of the bone chain when
:ref:\`is_end_bone_extended()\<class_ChainIK3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_end_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_get_end_bone_name\>\`

Returns the end bone name of the bone chain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_joint_bone**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_get_joint_bone\>\`

Returns the bone index at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_joint_bone_name**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_get_joint_bone_name\>\`

Returns the bone name at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_joint_count**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_get_joint_count\>\`

Returns the joint count of the bone chain\'s joint list.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_root_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_get_root_bone\>\`

Returns the root bone index of the bone chain.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_root_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_get_root_bone_name\>\`

Returns the root bone name of the bone chain.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_end_bone_extended**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ChainIK3D_method_is_end_bone_extended\>\`

Returns `true`{.docutils .literal} if the end bone is extended to have a
tail.

------------------------------------------------------------------------

\|void\| **set_end_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ChainIK3D_method_set_end_bone\>\`

Sets the end bone index of the bone chain.

------------------------------------------------------------------------

\|void\| **set_end_bone_direction**(index: :ref:\`int\<class_int\>\`,
bone_direction:
:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`)
:ref:\`🔗\<class_ChainIK3D_method_set_end_bone_direction\>\`

Sets the end bone tail direction of the bone chain when
:ref:\`is_end_bone_extended()\<class_ChainIK3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_end_bone_length**(index: :ref:\`int\<class_int\>\`,
length: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_ChainIK3D_method_set_end_bone_length\>\`

Sets the end bone tail length of the bone chain when
:ref:\`is_end_bone_extended()\<class_ChainIK3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_end_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ChainIK3D_method_set_end_bone_name\>\`

Sets the end bone name of the bone chain.

**Note:** The end bone must be the root bone or a child of the root
bone. If they are the same, the tail must be extended by
:ref:\`set_extend_end_bone()\<class_ChainIK3D_method_set_extend_end_bone\>\`
to modify the bone.

------------------------------------------------------------------------

\|void\| **set_extend_end_bone**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ChainIK3D_method_set_extend_end_bone\>\`

If `enabled`{.docutils .literal} is `true`{.docutils .literal}, the end
bone is extended to have a tail.

The extended tail config is allocated to the last element in the joint
list. In other words, if you set `enabled`{.docutils .literal} to
`false`{.docutils .literal}, the config of the last element in the joint
list has no effect in the simulated result.

------------------------------------------------------------------------

\|void\| **set_root_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ChainIK3D_method_set_root_bone\>\`

Sets the root bone index of the bone chain.

------------------------------------------------------------------------

\|void\| **set_root_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ChainIK3D_method_set_root_bone_name\>\`

Sets the root bone name of the bone chain.
:::
::::::
:::::::
