::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#aimmodifier3d .section}
[]{#class-aimmodifier3d}

# AimModifier3D

**Inherits:** :ref:\`BoneConstraint3D\<class_BoneConstraint3D\>\` **\<**
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

The **AimModifier3D** rotates a bone to look at a reference bone.

::: {#description .classref-introduction-group .section}
## Description

This is a simple version of
:ref:\`LookAtModifier3D\<class_LookAtModifier3D\>\` that only allows
bone to the reference without advanced options such as angle limitation
or time-based interpolation.

The feature is simplified, but instead it is implemented with smooth
tracking without euler, see
:ref:\`set_use_euler()\<class_AimModifier3D_method_set_use_euler\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ---------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`setting_count\<class_AimModifier3D_property_setting_count\>\`   `0`{.docutils .literal}
  --------------------------- ---------------------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`   :ref:\`get_forward_axis\<class_AimModifier3D_method_get_forward_axis\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Axis\<enum_Vector3_Axis\>\`                      :ref:\`get_primary_rotation_axis\<class_AimModifier3D_method_get_primary_rotation_axis\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`is_relative\<class_AimModifier3D_method_is_relative\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`is_using_euler\<class_AimModifier3D_method_is_using_euler\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`is_using_secondary_rotation\<class_AimModifier3D_method_is_using_secondary_rotation\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                :ref:\`set_forward_axis\<class_AimModifier3D_method_set_forward_axis\>\`(index: :ref:\`int\<class_int\>\`, axis: :ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`)
  \|void\|                                                :ref:\`set_primary_rotation_axis\<class_AimModifier3D_method_set_primary_rotation_axis\>\`(index: :ref:\`int\<class_int\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\`)
  \|void\|                                                :ref:\`set_relative\<class_AimModifier3D_method_set_relative\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                :ref:\`set_use_euler\<class_AimModifier3D_method_set_use_euler\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                :ref:\`set_use_secondary_rotation\<class_AimModifier3D_method_set_use_secondary_rotation\>\`(index: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  ------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **setting_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_AimModifier3D_property_setting_count\>\`

- \|void\| **set_setting_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_setting_count**()

The number of settings in the modifier.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`
**get_forward_axis**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AimModifier3D_method_get_forward_axis\>\`

Returns the forward axis of the bone.

------------------------------------------------------------------------

:ref:\`Axis\<enum_Vector3_Axis\>\` **get_primary_rotation_axis**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AimModifier3D_method_get_primary_rotation_axis\>\`

Returns the axis of the first rotation. It is enabled only if
:ref:\`is_using_euler()\<class_AimModifier3D_method_is_using_euler\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_relative**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AimModifier3D_method_is_relative\>\`

Returns `true`{.docutils .literal} if the relative option is enabled in
the setting at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_using_euler**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AimModifier3D_method_is_using_euler\>\`

Returns `true`{.docutils .literal} if it provides rotation with using
euler.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_using_secondary_rotation**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AimModifier3D_method_is_using_secondary_rotation\>\`

Returns `true`{.docutils .literal} if it provides rotation by two axes.
It is enabled only if
:ref:\`is_using_euler()\<class_AimModifier3D_method_is_using_euler\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_forward_axis**(index: :ref:\`int\<class_int\>\`, axis:
:ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`)
:ref:\`🔗\<class_AimModifier3D_method_set_forward_axis\>\`

Sets the forward axis of the bone.

------------------------------------------------------------------------

\|void\| **set_primary_rotation_axis**(index: :ref:\`int\<class_int\>\`,
axis: :ref:\`Axis\<enum_Vector3_Axis\>\`)
:ref:\`🔗\<class_AimModifier3D_method_set_primary_rotation_axis\>\`

Sets the axis of the first rotation. It is enabled only if
:ref:\`is_using_euler()\<class_AimModifier3D_method_is_using_euler\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_relative**(index: :ref:\`int\<class_int\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_AimModifier3D_method_set_relative\>\`

Sets relative option in the setting at `index`{.docutils .literal} to
`enabled`{.docutils .literal}.

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, the
rotation is applied relative to the pose.

If sets `enabled`{.docutils .literal} to `false`{.docutils .literal},
the rotation is applied relative to the rest. It means to replace the
current pose with the **AimModifier3D**\'s result.

------------------------------------------------------------------------

\|void\| **set_use_euler**(index: :ref:\`int\<class_int\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_AimModifier3D_method_set_use_euler\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, it
provides rotation with using euler.

If sets `enabled`{.docutils .literal} to `false`{.docutils .literal}, it
provides rotation with using rotation by arc generated from the forward
axis vector and the vector toward the reference.

------------------------------------------------------------------------

\|void\| **set_use_secondary_rotation**(index:
:ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_AimModifier3D_method_set_use_secondary_rotation\>\`

If sets `enabled`{.docutils .literal} to `true`{.docutils .literal}, it
provides rotation by two axes. It is enabled only if
:ref:\`is_using_euler()\<class_AimModifier3D_method_is_using_euler\>\`
is `true`{.docutils .literal}.
:::
::::::::
:::::::::
