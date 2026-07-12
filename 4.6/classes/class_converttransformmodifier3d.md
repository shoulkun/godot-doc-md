:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#converttransformmodifier3d .section}
[]{#class-converttransformmodifier3d}

# ConvertTransformModifier3D

**Inherits:** :ref:\`BoneConstraint3D\<class_BoneConstraint3D\>\` **\<**
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` that apply
transform to the bone which converted from reference.

::: {#description .classref-introduction-group .section}
## Description

Apply the copied transform of the bone set by
:ref:\`BoneConstraint3D.set_reference_bone()\<class_BoneConstraint3D_method_set_reference_bone\>\`
to the bone set by
:ref:\`BoneConstraint3D.set_apply_bone()\<class_BoneConstraint3D_method_set_apply_bone\>\`
about the specific axis with remapping it with some options.

There are 4 ways to apply the transform, depending on the combination of
:ref:\`set_relative()\<class_ConvertTransformModifier3D_method_set_relative\>\`
and
:ref:\`set_additive()\<class_ConvertTransformModifier3D_method_set_additive\>\`.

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

**Note:** If there is a rotation greater than `180`{.docutils .literal}
degrees with constrained axes, flipping may occur.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ----------------------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`setting_count\<class_ConvertTransformModifier3D_property_setting_count\>\`   `0`{.docutils .literal}
  --------------------------- ----------------------------------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Axis\<enum_Vector3_Axis\>\`                                        :ref:\`get_apply_axis\<class_ConvertTransformModifier3D_method_get_apply_axis\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                             :ref:\`get_apply_range_max\<class_ConvertTransformModifier3D_method_get_apply_range_max\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                             :ref:\`get_apply_range_min\<class_ConvertTransformModifier3D_method_get_apply_range_min\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`   :ref:\`get_apply_transform_mode\<class_ConvertTransformModifier3D_method_get_apply_transform_mode\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Axis\<enum_Vector3_Axis\>\`                                        :ref:\`get_reference_axis\<class_ConvertTransformModifier3D_method_get_reference_axis\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                             :ref:\`get_reference_range_max\<class_ConvertTransformModifier3D_method_get_reference_range_max\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                             :ref:\`get_reference_range_min\<class_ConvertTransformModifier3D_method_get_reference_range_min\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`   :ref:\`get_reference_transform_mode\<class_ConvertTransformModifier3D_method_get_reference_transform_mode\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                               :ref:\`is_additive\<class_ConvertTransformModifier3D_method_is_additive\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                               :ref:\`is_relative\<class_ConvertTransformModifier3D_method_is_relative\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                  :ref:\`set_additive\<class_ConvertTransformModifier3D_method_set_additive\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                  :ref:\`set_apply_axis\<class_ConvertTransformModifier3D_method_set_apply_axis\>\`(index: :ref:\`int\<class_int\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`)
  \|void\|                                                                  :ref:\`set_apply_range_max\<class_ConvertTransformModifier3D_method_set_apply_range_max\>\`(index: :ref:\`int\<class_int\>\`, range_max: :ref:\`float\<class_float\>\`)
  \|void\|                                                                  :ref:\`set_apply_range_min\<class_ConvertTransformModifier3D_method_set_apply_range_min\>\`(index: :ref:\`int\<class_int\>\`, range_min: :ref:\`float\<class_float\>\`)
  \|void\|                                                                  :ref:\`set_apply_transform_mode\<class_ConvertTransformModifier3D_method_set_apply_transform_mode\>\`(index: :ref:\`int\<class_int\>\`, transform_mode: :ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`)
  \|void\|                                                                  :ref:\`set_reference_axis\<class_ConvertTransformModifier3D_method_set_reference_axis\>\`(index: :ref:\`int\<class_int\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`)
  \|void\|                                                                  :ref:\`set_reference_range_max\<class_ConvertTransformModifier3D_method_set_reference_range_max\>\`(index: :ref:\`int\<class_int\>\`, range_max: :ref:\`float\<class_float\>\`)
  \|void\|                                                                  :ref:\`set_reference_range_min\<class_ConvertTransformModifier3D_method_set_reference_range_min\>\`(index: :ref:\`int\<class_int\>\`, range_min: :ref:\`float\<class_float\>\`)
  \|void\|                                                                  :ref:\`set_reference_transform_mode\<class_ConvertTransformModifier3D_method_set_reference_transform_mode\>\`(index: :ref:\`int\<class_int\>\`, transform_mode: :ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`)
  \|void\|                                                                  :ref:\`set_relative\<class_ConvertTransformModifier3D_method_set_relative\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  ------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TransformMode**:
:ref:\`🔗\<enum_ConvertTransformModifier3D_TransformMode\>\`

:ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`
**TRANSFORM_MODE_POSITION** = `0`{.docutils .literal}

Convert with position. Transfer the difference.

:ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`
**TRANSFORM_MODE_ROTATION** = `1`{.docutils .literal}

Convert with rotation. The angle is the roll for the specified axis.

:ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`
**TRANSFORM_MODE_SCALE** = `2`{.docutils .literal}

Convert with scale. Transfers the ratio, not the difference.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **setting_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_ConvertTransformModifier3D_property_setting_count\>\`

- \|void\| **set_setting_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_setting_count**()

The number of settings in the modifier.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Axis\<enum_Vector3_Axis\>\` **get_apply_axis**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_get_apply_axis\>\`

Returns the axis of the remapping destination transform.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_apply_range_max**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_get_apply_range_max\>\`

Returns the maximum value of the remapping destination range.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_apply_range_min**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_get_apply_range_min\>\`

Returns the minimum value of the remapping destination range.

------------------------------------------------------------------------

:ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`
**get_apply_transform_mode**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_get_apply_transform_mode\>\`

Returns the operation of the remapping destination transform.

------------------------------------------------------------------------

:ref:\`Axis\<enum_Vector3_Axis\>\` **get_reference_axis**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_get_reference_axis\>\`

Returns the axis of the remapping source transform.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_reference_range_max**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_get_reference_range_max\>\`

Returns the maximum value of the remapping source range.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_reference_range_min**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_get_reference_range_min\>\`

Returns the minimum value of the remapping source range.

------------------------------------------------------------------------

:ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`
**get_reference_transform_mode**(index: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_get_reference_transform_mode\>\`

Returns the operation of the remapping source transform.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_additive**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_is_additive\>\`

Returns `true`{.docutils .literal} if the additive option is enabled in
the setting at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_relative**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ConvertTransformModifier3D_method_is_relative\>\`

Returns `true`{.docutils .literal} if the relative option is enabled in
the setting at `index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_additive**(index: :ref:\`int\<class_int\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_additive\>\`

Sets additive option in the setting at `index`{.docutils .literal} to
`enabled`{.docutils .literal}. This mainly affects the process of
applying transform to the
:ref:\`BoneConstraint3D.set_apply_bone()\<class_BoneConstraint3D_method_set_apply_bone\>\`.

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
processed transform is added to the pose of the current apply bone.

If sets `enabled`{.docutils .literal} to `false`{.docutils .literal},
the pose of the current apply bone is replaced with the processed
transform. However, if set
:ref:\`set_relative()\<class_ConvertTransformModifier3D_method_set_relative\>\`
to `true`{.docutils .literal}, the transform is relative to rest.

------------------------------------------------------------------------

\|void\| **set_apply_axis**(index: :ref:\`int\<class_int\>\`, axis:
:ref:\`Axis\<enum_Vector3_Axis\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_apply_axis\>\`

Sets the axis of the remapping destination transform.

------------------------------------------------------------------------

\|void\| **set_apply_range_max**(index: :ref:\`int\<class_int\>\`,
range_max: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_apply_range_max\>\`

Sets the maximum value of the remapping destination range.

------------------------------------------------------------------------

\|void\| **set_apply_range_min**(index: :ref:\`int\<class_int\>\`,
range_min: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_apply_range_min\>\`

Sets the minimum value of the remapping destination range.

------------------------------------------------------------------------

\|void\| **set_apply_transform_mode**(index: :ref:\`int\<class_int\>\`,
transform_mode:
:ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_apply_transform_mode\>\`

Sets the operation of the remapping destination transform.

------------------------------------------------------------------------

\|void\| **set_reference_axis**(index: :ref:\`int\<class_int\>\`, axis:
:ref:\`Axis\<enum_Vector3_Axis\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_reference_axis\>\`

Sets the axis of the remapping source transform.

------------------------------------------------------------------------

\|void\| **set_reference_range_max**(index: :ref:\`int\<class_int\>\`,
range_max: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_reference_range_max\>\`

Sets the maximum value of the remapping source range.

------------------------------------------------------------------------

\|void\| **set_reference_range_min**(index: :ref:\`int\<class_int\>\`,
range_min: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_reference_range_min\>\`

Sets the minimum value of the remapping source range.

------------------------------------------------------------------------

\|void\| **set_reference_transform_mode**(index:
:ref:\`int\<class_int\>\`, transform_mode:
:ref:\`TransformMode\<enum_ConvertTransformModifier3D_TransformMode\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_reference_transform_mode\>\`

Sets the operation of the remapping source transform.

------------------------------------------------------------------------

\|void\| **set_relative**(index: :ref:\`int\<class_int\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ConvertTransformModifier3D_method_set_relative\>\`

Sets relative option in the setting at `index`{.docutils .literal} to
`enabled`{.docutils .literal}.

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
extracted and applying transform is relative to the rest.

If sets `enabled`{.docutils .literal} to `false`{.docutils .literal},
the extracted transform is absolute.
:::
:::::::::
::::::::::
