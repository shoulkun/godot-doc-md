:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#bonetwistdisperser3d .section}
[]{#class-bonetwistdisperser3d}

# BoneTwistDisperser3D

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node that propagates and disperses the child bone\'s twist to the
parent bones.

::: {#description .classref-introduction-group .section}
## Description

This **BoneTwistDisperser3D** allows for smooth twist interpolation
between multiple bones by dispersing the end bone\'s twist to the
parents. This only changes the twist without changing the global
position of each joint.

This is useful for smoothly twisting bones in combination with
:ref:\`CopyTransformModifier3D\<class_CopyTransformModifier3D\>\` and
IK.

**Note:** If an extracted twist is greater than 180 degrees, flipping
occurs. This is similar to
:ref:\`ConvertTransformModifier3D\<class_ConvertTransformModifier3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------------------------------------------------------------------------- ----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`mutable_bone_axes\<class_BoneTwistDisperser3D_property_mutable_bone_axes\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`     :ref:\`setting_count\<class_BoneTwistDisperser3D_property_setting_count\>\`           `0`{.docutils .literal}
  ----------------------------- ------------------------------------------------------------------------------------- ----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                          :ref:\`clear_settings\<class_BoneTwistDisperser3D_method_clear_settings\>\`()
  :ref:\`Curve\<class_Curve\>\`                                     :ref:\`get_damping_curve\<class_BoneTwistDisperser3D_method_get_damping_curve\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`DisperseMode\<enum_BoneTwistDisperser3D_DisperseMode\>\`   :ref:\`get_disperse_mode\<class_BoneTwistDisperser3D_method_get_disperse_mode\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_end_bone\<class_BoneTwistDisperser3D_method_get_end_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`   :ref:\`get_end_bone_direction\<class_BoneTwistDisperser3D_method_get_end_bone_direction\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_end_bone_name\<class_BoneTwistDisperser3D_method_get_end_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_joint_bone\<class_BoneTwistDisperser3D_method_get_joint_bone\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_joint_bone_name\<class_BoneTwistDisperser3D_method_get_joint_bone_name\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_joint_count\<class_BoneTwistDisperser3D_method_get_joint_count\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_joint_twist_amount\<class_BoneTwistDisperser3D_method_get_joint_twist_amount\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_reference_bone\<class_BoneTwistDisperser3D_method_get_reference_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_reference_bone_name\<class_BoneTwistDisperser3D_method_get_reference_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_root_bone\<class_BoneTwistDisperser3D_method_get_root_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_root_bone_name\<class_BoneTwistDisperser3D_method_get_root_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`                           :ref:\`get_twist_from\<class_BoneTwistDisperser3D_method_get_twist_from\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_weight_position\<class_BoneTwistDisperser3D_method_get_weight_position\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                       :ref:\`is_end_bone_extended\<class_BoneTwistDisperser3D_method_is_end_bone_extended\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                       :ref:\`is_twist_from_rest\<class_BoneTwistDisperser3D_method_is_twist_from_rest\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                          :ref:\`set_damping_curve\<class_BoneTwistDisperser3D_method_set_damping_curve\>\`(index: :ref:\`int\<class_int\>\`, curve: :ref:\`Curve\<class_Curve\>\`)
  \|void\|                                                          :ref:\`set_disperse_mode\<class_BoneTwistDisperser3D_method_set_disperse_mode\>\`(index: :ref:\`int\<class_int\>\`, disperse_mode: :ref:\`DisperseMode\<enum_BoneTwistDisperser3D_DisperseMode\>\`)
  \|void\|                                                          :ref:\`set_end_bone\<class_BoneTwistDisperser3D_method_set_end_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`set_end_bone_direction\<class_BoneTwistDisperser3D_method_set_end_bone_direction\>\`(index: :ref:\`int\<class_int\>\`, bone_direction: :ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`)
  \|void\|                                                          :ref:\`set_end_bone_name\<class_BoneTwistDisperser3D_method_set_end_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                          :ref:\`set_extend_end_bone\<class_BoneTwistDisperser3D_method_set_extend_end_bone\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                          :ref:\`set_joint_twist_amount\<class_BoneTwistDisperser3D_method_set_joint_twist_amount\>\`(index: :ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`, twist_amount: :ref:\`float\<class_float\>\`)
  \|void\|                                                          :ref:\`set_root_bone\<class_BoneTwistDisperser3D_method_set_root_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                                                          :ref:\`set_root_bone_name\<class_BoneTwistDisperser3D_method_set_root_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                          :ref:\`set_twist_from\<class_BoneTwistDisperser3D_method_set_twist_from\>\`(index: :ref:\`int\<class_int\>\`, from: :ref:\`Quaternion\<class_Quaternion\>\`)
  \|void\|                                                          :ref:\`set_twist_from_rest\<class_BoneTwistDisperser3D_method_set_twist_from_rest\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                          :ref:\`set_weight_position\<class_BoneTwistDisperser3D_method_set_weight_position\>\`(index: :ref:\`int\<class_int\>\`, weight_position: :ref:\`float\<class_float\>\`)
  ----------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DisperseMode**:
:ref:\`🔗\<enum_BoneTwistDisperser3D_DisperseMode\>\`

:ref:\`DisperseMode\<enum_BoneTwistDisperser3D_DisperseMode\>\`
**DISPERSE_MODE_EVEN** = `0`{.docutils .literal}

Assign amounts so that they monotonically increase from `0.0`{.docutils
.literal} to `1.0`{.docutils .literal}, ensuring all weights are equal.
For example, with five joints, the amounts would be `0.2`{.docutils
.literal}, `0.4`{.docutils .literal}, `0.6`{.docutils .literal},
`0.8`{.docutils .literal}, and `1.0`{.docutils .literal} starting from
the root bone.

:ref:\`DisperseMode\<enum_BoneTwistDisperser3D_DisperseMode\>\`
**DISPERSE_MODE_WEIGHTED** = `1`{.docutils .literal}

Assign amounts so that they monotonically increase from `0.0`{.docutils
.literal} to `1.0`{.docutils .literal}, based on the length of the bones
between joint segments. See also
:ref:\`set_weight_position()\<class_BoneTwistDisperser3D_method_set_weight_position\>\`.

:ref:\`DisperseMode\<enum_BoneTwistDisperser3D_DisperseMode\>\`
**DISPERSE_MODE_CUSTOM** = `2`{.docutils .literal}

You can assign arbitrary amounts to the joint list. See also
:ref:\`set_joint_twist_amount()\<class_BoneTwistDisperser3D_method_set_joint_twist_amount\>\`.

When
:ref:\`is_end_bone_extended()\<class_BoneTwistDisperser3D_method_is_end_bone_extended\>\`
is `false`{.docutils .literal}, a child of the reference bone exists
solely to determine the twist axis, so its custom amount has absolutely
no effect at all.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **mutable_bone_axes** = `true`{.docutils
.literal}
:ref:\`🔗\<class_BoneTwistDisperser3D_property_mutable_bone_axes\>\`

- \|void\| **set_mutable_bone_axes**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **are_bone_axes_mutable**()

If `true`{.docutils .literal}, the solver retrieves the bone axis from
the bone pose every frame.

If `false`{.docutils .literal}, the solver retrieves the bone axis from
the bone rest and caches it.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **setting_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_BoneTwistDisperser3D_property_setting_count\>\`

- \|void\| **set_setting_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_setting_count**()

The number of settings.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear_settings**()
:ref:\`🔗\<class_BoneTwistDisperser3D_method_clear_settings\>\`

Clears all settings.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **get_damping_curve**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_damping_curve\>\`

Returns the damping curve when
:ref:\`get_disperse_mode()\<class_BoneTwistDisperser3D_method_get_disperse_mode\>\`
is
:ref:\`DISPERSE_MODE_CUSTOM\<class_BoneTwistDisperser3D_constant_DISPERSE_MODE_CUSTOM\>\`.

------------------------------------------------------------------------

:ref:\`DisperseMode\<enum_BoneTwistDisperser3D_DisperseMode\>\`
**get_disperse_mode**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_disperse_mode\>\`

Returns whether to use automatic amount assignment or to allow manual
assignment.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_end_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_end_bone\>\`

Returns the end bone index of the bone chain.

------------------------------------------------------------------------

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**get_end_bone_direction**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_end_bone_direction\>\`

Returns the tail direction of the end bone of the bone chain when
:ref:\`is_end_bone_extended()\<class_BoneTwistDisperser3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_end_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_end_bone_name\>\`

Returns the end bone name of the bone chain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_joint_bone**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_joint_bone\>\`

Returns the bone index at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_joint_bone_name**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_joint_bone_name\>\`

Returns the bone name at `joint`{.docutils .literal} in the bone
chain\'s joint list.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_joint_count**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_joint_count\>\`

Returns the joint count of the bone chain\'s joint list.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_joint_twist_amount**(index:
:ref:\`int\<class_int\>\`, joint: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_joint_twist_amount\>\`

Returns the twist amount at `joint`{.docutils .literal} in the bone
chain\'s joint list when
:ref:\`get_disperse_mode()\<class_BoneTwistDisperser3D_method_get_disperse_mode\>\`
is
:ref:\`DISPERSE_MODE_CUSTOM\<class_BoneTwistDisperser3D_constant_DISPERSE_MODE_CUSTOM\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_reference_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_reference_bone\>\`

Returns the reference bone to extract twist of the setting at
`index`{.docutils .literal}.

This bone is either the end of the chain or its parent, depending on
:ref:\`is_end_bone_extended()\<class_BoneTwistDisperser3D_method_is_end_bone_extended\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_reference_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_reference_bone_name\>\`

Returns the reference bone name to extract twist of the setting at
`index`{.docutils .literal}.

This bone is either the end of the chain or its parent, depending on
:ref:\`is_end_bone_extended()\<class_BoneTwistDisperser3D_method_is_end_bone_extended\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_root_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_root_bone\>\`

Returns the root bone index of the bone chain.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_root_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_root_bone_name\>\`

Returns the root bone name of the bone chain.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **get_twist_from**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_twist_from\>\`

Returns the rotation to an arbitrary state before twisting for the
current bone pose to extract the twist when
:ref:\`is_twist_from_rest()\<class_BoneTwistDisperser3D_method_is_twist_from_rest\>\`
is `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_weight_position**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_get_weight_position\>\`

Returns the position at which to divide the segment between joints for
weight assignment when
:ref:\`get_disperse_mode()\<class_BoneTwistDisperser3D_method_get_disperse_mode\>\`
is
:ref:\`DISPERSE_MODE_WEIGHTED\<class_BoneTwistDisperser3D_constant_DISPERSE_MODE_WEIGHTED\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_end_bone_extended**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_is_end_bone_extended\>\`

Returns `true`{.docutils .literal} if the end bone is extended to have a
tail.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_twist_from_rest**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneTwistDisperser3D_method_is_twist_from_rest\>\`

Returns `true`{.docutils .literal} if extracting the twist amount from
the difference between the bone rest and the current bone pose.

------------------------------------------------------------------------

\|void\| **set_damping_curve**(index: :ref:\`int\<class_int\>\`, curve:
:ref:\`Curve\<class_Curve\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_damping_curve\>\`

Sets the damping curve when
:ref:\`get_disperse_mode()\<class_BoneTwistDisperser3D_method_get_disperse_mode\>\`
is
:ref:\`DISPERSE_MODE_CUSTOM\<class_BoneTwistDisperser3D_constant_DISPERSE_MODE_CUSTOM\>\`.

------------------------------------------------------------------------

\|void\| **set_disperse_mode**(index: :ref:\`int\<class_int\>\`,
disperse_mode:
:ref:\`DisperseMode\<enum_BoneTwistDisperser3D_DisperseMode\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_disperse_mode\>\`

Sets whether to use automatic amount assignment or to allow manual
assignment.

------------------------------------------------------------------------

\|void\| **set_end_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_end_bone\>\`

Sets the end bone index of the bone chain.

------------------------------------------------------------------------

\|void\| **set_end_bone_direction**(index: :ref:\`int\<class_int\>\`,
bone_direction:
:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_end_bone_direction\>\`

Sets the end bone tail direction of the bone chain when
:ref:\`is_end_bone_extended()\<class_BoneTwistDisperser3D_method_is_end_bone_extended\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_end_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_end_bone_name\>\`

Sets the end bone name of the bone chain.

**Note:** The end bone must be a child of the root bone.

------------------------------------------------------------------------

\|void\| **set_extend_end_bone**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_extend_end_bone\>\`

If `enabled`{.docutils .literal} is `true`{.docutils .literal}, the end
bone is extended to have a tail.

If `enabled`{.docutils .literal} is `false`{.docutils .literal},
:ref:\`get_reference_bone()\<class_BoneTwistDisperser3D_method_get_reference_bone\>\`
becomes a parent of the end bone and it uses the vector to the end bone
as a twist axis.

------------------------------------------------------------------------

\|void\| **set_joint_twist_amount**(index: :ref:\`int\<class_int\>\`,
joint: :ref:\`int\<class_int\>\`, twist_amount:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_joint_twist_amount\>\`

Sets the twist amount at `joint`{.docutils .literal} in the bone
chain\'s joint list when
:ref:\`get_disperse_mode()\<class_BoneTwistDisperser3D_method_get_disperse_mode\>\`
is
:ref:\`DISPERSE_MODE_CUSTOM\<class_BoneTwistDisperser3D_constant_DISPERSE_MODE_CUSTOM\>\`.

------------------------------------------------------------------------

\|void\| **set_root_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_root_bone\>\`

Sets the root bone index of the bone chain.

------------------------------------------------------------------------

\|void\| **set_root_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_root_bone_name\>\`

Sets the root bone name of the bone chain.

------------------------------------------------------------------------

\|void\| **set_twist_from**(index: :ref:\`int\<class_int\>\`, from:
:ref:\`Quaternion\<class_Quaternion\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_twist_from\>\`

Sets the rotation to an arbitrary state before twisting for the current
bone pose to extract the twist when
:ref:\`is_twist_from_rest()\<class_BoneTwistDisperser3D_method_is_twist_from_rest\>\`
is `false`{.docutils .literal}.

In other words, by calling
:ref:\`set_twist_from()\<class_BoneTwistDisperser3D_method_set_twist_from\>\`
by
:ref:\`SkeletonModifier3D.modification_processed\<class_SkeletonModifier3D_signal_modification_processed\>\`
of a specific :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`,
you can extract only the twists generated by modifiers processed after
that but before this **BoneTwistDisperser3D**.

------------------------------------------------------------------------

\|void\| **set_twist_from_rest**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_twist_from_rest\>\`

If `enabled`{.docutils .literal} is `true`{.docutils .literal}, it
extracts the twist amount from the difference between the bone rest and
the current bone pose.

If `enabled`{.docutils .literal} is `false`{.docutils .literal}, it
extracts the twist amount from the difference between
:ref:\`get_twist_from()\<class_BoneTwistDisperser3D_method_get_twist_from\>\`
and the current bone pose. See also
:ref:\`set_twist_from()\<class_BoneTwistDisperser3D_method_set_twist_from\>\`.

------------------------------------------------------------------------

\|void\| **set_weight_position**(index: :ref:\`int\<class_int\>\`,
weight_position: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_BoneTwistDisperser3D_method_set_weight_position\>\`

Sets the position at which to divide the segment between joints for
weight assignment when
:ref:\`get_disperse_mode()\<class_BoneTwistDisperser3D_method_get_disperse_mode\>\`
is
:ref:\`DISPERSE_MODE_WEIGHTED\<class_BoneTwistDisperser3D_constant_DISPERSE_MODE_WEIGHTED\>\`.

For example, when `weight_position`{.docutils .literal} is
`0.5`{.docutils .literal}, if two bone segments with a length of
`1.0`{.docutils .literal} exist between three joints, weights are
assigned to each joint from root to end at ratios of `0.5`{.docutils
.literal}, `1.0`{.docutils .literal}, and `0.5`{.docutils .literal}.
Then amounts become `0.25`{.docutils .literal}, `0.75`{.docutils
.literal}, and `1.0`{.docutils .literal} respectively.
:::
:::::::::
::::::::::
