github_url
:   hide

# AnimationNodeBlendTree {#class_AnimationNodeBlendTree}

**Inherits:** [AnimationRootNode](#class_AnimationRootNode) **\<** [AnimationNode](#class_AnimationNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A sub-tree of many type [AnimationNode](#class_AnimationNode)s used for complex animations. Used by [AnimationTree](#class_AnimationTree).

## Description

This animation node may contain a sub-tree of any other type animation nodes, such as [AnimationNodeTransition](#class_AnimationNodeTransition), [AnimationNodeBlend2](#class_AnimationNodeBlend2), [AnimationNodeBlend3](#class_AnimationNodeBlend3), [AnimationNodeOneShot](#class_AnimationNodeOneShot), etc. This is one of the most commonly used animation node roots.

An [AnimationNodeOutput](#class_AnimationNodeOutput) node named `output` is created by default.

## Tutorials

- [Using AnimationTree](tutorials/animation/animation_tree.md)

## Properties

## Methods

------------------------------------------------------------------------

## Signals

::: {#class_AnimationNodeBlendTree_signal_node_changed}
:::

**node_changed**(node_name: [StringName](#class_StringName)) [🔗](#class_AnimationNodeBlendTree_signal_node_changed)

Emitted when the input port information is changed.

------------------------------------------------------------------------

## Constants

::: {#class_AnimationNodeBlendTree_constant_CONNECTION_OK}
:::

**CONNECTION_OK** = `0` [🔗](#class_AnimationNodeBlendTree_constant_CONNECTION_OK)

The connection was successful.

::: {#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_NO_INPUT}
:::

**CONNECTION_ERROR_NO_INPUT** = `1` [🔗](#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_NO_INPUT)

The input node is `null`.

::: {#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_NO_INPUT_INDEX}
:::

**CONNECTION_ERROR_NO_INPUT_INDEX** = `2` [🔗](#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_NO_INPUT_INDEX)

The specified input port is out of range.

::: {#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_NO_OUTPUT}
:::

**CONNECTION_ERROR_NO_OUTPUT** = `3` [🔗](#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_NO_OUTPUT)

The output node is `null`.

::: {#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_SAME_NODE}
:::

**CONNECTION_ERROR_SAME_NODE** = `4` [🔗](#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_SAME_NODE)

Input and output nodes are the same.

::: {#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_CONNECTION_EXISTS}
:::

**CONNECTION_ERROR_CONNECTION_EXISTS** = `5` [🔗](#class_AnimationNodeBlendTree_constant_CONNECTION_ERROR_CONNECTION_EXISTS)

The specified connection already exists.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_AnimationNodeBlendTree_property_graph_offset}
:::

[Vector2](#class_Vector2) **graph_offset** = `Vector2(0, 0)` [🔗](#class_AnimationNodeBlendTree_property_graph_offset)

- void (No return value.) **set_graph_offset**(value: [Vector2](#class_Vector2))
- [Vector2](#class_Vector2) **get_graph_offset**()

The global offset of all sub animation nodes.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_AnimationNodeBlendTree_method_add_node}
:::

void (No return value.) **add_node**(name: [StringName](#class_StringName), node: [AnimationNode](#class_AnimationNode), position: [Vector2](#class_Vector2) = Vector2(0, 0)) [🔗](#class_AnimationNodeBlendTree_method_add_node)

Adds an [AnimationNode](#class_AnimationNode) at the given `position`. The `name` is used to identify the created sub animation node later.

------------------------------------------------------------------------

::: {#class_AnimationNodeBlendTree_method_connect_node}
:::

void (No return value.) **connect_node**(input_node: [StringName](#class_StringName), input_index: [int](#class_int), output_node: [StringName](#class_StringName)) [🔗](#class_AnimationNodeBlendTree_method_connect_node)

Connects the output of an [AnimationNode](#class_AnimationNode) as input for another [AnimationNode](#class_AnimationNode), at the input port specified by `input_index`.

------------------------------------------------------------------------

::: {#class_AnimationNodeBlendTree_method_disconnect_node}
:::

void (No return value.) **disconnect_node**(input_node: [StringName](#class_StringName), input_index: [int](#class_int)) [🔗](#class_AnimationNodeBlendTree_method_disconnect_node)

Disconnects the animation node connected to the specified input.

------------------------------------------------------------------------

::: {#class_AnimationNodeBlendTree_method_get_node}
:::

[AnimationNode](#class_AnimationNode) **get_node**(name: [StringName](#class_StringName)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNodeBlendTree_method_get_node)

Returns the sub animation node with the specified `name`.

------------------------------------------------------------------------

::: {#class_AnimationNodeBlendTree_method_get_node_list}
:::

[Array](#class_Array)\[[StringName](#class_StringName)\] **get_node_list**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNodeBlendTree_method_get_node_list)

Returns a list containing the names of all sub animation nodes in this blend tree.

------------------------------------------------------------------------

::: {#class_AnimationNodeBlendTree_method_get_node_position}
:::

[Vector2](#class_Vector2) **get_node_position**(name: [StringName](#class_StringName)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNodeBlendTree_method_get_node_position)

Returns the position of the sub animation node with the specified `name`.

------------------------------------------------------------------------

::: {#class_AnimationNodeBlendTree_method_has_node}
:::

[bool](#class_bool) **has_node**(name: [StringName](#class_StringName)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNodeBlendTree_method_has_node)

Returns `true` if a sub animation node with specified `name` exists.

------------------------------------------------------------------------

::: {#class_AnimationNodeBlendTree_method_remove_node}
:::

void (No return value.) **remove_node**(name: [StringName](#class_StringName)) [🔗](#class_AnimationNodeBlendTree_method_remove_node)

Removes a sub animation node.

------------------------------------------------------------------------

::: {#class_AnimationNodeBlendTree_method_rename_node}
:::

void (No return value.) **rename_node**(name: [StringName](#class_StringName), new_name: [StringName](#class_StringName)) [🔗](#class_AnimationNodeBlendTree_method_rename_node)

Changes the name of a sub animation node.

------------------------------------------------------------------------

::: {#class_AnimationNodeBlendTree_method_set_node_position}
:::

void (No return value.) **set_node_position**(name: [StringName](#class_StringName), position: [Vector2](#class_Vector2)) [🔗](#class_AnimationNodeBlendTree_method_set_node_position)

Modifies the position of a sub animation node.
