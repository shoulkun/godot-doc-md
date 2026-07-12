:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#visualshader .section}
[]{#class-visualshader}

# VisualShader

**Inherits:** :ref:\`Shader\<class_Shader\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A custom shader program with a visual editor.

::: {#description .classref-introduction-group .section}
## Description

This class provides a graph-like visual editor for creating a
:ref:\`Shader\<class_Shader\>\`. Although **VisualShader**s do not
require coding, they share the same logic with script shaders. They use
:ref:\`VisualShaderNode\<class_VisualShaderNode\>\`s that can be
connected to each other to control the flow of the shader. The visual
shader graph is converted to a script shader behind the scenes.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using VisualShaders \<../tutorials/shaders/visual_shaders\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- -------------------------------------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`graph_offset\<class_VisualShader_property_graph_offset\>\`
  ----------------------------------- -------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                   :ref:\`add_node\<class_VisualShader_method_add_node\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, node: :ref:\`VisualShaderNode\<class_VisualShaderNode\>\`, position: :ref:\`Vector2\<class_Vector2\>\`, id: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`add_varying\<class_VisualShader_method_add_varying\>\`(name: :ref:\`String\<class_String\>\`, mode: :ref:\`VaryingMode\<enum_VisualShader_VaryingMode\>\`, type: :ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`)
  \|void\|                                                                   :ref:\`attach_node_to_frame\<class_VisualShader_method_attach_node_to_frame\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`, frame: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                                :ref:\`can_connect_nodes\<class_VisualShader_method_can_connect_nodes\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, from_node: :ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`connect_nodes\<class_VisualShader_method_connect_nodes\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, from_node: :ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`connect_nodes_forced\<class_VisualShader_method_connect_nodes_forced\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, from_node: :ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`detach_node_from_frame\<class_VisualShader_method_detach_node_from_frame\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`disconnect_nodes\<class_VisualShader_method_disconnect_nodes\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, from_node: :ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`)
  :ref:\`VisualShaderNode\<class_VisualShaderNode\>\`                        :ref:\`get_node\<class_VisualShader_method_get_node\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_node_connections\<class_VisualShader_method_get_node_connections\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`get_node_list\<class_VisualShader_method_get_node_list\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`get_node_position\<class_VisualShader_method_get_node_position\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_valid_node_id\<class_VisualShader_method_get_valid_node_id\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_varying\<class_VisualShader_method_has_varying\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_node_connection\<class_VisualShader_method_is_node_connection\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, from_node: :ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`, to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                   :ref:\`remove_node\<class_VisualShader_method_remove_node\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`remove_varying\<class_VisualShader_method_remove_varying\>\`(name: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`replace_node\<class_VisualShader_method_replace_node\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`, new_class: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                   :ref:\`set_mode\<class_VisualShader_method_set_mode\>\`(mode: :ref:\`Mode\<enum_Shader_Mode\>\`)
  \|void\|                                                                   :ref:\`set_node_position\<class_VisualShader_method_set_node_position\>\`(type: :ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`, position: :ref:\`Vector2\<class_Vector2\>\`)
  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Type**: :ref:\`🔗\<enum_VisualShader_Type\>\`

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_VERTEX** = `0`{.docutils
.literal}

A vertex shader, operating on vertices.

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_FRAGMENT** =
`1`{.docutils .literal}

A fragment shader, operating on fragments (pixels).

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_LIGHT** = `2`{.docutils
.literal}

A shader for light calculations.

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_START** = `3`{.docutils
.literal}

A function for the \"start\" stage of particle shader.

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_PROCESS** = `4`{.docutils
.literal}

A function for the \"process\" stage of particle shader.

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_COLLIDE** = `5`{.docutils
.literal}

A function for the \"collide\" stage (particle collision handler) of
particle shader.

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_START_CUSTOM** =
`6`{.docutils .literal}

A function for the \"start\" stage of particle shader, with customized
output.

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_PROCESS_CUSTOM** =
`7`{.docutils .literal}

A function for the \"process\" stage of particle shader, with customized
output.

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_SKY** = `8`{.docutils
.literal}

A shader for 3D environment\'s sky.

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_FOG** = `9`{.docutils
.literal}

A compute shader that runs for each froxel of the volumetric fog map.

:ref:\`Type\<enum_VisualShader_Type\>\` **TYPE_MAX** = `10`{.docutils
.literal}

Represents the size of the :ref:\`Type\<enum_VisualShader_Type\>\` enum.

------------------------------------------------------------------------

enum **VaryingMode**: :ref:\`🔗\<enum_VisualShader_VaryingMode\>\`

:ref:\`VaryingMode\<enum_VisualShader_VaryingMode\>\`
**VARYING_MODE_VERTEX_TO_FRAG_LIGHT** = `0`{.docutils .literal}

Varying is passed from `Vertex`{.docutils .literal} function to
`Fragment`{.docutils .literal} and `Light`{.docutils .literal}
functions.

:ref:\`VaryingMode\<enum_VisualShader_VaryingMode\>\`
**VARYING_MODE_FRAG_TO_LIGHT** = `1`{.docutils .literal}

Varying is passed from `Fragment`{.docutils .literal} function to
`Light`{.docutils .literal} function.

:ref:\`VaryingMode\<enum_VisualShader_VaryingMode\>\`
**VARYING_MODE_MAX** = `2`{.docutils .literal}

Represents the size of the
:ref:\`VaryingMode\<enum_VisualShader_VaryingMode\>\` enum.

------------------------------------------------------------------------

enum **VaryingType**: :ref:\`🔗\<enum_VisualShader_VaryingType\>\`

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
**VARYING_TYPE_FLOAT** = `0`{.docutils .literal}

Varying is of type :ref:\`float\<class_float\>\`.

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
**VARYING_TYPE_INT** = `1`{.docutils .literal}

Varying is of type :ref:\`int\<class_int\>\`.

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
**VARYING_TYPE_UINT** = `2`{.docutils .literal}

Varying is of type unsigned :ref:\`int\<class_int\>\`.

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
**VARYING_TYPE_VECTOR_2D** = `3`{.docutils .literal}

Varying is of type :ref:\`Vector2\<class_Vector2\>\`.

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
**VARYING_TYPE_VECTOR_3D** = `4`{.docutils .literal}

Varying is of type :ref:\`Vector3\<class_Vector3\>\`.

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
**VARYING_TYPE_VECTOR_4D** = `5`{.docutils .literal}

Varying is of type :ref:\`Vector4\<class_Vector4\>\`.

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
**VARYING_TYPE_BOOLEAN** = `6`{.docutils .literal}

Varying is of type :ref:\`bool\<class_bool\>\`.

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
**VARYING_TYPE_TRANSFORM** = `7`{.docutils .literal}

Varying is of type :ref:\`Transform3D\<class_Transform3D\>\`.

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
**VARYING_TYPE_MAX** = `8`{.docutils .literal}

Represents the size of the
:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\` enum.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**NODE_ID_INVALID** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_VisualShader_constant_NODE_ID_INVALID\>\`

Indicates an invalid **VisualShader** node.

**NODE_ID_OUTPUT** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShader_constant_NODE_ID_OUTPUT\>\`

Indicates an output node of **VisualShader**.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **graph_offset**
:ref:\`🔗\<class_VisualShader_property_graph_offset\>\`

- \|void\| **set_graph_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_graph_offset**()

**Deprecated:** This property does nothing and always equals to zero.

Deprecated.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_node**(type: :ref:\`Type\<enum_VisualShader_Type\>\`,
node: :ref:\`VisualShaderNode\<class_VisualShaderNode\>\`, position:
:ref:\`Vector2\<class_Vector2\>\`, id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShader_method_add_node\>\`

Adds the specified `node`{.docutils .literal} to the shader.

------------------------------------------------------------------------

\|void\| **add_varying**(name: :ref:\`String\<class_String\>\`, mode:
:ref:\`VaryingMode\<enum_VisualShader_VaryingMode\>\`, type:
:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`)
:ref:\`🔗\<class_VisualShader_method_add_varying\>\`

Adds a new varying value node to the shader.

------------------------------------------------------------------------

\|void\| **attach_node_to_frame**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`,
frame: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShader_method_attach_node_to_frame\>\`

Attaches the given node to the given frame.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **can_connect_nodes**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, from_node:
:ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`,
to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_VisualShader_method_can_connect_nodes\>\`

Returns `true`{.docutils .literal} if the specified nodes and ports can
be connected together.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **connect_nodes**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, from_node:
:ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`,
to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShader_method_connect_nodes\>\`

Connects the specified nodes and ports.

------------------------------------------------------------------------

\|void\| **connect_nodes_forced**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, from_node:
:ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`,
to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShader_method_connect_nodes_forced\>\`

Connects the specified nodes and ports, even if they can\'t be
connected. Such connection is invalid and will not function properly.

------------------------------------------------------------------------

\|void\| **detach_node_from_frame**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShader_method_detach_node_from_frame\>\`

Detaches the given node from the frame it is attached to.

------------------------------------------------------------------------

\|void\| **disconnect_nodes**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, from_node:
:ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`,
to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShader_method_disconnect_nodes\>\`

Connects the specified nodes and ports.

------------------------------------------------------------------------

:ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **get_node**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_VisualShader_method_get_node\>\`

Returns the shader node instance with specified `type`{.docutils
.literal} and `id`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_node_connections**(type: :ref:\`Type\<enum_VisualShader_Type\>\`)
\|const\| :ref:\`🔗\<class_VisualShader_method_get_node_connections\>\`

Returns the list of connected nodes with the specified type.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_node_list**(type: :ref:\`Type\<enum_VisualShader_Type\>\`)
\|const\| :ref:\`🔗\<class_VisualShader_method_get_node_list\>\`

Returns the list of all nodes in the shader with the specified type.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_node_position**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_VisualShader_method_get_node_position\>\`

Returns the position of the specified node within the shader graph.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_valid_node_id**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`) \|const\|
:ref:\`🔗\<class_VisualShader_method_get_valid_node_id\>\`

Returns next valid node ID that can be added to the shader graph.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_varying**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_VisualShader_method_has_varying\>\`

Returns `true`{.docutils .literal} if the shader has a varying with the
given `name`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_node_connection**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, from_node:
:ref:\`int\<class_int\>\`, from_port: :ref:\`int\<class_int\>\`,
to_node: :ref:\`int\<class_int\>\`, to_port: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_VisualShader_method_is_node_connection\>\`

Returns `true`{.docutils .literal} if the specified node and port
connection exist.

------------------------------------------------------------------------

\|void\| **remove_node**(type: :ref:\`Type\<enum_VisualShader_Type\>\`,
id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShader_method_remove_node\>\`

Removes the specified node from the shader.

------------------------------------------------------------------------

\|void\| **remove_varying**(name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_VisualShader_method_remove_varying\>\`

Removes a varying value node with the given `name`{.docutils .literal}.
Prints an error if a node with this name is not found.

------------------------------------------------------------------------

\|void\| **replace_node**(type: :ref:\`Type\<enum_VisualShader_Type\>\`,
id: :ref:\`int\<class_int\>\`, new_class:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_VisualShader_method_replace_node\>\`

Replaces the specified node with a node of new class type.

------------------------------------------------------------------------

\|void\| **set_mode**(mode: :ref:\`Mode\<enum_Shader_Mode\>\`)
:ref:\`🔗\<class_VisualShader_method_set_mode\>\`

Sets the mode of this shader.

------------------------------------------------------------------------

\|void\| **set_node_position**(type:
:ref:\`Type\<enum_VisualShader_Type\>\`, id: :ref:\`int\<class_int\>\`,
position: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_VisualShader_method_set_node_position\>\`

Sets the position of the specified node.
:::
:::::::::::
::::::::::::
