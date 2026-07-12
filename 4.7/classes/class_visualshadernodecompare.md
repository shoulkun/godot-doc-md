github_url
:   hide

# VisualShaderNodeCompare {#class_VisualShaderNodeCompare}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A comparison function for common types within the visual shader graph.

## Description

Compares `a` and `b` of [type](#class_VisualShaderNodeCompare_property_type) by [function](#class_VisualShaderNodeCompare_property_function). Returns a boolean scalar. Translates to `if` instruction in shader code.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeCompare_ComparisonType}
:::

enum **ComparisonType**: [🔗](#enum_VisualShaderNodeCompare_ComparisonType)

::: {#class_VisualShaderNodeCompare_constant_CTYPE_SCALAR}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **CTYPE_SCALAR** = `0`

A floating-point scalar.

::: {#class_VisualShaderNodeCompare_constant_CTYPE_SCALAR_INT}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **CTYPE_SCALAR_INT** = `1`

An integer scalar.

::: {#class_VisualShaderNodeCompare_constant_CTYPE_SCALAR_UINT}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **CTYPE_SCALAR_UINT** = `2`

An unsigned integer scalar.

::: {#class_VisualShaderNodeCompare_constant_CTYPE_VECTOR_2D}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **CTYPE_VECTOR_2D** = `3`

A 2D vector type.

::: {#class_VisualShaderNodeCompare_constant_CTYPE_VECTOR_3D}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **CTYPE_VECTOR_3D** = `4`

A 3D vector type.

::: {#class_VisualShaderNodeCompare_constant_CTYPE_VECTOR_4D}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **CTYPE_VECTOR_4D** = `5`

A 4D vector type.

::: {#class_VisualShaderNodeCompare_constant_CTYPE_BOOLEAN}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **CTYPE_BOOLEAN** = `6`

A boolean type.

::: {#class_VisualShaderNodeCompare_constant_CTYPE_TRANSFORM}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **CTYPE_TRANSFORM** = `7`

A transform (`mat4`) type.

::: {#class_VisualShaderNodeCompare_constant_CTYPE_MAX}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **CTYPE_MAX** = `8`

Represents the size of the [ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) enum.

------------------------------------------------------------------------

::: {#enum_VisualShaderNodeCompare_Function}
:::

enum **Function**: [🔗](#enum_VisualShaderNodeCompare_Function)

::: {#class_VisualShaderNodeCompare_constant_FUNC_EQUAL}
:::

[Function](#enum_VisualShaderNodeCompare_Function) **FUNC_EQUAL** = `0`

Comparison for equality (`a == b`).

::: {#class_VisualShaderNodeCompare_constant_FUNC_NOT_EQUAL}
:::

[Function](#enum_VisualShaderNodeCompare_Function) **FUNC_NOT_EQUAL** = `1`

Comparison for inequality (`a != b`).

::: {#class_VisualShaderNodeCompare_constant_FUNC_GREATER_THAN}
:::

[Function](#enum_VisualShaderNodeCompare_Function) **FUNC_GREATER_THAN** = `2`

Comparison for greater than (`a > b`). Cannot be used if [type](#class_VisualShaderNodeCompare_property_type) set to [CTYPE_BOOLEAN](#class_VisualShaderNodeCompare_constant_CTYPE_BOOLEAN) or [CTYPE_TRANSFORM](#class_VisualShaderNodeCompare_constant_CTYPE_TRANSFORM).

::: {#class_VisualShaderNodeCompare_constant_FUNC_GREATER_THAN_EQUAL}
:::

[Function](#enum_VisualShaderNodeCompare_Function) **FUNC_GREATER_THAN_EQUAL** = `3`

Comparison for greater than or equal (`a >= b`). Cannot be used if [type](#class_VisualShaderNodeCompare_property_type) set to [CTYPE_BOOLEAN](#class_VisualShaderNodeCompare_constant_CTYPE_BOOLEAN) or [CTYPE_TRANSFORM](#class_VisualShaderNodeCompare_constant_CTYPE_TRANSFORM).

::: {#class_VisualShaderNodeCompare_constant_FUNC_LESS_THAN}
:::

[Function](#enum_VisualShaderNodeCompare_Function) **FUNC_LESS_THAN** = `4`

Comparison for less than (`a < b`). Cannot be used if [type](#class_VisualShaderNodeCompare_property_type) set to [CTYPE_BOOLEAN](#class_VisualShaderNodeCompare_constant_CTYPE_BOOLEAN) or [CTYPE_TRANSFORM](#class_VisualShaderNodeCompare_constant_CTYPE_TRANSFORM).

::: {#class_VisualShaderNodeCompare_constant_FUNC_LESS_THAN_EQUAL}
:::

[Function](#enum_VisualShaderNodeCompare_Function) **FUNC_LESS_THAN_EQUAL** = `5`

Comparison for less than or equal (`a <= b`). Cannot be used if [type](#class_VisualShaderNodeCompare_property_type) set to [CTYPE_BOOLEAN](#class_VisualShaderNodeCompare_constant_CTYPE_BOOLEAN) or [CTYPE_TRANSFORM](#class_VisualShaderNodeCompare_constant_CTYPE_TRANSFORM).

::: {#class_VisualShaderNodeCompare_constant_FUNC_MAX}
:::

[Function](#enum_VisualShaderNodeCompare_Function) **FUNC_MAX** = `6`

Represents the size of the [Function](#enum_VisualShaderNodeCompare_Function) enum.

------------------------------------------------------------------------

::: {#enum_VisualShaderNodeCompare_Condition}
:::

enum **Condition**: [🔗](#enum_VisualShaderNodeCompare_Condition)

::: {#class_VisualShaderNodeCompare_constant_COND_ALL}
:::

[Condition](#enum_VisualShaderNodeCompare_Condition) **COND_ALL** = `0`

The result will be `true` if all components in the vector satisfy the comparison condition.

::: {#class_VisualShaderNodeCompare_constant_COND_ANY}
:::

[Condition](#enum_VisualShaderNodeCompare_Condition) **COND_ANY** = `1`

The result will be `true` if any component in the vector satisfies the comparison condition.

::: {#class_VisualShaderNodeCompare_constant_COND_MAX}
:::

[Condition](#enum_VisualShaderNodeCompare_Condition) **COND_MAX** = `2`

Represents the size of the [Condition](#enum_VisualShaderNodeCompare_Condition) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeCompare_property_condition}
:::

[Condition](#enum_VisualShaderNodeCompare_Condition) **condition** = `0` [🔗](#class_VisualShaderNodeCompare_property_condition)

- void (No return value.) **set_condition**(value: [Condition](#enum_VisualShaderNodeCompare_Condition))
- [Condition](#enum_VisualShaderNodeCompare_Condition) **get_condition**()

Extra condition which is applied if [type](#class_VisualShaderNodeCompare_property_type) is set to [CTYPE_VECTOR_3D](#class_VisualShaderNodeCompare_constant_CTYPE_VECTOR_3D).

------------------------------------------------------------------------

::: {#class_VisualShaderNodeCompare_property_function}
:::

[Function](#enum_VisualShaderNodeCompare_Function) **function** = `0` [🔗](#class_VisualShaderNodeCompare_property_function)

- void (No return value.) **set_function**(value: [Function](#enum_VisualShaderNodeCompare_Function))
- [Function](#enum_VisualShaderNodeCompare_Function) **get_function**()

A comparison function.

------------------------------------------------------------------------

::: {#class_VisualShaderNodeCompare_property_type}
:::

[ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **type** = `0` [🔗](#class_VisualShaderNodeCompare_property_type)

- void (No return value.) **set_comparison_type**(value: [ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType))
- [ComparisonType](#enum_VisualShaderNodeCompare_ComparisonType) **get_comparison_type**()

The type to be used in the comparison.
