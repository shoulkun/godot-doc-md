:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#retargetmodifier3d .section}
[]{#class-retargetmodifier3d}

# RetargetModifier3D

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A modifier to transfer parent skeleton poses (or global poses) to child
skeletons in model space with different rests.

::: {#description .classref-introduction-group .section}
## Description

Retrieves the pose (or global pose) relative to the parent Skeleton\'s
rest in model space and transfers it to the child Skeleton.

This modifier rewrites the pose of the child skeleton directly in the
parent skeleton\'s update process. This means that it overwrites the
mapped bone pose set in the normal process on the target skeleton. If
you want to set the target skeleton bone pose after retargeting, you
will need to add a
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` child to the
target skeleton and thereby modify the pose.

**Note:** When the
:ref:\`use_global_pose\<class_RetargetModifier3D_property_use_global_pose\>\`
is enabled, even if it is an unmapped bone, it can cause visual problems
because the global pose is applied ignoring the parent bone\'s pose **if
it has mapped bone children**. See also
:ref:\`use_global_pose\<class_RetargetModifier3D_property_use_global_pose\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------------------- ------------------------------------------------------------------------------- -----------------------------
  \|bitfield\|\[:ref:\`TransformFlag\<enum_RetargetModifier3D_TransformFlag\>\`\]   :ref:\`enable\<class_RetargetModifier3D_property_enable\>\`                     `7`{.docutils .literal}
  :ref:\`SkeletonProfile\<class_SkeletonProfile\>\`                                 :ref:\`profile\<class_RetargetModifier3D_property_profile\>\`                    
  :ref:\`bool\<class_bool\>\`                                                       :ref:\`use_global_pose\<class_RetargetModifier3D_property_use_global_pose\>\`   `false`{.docutils .literal}
  --------------------------------------------------------------------------------- ------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- -----------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`is_position_enabled\<class_RetargetModifier3D_method_is_position_enabled\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`   :ref:\`is_rotation_enabled\<class_RetargetModifier3D_method_is_rotation_enabled\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`   :ref:\`is_scale_enabled\<class_RetargetModifier3D_method_is_scale_enabled\>\`() \|const\|
  \|void\|                      :ref:\`set_position_enabled\<class_RetargetModifier3D_method_set_position_enabled\>\`(enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                      :ref:\`set_rotation_enabled\<class_RetargetModifier3D_method_set_rotation_enabled\>\`(enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                      :ref:\`set_scale_enabled\<class_RetargetModifier3D_method_set_scale_enabled\>\`(enabled: :ref:\`bool\<class_bool\>\`)
  ----------------------------- -----------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

flags **TransformFlag**:
:ref:\`🔗\<enum_RetargetModifier3D_TransformFlag\>\`

:ref:\`TransformFlag\<enum_RetargetModifier3D_TransformFlag\>\`
**TRANSFORM_FLAG_POSITION** = `1`{.docutils .literal}

If set, allows to retarget the position.

:ref:\`TransformFlag\<enum_RetargetModifier3D_TransformFlag\>\`
**TRANSFORM_FLAG_ROTATION** = `2`{.docutils .literal}

If set, allows to retarget the rotation.

:ref:\`TransformFlag\<enum_RetargetModifier3D_TransformFlag\>\`
**TRANSFORM_FLAG_SCALE** = `4`{.docutils .literal}

If set, allows to retarget the scale.

:ref:\`TransformFlag\<enum_RetargetModifier3D_TransformFlag\>\`
**TRANSFORM_FLAG_ALL** = `7`{.docutils .literal}

If set, allows to retarget the position/rotation/scale.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

\|bitfield\|\[:ref:\`TransformFlag\<enum_RetargetModifier3D_TransformFlag\>\`\]
**enable** = `7`{.docutils .literal}
:ref:\`🔗\<class_RetargetModifier3D_property_enable\>\`

- \|void\| **set_enable_flags**(value:
  \|bitfield\|\[:ref:\`TransformFlag\<enum_RetargetModifier3D_TransformFlag\>\`\])
- \|bitfield\|\[:ref:\`TransformFlag\<enum_RetargetModifier3D_TransformFlag\>\`\]
  **get_enable_flags**()

Flags to control the process of the transform elements individually when
:ref:\`use_global_pose\<class_RetargetModifier3D_property_use_global_pose\>\`
is disabled.

------------------------------------------------------------------------

:ref:\`SkeletonProfile\<class_SkeletonProfile\>\` **profile**
:ref:\`🔗\<class_RetargetModifier3D_property_profile\>\`

- \|void\| **set_profile**(value:
  :ref:\`SkeletonProfile\<class_SkeletonProfile\>\`)
- :ref:\`SkeletonProfile\<class_SkeletonProfile\>\` **get_profile**()

:ref:\`SkeletonProfile\<class_SkeletonProfile\>\` for retargeting bones
with names matching the bone list.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_global_pose** = `false`{.docutils
.literal}
:ref:\`🔗\<class_RetargetModifier3D_property_use_global_pose\>\`

- \|void\| **set_use_global_pose**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_global_pose**()

If `false`{.docutils .literal}, in case the target skeleton has fewer
bones than the source skeleton, the source bone parent\'s transform will
be ignored.

Instead, it is possible to retarget between models with different body
shapes, and position, rotation, and scale can be retargeted separately.

If `true`{.docutils .literal}, retargeting is performed taking into
account global pose.

In case the target skeleton has fewer bones than the source skeleton,
the source bone parent\'s transform is taken into account. However, bone
length between skeletons must match exactly, if not, the bones will be
forced to expand or shrink.

This is useful for using dummy bone with length `0`{.docutils .literal}
to match postures when retargeting between models with different number
of bones.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_position_enabled**() \|const\|
:ref:\`🔗\<class_RetargetModifier3D_method_is_position_enabled\>\`

Returns `true`{.docutils .literal} if
:ref:\`enable\<class_RetargetModifier3D_property_enable\>\` has
:ref:\`TRANSFORM_FLAG_POSITION\<class_RetargetModifier3D_constant_TRANSFORM_FLAG_POSITION\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_rotation_enabled**() \|const\|
:ref:\`🔗\<class_RetargetModifier3D_method_is_rotation_enabled\>\`

Returns `true`{.docutils .literal} if
:ref:\`enable\<class_RetargetModifier3D_property_enable\>\` has
:ref:\`TRANSFORM_FLAG_ROTATION\<class_RetargetModifier3D_constant_TRANSFORM_FLAG_ROTATION\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_scale_enabled**() \|const\|
:ref:\`🔗\<class_RetargetModifier3D_method_is_scale_enabled\>\`

Returns `true`{.docutils .literal} if
:ref:\`enable\<class_RetargetModifier3D_property_enable\>\` has
:ref:\`TRANSFORM_FLAG_SCALE\<class_RetargetModifier3D_constant_TRANSFORM_FLAG_SCALE\>\`.

------------------------------------------------------------------------

\|void\| **set_position_enabled**(enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_RetargetModifier3D_method_set_position_enabled\>\`

Sets
:ref:\`TRANSFORM_FLAG_POSITION\<class_RetargetModifier3D_constant_TRANSFORM_FLAG_POSITION\>\`
into :ref:\`enable\<class_RetargetModifier3D_property_enable\>\`.

------------------------------------------------------------------------

\|void\| **set_rotation_enabled**(enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_RetargetModifier3D_method_set_rotation_enabled\>\`

Sets
:ref:\`TRANSFORM_FLAG_ROTATION\<class_RetargetModifier3D_constant_TRANSFORM_FLAG_ROTATION\>\`
into :ref:\`enable\<class_RetargetModifier3D_property_enable\>\`.

------------------------------------------------------------------------

\|void\| **set_scale_enabled**(enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_RetargetModifier3D_method_set_scale_enabled\>\`

Sets
:ref:\`TRANSFORM_FLAG_SCALE\<class_RetargetModifier3D_constant_TRANSFORM_FLAG_SCALE\>\`
into :ref:\`enable\<class_RetargetModifier3D_property_enable\>\`.
:::
:::::::::
::::::::::
