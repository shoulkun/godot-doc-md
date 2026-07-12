:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#boneconstraint3d .section}
[]{#class-boneconstraint3d}

# BoneConstraint3D

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`AimModifier3D\<class_AimModifier3D\>\`,
:ref:\`ConvertTransformModifier3D\<class_ConvertTransformModifier3D\>\`,
:ref:\`CopyTransformModifier3D\<class_CopyTransformModifier3D\>\`

A node that may modify Skeleton3D\'s bone with associating the two
bones.

::: {#description .classref-introduction-group .section}
## Description

Base class of :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
that modifies the bone set in
:ref:\`set_apply_bone()\<class_BoneConstraint3D_method_set_apply_bone\>\`
based on the transform of the bone retrieved by
:ref:\`get_reference_bone()\<class_BoneConstraint3D_method_get_reference_bone\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                        :ref:\`clear_setting\<class_BoneConstraint3D_method_clear_setting\>\`()
  :ref:\`float\<class_float\>\`                                   :ref:\`get_amount\<class_BoneConstraint3D_method_get_amount\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                       :ref:\`get_apply_bone\<class_BoneConstraint3D_method_get_apply_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                 :ref:\`get_apply_bone_name\<class_BoneConstraint3D_method_get_apply_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                       :ref:\`get_reference_bone\<class_BoneConstraint3D_method_get_reference_bone\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                 :ref:\`get_reference_bone_name\<class_BoneConstraint3D_method_get_reference_bone_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                             :ref:\`get_reference_node\<class_BoneConstraint3D_method_get_reference_node\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`ReferenceType\<enum_BoneConstraint3D_ReferenceType\>\`   :ref:\`get_reference_type\<class_BoneConstraint3D_method_get_reference_type\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                       :ref:\`get_setting_count\<class_BoneConstraint3D_method_get_setting_count\>\`() \|const\|
  \|void\|                                                        :ref:\`set_amount\<class_BoneConstraint3D_method_set_amount\>\`(index: :ref:\`int\<class_int\>\`, amount: :ref:\`float\<class_float\>\`)
  \|void\|                                                        :ref:\`set_apply_bone\<class_BoneConstraint3D_method_set_apply_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                                                        :ref:\`set_apply_bone_name\<class_BoneConstraint3D_method_set_apply_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                        :ref:\`set_reference_bone\<class_BoneConstraint3D_method_set_reference_bone\>\`(index: :ref:\`int\<class_int\>\`, bone: :ref:\`int\<class_int\>\`)
  \|void\|                                                        :ref:\`set_reference_bone_name\<class_BoneConstraint3D_method_set_reference_bone_name\>\`(index: :ref:\`int\<class_int\>\`, bone_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                        :ref:\`set_reference_node\<class_BoneConstraint3D_method_set_reference_node\>\`(index: :ref:\`int\<class_int\>\`, node: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                                                        :ref:\`set_reference_type\<class_BoneConstraint3D_method_set_reference_type\>\`(index: :ref:\`int\<class_int\>\`, type: :ref:\`ReferenceType\<enum_BoneConstraint3D_ReferenceType\>\`)
  \|void\|                                                        :ref:\`set_setting_count\<class_BoneConstraint3D_method_set_setting_count\>\`(count: :ref:\`int\<class_int\>\`)
  --------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ReferenceType**:
:ref:\`🔗\<enum_BoneConstraint3D_ReferenceType\>\`

:ref:\`ReferenceType\<enum_BoneConstraint3D_ReferenceType\>\`
**REFERENCE_TYPE_BONE** = `0`{.docutils .literal}

The reference target is a bone. In this case, the reference target
spaces is local space.

:ref:\`ReferenceType\<enum_BoneConstraint3D_ReferenceType\>\`
**REFERENCE_TYPE_NODE** = `1`{.docutils .literal}

The reference target is a :ref:\`Node3D\<class_Node3D\>\`. In this case,
the reference target spaces is model space.

In other words, the reference target\'s coordinates are treated as if it
were placed directly under :ref:\`Skeleton3D\<class_Skeleton3D\>\` which
parent of the **BoneConstraint3D**.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear_setting**()
:ref:\`🔗\<class_BoneConstraint3D_method_clear_setting\>\`

Clear all settings.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_amount**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneConstraint3D_method_get_amount\>\`

Returns the apply amount of the setting at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_apply_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneConstraint3D_method_get_apply_bone\>\`

Returns the apply bone of the setting at `index`{.docutils .literal}.
This bone will be modified.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_apply_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneConstraint3D_method_get_apply_bone_name\>\`

Returns the apply bone name of the setting at `index`{.docutils
.literal}. This bone will be modified.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_reference_bone**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneConstraint3D_method_get_reference_bone\>\`

Returns the reference bone of the setting at `index`{.docutils
.literal}.

This bone will be only referenced and not modified by this modifier.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_reference_bone_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneConstraint3D_method_get_reference_bone_name\>\`

Returns the reference bone name of the setting at `index`{.docutils
.literal}.

This bone will be only referenced and not modified by this modifier.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_reference_node**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneConstraint3D_method_get_reference_node\>\`

Returns the reference node path of the setting at `index`{.docutils
.literal}.

This node will be only referenced and not modified by this modifier.

------------------------------------------------------------------------

:ref:\`ReferenceType\<enum_BoneConstraint3D_ReferenceType\>\`
**get_reference_type**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_BoneConstraint3D_method_get_reference_type\>\`

Returns the reference target type of the setting at `index`{.docutils
.literal}. See also
:ref:\`ReferenceType\<enum_BoneConstraint3D_ReferenceType\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_setting_count**() \|const\|
:ref:\`🔗\<class_BoneConstraint3D_method_get_setting_count\>\`

Returns the number of settings in the modifier.

------------------------------------------------------------------------

\|void\| **set_amount**(index: :ref:\`int\<class_int\>\`, amount:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_BoneConstraint3D_method_set_amount\>\`

Sets the apply amount of the setting at `index`{.docutils .literal} to
`amount`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_apply_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_BoneConstraint3D_method_set_apply_bone\>\`

Sets the apply bone of the setting at `index`{.docutils .literal} to
`bone`{.docutils .literal}. This bone will be modified.

------------------------------------------------------------------------

\|void\| **set_apply_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_BoneConstraint3D_method_set_apply_bone_name\>\`

Sets the apply bone of the setting at `index`{.docutils .literal} to
`bone_name`{.docutils .literal}. This bone will be modified.

------------------------------------------------------------------------

\|void\| **set_reference_bone**(index: :ref:\`int\<class_int\>\`, bone:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_BoneConstraint3D_method_set_reference_bone\>\`

Sets the reference bone of the setting at `index`{.docutils .literal} to
`bone`{.docutils .literal}.

This bone will be only referenced and not modified by this modifier.

------------------------------------------------------------------------

\|void\| **set_reference_bone_name**(index: :ref:\`int\<class_int\>\`,
bone_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_BoneConstraint3D_method_set_reference_bone_name\>\`

Sets the reference bone of the setting at `index`{.docutils .literal} to
`bone_name`{.docutils .literal}.

This bone will be only referenced and not modified by this modifier.

------------------------------------------------------------------------

\|void\| **set_reference_node**(index: :ref:\`int\<class_int\>\`, node:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_BoneConstraint3D_method_set_reference_node\>\`

Sets the reference node path of the setting at `index`{.docutils
.literal} to `node`{.docutils .literal}.

This node will be only referenced and not modified by this modifier.

------------------------------------------------------------------------

\|void\| **set_reference_type**(index: :ref:\`int\<class_int\>\`, type:
:ref:\`ReferenceType\<enum_BoneConstraint3D_ReferenceType\>\`)
:ref:\`🔗\<class_BoneConstraint3D_method_set_reference_type\>\`

Sets the reference target type of the setting at `index`{.docutils
.literal} to `type`{.docutils .literal}. See also
:ref:\`ReferenceType\<enum_BoneConstraint3D_ReferenceType\>\`.

------------------------------------------------------------------------

\|void\| **set_setting_count**(count: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_BoneConstraint3D_method_set_setting_count\>\`

Sets the number of settings in the modifier.
:::
:::::::
::::::::
