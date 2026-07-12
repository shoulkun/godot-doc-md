:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodetransformfunc .section}
[]{#class-visualshadernodetransformfunc}

# VisualShaderNodeTransformFunc

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Computes a :ref:\`Transform3D\<class_Transform3D\>\` function within the
visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Computes an inverse or transpose function on the provided
:ref:\`Transform3D\<class_Transform3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------ ---------------------------------------------------------------------------- -------------------------
  :ref:\`Function\<enum_VisualShaderNodeTransformFunc_Function\>\`   :ref:\`function\<class_VisualShaderNodeTransformFunc_property_function\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------------ ---------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Function**:
:ref:\`🔗\<enum_VisualShaderNodeTransformFunc_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeTransformFunc_Function\>\`
**FUNC_INVERSE** = `0`{.docutils .literal}

Perform the inverse operation on the
:ref:\`Transform3D\<class_Transform3D\>\` matrix.

:ref:\`Function\<enum_VisualShaderNodeTransformFunc_Function\>\`
**FUNC_TRANSPOSE** = `1`{.docutils .literal}

Perform the transpose operation on the
:ref:\`Transform3D\<class_Transform3D\>\` matrix.

:ref:\`Function\<enum_VisualShaderNodeTransformFunc_Function\>\`
**FUNC_MAX** = `2`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeTransformFunc_Function\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Function\<enum_VisualShaderNodeTransformFunc_Function\>\`
**function** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTransformFunc_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeTransformFunc_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeTransformFunc_Function\>\`
  **get_function**()

The function to be computed.
:::
:::::::
::::::::
