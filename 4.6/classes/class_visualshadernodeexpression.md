::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodeexpression .section}
[]{#class-visualshadernodeexpression}

# VisualShaderNodeExpression

**Inherits:**
:ref:\`VisualShaderNodeGroupBase\<class_VisualShaderNodeGroupBase\>\`
**\<**
:ref:\`VisualShaderNodeResizableBase\<class_VisualShaderNodeResizableBase\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisualShaderNodeGlobalExpression\<class_VisualShaderNodeGlobalExpression\>\`

A custom visual shader graph expression written in Godot Shading
Language.

::: {#description .classref-introduction-group .section}
## Description

Custom Godot Shading Language expression, with a custom number of input
and output ports.

The provided code is directly injected into the graph\'s matching shader
function (`vertex`{.docutils .literal}, `fragment`{.docutils .literal},
or `light`{.docutils .literal}), so it cannot be used to declare
functions, varyings, uniforms, or global constants. See
:ref:\`VisualShaderNodeGlobalExpression\<class_VisualShaderNodeGlobalExpression\>\`
for such global definitions.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ----------------------------------------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`   :ref:\`expression\<class_VisualShaderNodeExpression_property_expression\>\`   `""`{.docutils .literal}
  --------------------------------- ----------------------------------------------------------------------------- --------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **expression** = `""`{.docutils
.literal}
:ref:\`🔗\<class_VisualShaderNodeExpression_property_expression\>\`

- \|void\| **set_expression**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_expression**()

An expression in Godot Shading Language, which will be injected at the
start of the graph\'s matching shader function (`vertex`{.docutils
.literal}, `fragment`{.docutils .literal}, or `light`{.docutils
.literal}), and thus cannot be used to declare functions, varyings,
uniforms, or global constants.
:::
::::::
:::::::
