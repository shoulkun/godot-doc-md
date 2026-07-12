:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#copytransformmodifier3d .section}
[]{#class-copytransformmodifier3d}

# CopyTransformModifier3D

**Inherits:** :ref:\`BoneConstraint3D\<class_BoneConstraint3D\>\` **\<**
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` that apply
transform to the bone which copied from reference.

::: {#description .classref-introduction-group .section}
## Description

Apply the copied transform of the bone set by
:ref:\`BoneConstraint3D.set_reference_bone()\<class_BoneConstraint3D_method_set_reference_bone\>\`
to the bone set by
:ref:\`BoneConstraint3D.set_apply_bone()\<class_BoneConstraint3D_method_set_apply_bone\>\`
with processing it with some masks and options.

There are 4 ways to apply the transform, depending on the combination of
:ref:\`set_relative()\<class_CopyTransformModifier3D_method_set_relative\>\`
and
:ref:\`set_additive()\<class_CopyTransformModifier3D_method_set_additive\>\`.

**Relative + Additive:**

- Extract reference pose relative to the rest and add it to the apply
  bone\'s pose.

**Relative + Not Additive:**

- Extract reference pose relative to the rest and add it to the apply
  bone\'s rest.

**Not Relative + Additive:**

- Extract reference pose absolutely and add it to the apply bone\'s
  pose.

**Not Relative + Not Additive:**

- Extract reference pose absolutely and the apply bone\'s pose is
  replaced with it.

**Note:** Relative option is available only in the case
:ref:\`BoneConstraint3D.get_reference_type()\<class_BoneConstraint3D_method_get_reference_type\>\`
is
:ref:\`BoneConstraint3D.REFERENCE_TYPE_BONE\<class_BoneConstraint3D_constant_REFERENCE_TYPE_BONE\>\`.
See also :ref:\`ReferenceType\<enum_BoneConstraint3D_ReferenceType\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- -------------------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`setting_count\<class_CopyTransformModifier3D_property_setting_count\>\`   `0`{.docutils .literal}
  --------------------------- -------------------------------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|bitfield\|\[:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`\]             :ref:\`get_axis_flags\<class_CopyTransformModifier3D_method_get_axis_flags\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|bitfield\|\[:ref:\`TransformFlag\<enum_CopyTransformModifier3D_TransformFlag\>\`\]   :ref:\`get_copy_flags\<class_CopyTransformModifier3D_method_get_copy_flags\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|bitfield\|\[:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`\]             :ref:\`get_invert_flags\<class_CopyTransformModifier3D_method_get_invert_flags\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_additive\<class_CopyTransformModifier3D_method_is_additive\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_axis_x_enabled\<class_CopyTransformModifier3D_method_is_axis_x_enabled\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_axis_x_inverted\<class_CopyTransformModifier3D_method_is_axis_x_inverted\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_axis_y_enabled\<class_CopyTransformModifier3D_method_is_axis_y_enabled\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_axis_y_inverted\<class_CopyTransformModifier3D_method_is_axis_y_inverted\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_axis_z_enabled\<class_CopyTransformModifier3D_method_is_axis_z_enabled\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_axis_z_inverted\<class_CopyTransformModifier3D_method_is_axis_z_inverted\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_position_copying\<class_CopyTransformModifier3D_method_is_position_copying\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_relative\<class_CopyTransformModifier3D_method_is_relative\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_rotation_copying\<class_CopyTransformModifier3D_method_is_rotation_copying\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                            :ref:\`is_scale_copying\<class_CopyTransformModifier3D_method_is_scale_copying\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                               :ref:\`set_additive\<class_CopyTransformModifier3D_method_set_additive\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_axis_flags\<class_CopyTransformModifier3D_method_set_axis_flags\>\`(index: :ref:\`int\<class_int\>\`, axis_flags: \|bitfield\|\[:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`\])
  \|void\|                                                                               :ref:\`set_axis_x_enabled\<class_CopyTransformModifier3D_method_set_axis_x_enabled\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_axis_x_inverted\<class_CopyTransformModifier3D_method_set_axis_x_inverted\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_axis_y_enabled\<class_CopyTransformModifier3D_method_set_axis_y_enabled\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_axis_y_inverted\<class_CopyTransformModifier3D_method_set_axis_y_inverted\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_axis_z_enabled\<class_CopyTransformModifier3D_method_set_axis_z_enabled\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_axis_z_inverted\<class_CopyTransformModifier3D_method_set_axis_z_inverted\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_copy_flags\<class_CopyTransformModifier3D_method_set_copy_flags\>\`(index: :ref:\`int\<class_int\>\`, copy_flags: \|bitfield\|\[:ref:\`TransformFlag\<enum_CopyTransformModifier3D_TransformFlag\>\`\])
  \|void\|                                                                               :ref:\`set_copy_position\<class_CopyTransformModifier3D_method_set_copy_position\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_copy_rotation\<class_CopyTransformModifier3D_method_set_copy_rotation\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_copy_scale\<class_CopyTransformModifier3D_method_set_copy_scale\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                               :ref:\`set_invert_flags\<class_CopyTransformModifier3D_method_set_invert_flags\>\`(index: :ref:\`int\<class_int\>\`, axis_flags: \|bitfield\|\[:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`\])
  \|void\|                                                                               :ref:\`set_relative\<class_CopyTransformModifier3D_method_set_relative\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  -------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

flags **TransformFlag**:
:ref:\`🔗\<enum_CopyTransformModifier3D_TransformFlag\>\`

:ref:\`TransformFlag\<enum_CopyTransformModifier3D_TransformFlag\>\`
**TRANSFORM_FLAG_POSITION** = `1`{.docutils .literal}

If set, allows to copy the position.

:ref:\`TransformFlag\<enum_CopyTransformModifier3D_TransformFlag\>\`
**TRANSFORM_FLAG_ROTATION** = `2`{.docutils .literal}

If set, allows to copy the rotation.

:ref:\`TransformFlag\<enum_CopyTransformModifier3D_TransformFlag\>\`
**TRANSFORM_FLAG_SCALE** = `4`{.docutils .literal}

If set, allows to copy the scale.

:ref:\`TransformFlag\<enum_CopyTransformModifier3D_TransformFlag\>\`
**TRANSFORM_FLAG_ALL** = `7`{.docutils .literal}

If set, allows to copy the position/rotation/scale.

------------------------------------------------------------------------

flags **AxisFlag**: :ref:\`🔗\<enum_CopyTransformModifier3D_AxisFlag\>\`

:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`
**AXIS_FLAG_X** = `1`{.docutils .literal}

If set, allows to process the X-axis.

:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`
**AXIS_FLAG_Y** = `2`{.docutils .literal}

If set, allows to process the Y-axis.

:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`
**AXIS_FLAG_Z** = `4`{.docutils .literal}

If set, allows to process the Z-axis.

:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`
**AXIS_FLAG_ALL** = `7`{.docutils .literal}

If set, allows to process the all axes.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **setting_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_CopyTransformModifier3D_property_setting_count\>\`

- \|void\| **set_setting_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_setting_count**()

The number of settings in the modifier.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|bitfield\|\[:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`\]
**get_axis_flags**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_get_axis_flags\>\`

Returns the axis flags of the setting at `index`{.docutils .literal}.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`TransformFlag\<enum_CopyTransformModifier3D_TransformFlag\>\`\]
**get_copy_flags**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_get_copy_flags\>\`

Returns the copy flags of the setting at `index`{.docutils .literal}.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`\]
**get_invert_flags**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_get_invert_flags\>\`

Returns the invert flags of the setting at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_additive**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_additive\>\`

Returns `true`{.docutils .literal} if the additive option is enabled in
the setting at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_axis_x_enabled**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_axis_x_enabled\>\`

Returns `true`{.docutils .literal} if the enable flags has the flag for
the X-axis in the setting at `index`{.docutils .literal}. See also
:ref:\`set_axis_flags()\<class_CopyTransformModifier3D_method_set_axis_flags\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_axis_x_inverted**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_axis_x_inverted\>\`

Returns `true`{.docutils .literal} if the invert flags has the flag for
the X-axis in the setting at `index`{.docutils .literal}. See also
:ref:\`set_invert_flags()\<class_CopyTransformModifier3D_method_set_invert_flags\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_axis_y_enabled**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_axis_y_enabled\>\`

Returns `true`{.docutils .literal} if the enable flags has the flag for
the Y-axis in the setting at `index`{.docutils .literal}. See also
:ref:\`set_axis_flags()\<class_CopyTransformModifier3D_method_set_axis_flags\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_axis_y_inverted**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_axis_y_inverted\>\`

Returns `true`{.docutils .literal} if the invert flags has the flag for
the Y-axis in the setting at `index`{.docutils .literal}. See also
:ref:\`set_invert_flags()\<class_CopyTransformModifier3D_method_set_invert_flags\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_axis_z_enabled**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_axis_z_enabled\>\`

Returns `true`{.docutils .literal} if the enable flags has the flag for
the Z-axis in the setting at `index`{.docutils .literal}. See also
:ref:\`set_axis_flags()\<class_CopyTransformModifier3D_method_set_axis_flags\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_axis_z_inverted**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_axis_z_inverted\>\`

Returns `true`{.docutils .literal} if the invert flags has the flag for
the Z-axis in the setting at `index`{.docutils .literal}. See also
:ref:\`set_invert_flags()\<class_CopyTransformModifier3D_method_set_invert_flags\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_position_copying**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_position_copying\>\`

Returns `true`{.docutils .literal} if the copy flags has the flag for
the position in the setting at `index`{.docutils .literal}. See also
:ref:\`set_copy_flags()\<class_CopyTransformModifier3D_method_set_copy_flags\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_relative**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_relative\>\`

Returns `true`{.docutils .literal} if the relative option is enabled in
the setting at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_rotation_copying**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_rotation_copying\>\`

Returns `true`{.docutils .literal} if the copy flags has the flag for
the rotation in the setting at `index`{.docutils .literal}. See also
:ref:\`set_copy_flags()\<class_CopyTransformModifier3D_method_set_copy_flags\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_scale_copying**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_CopyTransformModifier3D_method_is_scale_copying\>\`

Returns `true`{.docutils .literal} if the copy flags has the flag for
the scale in the setting at `index`{.docutils .literal}. See also
:ref:\`set_copy_flags()\<class_CopyTransformModifier3D_method_set_copy_flags\>\`.

------------------------------------------------------------------------

\|void\| **set_additive**(index: :ref:\`int\<class_int\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_additive\>\`

Sets additive option in the setting at `index`{.docutils .literal} to
`enabled`{.docutils .literal}. This mainly affects the process of
applying transform to the
:ref:\`BoneConstraint3D.set_apply_bone()\<class_BoneConstraint3D_method_set_apply_bone\>\`.

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
processed transform is added to the pose of the current apply bone.

If sets `enabled`{.docutils .literal} to `false`{.docutils .literal},
the pose of the current apply bone is replaced with the processed
transform. However, if set
:ref:\`set_relative()\<class_CopyTransformModifier3D_method_set_relative\>\`
to `true`{.docutils .literal}, the transform is relative to rest.

------------------------------------------------------------------------

\|void\| **set_axis_flags**(index: :ref:\`int\<class_int\>\`,
axis_flags:
\|bitfield\|\[:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`\])
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_axis_flags\>\`

Sets the flags to copy axes. If the flag is valid, the axis is copied.

------------------------------------------------------------------------

\|void\| **set_axis_x_enabled**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_axis_x_enabled\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
X-axis will be copied.

------------------------------------------------------------------------

\|void\| **set_axis_x_inverted**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_axis_x_inverted\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
X-axis will be inverted.

------------------------------------------------------------------------

\|void\| **set_axis_y_enabled**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_axis_y_enabled\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
Y-axis will be copied.

------------------------------------------------------------------------

\|void\| **set_axis_y_inverted**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_axis_y_inverted\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
Y-axis will be inverted.

------------------------------------------------------------------------

\|void\| **set_axis_z_enabled**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_axis_z_enabled\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
Z-axis will be copied.

------------------------------------------------------------------------

\|void\| **set_axis_z_inverted**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_axis_z_inverted\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
Z-axis will be inverted.

------------------------------------------------------------------------

\|void\| **set_copy_flags**(index: :ref:\`int\<class_int\>\`,
copy_flags:
\|bitfield\|\[:ref:\`TransformFlag\<enum_CopyTransformModifier3D_TransformFlag\>\`\])
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_copy_flags\>\`

Sets the flags to process the transform operations. If the flag is
valid, the transform operation is processed.

**Note:** If the rotation is valid for only one axis, it respects the
roll of the valid axis. If the rotation is valid for two axes, it
discards the roll of the invalid axis.

------------------------------------------------------------------------

\|void\| **set_copy_position**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_copy_position\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
position will be copied.

------------------------------------------------------------------------

\|void\| **set_copy_rotation**(index: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_copy_rotation\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
rotation will be copied.

------------------------------------------------------------------------

\|void\| **set_copy_scale**(index: :ref:\`int\<class_int\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_copy_scale\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
scale will be copied.

------------------------------------------------------------------------

\|void\| **set_invert_flags**(index: :ref:\`int\<class_int\>\`,
axis_flags:
\|bitfield\|\[:ref:\`AxisFlag\<enum_CopyTransformModifier3D_AxisFlag\>\`\])
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_invert_flags\>\`

Sets the flags to inverte axes. If the flag is valid, the axis is
copied.

**Note:** An inverted scale means an inverse number, not a negative
scale. For example, inverting `2.0`{.docutils .literal} means
`0.5`{.docutils .literal}.

**Note:** An inverted rotation flips the elements of the quaternion. For
example, a two-axis inversion will flip the roll of each axis, and a
three-axis inversion will flip the final orientation. However, be aware
that flipping only one axis may cause unintended rotation by the
unflipped axes, due to the characteristics of the quaternion.

------------------------------------------------------------------------

\|void\| **set_relative**(index: :ref:\`int\<class_int\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CopyTransformModifier3D_method_set_relative\>\`

Sets relative option in the setting at `index`{.docutils .literal} to
`enabled`{.docutils .literal}.

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
extracted and applying transform is relative to the rest.

If sets `enabled`{.docutils .literal} to `false`{.docutils .literal},
the extracted transform is absolute.
:::
:::::::::
::::::::::
