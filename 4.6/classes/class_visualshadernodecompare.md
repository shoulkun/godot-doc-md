:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodecompare .section}
[]{#class-visualshadernodecompare}

# VisualShaderNodeCompare

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A comparison function for common types within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Compares `a`{.docutils .literal} and `b`{.docutils .literal} of
:ref:\`type\<class_VisualShaderNodeCompare_property_type\>\` by
:ref:\`function\<class_VisualShaderNodeCompare_property_function\>\`.
Returns a boolean scalar. Translates to `if`{.docutils .literal}
instruction in shader code.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------ ------------------------------------------------------------------------ -------------------------
  :ref:\`Condition\<enum_VisualShaderNodeCompare_Condition\>\`             :ref:\`condition\<class_VisualShaderNodeCompare_property_condition\>\`   `0`{.docutils .literal}
  :ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\`               :ref:\`function\<class_VisualShaderNodeCompare_property_function\>\`     `0`{.docutils .literal}
  :ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`   :ref:\`type\<class_VisualShaderNodeCompare_property_type\>\`             `0`{.docutils .literal}
  ------------------------------------------------------------------------ ------------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ComparisonType**:
:ref:\`🔗\<enum_VisualShaderNodeCompare_ComparisonType\>\`

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**CTYPE_SCALAR** = `0`{.docutils .literal}

A floating-point scalar.

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**CTYPE_SCALAR_INT** = `1`{.docutils .literal}

An integer scalar.

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**CTYPE_SCALAR_UINT** = `2`{.docutils .literal}

An unsigned integer scalar.

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**CTYPE_VECTOR_2D** = `3`{.docutils .literal}

A 2D vector type.

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**CTYPE_VECTOR_3D** = `4`{.docutils .literal}

A 3D vector type.

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**CTYPE_VECTOR_4D** = `5`{.docutils .literal}

A 4D vector type.

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**CTYPE_BOOLEAN** = `6`{.docutils .literal}

A boolean type.

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**CTYPE_TRANSFORM** = `7`{.docutils .literal}

A transform (`mat4`{.docutils .literal}) type.

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**CTYPE_MAX** = `8`{.docutils .literal}

Represents the size of the
:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
enum.

------------------------------------------------------------------------

enum **Function**: :ref:\`🔗\<enum_VisualShaderNodeCompare_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\`
**FUNC_EQUAL** = `0`{.docutils .literal}

Comparison for equality (`a == b`{.docutils .literal}).

:ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\`
**FUNC_NOT_EQUAL** = `1`{.docutils .literal}

Comparison for inequality (`a != b`{.docutils .literal}).

:ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\`
**FUNC_GREATER_THAN** = `2`{.docutils .literal}

Comparison for greater than (`a > b`{.docutils .literal}). Cannot be
used if :ref:\`type\<class_VisualShaderNodeCompare_property_type\>\` set
to
:ref:\`CTYPE_BOOLEAN\<class_VisualShaderNodeCompare_constant_CTYPE_BOOLEAN\>\`
or
:ref:\`CTYPE_TRANSFORM\<class_VisualShaderNodeCompare_constant_CTYPE_TRANSFORM\>\`.

:ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\`
**FUNC_GREATER_THAN_EQUAL** = `3`{.docutils .literal}

Comparison for greater than or equal (`a >= b`{.docutils .literal}).
Cannot be used if
:ref:\`type\<class_VisualShaderNodeCompare_property_type\>\` set to
:ref:\`CTYPE_BOOLEAN\<class_VisualShaderNodeCompare_constant_CTYPE_BOOLEAN\>\`
or
:ref:\`CTYPE_TRANSFORM\<class_VisualShaderNodeCompare_constant_CTYPE_TRANSFORM\>\`.

:ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\`
**FUNC_LESS_THAN** = `4`{.docutils .literal}

Comparison for less than (`a < b`{.docutils .literal}). Cannot be used
if :ref:\`type\<class_VisualShaderNodeCompare_property_type\>\` set to
:ref:\`CTYPE_BOOLEAN\<class_VisualShaderNodeCompare_constant_CTYPE_BOOLEAN\>\`
or
:ref:\`CTYPE_TRANSFORM\<class_VisualShaderNodeCompare_constant_CTYPE_TRANSFORM\>\`.

:ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\`
**FUNC_LESS_THAN_EQUAL** = `5`{.docutils .literal}

Comparison for less than or equal (`a <= b`{.docutils .literal}). Cannot
be used if :ref:\`type\<class_VisualShaderNodeCompare_property_type\>\`
set to
:ref:\`CTYPE_BOOLEAN\<class_VisualShaderNodeCompare_constant_CTYPE_BOOLEAN\>\`
or
:ref:\`CTYPE_TRANSFORM\<class_VisualShaderNodeCompare_constant_CTYPE_TRANSFORM\>\`.

:ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\` **FUNC_MAX**
= `6`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\` enum.

------------------------------------------------------------------------

enum **Condition**:
:ref:\`🔗\<enum_VisualShaderNodeCompare_Condition\>\`

:ref:\`Condition\<enum_VisualShaderNodeCompare_Condition\>\`
**COND_ALL** = `0`{.docutils .literal}

The result will be `true`{.docutils .literal} if all components in the
vector satisfy the comparison condition.

:ref:\`Condition\<enum_VisualShaderNodeCompare_Condition\>\`
**COND_ANY** = `1`{.docutils .literal}

The result will be `true`{.docutils .literal} if any component in the
vector satisfies the comparison condition.

:ref:\`Condition\<enum_VisualShaderNodeCompare_Condition\>\`
**COND_MAX** = `2`{.docutils .literal}

Represents the size of the
:ref:\`Condition\<enum_VisualShaderNodeCompare_Condition\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Condition\<enum_VisualShaderNodeCompare_Condition\>\`
**condition** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeCompare_property_condition\>\`

- \|void\| **set_condition**(value:
  :ref:\`Condition\<enum_VisualShaderNodeCompare_Condition\>\`)
- :ref:\`Condition\<enum_VisualShaderNodeCompare_Condition\>\`
  **get_condition**()

Extra condition which is applied if
:ref:\`type\<class_VisualShaderNodeCompare_property_type\>\` is set to
:ref:\`CTYPE_VECTOR_3D\<class_VisualShaderNodeCompare_constant_CTYPE_VECTOR_3D\>\`.

------------------------------------------------------------------------

:ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\` **function**
= `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeCompare_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeCompare_Function\>\`
  **get_function**()

A comparison function.

------------------------------------------------------------------------

:ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
**type** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeCompare_property_type\>\`

- \|void\| **set_comparison_type**(value:
  :ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`)
- :ref:\`ComparisonType\<enum_VisualShaderNodeCompare_ComparisonType\>\`
  **get_comparison_type**()

The type to be used in the comparison.
:::
:::::::
::::::::
