::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#modifierbonetarget3d .section}
[]{#class-modifierbonetarget3d}

# ModifierBoneTarget3D

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

А node that dynamically copies the 3D transform of a bone in its parent
:ref:\`Skeleton3D\<class_Skeleton3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

This node selects a bone in a :ref:\`Skeleton3D\<class_Skeleton3D\>\`
and attaches to it. This means that the **ModifierBoneTarget3D** node
will dynamically copy the 3D transform of the selected bone.

The functionality is similar to
:ref:\`BoneAttachment3D\<class_BoneAttachment3D\>\`, but this node
adopts the :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` cycle
and is intended to be used as another
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`\'s target.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- --------------------------------------------------------------------- ----------------------------------
  :ref:\`int\<class_int\>\`         :ref:\`bone\<class_ModifierBoneTarget3D_property_bone\>\`             [`-1`{.docutils .literal}](.pre)
  :ref:\`String\<class_String\>\`   :ref:\`bone_name\<class_ModifierBoneTarget3D_property_bone_name\>\`   `""`{.docutils .literal}
  --------------------------------- --------------------------------------------------------------------- ----------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **bone** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_ModifierBoneTarget3D_property_bone\>\`

- \|void\| **set_bone**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_bone**()

The index of the attached bone.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **bone_name** = `""`{.docutils .literal}
:ref:\`🔗\<class_ModifierBoneTarget3D_property_bone_name\>\`

- \|void\| **set_bone_name**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_bone_name**()

The name of the attached bone.
:::
::::::
:::::::
