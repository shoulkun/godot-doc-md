github_url
:   hide

# AnimationNode {#class_AnimationNode}

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

**Inherited By:** [AnimationNodeExtension](#class_AnimationNodeExtension), [AnimationNodeOutput](#class_AnimationNodeOutput), [AnimationNodeSync](#class_AnimationNodeSync), [AnimationNodeTimeScale](#class_AnimationNodeTimeScale), [AnimationNodeTimeSeek](#class_AnimationNodeTimeSeek), [AnimationRootNode](#class_AnimationRootNode)

Base class for [AnimationTree](#class_AnimationTree) nodes. Not related to scene nodes.

## Description

Base resource for [AnimationTree](#class_AnimationTree) nodes. In general, it\'s not used directly, but you can create custom ones with custom blending formulas.

Inherit this when creating animation nodes mainly for use in [AnimationNodeBlendTree](#class_AnimationNodeBlendTree), otherwise [AnimationRootNode](#class_AnimationRootNode) should be used instead.

You can access the time information as read-only parameter which is processed and stored in the previous frame for all nodes except [AnimationNodeOutput](#class_AnimationNodeOutput).

\*\*Note:\*\* If multiple inputs exist in the **AnimationNode**, which time information takes precedence depends on the type of **AnimationNode**.

    var current_length = $AnimationTree["parameters/AnimationNodeName/current_length"]
    var current_position = $AnimationTree["parameters/AnimationNodeName/current_position"]
    var current_delta = $AnimationTree["parameters/AnimationNodeName/current_delta"]

## Tutorials

- [Using AnimationTree](tutorials/animation/animation_tree.md)

## Properties

## Methods

------------------------------------------------------------------------

## Signals

::: {#class_AnimationNode_signal_animation_node_removed}
:::

**animation_node_removed**(object_id: [int](#class_int), node_name: [String](#class_String)) [🔗](#class_AnimationNode_signal_animation_node_removed)

Emitted by nodes that inherit from this class and that have an internal tree when one of their animation nodes removes. The animation nodes that emit this signal are [AnimationNodeBlendSpace1D](#class_AnimationNodeBlendSpace1D), [AnimationNodeBlendSpace2D](#class_AnimationNodeBlendSpace2D), [AnimationNodeStateMachine](#class_AnimationNodeStateMachine), and [AnimationNodeBlendTree](#class_AnimationNodeBlendTree).

------------------------------------------------------------------------

::: {#class_AnimationNode_signal_animation_node_renamed}
:::

**animation_node_renamed**(object_id: [int](#class_int), old_name: [String](#class_String), new_name: [String](#class_String)) [🔗](#class_AnimationNode_signal_animation_node_renamed)

Emitted by nodes that inherit from this class and that have an internal tree when one of their animation node names changes. The animation nodes that emit this signal are [AnimationNodeBlendSpace1D](#class_AnimationNodeBlendSpace1D), [AnimationNodeBlendSpace2D](#class_AnimationNodeBlendSpace2D), [AnimationNodeStateMachine](#class_AnimationNodeStateMachine), and [AnimationNodeBlendTree](#class_AnimationNodeBlendTree).

------------------------------------------------------------------------

::: {#class_AnimationNode_signal_node_updated}
:::

**node_updated**(object_id: [int](#class_int)) [🔗](#class_AnimationNode_signal_node_updated)

**Experimental:** This signal may be changed or removed in future versions.

Emitted by [AnimationNodeAnimation](#class_AnimationNodeAnimation) when its [AnimationNodeAnimation.animation](#class_AnimationNodeAnimation_property_animation) resource is changed, or by [AnimationNodeBlendTree](#class_AnimationNodeBlendTree) when its connections change.

------------------------------------------------------------------------

::: {#class_AnimationNode_signal_tree_changed}
:::

**tree_changed**() [🔗](#class_AnimationNode_signal_tree_changed)

Emitted by nodes that inherit from this class and that have an internal tree when one of their animation nodes changes. The animation nodes that emit this signal are [AnimationNodeBlendSpace1D](#class_AnimationNodeBlendSpace1D), [AnimationNodeBlendSpace2D](#class_AnimationNodeBlendSpace2D), [AnimationNodeStateMachine](#class_AnimationNodeStateMachine), [AnimationNodeBlendTree](#class_AnimationNodeBlendTree) and [AnimationNodeTransition](#class_AnimationNodeTransition).

------------------------------------------------------------------------

## Enumerations

::: {#enum_AnimationNode_FilterAction}
:::

enum **FilterAction**: [🔗](#enum_AnimationNode_FilterAction)

::: {#class_AnimationNode_constant_FILTER_IGNORE}
:::

[FilterAction](#enum_AnimationNode_FilterAction) **FILTER_IGNORE** = `0`

Do not use filtering.

::: {#class_AnimationNode_constant_FILTER_PASS}
:::

[FilterAction](#enum_AnimationNode_FilterAction) **FILTER_PASS** = `1`

Paths matching the filter will be allowed to pass.

::: {#class_AnimationNode_constant_FILTER_STOP}
:::

[FilterAction](#enum_AnimationNode_FilterAction) **FILTER_STOP** = `2`

Paths matching the filter will be discarded.

::: {#class_AnimationNode_constant_FILTER_BLEND}
:::

[FilterAction](#enum_AnimationNode_FilterAction) **FILTER_BLEND** = `3`

Paths matching the filter will be blended (by the blend value).

------------------------------------------------------------------------

## Property Descriptions

::: {#class_AnimationNode_property_filter_enabled}
:::

[bool](#class_bool) **filter_enabled** [🔗](#class_AnimationNode_property_filter_enabled)

- void (No return value.) **set_filter_enabled**(value: [bool](#class_bool))
- [bool](#class_bool) **is_filter_enabled**()

If `true`, filtering is enabled.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_AnimationNode_private_method__get_caption}
:::

[String](#class_String) **\_get_caption**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_private_method__get_caption)

When inheriting from [AnimationRootNode](#class_AnimationRootNode), implement this virtual method to override the text caption for this animation node.

------------------------------------------------------------------------

::: {#class_AnimationNode_private_method__get_child_by_name}
:::

[AnimationNode](#class_AnimationNode) **\_get_child_by_name**(name: [StringName](#class_StringName)) virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_private_method__get_child_by_name)

When inheriting from [AnimationRootNode](#class_AnimationRootNode), implement this virtual method to return a child animation node by its `name`.

------------------------------------------------------------------------

::: {#class_AnimationNode_private_method__get_child_nodes}
:::

[Dictionary](#class_Dictionary) **\_get_child_nodes**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_private_method__get_child_nodes)

When inheriting from [AnimationRootNode](#class_AnimationRootNode), implement this virtual method to return all child animation nodes in order as a `name: node` dictionary.

------------------------------------------------------------------------

::: {#class_AnimationNode_private_method__get_parameter_default_value}
:::

[Variant](#class_Variant) **\_get_parameter_default_value**(parameter: [StringName](#class_StringName)) virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_private_method__get_parameter_default_value)

When inheriting from [AnimationRootNode](#class_AnimationRootNode), implement this virtual method to return the default value of a `parameter`. Parameters are custom local memory used for your animation nodes, given a resource can be reused in multiple trees.

------------------------------------------------------------------------

::: {#class_AnimationNode_private_method__get_parameter_list}
:::

[Array](#class_Array) **\_get_parameter_list**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_private_method__get_parameter_list)

When inheriting from [AnimationRootNode](#class_AnimationRootNode), implement this virtual method to return a list of the properties on this animation node. Parameters are custom local memory used for your animation nodes, given a resource can be reused in multiple trees. Format is similar to [Object.get_property_list()](#class_Object_method_get_property_list).

------------------------------------------------------------------------

::: {#class_AnimationNode_private_method__has_filter}
:::

[bool](#class_bool) **\_has_filter**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_private_method__has_filter)

When inheriting from [AnimationRootNode](#class_AnimationRootNode), implement this virtual method to return whether the blend tree editor should display filter editing on this animation node.

------------------------------------------------------------------------

::: {#class_AnimationNode_private_method__is_parameter_read_only}
:::

[bool](#class_bool) **\_is_parameter_read_only**(parameter: [StringName](#class_StringName)) virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_private_method__is_parameter_read_only)

When inheriting from [AnimationRootNode](#class_AnimationRootNode), implement this virtual method to return whether the `parameter` is read-only. Parameters are custom local memory used for your animation nodes, given a resource can be reused in multiple trees.

------------------------------------------------------------------------

::: {#class_AnimationNode_private_method__process}
:::

[float](#class_float) **\_process**(time: [float](#class_float), seek: [bool](#class_bool), is_external_seeking: [bool](#class_bool), test_only: [bool](#class_bool)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_AnimationNode_private_method__process)

**Deprecated:** Currently this is mostly useless as there is a lack of many APIs to extend AnimationNode by GDScript. It is planned that a more flexible API using structures will be provided in the future.

When inheriting from [AnimationRootNode](#class_AnimationRootNode), implement this virtual method to run some code when this animation node is processed. The `time` parameter is a relative delta, unless `seek` is `true`, in which case it is absolute.

Here, call the [blend_input()](#class_AnimationNode_method_blend_input), [blend_node()](#class_AnimationNode_method_blend_node) or [blend_animation()](#class_AnimationNode_method_blend_animation) functions. You can also use [get_parameter()](#class_AnimationNode_method_get_parameter) and [set_parameter()](#class_AnimationNode_method_set_parameter) to modify local memory.

This function should return the delta.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_add_input}
:::

[bool](#class_bool) **add_input**(name: [String](#class_String)) [🔗](#class_AnimationNode_method_add_input)

Adds an input to the animation node. This is only useful for animation nodes created for use in an [AnimationNodeBlendTree](#class_AnimationNodeBlendTree). If the addition fails, returns `false`.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_blend_animation}
:::

void (No return value.) **blend_animation**(animation: [StringName](#class_StringName), time: [float](#class_float), delta: [float](#class_float), seeked: [bool](#class_bool), is_external_seeking: [bool](#class_bool), blend: [float](#class_float), looped_flag: [LoopedFlag](#enum_Animation_LoopedFlag) = 0) [🔗](#class_AnimationNode_method_blend_animation)

Blends an animation by `blend` amount (name must be valid in the linked [AnimationPlayer](#class_AnimationPlayer)). A `time` and `delta` may be passed, as well as whether `seeked` happened.

A `looped_flag` is used by internal processing immediately after the loop.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_blend_input}
:::

[float](#class_float) **blend_input**(input_index: [int](#class_int), time: [float](#class_float), seek: [bool](#class_bool), is_external_seeking: [bool](#class_bool), blend: [float](#class_float), filter: [FilterAction](#enum_AnimationNode_FilterAction) = 0, sync: [bool](#class_bool) = true, test_only: [bool](#class_bool) = false) [🔗](#class_AnimationNode_method_blend_input)

Blends an input. This is only useful for animation nodes created for an [AnimationNodeBlendTree](#class_AnimationNodeBlendTree). The `time` parameter is a relative delta, unless `seek` is `true`, in which case it is absolute. A filter mode may be optionally passed.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_blend_node}
:::

[float](#class_float) **blend_node**(name: [StringName](#class_StringName), node: [AnimationNode](#class_AnimationNode), time: [float](#class_float), seek: [bool](#class_bool), is_external_seeking: [bool](#class_bool), blend: [float](#class_float), filter: [FilterAction](#enum_AnimationNode_FilterAction) = 0, sync: [bool](#class_bool) = true, test_only: [bool](#class_bool) = false) [🔗](#class_AnimationNode_method_blend_node)

Blend another animation node (in case this animation node contains child animation nodes). This function is only useful if you inherit from [AnimationRootNode](#class_AnimationRootNode) instead, otherwise editors will not display your animation node for addition.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_find_input}
:::

[int](#class_int) **find_input**(name: [String](#class_String)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_method_find_input)

Returns the input index which corresponds to `name`. If not found, returns `-1`.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_get_input_count}
:::

[int](#class_int) **get_input_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_method_get_input_count)

Amount of inputs in this animation node, only useful for animation nodes that go into [AnimationNodeBlendTree](#class_AnimationNodeBlendTree).

------------------------------------------------------------------------

::: {#class_AnimationNode_method_get_input_name}
:::

[String](#class_String) **get_input_name**(input: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_method_get_input_name)

Gets the name of an input by index.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_get_parameter}
:::

[Variant](#class_Variant) **get_parameter**(name: [StringName](#class_StringName)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_method_get_parameter)

Gets the value of a parameter. Parameters are custom local memory used for your animation nodes, given a resource can be reused in multiple trees.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_get_processing_animation_tree_instance_id}
:::

[int](#class_int) **get_processing_animation_tree_instance_id**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_method_get_processing_animation_tree_instance_id)

Returns the object id of the [AnimationTree](#class_AnimationTree) that owns this node.

\*\*Note:\*\* This method should only be called from within the [AnimationNodeExtension.\_process_animation_node()](#class_AnimationNodeExtension_private_method__process_animation_node) method, and will return an invalid id otherwise.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_is_path_filtered}
:::

[bool](#class_bool) **is_path_filtered**(path: [NodePath](#class_NodePath)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_method_is_path_filtered)

Returns `true` if the given path is filtered.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_is_process_testing}
:::

[bool](#class_bool) **is_process_testing**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AnimationNode_method_is_process_testing)

Returns `true` if this animation node is being processed in test-only mode.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_remove_input}
:::

void (No return value.) **remove_input**(index: [int](#class_int)) [🔗](#class_AnimationNode_method_remove_input)

Removes an input, call this only when inactive.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_set_filter_path}
:::

void (No return value.) **set_filter_path**(path: [NodePath](#class_NodePath), enable: [bool](#class_bool)) [🔗](#class_AnimationNode_method_set_filter_path)

Adds or removes a path for the filter.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_set_input_name}
:::

[bool](#class_bool) **set_input_name**(input: [int](#class_int), name: [String](#class_String)) [🔗](#class_AnimationNode_method_set_input_name)

Sets the name of the input at the given `input` index. If the setting fails, returns `false`.

------------------------------------------------------------------------

::: {#class_AnimationNode_method_set_parameter}
:::

void (No return value.) **set_parameter**(name: [StringName](#class_StringName), value: [Variant](#class_Variant)) [🔗](#class_AnimationNode_method_set_parameter)

Sets a custom parameter. These are used as local memory, because resources can be reused across the tree or scenes.
