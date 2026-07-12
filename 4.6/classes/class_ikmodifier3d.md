:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#ikmodifier3d .section}
[]{#class-ikmodifier3d}

# IKModifier3D

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`ChainIK3D\<class_ChainIK3D\>\`,
:ref:\`TwoBoneIK3D\<class_TwoBoneIK3D\>\`

A node for inverse kinematics which may modify more than one bone.

::: {#description .classref-introduction-group .section}
## Description

Base class of :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`s
that has some joint lists and applies inverse kinematics. This class has
some structs, enums, and helper methods which are useful to solve
inverse kinematics.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Inverse Kinematics Returns to Godot 4.6 -
  IKModifier3D](https://godotengine.org/article/inverse-kinematics-returns-to-godot-4-6/#ikmodifier3d-and-7-child-classes){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ----------------------------------------------------------------------------- ----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`mutable_bone_axes\<class_IKModifier3D_property_mutable_bone_axes\>\`   `true`{.docutils .literal}
  ----------------------------- ----------------------------------------------------------------------------- ----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- -------------------------------------------------------------------------------------------------------------
  \|void\|                    :ref:\`clear_settings\<class_IKModifier3D_method_clear_settings\>\`()
  :ref:\`int\<class_int\>\`   :ref:\`get_setting_count\<class_IKModifier3D_method_get_setting_count\>\`() \|const\|
  \|void\|                    :ref:\`reset\<class_IKModifier3D_method_reset\>\`()
  \|void\|                    :ref:\`set_setting_count\<class_IKModifier3D_method_set_setting_count\>\`(count: :ref:\`int\<class_int\>\`)
  --------------------------- -------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **mutable_bone_axes** = `true`{.docutils
.literal} :ref:\`🔗\<class_IKModifier3D_property_mutable_bone_axes\>\`

- \|void\| **set_mutable_bone_axes**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **are_bone_axes_mutable**()

If `true`{.docutils .literal}, the solver retrieves the bone axis from
the bone pose every frame.

If `false`{.docutils .literal}, the solver retrieves the bone axis from
the bone rest and caches it, which increases performance slightly, but
position changes in the bone pose made before processing this
**IKModifier3D** are ignored.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear_settings**()
:ref:\`🔗\<class_IKModifier3D_method_clear_settings\>\`

Clears all settings.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_setting_count**() \|const\|
:ref:\`🔗\<class_IKModifier3D_method_get_setting_count\>\`

Returns the number of settings.

------------------------------------------------------------------------

\|void\| **reset**() :ref:\`🔗\<class_IKModifier3D_method_reset\>\`

Resets a state with respect to the current bone pose.

------------------------------------------------------------------------

\|void\| **set_setting_count**(count: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_IKModifier3D_method_set_setting_count\>\`

Sets the number of settings.
:::
:::::::::
::::::::::
