:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeintfunc .section}
[]{#class-visualshadernodeintfunc}

# VisualShaderNodeIntFunc

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A scalar integer function to be used within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Accept an integer scalar (`x`{.docutils .literal}) to the input port and
transform it according to
:ref:\`function\<class_VisualShaderNodeIntFunc_property_function\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ ---------------------------------------------------------------------- -------------------------
  :ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\`   :ref:\`function\<class_VisualShaderNodeIntFunc_property_function\>\`   `2`{.docutils .literal}
  ------------------------------------------------------------ ---------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Function**: :ref:\`🔗\<enum_VisualShaderNodeIntFunc_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\` **FUNC_ABS**
= `0`{.docutils .literal}

Returns the absolute value of the parameter. Translates to
`abs(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\`
**FUNC_NEGATE** = `1`{.docutils .literal}

Negates the `x`{.docutils .literal} using [`-(x)`{.docutils
.literal}](.pre).

:ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\` **FUNC_SIGN**
= `2`{.docutils .literal}

Extracts the sign of the parameter. Translates to `sign(x)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\`
**FUNC_BITWISE_NOT** = `3`{.docutils .literal}

Returns the result of bitwise `NOT`{.docutils .literal} operation on the
integer. Translates to `~a`{.docutils .literal} in the Godot Shader
Language.

:ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\` **FUNC_MAX**
= `4`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\` **function**
= `2`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeIntFunc_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeIntFunc_Function\>\`
  **get_function**()

A function to be applied to the scalar.
:::
:::::::
::::::::
