::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#physicalbone2d .section}
[]{#class-physicalbone2d}

# PhysicalBone2D

**Inherits:** :ref:\`RigidBody2D\<class_RigidBody2D\>\` **\<**
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` **\<**
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\` **\<**
:ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A :ref:\`RigidBody2D\<class_RigidBody2D\>\`-derived node used to make
:ref:\`Bone2D\<class_Bone2D\>\`s in a
:ref:\`Skeleton2D\<class_Skeleton2D\>\` react to physics.

::: {#description .classref-introduction-group .section}
## Description

The **PhysicalBone2D** node is a
:ref:\`RigidBody2D\<class_RigidBody2D\>\`-based node that can be used to
make :ref:\`Bone2D\<class_Bone2D\>\`s in a
:ref:\`Skeleton2D\<class_Skeleton2D\>\` react to physics.

**Note:** To make the :ref:\`Bone2D\<class_Bone2D\>\`s visually follow
the **PhysicalBone2D** node, use a
:ref:\`SkeletonModification2DPhysicalBones\<class_SkeletonModification2DPhysicalBones\>\`
modification on the :ref:\`Skeleton2D\<class_Skeleton2D\>\` parent.

**Note:** The **PhysicalBone2D** node does not automatically create a
:ref:\`Joint2D\<class_Joint2D\>\` node to keep **PhysicalBone2D** nodes
together. They must be created manually. For most cases, you want to use
a :ref:\`PinJoint2D\<class_PinJoint2D\>\` node. The **PhysicalBone2D**
node will automatically configure the :ref:\`Joint2D\<class_Joint2D\>\`
node once it\'s been added as a child node.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- --------------------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`bool\<class_bool\>\`           :ref:\`auto_configure_joint\<class_PhysicalBone2D_property_auto_configure_joint\>\`                 `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`bone2d_index\<class_PhysicalBone2D_property_bone2d_index\>\`                                 [`-1`{.docutils .literal}](.pre)
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`bone2d_nodepath\<class_PhysicalBone2D_property_bone2d_nodepath\>\`                           [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`           :ref:\`follow_bone_when_simulating\<class_PhysicalBone2D_property_follow_bone_when_simulating\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`           :ref:\`simulate_physics\<class_PhysicalBone2D_property_simulate_physics\>\`                         `false`{.docutils .literal}
  ------------------------------------- --------------------------------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- -------------------------------------------------------------------------------------------------
  :ref:\`Joint2D\<class_Joint2D\>\`   :ref:\`get_joint\<class_PhysicalBone2D_method_get_joint\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_simulating_physics\<class_PhysicalBone2D_method_is_simulating_physics\>\`() \|const\|
  ----------------------------------- -------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **auto_configure_joint** = `true`{.docutils
.literal}
:ref:\`🔗\<class_PhysicalBone2D_property_auto_configure_joint\>\`

- \|void\| **set_auto_configure_joint**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_auto_configure_joint**()

If `true`{.docutils .literal}, the **PhysicalBone2D** will automatically
configure the first :ref:\`Joint2D\<class_Joint2D\>\` child node. The
automatic configuration is limited to setting up the node properties and
positioning the :ref:\`Joint2D\<class_Joint2D\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **bone2d_index** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_PhysicalBone2D_property_bone2d_index\>\`

- \|void\| **set_bone2d_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_bone2d_index**()

The index of the :ref:\`Bone2D\<class_Bone2D\>\` that this
**PhysicalBone2D** should simulate.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **bone2d_nodepath** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_PhysicalBone2D_property_bone2d_nodepath\>\`

- \|void\| **set_bone2d_nodepath**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_bone2d_nodepath**()

The :ref:\`NodePath\<class_NodePath\>\` to the
:ref:\`Bone2D\<class_Bone2D\>\` that this **PhysicalBone2D** should
simulate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **follow_bone_when_simulating** =
`false`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone2D_property_follow_bone_when_simulating\>\`

- \|void\| **set_follow_bone_when_simulating**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_follow_bone_when_simulating**()

If `true`{.docutils .literal}, the **PhysicalBone2D** will keep the
transform of the bone it is bound to when simulating physics.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **simulate_physics** = `false`{.docutils
.literal} :ref:\`🔗\<class_PhysicalBone2D_property_simulate_physics\>\`

- \|void\| **set_simulate_physics**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_simulate_physics**()

If `true`{.docutils .literal}, the **PhysicalBone2D** will start
simulating using physics. If `false`{.docutils .literal}, the
**PhysicalBone2D** will follow the transform of the
:ref:\`Bone2D\<class_Bone2D\>\` node.

**Note:** To have the :ref:\`Bone2D\<class_Bone2D\>\`s visually follow
the **PhysicalBone2D**, use a
:ref:\`SkeletonModification2DPhysicalBones\<class_SkeletonModification2DPhysicalBones\>\`
modification on the :ref:\`Skeleton2D\<class_Skeleton2D\>\` node with
the :ref:\`Bone2D\<class_Bone2D\>\` nodes.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Joint2D\<class_Joint2D\>\` **get_joint**() \|const\|
:ref:\`🔗\<class_PhysicalBone2D_method_get_joint\>\`

Returns the first :ref:\`Joint2D\<class_Joint2D\>\` child node, if one
exists. This is mainly a helper function to make it easier to get the
:ref:\`Joint2D\<class_Joint2D\>\` that the **PhysicalBone2D** is
autoconfiguring.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_simulating_physics**() \|const\|
:ref:\`🔗\<class_PhysicalBone2D_method_is_simulating_physics\>\`

Returns a boolean that indicates whether the **PhysicalBone2D** is
running and simulating using the Godot 2D physics engine. When
`true`{.docutils .literal}, the PhysicalBone2D node is using physics.
:::
::::::::
:::::::::
