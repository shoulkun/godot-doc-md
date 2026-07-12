:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeis .section}
[]{#class-visualshadernodeis}

# VisualShaderNodeIs

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A boolean comparison operator to be used within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Returns the boolean result of the comparison between `INF`{.docutils
.literal} or `NaN`{.docutils .literal} and a scalar parameter.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ----------------------------------------------------------------- -------------------------
  :ref:\`Function\<enum_VisualShaderNodeIs_Function\>\`   :ref:\`function\<class_VisualShaderNodeIs_property_function\>\`   `0`{.docutils .literal}
  ------------------------------------------------------- ----------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Function**: :ref:\`🔗\<enum_VisualShaderNodeIs_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeIs_Function\>\` **FUNC_IS_INF** =
`0`{.docutils .literal}

Comparison with `INF`{.docutils .literal} (Infinity).

:ref:\`Function\<enum_VisualShaderNodeIs_Function\>\` **FUNC_IS_NAN** =
`1`{.docutils .literal}

Comparison with `NaN`{.docutils .literal} (Not a Number; indicates
invalid numeric results, such as division by zero).

:ref:\`Function\<enum_VisualShaderNodeIs_Function\>\` **FUNC_MAX** =
`2`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeIs_Function\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Function\<enum_VisualShaderNodeIs_Function\>\` **function** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeIs_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeIs_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeIs_Function\>\`
  **get_function**()

The comparison function.
:::
:::::::
::::::::
