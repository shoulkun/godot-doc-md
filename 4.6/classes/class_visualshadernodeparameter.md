:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeparameter .section}
[]{#class-visualshadernodeparameter}

# VisualShaderNodeParameter

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisualShaderNodeBooleanParameter\<class_VisualShaderNodeBooleanParameter\>\`,
:ref:\`VisualShaderNodeColorParameter\<class_VisualShaderNodeColorParameter\>\`,
:ref:\`VisualShaderNodeFloatParameter\<class_VisualShaderNodeFloatParameter\>\`,
:ref:\`VisualShaderNodeIntParameter\<class_VisualShaderNodeIntParameter\>\`,
:ref:\`VisualShaderNodeTextureParameter\<class_VisualShaderNodeTextureParameter\>\`,
:ref:\`VisualShaderNodeTransformParameter\<class_VisualShaderNodeTransformParameter\>\`,
:ref:\`VisualShaderNodeUIntParameter\<class_VisualShaderNodeUIntParameter\>\`,
:ref:\`VisualShaderNodeVec2Parameter\<class_VisualShaderNodeVec2Parameter\>\`,
:ref:\`VisualShaderNodeVec3Parameter\<class_VisualShaderNodeVec3Parameter\>\`,
:ref:\`VisualShaderNodeVec4Parameter\<class_VisualShaderNodeVec4Parameter\>\`

A base type for the parameters within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

A parameter represents a variable in the shader which is set externally,
i.e. from the :ref:\`ShaderMaterial\<class_ShaderMaterial\>\`.
Parameters are exposed as properties in the
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\` and can be assigned from
the Inspector or from a script.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- ------------------------------------------------------------------------------------ --------------------------
  :ref:\`int\<class_int\>\`                                        :ref:\`instance_index\<class_VisualShaderNodeParameter_property_instance_index\>\`   `0`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                  :ref:\`parameter_name\<class_VisualShaderNodeParameter_property_parameter_name\>\`   `""`{.docutils .literal}
  :ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\`   :ref:\`qualifier\<class_VisualShaderNodeParameter_property_qualifier\>\`             `0`{.docutils .literal}
  ---------------------------------------------------------------- ------------------------------------------------------------------------------------ --------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Qualifier**:
:ref:\`🔗\<enum_VisualShaderNodeParameter_Qualifier\>\`

:ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\`
**QUAL_NONE** = `0`{.docutils .literal}

The parameter will be tied to the
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\` using this shader.

:ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\`
**QUAL_GLOBAL** = `1`{.docutils .literal}

The parameter will use a global value, defined in Project Settings.

:ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\`
**QUAL_INSTANCE** = `2`{.docutils .literal}

The parameter will be tied to the node with attached
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\` using this shader.

:ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\`
**QUAL_INSTANCE_INDEX** = `3`{.docutils .literal}

The parameter will be tied to the node with attached
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\` using this shader.
Enables setting a
:ref:\`instance_index\<class_VisualShaderNodeParameter_property_instance_index\>\`
property.

:ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\`
**QUAL_MAX** = `4`{.docutils .literal}

Represents the size of the
:ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **instance_index** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeParameter_property_instance_index\>\`

- \|void\| **set_instance_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_instance_index**()

The index within 0-15 range, which is used to avoid clashes when shader
used on multiple materials.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **parameter_name** = `""`{.docutils
.literal}
:ref:\`🔗\<class_VisualShaderNodeParameter_property_parameter_name\>\`

- \|void\| **set_parameter_name**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_parameter_name**()

Name of the parameter, by which it can be accessed through the
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\` properties.

------------------------------------------------------------------------

:ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\`
**qualifier** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeParameter_property_qualifier\>\`

- \|void\| **set_qualifier**(value:
  :ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\`)
- :ref:\`Qualifier\<enum_VisualShaderNodeParameter_Qualifier\>\`
  **get_qualifier**()

Defines the scope of the parameter.
:::
:::::::
::::::::
