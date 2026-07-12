::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#visualshadernode .section}
[]{#class-visualshadernode}

# VisualShaderNode

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisualShaderNodeBillboard\<class_VisualShaderNodeBillboard\>\`,
:ref:\`VisualShaderNodeClamp\<class_VisualShaderNodeClamp\>\`,
:ref:\`VisualShaderNodeColorFunc\<class_VisualShaderNodeColorFunc\>\`,
:ref:\`VisualShaderNodeColorOp\<class_VisualShaderNodeColorOp\>\`,
:ref:\`VisualShaderNodeCompare\<class_VisualShaderNodeCompare\>\`,
:ref:\`VisualShaderNodeConstant\<class_VisualShaderNodeConstant\>\`,
:ref:\`VisualShaderNodeCubemap\<class_VisualShaderNodeCubemap\>\`,
:ref:\`VisualShaderNodeCustom\<class_VisualShaderNodeCustom\>\`,
:ref:\`VisualShaderNodeDerivativeFunc\<class_VisualShaderNodeDerivativeFunc\>\`,
:ref:\`VisualShaderNodeDeterminant\<class_VisualShaderNodeDeterminant\>\`,
:ref:\`VisualShaderNodeDistanceFade\<class_VisualShaderNodeDistanceFade\>\`,
:ref:\`VisualShaderNodeDotProduct\<class_VisualShaderNodeDotProduct\>\`,
:ref:\`VisualShaderNodeFloatFunc\<class_VisualShaderNodeFloatFunc\>\`,
:ref:\`VisualShaderNodeFloatOp\<class_VisualShaderNodeFloatOp\>\`,
:ref:\`VisualShaderNodeFresnel\<class_VisualShaderNodeFresnel\>\`,
:ref:\`VisualShaderNodeIf\<class_VisualShaderNodeIf\>\`,
:ref:\`VisualShaderNodeInput\<class_VisualShaderNodeInput\>\`,
:ref:\`VisualShaderNodeIntFunc\<class_VisualShaderNodeIntFunc\>\`,
:ref:\`VisualShaderNodeIntOp\<class_VisualShaderNodeIntOp\>\`,
:ref:\`VisualShaderNodeIs\<class_VisualShaderNodeIs\>\`,
:ref:\`VisualShaderNodeLinearSceneDepth\<class_VisualShaderNodeLinearSceneDepth\>\`,
:ref:\`VisualShaderNodeMix\<class_VisualShaderNodeMix\>\`,
:ref:\`VisualShaderNodeMultiplyAdd\<class_VisualShaderNodeMultiplyAdd\>\`,
:ref:\`VisualShaderNodeOuterProduct\<class_VisualShaderNodeOuterProduct\>\`,
:ref:\`VisualShaderNodeOutput\<class_VisualShaderNodeOutput\>\`,
:ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`,
:ref:\`VisualShaderNodeParameterRef\<class_VisualShaderNodeParameterRef\>\`,
:ref:\`VisualShaderNodeParticleAccelerator\<class_VisualShaderNodeParticleAccelerator\>\`,
:ref:\`VisualShaderNodeParticleConeVelocity\<class_VisualShaderNodeParticleConeVelocity\>\`,
:ref:\`VisualShaderNodeParticleEmit\<class_VisualShaderNodeParticleEmit\>\`,
:ref:\`VisualShaderNodeParticleEmitter\<class_VisualShaderNodeParticleEmitter\>\`,
:ref:\`VisualShaderNodeParticleMultiplyByAxisAngle\<class_VisualShaderNodeParticleMultiplyByAxisAngle\>\`,
:ref:\`VisualShaderNodeParticleRandomness\<class_VisualShaderNodeParticleRandomness\>\`,
:ref:\`VisualShaderNodeProximityFade\<class_VisualShaderNodeProximityFade\>\`,
:ref:\`VisualShaderNodeRandomRange\<class_VisualShaderNodeRandomRange\>\`,
:ref:\`VisualShaderNodeRemap\<class_VisualShaderNodeRemap\>\`,
:ref:\`VisualShaderNodeReroute\<class_VisualShaderNodeReroute\>\`,
:ref:\`VisualShaderNodeResizableBase\<class_VisualShaderNodeResizableBase\>\`,
:ref:\`VisualShaderNodeRotationByAxis\<class_VisualShaderNodeRotationByAxis\>\`,
:ref:\`VisualShaderNodeSample3D\<class_VisualShaderNodeSample3D\>\`,
:ref:\`VisualShaderNodeScreenNormalWorldSpace\<class_VisualShaderNodeScreenNormalWorldSpace\>\`,
:ref:\`VisualShaderNodeScreenUVToSDF\<class_VisualShaderNodeScreenUVToSDF\>\`,
:ref:\`VisualShaderNodeSDFRaymarch\<class_VisualShaderNodeSDFRaymarch\>\`,
:ref:\`VisualShaderNodeSDFToScreenUV\<class_VisualShaderNodeSDFToScreenUV\>\`,
:ref:\`VisualShaderNodeSmoothStep\<class_VisualShaderNodeSmoothStep\>\`,
:ref:\`VisualShaderNodeStep\<class_VisualShaderNodeStep\>\`,
:ref:\`VisualShaderNodeSwitch\<class_VisualShaderNodeSwitch\>\`,
:ref:\`VisualShaderNodeTexture\<class_VisualShaderNodeTexture\>\`,
:ref:\`VisualShaderNodeTextureSDF\<class_VisualShaderNodeTextureSDF\>\`,
:ref:\`VisualShaderNodeTextureSDFNormal\<class_VisualShaderNodeTextureSDFNormal\>\`,
:ref:\`VisualShaderNodeTransformCompose\<class_VisualShaderNodeTransformCompose\>\`,
:ref:\`VisualShaderNodeTransformDecompose\<class_VisualShaderNodeTransformDecompose\>\`,
:ref:\`VisualShaderNodeTransformFunc\<class_VisualShaderNodeTransformFunc\>\`,
:ref:\`VisualShaderNodeTransformOp\<class_VisualShaderNodeTransformOp\>\`,
:ref:\`VisualShaderNodeTransformVecMult\<class_VisualShaderNodeTransformVecMult\>\`,
:ref:\`VisualShaderNodeUIntFunc\<class_VisualShaderNodeUIntFunc\>\`,
:ref:\`VisualShaderNodeUIntOp\<class_VisualShaderNodeUIntOp\>\`,
:ref:\`VisualShaderNodeUVFunc\<class_VisualShaderNodeUVFunc\>\`,
:ref:\`VisualShaderNodeUVPolarCoord\<class_VisualShaderNodeUVPolarCoord\>\`,
:ref:\`VisualShaderNodeVarying\<class_VisualShaderNodeVarying\>\`,
:ref:\`VisualShaderNodeVectorBase\<class_VisualShaderNodeVectorBase\>\`,
:ref:\`VisualShaderNodeWorldPositionFromDepth\<class_VisualShaderNodeWorldPositionFromDepth\>\`

Base class for :ref:\`VisualShader\<class_VisualShader\>\` nodes. Not
related to scene nodes.

::: {#description .classref-introduction-group .section}
## Description

Visual shader graphs consist of various nodes. Each node in the graph is
a separate object and they are represented as a rectangular boxes with
title and a set of properties. Each node also has connection ports that
allow to connect it to another nodes and control the flow of the shader.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using VisualShaders \<../tutorials/shaders/visual_shaders\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ------------------------------------------------------------------------------------------------- ----------------------------------
  :ref:\`int\<class_int\>\`   :ref:\`linked_parent_graph_frame\<class_VisualShaderNode_property_linked_parent_graph_frame\>\`   [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`   :ref:\`output_port_for_preview\<class_VisualShaderNode_property_output_port_for_preview\>\`       [`-1`{.docutils .literal}](.pre)
  --------------------------- ------------------------------------------------------------------------------------------------- ----------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                            :ref:\`clear_default_input_values\<class_VisualShaderNode_method_clear_default_input_values\>\`()
  :ref:\`int\<class_int\>\`           :ref:\`get_default_input_port\<class_VisualShaderNode_method_get_default_input_port\>\`(type: :ref:\`PortType\<enum_VisualShaderNode_PortType\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`       :ref:\`get_default_input_values\<class_VisualShaderNode_method_get_default_input_values\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`   :ref:\`get_input_port_default_value\<class_VisualShaderNode_method_get_input_port_default_value\>\`(port: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                            :ref:\`remove_input_port_default_value\<class_VisualShaderNode_method_remove_input_port_default_value\>\`(port: :ref:\`int\<class_int\>\`)
  \|void\|                            :ref:\`set_default_input_values\<class_VisualShaderNode_method_set_default_input_values\>\`(values: :ref:\`Array\<class_Array\>\`)
  \|void\|                            :ref:\`set_input_port_default_value\<class_VisualShaderNode_method_set_input_port_default_value\>\`(port: :ref:\`int\<class_int\>\`, value: :ref:\`Variant\<class_Variant\>\`, prev_value: :ref:\`Variant\<class_Variant\>\` = null)
  ----------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PortType**: :ref:\`🔗\<enum_VisualShaderNode_PortType\>\`

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\` **PORT_TYPE_SCALAR**
= `0`{.docutils .literal}

Floating-point scalar. Translated to `float`{.docutils .literal} type in
shader code.

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\`
**PORT_TYPE_SCALAR_INT** = `1`{.docutils .literal}

Integer scalar. Translated to `int`{.docutils .literal} type in shader
code.

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\`
**PORT_TYPE_SCALAR_UINT** = `2`{.docutils .literal}

Unsigned integer scalar. Translated to `uint`{.docutils .literal} type
in shader code.

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\`
**PORT_TYPE_VECTOR_2D** = `3`{.docutils .literal}

2D vector of floating-point values. Translated to `vec2`{.docutils
.literal} type in shader code.

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\`
**PORT_TYPE_VECTOR_3D** = `4`{.docutils .literal}

3D vector of floating-point values. Translated to `vec3`{.docutils
.literal} type in shader code.

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\`
**PORT_TYPE_VECTOR_4D** = `5`{.docutils .literal}

4D vector of floating-point values. Translated to `vec4`{.docutils
.literal} type in shader code.

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\`
**PORT_TYPE_BOOLEAN** = `6`{.docutils .literal}

Boolean type. Translated to `bool`{.docutils .literal} type in shader
code.

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\`
**PORT_TYPE_TRANSFORM** = `7`{.docutils .literal}

Transform type. Translated to `mat4`{.docutils .literal} type in shader
code.

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\`
**PORT_TYPE_SAMPLER** = `8`{.docutils .literal}

Sampler type. Translated to reference of sampler uniform in shader code.
Can only be used for input ports in non-uniform nodes.

:ref:\`PortType\<enum_VisualShaderNode_PortType\>\` **PORT_TYPE_MAX** =
`9`{.docutils .literal}

Represents the size of the
:ref:\`PortType\<enum_VisualShaderNode_PortType\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **linked_parent_graph_frame** =
[`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_VisualShaderNode_property_linked_parent_graph_frame\>\`

- \|void\| **set_frame**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_frame**()

Represents the index of the frame this node is linked to. If set to
[`-1`{.docutils .literal}](.pre) the node is not linked to any frame.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **output_port_for_preview** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_VisualShaderNode_property_output_port_for_preview\>\`

- \|void\| **set_output_port_for_preview**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_output_port_for_preview**()

Sets the output port index which will be showed for preview. If set to
[`-1`{.docutils .literal}](.pre) no port will be open for preview.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear_default_input_values**()
:ref:\`🔗\<class_VisualShaderNode_method_clear_default_input_values\>\`

Clears the default input ports value.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_default_input_port**(type:
:ref:\`PortType\<enum_VisualShaderNode_PortType\>\`) \|const\|
:ref:\`🔗\<class_VisualShaderNode_method_get_default_input_port\>\`

Returns the input port which should be connected by default when this
node is created as a result of dragging a connection from an existing
node to the empty space on the graph.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_default_input_values**() \|const\|
:ref:\`🔗\<class_VisualShaderNode_method_get_default_input_values\>\`

Returns an :ref:\`Array\<class_Array\>\` containing default values for
all of the input ports of the node in the form
`[index0, value0, index1, value1, `{.docutils .literal}[`...]`{.docutils
.literal}]{.pre}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_input_port_default_value**(port:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_VisualShaderNode_method_get_input_port_default_value\>\`

Returns the default value of the input `port`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_input_port_default_value**(port:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_VisualShaderNode_method_remove_input_port_default_value\>\`

Removes the default value of the input `port`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_default_input_values**(values:
:ref:\`Array\<class_Array\>\`)
:ref:\`🔗\<class_VisualShaderNode_method_set_default_input_values\>\`

Sets the default input ports values using an
:ref:\`Array\<class_Array\>\` of the form
`[index0, value0, index1, value1, `{.docutils .literal}[`...]`{.docutils
.literal}]{.pre}. For example:
`[0, Vector3(0, 0, 0), 1, Vector3(0, 0, 0)]`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_input_port_default_value**(port:
:ref:\`int\<class_int\>\`, value: :ref:\`Variant\<class_Variant\>\`,
prev_value: :ref:\`Variant\<class_Variant\>\` = null)
:ref:\`🔗\<class_VisualShaderNode_method_set_input_port_default_value\>\`

Sets the default `value`{.docutils .literal} for the selected input
`port`{.docutils .literal}.
:::
::::::::::
:::::::::::
