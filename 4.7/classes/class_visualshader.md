github_url
:   hide

# VisualShader {#class_VisualShader}

**Inherits:** [Shader](#class_Shader) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A custom shader program with a visual editor.

## Description

This class provides a graph-like visual editor for creating a [Shader](#class_Shader). Although **VisualShader**s do not require coding, they share the same logic with script shaders. They use [VisualShaderNode](#class_VisualShaderNode)s that can be connected to each other to control the flow of the shader. The visual shader graph is converted to a script shader behind the scenes.

## Tutorials

- [Using VisualShaders](tutorials/shaders/visual_shaders.md)

## Properties

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShader_Type}
:::

enum **Type**: [🔗](#enum_VisualShader_Type)

::: {#class_VisualShader_constant_TYPE_VERTEX}
:::

[Type](#enum_VisualShader_Type) **TYPE_VERTEX** = `0`

A vertex shader, operating on vertices.

::: {#class_VisualShader_constant_TYPE_FRAGMENT}
:::

[Type](#enum_VisualShader_Type) **TYPE_FRAGMENT** = `1`

A fragment shader, operating on fragments (pixels).

::: {#class_VisualShader_constant_TYPE_LIGHT}
:::

[Type](#enum_VisualShader_Type) **TYPE_LIGHT** = `2`

A shader for light calculations.

::: {#class_VisualShader_constant_TYPE_START}
:::

[Type](#enum_VisualShader_Type) **TYPE_START** = `3`

A function for the \"start\" stage of particle shader.

::: {#class_VisualShader_constant_TYPE_PROCESS}
:::

[Type](#enum_VisualShader_Type) **TYPE_PROCESS** = `4`

A function for the \"process\" stage of particle shader.

::: {#class_VisualShader_constant_TYPE_COLLIDE}
:::

[Type](#enum_VisualShader_Type) **TYPE_COLLIDE** = `5`

A function for the \"collide\" stage (particle collision handler) of particle shader.

::: {#class_VisualShader_constant_TYPE_START_CUSTOM}
:::

[Type](#enum_VisualShader_Type) **TYPE_START_CUSTOM** = `6`

A function for the \"start\" stage of particle shader, with customized output.

::: {#class_VisualShader_constant_TYPE_PROCESS_CUSTOM}
:::

[Type](#enum_VisualShader_Type) **TYPE_PROCESS_CUSTOM** = `7`

A function for the \"process\" stage of particle shader, with customized output.

::: {#class_VisualShader_constant_TYPE_SKY}
:::

[Type](#enum_VisualShader_Type) **TYPE_SKY** = `8`

A shader for 3D environment\'s sky.

::: {#class_VisualShader_constant_TYPE_FOG}
:::

[Type](#enum_VisualShader_Type) **TYPE_FOG** = `9`

A compute shader that runs for each froxel of the volumetric fog map.

::: {#class_VisualShader_constant_TYPE_TEXTURE_BLIT}
:::

[Type](#enum_VisualShader_Type) **TYPE_TEXTURE_BLIT** = `10`

A shader used to process blit calls to a DrawableTexture.

::: {#class_VisualShader_constant_TYPE_MAX}
:::

[Type](#enum_VisualShader_Type) **TYPE_MAX** = `11`

Represents the size of the [Type](#enum_VisualShader_Type) enum.

------------------------------------------------------------------------

::: {#enum_VisualShader_VaryingMode}
:::

enum **VaryingMode**: [🔗](#enum_VisualShader_VaryingMode)

::: {#class_VisualShader_constant_VARYING_MODE_VERTEX_TO_FRAG_LIGHT}
:::

[VaryingMode](#enum_VisualShader_VaryingMode) **VARYING_MODE_VERTEX_TO_FRAG_LIGHT** = `0`

Varying is passed from `Vertex` function to `Fragment` and `Light` functions.

::: {#class_VisualShader_constant_VARYING_MODE_FRAG_TO_LIGHT}
:::

[VaryingMode](#enum_VisualShader_VaryingMode) **VARYING_MODE_FRAG_TO_LIGHT** = `1`

Varying is passed from `Fragment` function to `Light` function.

::: {#class_VisualShader_constant_VARYING_MODE_MAX}
:::

[VaryingMode](#enum_VisualShader_VaryingMode) **VARYING_MODE_MAX** = `2`

Represents the size of the [VaryingMode](#enum_VisualShader_VaryingMode) enum.

------------------------------------------------------------------------

::: {#enum_VisualShader_VaryingType}
:::

enum **VaryingType**: [🔗](#enum_VisualShader_VaryingType)

::: {#class_VisualShader_constant_VARYING_TYPE_FLOAT}
:::

[VaryingType](#enum_VisualShader_VaryingType) **VARYING_TYPE_FLOAT** = `0`

Varying is of type [float](#class_float).

::: {#class_VisualShader_constant_VARYING_TYPE_INT}
:::

[VaryingType](#enum_VisualShader_VaryingType) **VARYING_TYPE_INT** = `1`

Varying is of type [int](#class_int).

::: {#class_VisualShader_constant_VARYING_TYPE_UINT}
:::

[VaryingType](#enum_VisualShader_VaryingType) **VARYING_TYPE_UINT** = `2`

Varying is of type unsigned [int](#class_int).

::: {#class_VisualShader_constant_VARYING_TYPE_VECTOR_2D}
:::

[VaryingType](#enum_VisualShader_VaryingType) **VARYING_TYPE_VECTOR_2D** = `3`

Varying is of type [Vector2](#class_Vector2).

::: {#class_VisualShader_constant_VARYING_TYPE_VECTOR_3D}
:::

[VaryingType](#enum_VisualShader_VaryingType) **VARYING_TYPE_VECTOR_3D** = `4`

Varying is of type [Vector3](#class_Vector3).

::: {#class_VisualShader_constant_VARYING_TYPE_VECTOR_4D}
:::

[VaryingType](#enum_VisualShader_VaryingType) **VARYING_TYPE_VECTOR_4D** = `5`

Varying is of type [Vector4](#class_Vector4).

::: {#class_VisualShader_constant_VARYING_TYPE_BOOLEAN}
:::

[VaryingType](#enum_VisualShader_VaryingType) **VARYING_TYPE_BOOLEAN** = `6`

Varying is of type [bool](#class_bool).

::: {#class_VisualShader_constant_VARYING_TYPE_TRANSFORM}
:::

[VaryingType](#enum_VisualShader_VaryingType) **VARYING_TYPE_TRANSFORM** = `7`

Varying is of type [Transform3D](#class_Transform3D).

::: {#class_VisualShader_constant_VARYING_TYPE_MAX}
:::

[VaryingType](#enum_VisualShader_VaryingType) **VARYING_TYPE_MAX** = `8`

Represents the size of the [VaryingType](#enum_VisualShader_VaryingType) enum.

------------------------------------------------------------------------

## Constants

::: {#class_VisualShader_constant_NODE_ID_INVALID}
:::

**NODE_ID_INVALID** = `-1` [🔗](#class_VisualShader_constant_NODE_ID_INVALID)

Indicates an invalid **VisualShader** node.

::: {#class_VisualShader_constant_NODE_ID_OUTPUT}
:::

**NODE_ID_OUTPUT** = `0` [🔗](#class_VisualShader_constant_NODE_ID_OUTPUT)

Indicates an output node of **VisualShader**.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShader_property_graph_offset}
:::

[Vector2](#class_Vector2) **graph_offset** [🔗](#class_VisualShader_property_graph_offset)

- void (No return value.) **set_graph_offset**(value: [Vector2](#class_Vector2))
- [Vector2](#class_Vector2) **get_graph_offset**()

**Deprecated:** This property does nothing and always equals to zero.

Deprecated.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_VisualShader_method_add_node}
:::

void (No return value.) **add_node**(type: [Type](#enum_VisualShader_Type), node: [VisualShaderNode](#class_VisualShaderNode), position: [Vector2](#class_Vector2), id: [int](#class_int)) [🔗](#class_VisualShader_method_add_node)

Adds the specified `node` to the shader.

------------------------------------------------------------------------

::: {#class_VisualShader_method_add_varying}
:::

void (No return value.) **add_varying**(name: [String](#class_String), mode: [VaryingMode](#enum_VisualShader_VaryingMode), type: [VaryingType](#enum_VisualShader_VaryingType)) [🔗](#class_VisualShader_method_add_varying)

Adds a new varying value node to the shader.

------------------------------------------------------------------------

::: {#class_VisualShader_method_attach_node_to_frame}
:::

void (No return value.) **attach_node_to_frame**(type: [Type](#enum_VisualShader_Type), id: [int](#class_int), frame: [int](#class_int)) [🔗](#class_VisualShader_method_attach_node_to_frame)

Attaches the given node to the given frame.

------------------------------------------------------------------------

::: {#class_VisualShader_method_can_connect_nodes}
:::

[bool](#class_bool) **can_connect_nodes**(type: [Type](#enum_VisualShader_Type), from_node: [int](#class_int), from_port: [int](#class_int), to_node: [int](#class_int), to_port: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VisualShader_method_can_connect_nodes)

Returns `true` if the specified nodes and ports can be connected together.

------------------------------------------------------------------------

::: {#class_VisualShader_method_connect_nodes}
:::

[Error](#enum_@GlobalScope_Error) **connect_nodes**(type: [Type](#enum_VisualShader_Type), from_node: [int](#class_int), from_port: [int](#class_int), to_node: [int](#class_int), to_port: [int](#class_int)) [🔗](#class_VisualShader_method_connect_nodes)

Connects the specified nodes and ports.

------------------------------------------------------------------------

::: {#class_VisualShader_method_connect_nodes_forced}
:::

void (No return value.) **connect_nodes_forced**(type: [Type](#enum_VisualShader_Type), from_node: [int](#class_int), from_port: [int](#class_int), to_node: [int](#class_int), to_port: [int](#class_int)) [🔗](#class_VisualShader_method_connect_nodes_forced)

Connects the specified nodes and ports, even if they can\'t be connected. Such connection is invalid and will not function properly.

------------------------------------------------------------------------

::: {#class_VisualShader_method_detach_node_from_frame}
:::

void (No return value.) **detach_node_from_frame**(type: [Type](#enum_VisualShader_Type), id: [int](#class_int)) [🔗](#class_VisualShader_method_detach_node_from_frame)

Detaches the given node from the frame it is attached to.

------------------------------------------------------------------------

::: {#class_VisualShader_method_disconnect_nodes}
:::

void (No return value.) **disconnect_nodes**(type: [Type](#enum_VisualShader_Type), from_node: [int](#class_int), from_port: [int](#class_int), to_node: [int](#class_int), to_port: [int](#class_int)) [🔗](#class_VisualShader_method_disconnect_nodes)

Connects the specified nodes and ports.

------------------------------------------------------------------------

::: {#class_VisualShader_method_get_node}
:::

[VisualShaderNode](#class_VisualShaderNode) **get_node**(type: [Type](#enum_VisualShader_Type), id: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VisualShader_method_get_node)

Returns the shader node instance with specified `type` and `id`.

------------------------------------------------------------------------

::: {#class_VisualShader_method_get_node_connections}
:::

[Array](#class_Array)\[[Dictionary](#class_Dictionary)\] **get_node_connections**(type: [Type](#enum_VisualShader_Type)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VisualShader_method_get_node_connections)

Returns the list of connected nodes with the specified type.

------------------------------------------------------------------------

::: {#class_VisualShader_method_get_node_list}
:::

[PackedInt32Array](#class_PackedInt32Array) **get_node_list**(type: [Type](#enum_VisualShader_Type)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VisualShader_method_get_node_list)

Returns the list of all nodes in the shader with the specified type.

------------------------------------------------------------------------

::: {#class_VisualShader_method_get_node_position}
:::

[Vector2](#class_Vector2) **get_node_position**(type: [Type](#enum_VisualShader_Type), id: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VisualShader_method_get_node_position)

Returns the position of the specified node within the shader graph.

------------------------------------------------------------------------

::: {#class_VisualShader_method_get_valid_node_id}
:::

[int](#class_int) **get_valid_node_id**(type: [Type](#enum_VisualShader_Type)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VisualShader_method_get_valid_node_id)

Returns next valid node ID that can be added to the shader graph.

------------------------------------------------------------------------

::: {#class_VisualShader_method_has_varying}
:::

[bool](#class_bool) **has_varying**(name: [String](#class_String)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VisualShader_method_has_varying)

Returns `true` if the shader has a varying with the given `name`.

------------------------------------------------------------------------

::: {#class_VisualShader_method_is_node_connection}
:::

[bool](#class_bool) **is_node_connection**(type: [Type](#enum_VisualShader_Type), from_node: [int](#class_int), from_port: [int](#class_int), to_node: [int](#class_int), to_port: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VisualShader_method_is_node_connection)

Returns `true` if the specified node and port connection exist.

------------------------------------------------------------------------

::: {#class_VisualShader_method_remove_node}
:::

void (No return value.) **remove_node**(type: [Type](#enum_VisualShader_Type), id: [int](#class_int)) [🔗](#class_VisualShader_method_remove_node)

Removes the specified node from the shader.

------------------------------------------------------------------------

::: {#class_VisualShader_method_remove_varying}
:::

void (No return value.) **remove_varying**(name: [String](#class_String)) [🔗](#class_VisualShader_method_remove_varying)

Removes a varying value node with the given `name`. Prints an error if a node with this name is not found.

------------------------------------------------------------------------

::: {#class_VisualShader_method_replace_node}
:::

void (No return value.) **replace_node**(type: [Type](#enum_VisualShader_Type), id: [int](#class_int), new_class: [StringName](#class_StringName)) [🔗](#class_VisualShader_method_replace_node)

Replaces the specified node with a node of new class type.

------------------------------------------------------------------------

::: {#class_VisualShader_method_set_mode}
:::

void (No return value.) **set_mode**(mode: [Mode](#enum_Shader_Mode)) [🔗](#class_VisualShader_method_set_mode)

Sets the mode of this shader.

------------------------------------------------------------------------

::: {#class_VisualShader_method_set_node_position}
:::

void (No return value.) **set_node_position**(type: [Type](#enum_VisualShader_Type), id: [int](#class_int), position: [Vector2](#class_Vector2)) [🔗](#class_VisualShader_method_set_node_position)

Sets the position of the specified node.
