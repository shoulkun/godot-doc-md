:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeuvfunc .section}
[]{#class-visualshadernodeuvfunc}

# VisualShaderNodeUVFunc

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Contains functions to modify texture coordinates (`uv`{.docutils
.literal}) to be used within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

UV functions are similar to :ref:\`Vector2\<class_Vector2\>\` functions,
but the input port of this node uses the shader\'s UV value by default.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- --------------------------------------------------------------------- -------------------------
  :ref:\`Function\<enum_VisualShaderNodeUVFunc_Function\>\`   :ref:\`function\<class_VisualShaderNodeUVFunc_property_function\>\`   `0`{.docutils .literal}
  ----------------------------------------------------------- --------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Function**: :ref:\`🔗\<enum_VisualShaderNodeUVFunc_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeUVFunc_Function\>\`
**FUNC_PANNING** = `0`{.docutils .literal}

Translates `uv`{.docutils .literal} by using `scale`{.docutils .literal}
and `offset`{.docutils .literal} values using the following formula:
`uv = uv + offset * scale`{.docutils .literal}. `uv`{.docutils .literal}
port is connected to `UV`{.docutils .literal} built-in by default.

:ref:\`Function\<enum_VisualShaderNodeUVFunc_Function\>\`
**FUNC_SCALING** = `1`{.docutils .literal}

Scales `uv`{.docutils .literal} by using `scale`{.docutils .literal} and
`pivot`{.docutils .literal} values using the following formula:
`uv = (uv - pivot) * scale + pivot`{.docutils .literal}. `uv`{.docutils
.literal} port is connected to `UV`{.docutils .literal} built-in by
default.

:ref:\`Function\<enum_VisualShaderNodeUVFunc_Function\>\` **FUNC_MAX** =
`2`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeUVFunc_Function\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Function\<enum_VisualShaderNodeUVFunc_Function\>\` **function** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeUVFunc_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeUVFunc_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeUVFunc_Function\>\`
  **get_function**()

A function to be applied to the texture coordinates.
:::
:::::::
::::::::
