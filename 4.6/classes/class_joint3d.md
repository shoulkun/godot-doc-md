:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#joint3d .section}
[]{#class-joint3d}

# Joint3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`ConeTwistJoint3D\<class_ConeTwistJoint3D\>\`,
:ref:\`Generic6DOFJoint3D\<class_Generic6DOFJoint3D\>\`,
:ref:\`HingeJoint3D\<class_HingeJoint3D\>\`,
:ref:\`PinJoint3D\<class_PinJoint3D\>\`,
:ref:\`SliderJoint3D\<class_SliderJoint3D\>\`

Abstract base class for all 3D physics joints.

::: {#description .classref-introduction-group .section}
## Description

Abstract base class for all joints in 3D physics. 3D joints bind
together two physics bodies
(:ref:\`node_a\<class_Joint3D_property_node_a\>\` and
:ref:\`node_b\<class_Joint3D_property_node_b\>\`) and apply a
constraint. If only one body is defined, it is attached to a fixed
:ref:\`StaticBody3D\<class_StaticBody3D\>\` without collision shapes.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3D Truck Town
  Demo](https://godotengine.org/asset-library/asset/2752){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ---------------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`bool\<class_bool\>\`           :ref:\`exclude_nodes_from_collision\<class_Joint3D_property_exclude_nodes_from_collision\>\`   `true`{.docutils .literal}
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`node_a\<class_Joint3D_property_node_a\>\`                                               [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`node_b\<class_Joint3D_property_node_b\>\`                                               [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`             :ref:\`solver_priority\<class_Joint3D_property_solver_priority\>\`                             `1`{.docutils .literal}
  ------------------------------------- ---------------------------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- --------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`   :ref:\`get_rid\<class_Joint3D_method_get_rid\>\`() \|const\|
  --------------------------- --------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **exclude_nodes_from_collision** =
`true`{.docutils .literal}
:ref:\`🔗\<class_Joint3D_property_exclude_nodes_from_collision\>\`

- \|void\| **set_exclude_nodes_from_collision**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_exclude_nodes_from_collision**()

If `true`{.docutils .literal}, the two bodies bound together do not
collide with each other.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **node_a** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_Joint3D_property_node_a\>\`

- \|void\| **set_node_a**(value: :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_node_a**()

Path to the first node (A) attached to the joint. The node must inherit
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`.

If left empty and :ref:\`node_b\<class_Joint3D_property_node_b\>\` is
set, the body is attached to a fixed
:ref:\`StaticBody3D\<class_StaticBody3D\>\` without collision shapes.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **node_b** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_Joint3D_property_node_b\>\`

- \|void\| **set_node_b**(value: :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_node_b**()

Path to the second node (B) attached to the joint. The node must inherit
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`.

If left empty and :ref:\`node_a\<class_Joint3D_property_node_a\>\` is
set, the body is attached to a fixed
:ref:\`StaticBody3D\<class_StaticBody3D\>\` without collision shapes.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **solver_priority** = `1`{.docutils .literal}
:ref:\`🔗\<class_Joint3D_property_solver_priority\>\`

- \|void\| **set_solver_priority**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_solver_priority**()

The priority used to define which solver is executed first for multiple
joints. The lower the value, the higher the priority.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RID\<class_RID\>\` **get_rid**() \|const\|
:ref:\`🔗\<class_Joint3D_method_get_rid\>\`

Returns the joint\'s internal :ref:\`RID\<class_RID\>\` from the
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`.
:::
:::::::::
::::::::::
