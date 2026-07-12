::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#limitangularvelocitymodifier3d .section}
[]{#class-limitangularvelocitymodifier3d}

# LimitAngularVelocityModifier3D

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Limit bone rotation angular velocity.

::: {#description .classref-introduction-group .section}
## Description

This modifier limits bone rotation angular velocity by comparing poses
between previous and current frame.

You can add bone chains by specifying their root and end bones, then add
the bones between them to a list. Modifier processes either that list or
the bones excluding those in the list depending on the option
:ref:\`exclude\<class_LimitAngularVelocityModifier3D_property_exclude\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ----------------------------------------------------------------------------------------------------- ---------------------------------
  :ref:\`int\<class_int\>\`       :ref:\`chain_count\<class_LimitAngularVelocityModifier3D_property_chain_count\>\`                     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`exclude\<class_LimitAngularVelocityModifier3D_property_exclude\>\`                             `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`joint_count\<class_LimitAngularVelocityModifier3D_property_joint_count\>\`                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`max_angular_velocity\<class_LimitAngularVelocityModifier3D_property_max_angular_velocity\>\`   `6.2831855`{.docutils .literal}
  ------------------------------- ----------------------------------------------------------------------------------------------------- ---------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                          :ref:\`clear_chains\<class_LimitAngularVelocityModifier3D_method_clear_chains\>\`()
  :ref:\`int\<class_int\>\`         :ref:\`get_end_bone\<class_LimitAngularVelocityModifier3D_method_get_end_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`   :ref:\`get_end_bone_name\<class_LimitAngularVelocityModifier3D_method_get_end_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`         :ref:\`get_root_bone\<class_LimitAngularVelocityModifier3D_method_get_root_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`   :ref:\`get_root_bone_name\<class_LimitAngularVelocityModifier3D_method_get_root_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                          :ref:\`reset\<class_LimitAngularVelocityModifier3D_method_reset\>\`()
  \|void\|                          :ref:\`set_end_bone\<class_LimitAngularVelocityModifier3D_method_set_end_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                          :ref:\`set_end_bone_name\<class_LimitAngularVelocityModifier3D_method_set_end_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  \|void\|                          :ref:\`set_root_bone\<class_LimitAngularVelocityModifier3D_method_set_root_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                          :ref:\`set_root_bone_name\<class_LimitAngularVelocityModifier3D_method_set_root_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  --------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **chain_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_property_chain_count\>\`

- \|void\| **set_chain_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_chain_count**()

The number of chains.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **exclude** = `false`{.docutils .literal}
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_property_exclude\>\`

- \|void\| **set_exclude**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_exclude**()

If `true`{.docutils .literal}, the modifier processes bones not included
in the bone list.

If `false`{.docutils .literal}, the bones processed by the modifier are
equal to the bone list.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **joint_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_property_joint_count\>\`

The number of joints in the list which created by chains dynamically.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **max_angular_velocity** =
`6.2831855`{.docutils .literal}
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_property_max_angular_velocity\>\`

- \|void\| **set_max_angular_velocity**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_max_angular_velocity**()

The maximum angular velocity per second.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear_chains**()
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_clear_chains\>\`

Clear all chains.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_end_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_get_end_bone\>\`

Returns the end bone index of the bone chain.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_end_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_get_end_bone_name\>\`

Returns the end bone name of the bone chain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_root_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_get_root_bone\>\`

Returns the root bone index of the bone chain.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_root_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_get_root_bone_name\>\`

Returns the root bone name of the bone chain.

------------------------------------------------------------------------

\|void\| **reset**()
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_reset\>\`

Sets the reference pose for angle comparison to the current pose with
the influence of constraints removed. This function is automatically
triggered when joints change or upon activation.

------------------------------------------------------------------------

\|void\| **set_end_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_set_end_bone\>\`

Sets the end bone index of the bone chain.

------------------------------------------------------------------------

\|void\| **set_end_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_set_end_bone_name\>\`

Sets the end bone name of the bone chain.

**Note:** End bone must be the root bone or a child of the root bone.

------------------------------------------------------------------------

\|void\| **set_root_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_set_root_bone\>\`

Sets the root bone index of the bone chain.

------------------------------------------------------------------------

\|void\| **set_root_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_LimitAngularVelocityModifier3D_method_set_root_bone_name\>\`

Sets the root bone name of the bone chain.
:::
::::::::
:::::::::
