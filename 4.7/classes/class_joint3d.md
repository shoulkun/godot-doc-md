github_url
:   hide

# Joint3D {#class_Joint3D}

**Inherits:** [Node3D](#class_Node3D) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

**Inherited By:** [ConeTwistJoint3D](#class_ConeTwistJoint3D), [Generic6DOFJoint3D](#class_Generic6DOFJoint3D), [HingeJoint3D](#class_HingeJoint3D), [PinJoint3D](#class_PinJoint3D), [SliderJoint3D](#class_SliderJoint3D)

Abstract base class for all 3D physics joints.

## Description

Abstract base class for all joints in 3D physics. 3D joints bind together two physics bodies ([node_a](#class_Joint3D_property_node_a) and [node_b](#class_Joint3D_property_node_b)) and apply a constraint. If only one body is defined, it is attached to a fixed [StaticBody3D](#class_StaticBody3D) without collision shapes.

## Tutorials

- [3D Truck Town Demo](https://godotengine.org/asset-library/asset/2752)

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_Joint3D_property_exclude_nodes_from_collision}
:::

[bool](#class_bool) **exclude_nodes_from_collision** = `true` [🔗](#class_Joint3D_property_exclude_nodes_from_collision)

- void (No return value.) **set_exclude_nodes_from_collision**(value: [bool](#class_bool))
- [bool](#class_bool) **get_exclude_nodes_from_collision**()

If `true`, the two bodies bound together do not collide with each other.

------------------------------------------------------------------------

::: {#class_Joint3D_property_node_a}
:::

[NodePath](#class_NodePath) **node_a** = `NodePath("")` [🔗](#class_Joint3D_property_node_a)

- void (No return value.) **set_node_a**(value: [NodePath](#class_NodePath))
- [NodePath](#class_NodePath) **get_node_a**()

Path to the first node (A) attached to the joint. The node must inherit [PhysicsBody3D](#class_PhysicsBody3D).

If left empty and [node_b](#class_Joint3D_property_node_b) is set, the body is attached to a fixed [StaticBody3D](#class_StaticBody3D) without collision shapes.

------------------------------------------------------------------------

::: {#class_Joint3D_property_node_b}
:::

[NodePath](#class_NodePath) **node_b** = `NodePath("")` [🔗](#class_Joint3D_property_node_b)

- void (No return value.) **set_node_b**(value: [NodePath](#class_NodePath))
- [NodePath](#class_NodePath) **get_node_b**()

Path to the second node (B) attached to the joint. The node must inherit [PhysicsBody3D](#class_PhysicsBody3D).

If left empty and [node_a](#class_Joint3D_property_node_a) is set, the body is attached to a fixed [StaticBody3D](#class_StaticBody3D) without collision shapes.

------------------------------------------------------------------------

::: {#class_Joint3D_property_solver_priority}
:::

[int](#class_int) **solver_priority** = `1` [🔗](#class_Joint3D_property_solver_priority)

- void (No return value.) **set_solver_priority**(value: [int](#class_int))
- [int](#class_int) **get_solver_priority**()

The priority used to define which solver is executed first for multiple joints. The lower the value, the higher the priority.

\*\*Note:\*\* Only supported when using GodotPhysics3D. This property is ignored when using Jolt Physics.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_Joint3D_method_get_rid}
:::

[RID](#class_RID) **get_rid**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Joint3D_method_get_rid)

Returns the joint\'s internal [RID](#class_RID) from the [PhysicsServer3D](#class_PhysicsServer3D).
