::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#skeletonmodification2dphysicalbones .section}
[]{#class-skeletonmodification2dphysicalbones}

# SkeletonModification2DPhysicalBones

**Experimental:** Physical bones may be changed in the future to perform
the position update of :ref:\`Bone2D\<class_Bone2D\>\` on their own,
without needing this resource.

**Inherits:**
:ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A modification that applies the transforms of
:ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\` nodes to
:ref:\`Bone2D\<class_Bone2D\>\` nodes.

::: {#description .classref-introduction-group .section}
## Description

This modification takes the transforms of
:ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\` nodes and applies them
to :ref:\`Bone2D\<class_Bone2D\>\` nodes. This allows the
:ref:\`Bone2D\<class_Bone2D\>\` nodes to react to physics thanks to the
linked :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\` nodes.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ---------------------------------------------------------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`physical_bone_chain_length\<class_SkeletonModification2DPhysicalBones_property_physical_bone_chain_length\>\`   `0`{.docutils .literal}
  --------------------------- ---------------------------------------------------------------------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                              :ref:\`fetch_physical_bones\<class_SkeletonModification2DPhysicalBones_method_fetch_physical_bones\>\`()
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`get_physical_bone_node\<class_SkeletonModification2DPhysicalBones_method_get_physical_bone_node\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                              :ref:\`set_physical_bone_node\<class_SkeletonModification2DPhysicalBones_method_set_physical_bone_node\>\`(joint_idx: :ref:\`int\<class_int\>\`, physicalbone2d_node: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                              :ref:\`start_simulation\<class_SkeletonModification2DPhysicalBones_method_start_simulation\>\`(bones: :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\] = \[\])
  \|void\|                              :ref:\`stop_simulation\<class_SkeletonModification2DPhysicalBones_method_stop_simulation\>\`(bones: :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\] = \[\])
  ------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **physical_bone_chain_length** = `0`{.docutils
.literal}
:ref:\`🔗\<class_SkeletonModification2DPhysicalBones_property_physical_bone_chain_length\>\`

- \|void\| **set_physical_bone_chain_length**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_physical_bone_chain_length**()

The number of :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\` nodes
linked in this modification.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **fetch_physical_bones**()
:ref:\`🔗\<class_SkeletonModification2DPhysicalBones_method_fetch_physical_bones\>\`

Empties the list of :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\`
nodes and populates it with all
:ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\` nodes that are children
of the :ref:\`Skeleton2D\<class_Skeleton2D\>\`.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\`
**get_physical_bone_node**(joint_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_SkeletonModification2DPhysicalBones_method_get_physical_bone_node\>\`

Returns the :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\` node at
`joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_physical_bone_node**(joint_idx:
:ref:\`int\<class_int\>\`, physicalbone2d_node:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SkeletonModification2DPhysicalBones_method_set_physical_bone_node\>\`

Sets the :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\` node at
`joint_idx`{.docutils .literal}.

**Note:** This is just the index used for this modification, not the
bone index used in the :ref:\`Skeleton2D\<class_Skeleton2D\>\`.

------------------------------------------------------------------------

\|void\| **start_simulation**(bones:
:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
= \[\])
:ref:\`🔗\<class_SkeletonModification2DPhysicalBones_method_start_simulation\>\`

Tell the :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\` nodes to start
simulating and interacting with the physics world.

Optionally, an array of bone names can be passed to this function, and
that will cause only :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\`
nodes with those names to start simulating.

------------------------------------------------------------------------

\|void\| **stop_simulation**(bones:
:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
= \[\])
:ref:\`🔗\<class_SkeletonModification2DPhysicalBones_method_stop_simulation\>\`

Tell the :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\` nodes to stop
simulating and interacting with the physics world.

Optionally, an array of bone names can be passed to this function, and
that will cause only :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\`
nodes with those names to stop simulating.
:::
::::::::
:::::::::
