:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeuintfunc .section}
[]{#class-visualshadernodeuintfunc}

# VisualShaderNodeUIntFunc

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An unsigned scalar integer function to be used within the visual shader
graph.

::: {#description .classref-introduction-group .section}
## Description

Accept an unsigned integer scalar (`x`{.docutils .literal}) to the input
port and transform it according to
:ref:\`function\<class_VisualShaderNodeUIntFunc_property_function\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------- ----------------------------------------------------------------------- -------------------------
  :ref:\`Function\<enum_VisualShaderNodeUIntFunc_Function\>\`   :ref:\`function\<class_VisualShaderNodeUIntFunc_property_function\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------- ----------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Function**: :ref:\`🔗\<enum_VisualShaderNodeUIntFunc_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeUIntFunc_Function\>\`
**FUNC_NEGATE** = `0`{.docutils .literal}

Negates the `x`{.docutils .literal} using [`-(x)`{.docutils
.literal}](.pre).

:ref:\`Function\<enum_VisualShaderNodeUIntFunc_Function\>\`
**FUNC_BITWISE_NOT** = `1`{.docutils .literal}

Returns the result of bitwise `NOT`{.docutils .literal} operation on the
integer. Translates to `~a`{.docutils .literal} in the Godot Shader
Language.

:ref:\`Function\<enum_VisualShaderNodeUIntFunc_Function\>\` **FUNC_MAX**
= `2`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeUIntFunc_Function\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Function\<enum_VisualShaderNodeUIntFunc_Function\>\` **function**
= `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeUIntFunc_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeUIntFunc_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeUIntFunc_Function\>\`
  **get_function**()

A function to be applied to the scalar.
:::
:::::::
::::::::
